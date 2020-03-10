## Event fonctionnalities

This section shows how to configure an event.

### Create an event
This action is only available for super admin users.

You can create a new event by clicking on the + button on the sidebar of the page.
![](https://storage.googleapis.com/csgames-storage/wiki/event/create-event-button.png)

After clicking on the create button, a modal will be prompt with a form to fill.
![](https://storage.googleapis.com/csgames-storage/wiki/event/event-creation-modal.png)

#### Event form definition
| Name               | Description                                                    | State    | Example       |
|--------------------|----------------------------------------------------------------|----------|---------------|
| Name of the event  | Unique name of the event                                       | Required | CS Games 2020 |
| Details            | Event details (FR and EN)                                      | Optional | CS Games 2020 |
| Begin date         | When the event start                                           | Required | 13/03/2020    |
| End date           | When the event end.                                            | Required | 16/03/2020    |
| Team edit end date | Date when the teams will no longer be able to edit their names | Required | 08/03/2020    |
| Logo URL           | Image url of the event logo                                    | Required | https://...   |
| Cover URL (legacy) | Image url of the cover of the mobile app event card            | Required | https://...   |
| Primary color      | Theme color for the event                                      | Required | #124fd2       |
| Disclaimer         | Link of the event disclaimer (FR and EN)                       | Required | https://...   |
| We use public transportation as a means of transportation | If we should ask attendee if they need public transportation tickets | Required | |
| Ask participants for dietary restrictions | If we should ask attendee for dietary restrictions | Required | | |

## Event settings
This section is only available for super admin and event admin users.

You can have access to the event setting page by clicking on the Settings button on the bottom of the event navbar
![](https://storage.googleapis.com/csgames-storage/wiki/event/event-setting-button.png)

### General settings
This page contains all the information that where provide in the event creation modal, see the [form information](#event-form-definition) for more information.
![](https://storage.googleapis.com/csgames-storage/wiki/event/event-general-settings.png)

### Template settings
This page contains all the templates an event need to invite an attendee to join the platform. The platform supports three types of template
* Attendee
* Captain
* Godparent

To add a new template, you need to copy the template html in the text editor. 
![](https://storage.googleapis.com/csgames-storage/wiki/event/event-template-setting.png)

You can toggle the email preview by clicking on the top right button.
![](https://storage.googleapis.com/csgames-storage/wiki/event/event-template-preview.png)

