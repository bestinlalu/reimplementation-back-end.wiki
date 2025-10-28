In this project, Response model was modified and a Response controller was added. 

# Response Type Mapping
- Purpose: In Expertiza, each Response is associated with a specific type of ResponseMap (e.g., ReviewResponseMap, TeammateReviewResponseMap, QuizResponseMap, etc.). To display a readable label such as “Review” or “Teammate Review” on the front end, a mapping system is added to convert each ResponseMap subclass into a human-friendly name.

- Implementation Summary: The following code is added in app/models/response.rb:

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

- How It Works
  - Look for the Hash mapping first (KIND_LABELS): Curated mapping from ResponseMap subclass → label. This fixes cases where inheritance would otherwise return the wrong title (e.g., TeammateReviewResponseMap inheriting “Review”).
  - get_title second: For legacy/older subclasses that already define get_title, we use it as a fallback
  - Default: If we cannot determine a label (no map, no mapping, no title), we return "Unknown Type" (or "Response" if the association is missing).

