## Competition features

This section shows how to configure event competitions.

### Competitions setting

You edit competitions setting by clicking on the setting button on the top right of the screen.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/competition-setting.png)

After clicking on the setting button, a modal will be prompt with a close option available to change.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/competition-setting-modal.png)

The close option allowed you to restrict the access to competition to the attendees.

Click on the **save** button to apply the changes.

### Create competitions
This action is only available for super admin and event admin users.

You can create a new competition by clicking on the **+ Add competition** button.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/create-competition.png)

After clicking on the create button, a form will appear.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/create-competition-form.png)

#### competition form definition
| Name               | Description                                                 | State    | Example          |
|--------------------|-------------------------------------------------------------|----------|------------------|
| Linked activities  | Activities from the schedule                                | Required | Web              |
| Directors          | Directors of the competition that can update the competition| Optional | Julien Dufresne  |
| Max members        | Max participants per team                                   | Required | 2                |
| Weight             | Global weight of the competition (For global ranking)       | Required | 5                |
| Password           | Password of the competition                                 | Required | Password0        |
| Competition in dashboard | If the competition if shown in the competition list   | Required | Not checked      |
| Competition in live | If the competition can be accessed by attendees              | Required | Not checked      |

Click on the **Add +** button to apply the changes.

### Update a competition
This action is only available for super admin, event admin and director users.

You can edit an existing competition by clicking on the edit button of the team card.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/edit-competition.png)

After clicking on the edit button, a modal will be prompt with a form to fill.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/edit-competition-modal.png)

Go to the [form information](#competition-form-definition) for more information.

Click on the **save** button to apply the changes.

### View the details of a competition
The competition details view is available for all types of user.
**Only a director, a super admin or an organizer can update the details of a competition**

#### Super admin, directors and organizers
You can have access to the competition view by clicking on the eye in the competition card.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/view-competition.png)

#### Team captain and attendees
You can have access to a competition if the competition is live. To access the competition, you need to click on the **Participate** button.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/participate-competition.png)

After clicking on the participate button, a modal will be prompt asking you for a password.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/enter-competition-password.png)

Enter the password provided by the director and click on the **Participate** button.

### Edit competition details from the team view
This action is only available for super admin, event admin and director users.

![](https://storage.googleapis.com/csgames-storage/wiki/competition/competition-edit-details.png)

1. You can update a competition general details by clicking on the setting button, see [Update a competition](#update-a-competition) for more details.
2. You can change the language to edit the description of the competition in the other supported languages.
3. You can update the competition description using Markdown.
4. To save the information you changed, click on the **Save** button.

#### Questions
You can add a question to the competition by clicking on the **+ Add question** button.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/add-question.png)

After clicking on the edit button, a modal will be prompt with a form to fill.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/question-modal.png)

##### question form definition
| Name                    | Description                                               | State    | Example       |
|-------------------------|-----------------------------------------------------------|----------|---------------|
| Your puzzle title here  | Question title                                            | Required | Your title    |
| Description             | Question description, in Markdown (FR and EN)             | Optional | Description   |
| Puzzle type             | Category of the puzzle                                    | Required | Debugging     |
| Validate type           | Type of validation                                        | Required | string        |
| Answser                 | The answer or a url if the validation is a function      | Optional | the_answer    |
| Input type              | The input that the participant will be answering the question | Required | string      |
| Puzzle value            | The value of the question (used to calculate the winner)   | Required | 5             |

1. You can change the language to edit the description of the question in the other supported languages.
2. You can create the question by clicking on the **Save** button.

You can see the list of questions in order that they were created below the descriptions.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/question.png)

1. You can click on the question card to expand the details.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/question-details.png)

2. You can update a question by clicking on the setting button. Go to the [form information](#question-form-definition) for more information.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/update-question-modal.png)

### Participate to a competition
Once an attendee has correctly enter a password to a competition, [see View the details of a competition](#team-captain-and-attendees) for more information, the attendee will be able to answer the competition questions.

You can click on the question card to expand the question details.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/competition-question-view.png)

You can now answer the question.
![](https://storage.googleapis.com/csgames-storage/wiki/competition/answer-question.png)

Click on the **Submit** button to send the answer.