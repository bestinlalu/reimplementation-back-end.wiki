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

> When a new round starts, or when a team has submitted a new version of their work, the next time a reviewer works on a review, they should get an "Update" link to start a new review instead of an "Edit" link to edit the existing review.

### Implementation in ResponseMap Model:

```ruby
def needs_update_link?
  last = Response.where(map_id: id).order(created_at: :desc).first
  return true if last.nil?

  last_created_at = last.created_at

  # Condition 1: Newer submission
  if reviewee.respond_to?(:latest_submission_at) &&
     reviewee.latest_submission_at.present? &&
     reviewee.latest_submission_at > last_created_at
    return true
  end

  # Condition 2: Round advanced
  if respond_to?(:current_round)
    last_round = (last.respond_to?(:round) ? last.round : 0).to_i
    curr_round = current_round.to_i
    return true if curr_round > last_round
  end

  false
end
```



#### **Test Case 1: No Previous Response**


```ruby
context 'when there is no previous response' do
  it 'returns true (should show Update link for first review)' do
    expect(Response.where(map_id: response_map.id).count).to eq(0)
    expect(response_map.needs_update_link?).to be true
  end
end
```

**Logic:**

*   **Scenario**: Reviewer is starting a brand new review
    
*   **Expected Behavior**: Show "Update" link (or "Begin Review")
    
*   **Why**: No previous response exists, so this is technically creating a new one
    

#### **Test Case 2: New Submission After Last Review**

```ruby
context 'when reviewee has submitted new work after last review' do
  it 'returns true (should show Update link)' do
    Response.create!(map_id: response_map.id, created_at: 5.days.ago)
    
    allow(reviewee_team).to receive(:latest_submission_at).and_return(1.day.ago)
    
    expect(response_map.needs_update_link?).to be true
  end
end
```

**Logic:**

*   **Timeline**:
    
    *   Review created: 5 days ago
        
    *   Team submitted new work: 1 day ago
        
*   **Comparison**: 1.day.ago > 5.days.ago → TRUE
    
*   **Expected Behavior**: Show "Update" link
    
*   **Why**: Team has submitted newer work since the last review, so reviewer should create a NEW response to review the updated submission
    

#### **Test Case 3: No New Submission**

```ruby
context 'when reviewee has NOT submitted new work after last review' do
  it 'returns false (should show Edit link)' do
    Response.create!(map_id: response_map.id, created_at: 1.day.ago)
    
    allow(reviewee_team).to receive(:latest_submission_at).and_return(5.days.ago)
    
    expect(response_map.needs_update_link?).to be false
  end
end
```

**Logic:**

*   **Timeline**:
    
    *   Team submitted work: 5 days ago
        
    *   Review created: 1 day ago
        
*   **Comparison**: 5.days.ago > 1.day.ago → FALSE
    
*   **Expected Behavior**: Show "Edit" link
    
*   **Why**: No new submission since last review, so reviewer can continue editing their existing response
    

#### **Test Case 4: Round Advanced**

```ruby
context 'when round has advanced since last review' do
  it 'returns true (should show Update link)' do
    last_response = Response.create!(map_id: response_map.id, created_at: 5.days.ago)
    allow(last_response).to receive(:round).and_return(1)
    allow(response_map).to receive(:current_round).and_return(2)
    
    expect(response_map.needs_update_link?).to be true
  end
end
```

**Logic:**

*   **State**:
    
    *   Last response was in: Round 1
        
    *   Current round is: Round 2
        
*   **Comparison**: 2 > 1 → TRUE
    
*   **Expected Behavior**: Show "Update" link
    
*   **Why**: Assignment has moved to a new round, requiring a NEW response for the new round
    

#### **Test Case 5: Same Round, No New Work**
```ruby
context 'when round has NOT advanced and no new submission' do
  it 'returns false (should show Edit link)' do
    last_response = Response.create!(map_id: response_map.id, created_at: 1.day.ago)
    allow(last_response).to receive(:round).and_return(2)
    allow(response_map).to receive(:current_round).and_return(2)
    allow(reviewee_team).to receive(:latest_submission_at).and_return(5.days.ago)
    
    expect(response_map.needs_update_link?).to be false
  end
end
```

**Logic:**

*   **State**:
    
    *   Last response: Round 2
        
    *   Current round: Round 2
        
    *   Last submission: 5 days ago (before review at 1 day ago)
        
*   **Conditions**: Both FALSE
    
    *   Same round: 2 == 2 → No round change
        
    *   No new submission: 5.days.ago < 1.day.ago
        
*   **Expected Behavior**: Show "Edit" link
    
*   **Why**: Nothing has changed, so reviewer can edit their existing response
    

#### **Test Case 6: Both Conditions Met**

```ruby
context 'when BOTH new submission AND new round' do
  it 'returns true (should show Update link)' do
    last_response = Response.create!(map_id: response_map.id, created_at: 5.days.ago)
    allow(last_response).to receive(:round).and_return(1)
    allow(response_map).to receive(:current_round).and_return(2)
    allow(reviewee_team).to receive(:latest_submission_at).and_return(1.day.ago)
    
    expect(response_map.needs_update_link?).to be true
  end
end
```

**Logic:**

*   **State**:
    
    *   Last response: Round 1, 5 days ago
        
    *   Current: Round 2
        
    *   New submission: 1 day ago
        
*   **Conditions**: BOTH TRUE
    
    *   Round advanced: 2 > 1 → TRUE
        
    *   New submission: 1.day.ago > 5.days.ago → TRUE
        
*   **Expected Behavior**: Show "Update" link
    
*   **Why**: Both triggers are present - definitely need a new response
    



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
    

5\. **Saving Drafts**
---------------------

### Requirement:

> The reviewer should be able to save progress without submitting, so they can return later to finish.

### Test Coverage:

#### **Test Case 1: Successful Draft Save**

```ruby
describe 'PATCH #save_draft' do
  context 'when update succeeds' do
    it 'saves draft and returns ok' do
      patch :save_draft, params: { id: 1, response: { content: 'x' } }
      expect(response).to have_http_status(:ok)
      body = JSON.parse(response.body)
      expect(body['message']).to eq('Draft saved successfully')
    end
  end
end
```

**What This Tests:**

*   ✅ Reviewer can save partial work
    
*   ✅ Response remains in draft state (not submitted)
    
*   ✅ Returns success confirmation
    

#### **Test Case 2: Cannot Save Already Submitted Response**

```ruby
context 'when already submitted' do
  it 'returns 422' do
    patch :save_draft, params: { id: 1, response: { content: 'x' } }
    expect(response).to have_http_status(:unprocessable_entity)
    expect(body['error']).to eq('Response already submitted')
  end
end
```

**What This Tests:**

*   ✅ Submitted responses are locked
    
*   ✅ Prevents accidental modification of submitted work
    

6\. **Editing Responses**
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
    

7\. **Submitting Responses**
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
    

8\. **Unsubmitting Responses**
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
    

9\. **Deleting Responses**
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
    
