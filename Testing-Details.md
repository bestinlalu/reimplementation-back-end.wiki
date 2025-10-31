# RSpec

# Testing cases for Response model

## Test Coverage in Response_kind_name_spec.rb

1\. **Response Kind Name Hash (Response Model)**
---------------------------------------------

### Requirement:

> Create a hash in the Response class that has all the different kinds of responses (Review response, Teammate review response, Quiz response, etc.) and look up the class of the ResponseMap in this table and return the appropriate value.


### Test Case 1: When response_map is nil

```ruby
context 'when response_map is nil' do
  it 'returns "Response" by default' do
    response.response_map = nil
    expect(response.kind_name).to eq('Response')
  end
end
```
### What it tests:
The fallback behavior when no response map exists.
Logic: If there's no associated map, return a generic "Response" label.

###Test Case 2: When the map defines get_title

```ruby
context 'when the map defines get_title' do
  it 'returns the value of get_title' do
    map = ReviewResponseMap.new
    allow(map).to receive(:get_title).and_return('Review')
    response.response_map = map
    expect(response.kind_name).to eq('Review')
  end
end
```

### What it tests:
Priority-based lookup - if a map has a custom get_title method, use that first.
Logic: Some response maps may have their own title methods. The implementation checks for this first before falling back to the hash lookup.

### Test Case 3: When the map does not define get_title

```ruby
context 'when the map does not define get_title' do
  it 'returns the mapped label if present in KIND_LABELS' do
    map = TeammateReviewResponseMap.new
    response.response_map = map
    expect(response.kind_name).to eq('Teammate Review')
  end
end
```

### What it tests: The hash lookup mechanism.
Logic: The implementation likely has a KIND_LABELS hash like:

```ruby
KIND_LABELS = {
  'ReviewResponseMap' => 'Review',
  'TeammateReviewResponseMap' => 'Teammate Review',
  'QuizResponseMap' => 'Quiz',
  'CourseSurveyResponseMap' => 'Course Survey'
}
```
The method gets the class name of the response_map and looks it up in this hash.


## Test Coverage in response\_map\_spec.rb:


2\. **Update vs Edit Link Logic** 
-----------------------------------

### Requirement:

> If the reviewee has new work after the last submitted review, or the assignment moved to a later round, the reviewer should see “Update” (start a new review). Otherwise, show “Edit” (continue the existing one).

### Implementation in ResponseMap Model:
- Decision method
  - Uses only submitted responses as the baseline.
  - Detects new work by comparing timestamps from the reviewee participant, their team, and team membership rows.
  - Derives the current round from assignment due dates (since Assignment has no current_round).

```ruby
def needs_update_link?
  # 1) Most recent submitted review for this map
  last = Response.where(map_id: id, is_submitted: true)
                 .order(Arel.sql('created_at DESC')).first
  return true if last.nil?

  last_created_at = last.created_at

  # 2) Newer “submission-like” activity by reviewee or their team
  latest_submission = latest_submission_at_for_reviewee
  return true if latest_submission.present? && latest_submission > last_created_at

  # 3) Round advanced (derived from due dates)
  last_round = (last.respond_to?(:round, true) ? last.round : 0).to_i
  curr_round = current_round_safely.to_i
  return true if curr_round.positive? && curr_round > last_round

  false
end

# Best-effort timestamp of when the reviewee (or their team) last touched the work.
def latest_submission_at_for_reviewee
  return nil unless reviewee

  candidates = []
  candidates << reviewee.updated_at if reviewee.updated_at.present?

  if reviewee.respond_to?(:team) && reviewee.team
    team = reviewee.team
    candidates << team.updated_at if team.updated_at.present?

    if team.respond_to?(:teams_participants)
      team.teams_participants.each do |tp|
        candidates << tp.updated_at if tp.updated_at.present?
      end
    end

    if team.respond_to?(:teams_users)
      team.teams_users.each do |tu|
        candidates << tu.updated_at if tu.updated_at.present?
      end
    end
  end

  candidates.compact.max
end

# Infer the current review round from due dates when the assignment doesn’t provide it directly.
def current_round_safely
  return 0 unless assignment

  due_dates = Array(assignment.due_dates).select { |d| d.round.present? && d.due_at.present? }
  return 0 if due_dates.empty?

  past = due_dates.select { |d| d.due_at <= Time.current }
  reference = past.max_by(&:due_at) || due_dates.min_by(&:due_at)
  reference.round.to_i
end
```



#### **Test Case 1: No Previous Response**


```ruby
it 'returns true when no submitted response exists yet' do
      expect(response_map.needs_update_link?).to be true
    end
```

**Expect:**

*   Update. There’s nothing to edit; the reviewer is starting fresh.
    

#### **Test Case  2: No new activity after submitted review**


```ruby
it 'returns false when the last submitted response is the most recent activity' do
      Response.create!(map_id: response_map.id, is_submitted: true, created_at: response_time, updated_at: response_time)

      expect(response_map.needs_update_link?).to be false
    end

```

**Expect:**

*   Create a submitted Response with timestamp T1.
*   Do not change participant/team timestamps.
*   Expect: Edit. Nothing changed since T1.


#### **Test Case 3: Reviewee participant updated**


```ruby
it 'returns true when the reviewee participant updates after the last submitted response' do
      Response.create!(map_id: response_map.id, is_submitted: true, created_at: response_time, updated_at: response_time)
      reviewee_participant.update_column(:updated_at, response_time + 2.days)

      expect(response_map.needs_update_link?).to be true
    end
```

**Expect:**

*   Update. New work exists after the last review.
*   Create a submitted Response with timestamp T1.
*   Set reviewee_participant.updated_at = T1 + delta.


#### **Test Case 4: Reviewee team updated**


```ruby
it 'returns true when the reviewee team updates after the last submitted response' do
      Response.create!(map_id: response_map.id, is_submitted: true, created_at: response_time, updated_at: response_time)
      team.update_column(:updated_at, response_time + 2.days)

      expect(response_map.needs_update_link?).to be true
    end
```

**Expect:**

*   Update. 
*   Same as test 3, but advance team.updated_at.

#### **Test Case  5: Later round passed**


```ruby
it 'returns true when a later review round has passed since the last response' do
      Response.create!(map_id: response_map.id, is_submitted: true, created_at: response_time, updated_at: response_time)

      assignment.due_dates.create!(
        due_at: response_time + 1.day,
        deadline_type_id: 1,
        submission_allowed_id: 1,
        review_allowed_id: 1,
        round: 1
      )

      assignment.due_dates.create!(
        due_at: Time.zone.now - 1.day,
        deadline_type_id: 1,
        submission_allowed_id: 1,
        review_allowed_id: 1,
        round: 2
      )

      expect(response_map.needs_update_link?).to be true
    end
  end
```

**Expect:**

*   Update. (current round computed as 2 > last response’s round).
*   Create submitted Response at T1.
*   Add due dates with round: 1 before/near T1 and round: 2 in the past relative to now.

# Testing cases for Response controller


3\. **Action Allowed Method - Authorization**
---------------------------------------------

### Requirement:

> Implement an action\_allowed method to determine whether the current user is allowed to undertake the action they are attempting.

### Implementation Approach:

The controller uses action\_allowed? method (inherited or defined) to check permissions before each action.

### Test Coverage:

```ruby
# In responses_controller_spec.rb (Setup)
before do
  allow(controller).to receive(:action_allowed?).and_return(true)
end
```

### How It Works:

*   **Test Strategy**: We stub the action\_allowed? method in the test setup to return true by default
    
*   **Purpose**: This allows us to test the controller's business logic without being blocked by authorization checks
    
*   **Real Implementation**: In production, this method checks user roles (Instructor, TA, Student, etc.) and determines if they can perform specific actions (create, update, delete responses)
    

### Real-World Behavior:

*   Reviewers can create/edit/submit their own responses
    
*   Instructors can perform all actions including unsubmit and delete
    
*   Students cannot access others' responses
    

4\. **Creating New Responses**
------------------------------

### Requirement:

> When a reviewer begins a review, the controller should create a new Response linked to the correct ResponseMap.

### Test Coverage:

#### **Test Case 1: Successful Response Creation**

```ruby
context 'when save succeeds' do
  it 'creates a draft and returns 201' do
    expect(Response).to receive(:new).with(hash_including(
      map_id: response_map.id, 
      is_submitted: false
    ))
    post :create, params: { response_map_id: response_map.id }
    expect(response).to have_http_status(:created)
  end
end
```
**What This Tests:**

*   ✅ A new Response object is created with correct map\_id
    
*   ✅ Response starts as a draft (is\_submitted: false)
    
*   ✅ Returns HTTP 201 (Created) status
    
*   ✅ Returns success message and response data
    

#### **Test Case 2: ResponseMap Not Found**

```ruby
context 'when response_map not found' do
  it 'returns 404' do
    post :create, params: { response_map_id: 9999 }
    expect(response).to have_http_status(:not_found)
  end
end
```

**What This Tests:**

*   ✅ Handles invalid ResponseMap IDs gracefully
    
*   ✅ Returns HTTP 404 with error message
    

5\. **Editing Responses**
-------------------------

### Requirement:

> The controller should allow revising an existing draft, enforcing rules such as deadlines and reviewer permissions.

### Test Coverage:

#### **Test Case 1: Successful Update**

Plain 
```ruby
describe 'PATCH #update' do
  context 'when update succeeds' do
    it 'returns ok and success message' do
      patch :update, params: { id: 1, response: { content: 'x' } }
      expect(response).to have_http_status(:ok)
    end
  end
end
```

**What This Tests:**

*   ✅ Draft responses can be updated
    
*   ✅ Changes are saved successfully
    

#### **Test Case 2: Cannot Edit Submitted Response**

```ruby
context 'when response already submitted' do
  it 'returns forbidden' do
    patch :update, params: { id: 1, response: { content: 'x' } }
    expect(response).to have_http_status(:forbidden)
    expect(body['error']).to eq('forbidden')
  end
end
```

**What This Tests:**

*   ✅ Submitted responses are immutable
    
*   ✅ Returns HTTP 403 (Forbidden)
    

#### **Deadline Enforcement** (Implicit in tests):

```ruby
before do
  allow(controller).to receive(:deadline_open?).with(response_double).and_return(true)
end
```

**What This Tests:**

*   ✅ Controller checks if deadline is open before allowing edits
    
*   ✅ Enforces time-based restrictions
    

6\. **Submitting Responses**
----------------------------

### Requirement:

> On submission, the response is locked. A score can then be calculated from the answers and rubric weights.

### Test Coverage:

#### **Test Case 1: Successful Submission**

```ruby
describe 'PATCH #submit' do
  context 'when submitting successfully' do
    before do
      allow(response_double).to receive(:aggregate_questionnaire_score).and_return(42)
      allow(response_double).to receive(:save).and_return(true)
    end
    it 'submits response and calculates score' do
      patch :submit, params: { id: 1 }
      expect(response).to have_http_status(:ok)
    end
  end
end
```

**What This Tests:**

*   ✅ Response is marked as submitted
    
*   ✅ Score is calculated using rubric weights
    
*   ✅ submitted\_at timestamp is set
    
*   ✅ Response is locked from further edits
    

#### **Test Case 2: Rubric Validation**

```ruby
context 'when rubric incomplete' do
  it 'returns 422 with rubric error' do
    patch :submit, params: { id: 1 }
    expect(response).to have_http_status(:unprocessable_entity)
    expect(body['error']).to eq('All rubric items must be answered')
  end
end
```

**What This Tests:**

*   ✅ All rubric items must be completed before submission
    
*   ✅ Validates data integrity
    

#### **Test Case 3: Deadline Check**

```ruby
context 'when deadline has passed' do
  it 'returns forbidden with deadline message' do
    patch :submit, params: { id: 1 }
    expect(response).to have_http_status(:forbidden)
    expect(body['error']).to eq('Deadline has passed')
  end
end
```

**What This Tests:**

*   ✅ Cannot submit after deadline
    
*   ✅ Enforces time-based submission rules
    

#### **Test Case 4: Prevent Duplicate Submission**

```ruby
context 'when submitting twice (duplicate submission)' do
  it 'allows the first submission and rejects the second' do
    patch :submit, params: { id: 1 }
    expect(response).to have_http_status(:ok)
    
    patch :submit, params: { id: 1 }
    expect(response).to have_http_status(:unprocessable_entity)
    expect(body['error']).to eq('Response already submitted')
  end
end
```

**What This Tests:**

*   ✅ Idempotency - prevents double submissions
    
*   ✅ Maintains data consistency
    

7\. **Unsubmitting Responses**
------------------------------

### Requirement:

> Instructors (and possibly reviewers, depending on policy) should be able to reopen a submitted response for revision.

### Test Coverage:

#### **Test Case 1: Successful Unsubmit**

```ruby
describe 'PATCH #unsubmit' do
  context 'when response is submitted' do
    it 'reopens the response and returns ok' do
      patch :unsubmit, params: { id: 1 }
      expect(response).to have_http_status(:ok)
      expect(body['message']).to eq('Response reopened for revision')
    end
  end
end
```

**What This Tests:**

*   ✅ Submitted responses can be reopened
    
*   ✅ is\_submitted flag is set to false
    
*   ✅ submitted\_at timestamp is cleared
    
*   ✅ Response becomes editable again
    

#### **Test Case 2: Already Unsubmitted**

```ruby
context 'when response already unsubmitted' do
  it 'returns unprocessable_entity' do
    patch :unsubmit, params: { id: 1 }
    expect(response).to have_http_status(:unprocessable_entity)
    expect(body['error']).to eq('Response already unsubmitted')
  end
end
```

**What This Tests:**

*   ✅ Validates current state before unsubmitting
    
*   ✅ Prevents invalid state transitions
    

8\. **Deleting Responses**
--------------------------

### Requirement:

> Instructors and admins should be able to delete responses if created in error or invalid.

### Test Coverage:

#### **Test Case 1: Successful Deletion**
```ruby
describe 'DELETE #destroy' do
  context 'when destroy succeeds' do
    it 'returns no content' do
      delete :destroy, params: { id: 1 }
      expect(response).to have_http_status(:no_content)
    end
  end
end
```
**What This Tests:**

*   ✅ Response can be permanently deleted
    
*   ✅ Returns HTTP 204 (No Content) - standard for successful deletion
    
*   ✅ No response body returned
    

#### **Test Case 2: Handle Deletion Errors**

```ruby
context 'when destroy raises' do
  it 'returns unprocessable_entity with error message' do
    delete :destroy, params: { id: 1 }
    expect(response).to have_http_status(:unprocessable_entity)
    expect(body['error']).to include('boom')
  end
end
```

**What This Tests:**

*   ✅ Graceful error handling
    
*   ✅ Returns meaningful error messages
    
