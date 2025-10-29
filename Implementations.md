In this project, Response model was modified and a Response controller was added. 

# Response Type Mapping
- **Purpose**: In Expertiza, each Response is associated with a specific type of ResponseMap (e.g., ReviewResponseMap, TeammateReviewResponseMap, QuizResponseMap, etc.). To display a readable label such as “Review” or “Teammate Review” on the front end, a mapping system is added to convert each ResponseMap subclass into a human-friendly name.

- **Implementation Summary**: The following code is added in app/models/response.rb:

```ruby
KIND_LABELS = {
  'ReviewResponseMap'          => 'Review',
  'TeammateReviewResponseMap'  => 'Teammate Review',
  'BookmarkRatingResponseMap'  => 'Bookmark Review',
  'QuizResponseMap'            => 'Quiz',
  'SurveyResponseMap'          => 'Survey',
  'AssignmentSurveyResponseMap'=> 'Assignment Survey',
  'GlobalSurveyResponseMap'    => 'Global Survey',
  'CourseSurveyResponseMap'    => 'Course Survey',
  'FeedbackResponseMap'        => 'Feedback'
}.freeze

def kind_name
    return 'Response' if map.nil?

    klass_name = map.class.name
    # use hash for the mapping first
    if (label = KIND_LABELS[klass_name]).present?
      return label
    end
  
    # back up plan: use get_title
    if map.respond_to?(:get_title)
      title = map.get_title
      return title if title.present?
    end
  
    # response type doesn't exist
    'Unknown Type'
  end
```

- **How It Works**
  - Look for the Hash mapping first (KIND_LABELS): Curated mapping from ResponseMap subclass → label. This fixes cases where inheritance would otherwise return the wrong title (e.g., TeammateReviewResponseMap inheriting “Review”).
  - get_title second: For legacy/older subclasses that already define get_title, we use it as a fallback
  - Default: If we cannot determine a label (no map, no mapping, no title), we return "Unknown Type" (or "Response" if the association is missing).


# Authorization Logic — action_allowed?
- **Purpose**: To ensure that only users with the proper roles (Reviewer, Instructor, or Admin) can perform specific actions on Responses. This prevents unauthorized users from creating, modifying, or deleting responses.

- **Implementation Summary**: The following method was implemented in app/controllers/responses_controller.rb:

```ruby
def action_allowed?
    case action_name
    when 'create', 'update', 'save_draft', 'submit'
      render json: { error: 'forbidden' }, status: :forbidden unless has_role?('Reviewer')
    when 'unsubmit', 'destroy'
      render json: { error: 'forbidden' }, status: :forbidden unless has_role?('Instructor') || has_role?('Admin')
    end
 end

private

def owns_response_or_map?
    # Member actions: we have @response from set_response
    return @response.map&.reviewer == current_user if @response&.map && current_user

    # Collection actions (create, next_action): check map ownership
    map_id = params[:response_map_id] || params[:map_id]
    return false if map_id.blank?


    map = ResponseMap.find_by(id: map_id)
    return false unless map

    map.reviewer == current_user
  end
```

- **How It Works**
  - For Reviewers, only the actions create, update, save_draft, submit, and next_action are allowed.
  - For Instructors and Admins, only unsubmit (reopen) and destroy (delete) are permitted.
  - The helper method owns_response_or_map? ensures that the reviewer can only access their own assigned response or response map.
  - If a user lacks permission, a 403 Forbidden JSON response is returned.

# Creating a New Response (Linked to Correct ResponseMap)
- **Purpose**: When a reviewer begins a review, the system must create a new Response that is correctly linked to the ResponseMap record assigned to that reviewer–reviewee pair.
- **Implementation Summary**: The following method was implemented in ResponsesController#create:

```ruby
def create
  @response_map = ResponseMap.find_by(id: params[:response_map_id] || params[:map_id])
  return render json: { error: 'ResponseMap not found' }, status: :not_found unless @response_map

  @response = Response.new(
    map_id: @response_map.id,
    is_submitted: false,
    created_at: Time.current
  )

  if @response.save
    render json: { message: 'Response draft created successfully', response: @response }, status: :created
  else
    render json: { error: @response.errors.full_messages.to_sentence }, status: :unprocessable_entity
  end
end
```

- **How It Works**
  - The system looks up the ResponseMap using map_id or response_map_id.
  - If the map exists, a new draft Response is created with is_submitted: false.
  - The Response becomes linked to the appropriate reviewer and reviewee through the map.
  - Proper error handling ensures invalid map IDs or save failures are reported.

# Saving Drafts
- **Purpose**: Reviewers may need to save progress without submitting the full review. This feature enables draft saving so that they can return later to complete it.
- **Implementation Summary**: The following method was implemented in ResponsesController#save_draft:

```ruby
 def update
    return render json: { error: 'forbidden' }, status: :forbidden if @response.is_submitted?
    return render json: { error: 'Deadline has passed' }, status: :forbidden unless deadline_open?(@response)

    if @response.update(response_params)
      render json: { message: 'Draft updated successfully', response: @response }, status: :ok
    else
      render json: { error: @response.errors.full_messages.to_sentence }, status: :unprocessable_entity
    end
end
```

- **How It Works**
  - Reviewers can save partial work anytime before the submission deadline.
  - The is_submitted flag ensures that once a response is submitted, it can no longer be modified.
  - The deadline_open? method validates that the due date has not passed.
  - Drafts are stored using Rails’ nested attribute support for updating associated scores.

# Editing Drafts (Before Submission)
- **Purpose**: Allows reviewers to revise an existing draft as long as it has not been submitted and the submission deadline is still open.
- **Implementation Summary**: The following method was implemented in ResponsesController#update:

```ruby
def update
  return render json: { error: 'forbidden' }, status: :forbidden if @response.is_submitted?
  return render json: { error: 'Deadline has passed' }, status: :forbidden unless deadline_open?(@response)

  if @response.update(response_params)
    render json: { message: 'Draft updated successfully', response: @response }, status: :ok
  else
    render json: { error: @response.errors.full_messages.to_sentence }, status: :unprocessable_entity
  end
end
```

- **How It Works**
  - A reviewer can edit responses only if:
    * The response is still a draft (is_submitted == false), and
    * The assignment deadline is still valid.
  - Once updated, the response remains a draft until explicitly submitted.

# Submitting Responses
- **Purpose**: When a reviewer submits a response, it becomes locked, and the system calculates a total score from the rubric answers.
- **Implementation Summary**: The following method was implemented in ResponsesController#submit and Response#aggregate_questionnaire_score.

```ruby
def submit
  return render json: { error: 'Response not found' }, status: :not_found unless @response
  return render json: { error: 'Response already submitted' }, status: :unprocessable_entity if @response.is_submitted?
  return render json: { error: 'Deadline has passed' }, status: :forbidden unless deadline_open?(@response)

  unanswered = @response.scores.select { |a| a.answer.nil? }
  return render json: { error: 'All rubric items must be answered' }, status: :unprocessable_entity unless unanswered.empty?

  @response.is_submitted = true
  @response.submitted_at = Time.current

  total_score = @response.aggregate_questionnaire_score

  if @response.save
    render json: { message: 'Response submitted successfully', response: @response, total_score: total_score }, status: :ok
  else
    render json: { error: @response.errors.full_messages.to_sentence }, status: :unprocessable_entity
  end
end
```
```ruby
def aggregate_questionnaire_score
  sum = 0
  scores.each do |s|
    item = Item.find(s.question_id)
    sum += s.answer * item.weight unless s.answer.nil? || !item.scorable?
  end
  sum
end
```

- **How It Works**
  - Ensures all rubric items are filled before submission.
  - Marks the response as submitted (is_submitted = true) and locks further edits.
  - Uses the helper aggregate_questionnaire_score to calculate total points based on the rubric’s weighted answers.
  - Returns the computed total score in the response payload.

# Unsubmitting Responses (Instructor/Admin Privilege)
- **Purpose**: Instructors or administrators may reopen a submitted response so that the reviewer can make further changes.
- **Implementation Summary**: The following method was implemented in ResponsesController#unsubmit:

```ruby
def unsubmit
  return render json: { error: 'Response not found' }, status: :not_found unless @response

  if @response.is_submitted?
    @response.update(is_submitted: false, submitted_at: nil)
    render json: { message: 'Response reopened for revision', response: @response }, status: :ok
  else
    render json: { error: 'Response already unsubmitted' }, status: :unprocessable_entity
  end
end
```

- **How It Works**
  - Authorized only for Instructors and Admins through the action_allowed? check.
  - Changes the response’s status back to unsubmitted, allowing the reviewer to edit again.
  - Prevents errors if the response is already open.

# Deleting Responses
- **Purpose**: Allows Instructors and Admins to delete invalid, test, or redundant responses.
- **Implementation Summary**: The following method was implemented in ResponsesController#destroy:

```ruby
def destroy
  return render json: { error: 'Response not found' }, status: :not_found unless @response
  @response.destroy
  head :no_content
rescue StandardError => e
  render json: { error: e.message }, status: :unprocessable_entity
end
```

- **How It Works**
  - Accessible only to users with the Instructor or Admin role.
  - The dependent: :destroy in ResponseMap ensures that associated Answer records are automatically removed.
  - Provides clean error handling with proper HTTP status codes.

# Showing “Update” Instead of “Edit” for New Rounds or Versions
- **Purpose**: When a new round begins or a team submits a new artifact version, reviewers should see an “Update” option to start a new review instead of editing the old one.
- **Implementation Summary**: Added logic in ResponseMap#needs_update_link? and ResponsesController#next_action, with routing in config/routes.rb.

```ruby
# app/models/response_map.rb
def needs_update_link?
  return true if response.empty?

  last = Response.where(map_id: map_id)
                 .order(Arel.sql('COALESCE(submitted_at, created_at) DESC'))
                 .first

  if reviewee.respond_to?(:latest_submission_at) && last&.submitted_at
    return reviewee.latest_submission_at > last.submitted_at
  end

  if respond_to?(:current_round) && last.respond_to?(:round)
    return last.round.to_i < current_round.to_i
  end

  false
end
```
```ruby
# app/models/response_map.rb
def needs_update_link?
  return true if response.empty?

  last = Response.where(map_id: map_id)
                 .order(Arel.sql('COALESCE(submitted_at, created_at) DESC'))
                 .first

  if reviewee.respond_to?(:latest_submission_at) && last&.submitted_at
    return reviewee.latest_submission_at > last.submitted_at
  end

  if respond_to?(:current_round) && last.respond_to?(:round)
    return last.round.to_i < current_round.to_i
  end

  false
end
```
```ruby
# config/routes.rb
resources :responses do
  collection do
    get :next_action # GET /responses/next_action?map_id=123
  end
  member do
    patch :save_draft
    patch :submit
    patch :unsubmit
  end
end
```

- **How It Works**
  - needs_update_link? checks whether:
    * The team’s latest submission occurred after the last review (new version).
    * The current round number is higher than the last review’s round (new round).
  - Based on this, /responses/next_action returns "update" or "edit".
  - The frontend can display an Update button when a new review should start.

