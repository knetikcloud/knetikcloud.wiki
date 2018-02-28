<!---Page Links--->
[base_url]: https://sandbox.knetikcloud.com
[base_uri]: https://sandbox.knetikcloud.com/trivia/questions
[swagger_api]: https://sandbox.knetikcloud.com/api.html?ref=Gamification_Trivia
[crud_guide]: https://github.com/knetikcloud/knetikcloud/wiki/CRUD
[user_service]: https://github.com/knetikcloud/knetikcloud/wiki/User-Service
[config_service]: https://github.com/knetikcloud/knetikcloud/wiki/Config-Service
[additional_properties]: https://github.com/knetikcloud/knetikcloud/wiki/Additional-Properties
[templates]: https://github.com/knetikcloud/knetikcloud/wiki/Templates


Store trivia questions and answers.

<blockquote>

**URI:** /trivia/questions

**Service Endpoints/Models:** [Swagger API][swagger_api]

**Supported Features:** [Additional Properties][additional_properties], [Templates][templates]

**Prerequisites:** [Categories](https://github.com/knetikcloud/knetikcloud/wiki/Category-Service)

</blockquote>

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Question Breakdown](#question_breakdown)
* [Basic Examples](#basic_examples)
  * [Creating a question](#creating_a_question)
  * [Bulk Import](#bulk_import)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="question_breakdown"></a>Question Breakdown

A trivia question consists of a "question" [Property][additional_properties] that can be of a number of different types to support text, image, video, and even more complex constructs. There is also a Property for each answer, and some number of answers can be marked as correct to allow for variety when presenting the question. It is up to the front end application to decide which answers to present as options if there are multiple correct answers or a surplus of incorrect ones.

Trivia questions can also be given [Templates][templates] and other [Additional Properties][additional_properties]. Random question selection can be done by getting the count of questions that match your filters and then calling the api for a list of questions with a page size of 1 and a random page number between 1 and the max count. The count can come from the count endpoint, or from the total_elements property of the response when getting a list.

The question model and endpoints for question retrieval and management are described in the [REST API documentation](https://sandbox.knetikcloud.com/api.html?ref=Gamification_Trivia).

You can also perform question management in the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Trivia > Questions.

## <a name="basic_examples"></a>Basic Examples

### <a name="creating_a_question"></a>Creating a Question

[API Documentation](createQuestion)

`POST [YOUR_URL]/trivia/questions`

request body:

```javascript

{
  "question": {"type":"text", "value":"Has anyone really been far even as decided to use even go want to do look more like?"},
  "difficulty": 0,
  "published_date": 1508960310,
  "tags": ["meme"],
  "answers": [
    {
      "correct": false,
      "answer": {"type":"text", "value": "Yes"}
    },
    {
      "correct": false,
      "answer": {"type":"text", "value": "No"}
    },
    {
      "correct": true,
      "answer": {"type":"text", "value": "I like turtles"}
    }
  ],
  "category": {
    "id": "5a8708ce19b9624a3334fa73"
  }
}
```

response:

```javascript
{
    "created_date": 1519832009,
    "updated_date": 1519832009,
    "id": "5a96cbc96840697b84e73ca9",
    "import_id": null,
    "category": {
        "name": "Information",
        "active": true,
        "id": "5a8708ce19b9624a3334fa73"
    },
    "question": {
        "type": "text",
        "value": "Has anyone really been far even as decided to use even go want to do look more like?"
    },
    "source1": null,
    "source2": null,
    "difficulty": 0,
    "published_date": 1508960310,
    "answers": [
        {
            "id": "5a96cbc96840697b84e73ca6",
            "correct": false,
            "answer": {
                "type": "text",
                "value": "Yes"
            }
        },
        {
            "id": "5a96cbc96840697b84e73ca7",
            "correct": false,
            "answer": {
                "type": "text",
                "value": "No"
            }
        },
        {
            "id": "5a96cbc96840697b84e73ca8",
            "correct": true,
            "answer": {
                "type": "text",
                "value": "I like turtles"
            }
        }
    ],
    "tags": [
        "meme"
    ],
    "template": null,
    "additional_properties": {},
    "vendor": null
}
```

Please see our [CRUD guide](crud_guide) (create, read, update, delete) guide if you have further questions about general resource management with the [REST API](https://sandbox.knetikcloud.com/api.html?ref=Gamification_Trivia).

### <a name="bulk_import"></a>Bulk Import

Through the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel) under Trivia > Import one can upload a CSV file with a batch of trivia questions that share a category. Once uploaded, the questions will be added to the existing list. If the CSV file is improperly formatted, an error will be displayed. See the template or example cvs files provided when you click "Upload Batch" to get started, as the columns listed at the top are required to be there.