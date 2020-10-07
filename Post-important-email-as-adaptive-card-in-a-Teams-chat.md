# Post important email as adaptive card in a Teams chat

### Documentation index
* [Requirements](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#Requirements)
* [Connectors](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#connectors-used)
* [Step 1 - Trigger](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#step-1---trigger)
* [Step 2 - Get my profile](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#step-2---get-my-profile)
* [Step 3 - Html to text](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#step-3---html-to-text)
* [Step 4 - Post your adaptive card as Flow bot to a user](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#step-4---post-your-adaptive-card-as-the-flow-bot-to-a-user)
* [Adaptive card code](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#adaptive-card-code)
* [Adaptive card configuration](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#adaptive-card-configuration)

***

### Requirements
* Teams license
* Power Automate license
* Exchange Online license
* Teams app "Flow" installed

***

### Connectors used
* Office 365 Outlook
* Office 365 Users
* Content conversion
* Microsoft Teams

![Connectors](https://raw.githubusercontent.com/burnwalled/M365-EndUser-Automations/main/Misc/Important%20email%20to%20Teams/connectors.PNG)

***

### Step 1 - Trigger
Connector: Office 365 Outlook

Action: When a new email arrives (V3)

Folder: Inbox

To: blank

CC: blank

To or CC: blank

From: blank

Include attachments: Yes

Subject filter: blank

Importance: High

Only with attachments: No

**Comment:** Flow will be triggered when a new email arrives to the inbox folder of the user who has this flow installed and the email is marked as high importance.

![Screenshot of "When new email arrives (V3)"](https://raw.githubusercontent.com/burnwalled/M365-EndUser-Automations/main/Misc/Important%20email%20to%20Teams/trigger.PNG)

***

### Step 2 - Get my profile 
Connector: Office 365 profiles

Action: Get my profile (V2)

**Comment:** Loads the profile of the user running the flow which we can use in later steps. Makes it possible for us to not hardcode this flow to a specific user for easier export/imports of the flow.

![Screenshot of "Get my profile (V2)"](https://raw.githubusercontent.com/burnwalled/M365-EndUser-Automations/main/Misc/Important%20email%20to%20Teams/getmyprofile.PNG)

***

### Step 3 - Html to text
Connector: Content conversion
Action: Html to text (preview)

Content: Body of the email item that triggered the flow.

**Comment:** Since most of todays email comes in HTML format with this action all htlm tags are removed and the email message is in clean text and makes it easier to read the message in the next step.

![Screenshot of "Html to text"](https://raw.githubusercontent.com/burnwalled/M365-EndUser-Automations/main/Misc/Important%20email%20to%20Teams/htmltotext.PNG)

***

### Step 4 - Post your adaptive card as the Flow bot to a user
Connector: Microsoft Teams

Action: Post your adaptive card as the Flow bot to a user (preview)

Recipient: "Mail" object from "Get my profile" action

Message: [Adaptive card code](https://github.com/burnwalled/M365-EndUser-Automations/wiki/Post-important-email-as-adaptive-card-in-a-Teams-chat#adaptive-card-code)

Headline: "Subject" object of the email item that triggered the flow.

Summary: "Body Preview" object of the email item that triggered the flow.

IsAlert: No

**Comment:**

![Screenshot of "Post your own adaptive card..." without code in message](https://raw.githubusercontent.com/burnwalled/M365-EndUser-Automations/main/Misc/Important%20email%20to%20Teams/postadaptivecardasflowbottouser.PNG)

***

### Adaptive card code
The adaptive card is created with the [Microsoft Adaptive card designer](https://adaptivecards.io/designer/).

Adaptive card version: 1.2

Code language: JSON


```
{
    "type": "AdaptiveCard",
    "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
    "version": "1.2",
    "body": [
        {
            "type": "TextBlock",
            "text": "Email subject: @{triggerOutputs()?['body/subject']}",
            "wrap": true,
            "id": "Subject",
            "weight": "Bolder",
            "color": "Attention"
        },
        {
            "type": "ColumnSet",
            "columns": [
                {
                    "type": "Column",
                    "width": "50px",
                    "items": [
                        {
                            "type": "TextBlock",
                            "text": "From:",
                            "wrap": true,
                            "id": "From"
                        }
                    ]
                },
                {
                    "type": "Column",
                    "width": "stretch",
                    "items": [
                        {
                            "type": "TextBlock",
                            "text": "@{triggerOutputs()?['body/from']}",
                            "wrap": true,
                            "id": "From2",
                            "height": "stretch"
                        }
                    ]
                }
            ],
            "spacing": "Small"
        },
        {
            "type": "ColumnSet",
            "columns": [
                {
                    "type": "Column",
                    "width": "50px",
                    "items": [
                        {
                            "type": "TextBlock",
                            "text": "To:",
                            "wrap": true,
                            "id": "To"
                        }
                    ]
                },
                {
                    "type": "Column",
                    "width": "stretch",
                    "items": [
                        {
                            "type": "TextBlock",
                            "text": "@{triggerOutputs()?['body/toRecipients']}",
                            "wrap": true,
                            "id": "To2"
                        }
                    ]
                }
            ]
        },
        {
            "type": "ColumnSet",
            "columns": [
                {
                    "type": "Column",
                    "width": "50px",
                    "items": [
                        {
                            "type": "TextBlock",
                            "text": "CC:",
                            "wrap": true,
                            "id": "CC"
                        }
                    ]
                },
                {
                    "type": "Column",
                    "width": "stretch",
                    "items": [
                        {
                            "type": "TextBlock",
                            "text": "@{triggerOutputs()?['body/ccRecipients']}",
                            "wrap": true,
                            "id": "CC2"
                        }
                    ]
                }
            ]
        },
        {
            "type": "ColumnSet",
            "columns": [
                {
                    "type": "Column",
                    "width": "150px",
                    "items": [
                        {
                            "type": "TextBlock",
                            "text": "Received:",
                            "wrap": true,
                            "id": "Received"
                        },
                        {
                            "type": "TextBlock",
                            "text": "Has attachments:",
                            "wrap": true,
                            "id": "Attach"
                        }
                    ]
                },
                {
                    "type": "Column",
                    "width": "stretch",
                    "items": [
                        {
                            "type": "TextBlock",
                            "text": "@{triggerOutputs()?['body/receivedDateTime']}",
                            "wrap": true,
                            "id": "RecDate"
                        },
                        {
                            "type": "TextBlock",
                            "text": "@{triggerOutputs()?['body/hasAttachments']}",
                            "wrap": true,
                            "id": "Attachments"
                        }
                    ]
                }
            ]
        },
        {
            "type": "TextBlock",
            "text": "Message:",
            "wrap": true,
            "weight": "Bolder"
        },
        {
            "type": "TextBlock",
            "text": "@{outputs('Html_to_text')?['body']}",
            "wrap": true,
            "id": "EmailBody"
        },
        {
            "type": "ActionSet",
            "actions": [
                {
                    "type": "Action.OpenUrl",
                    "title": "Chatt with @{triggerOutputs()?['body/from']}",
                    "url": "https://teams.microsoft.com/l/chat/0/0?users=@{triggerOutputs()?['body/from']}"
                }
            ]
        },
        {
            "type": "ActionSet",
            "actions": [
                {
                    "type": "Action.OpenUrl",
                    "title": "Open your email inbox",
                    "url": "https://outlook.office.com/mail/"
                }
            ]
        }
    ]
}
```
![Screenshot with code inside "Post your own adaptive card..."](https://raw.githubusercontent.com/burnwalled/M365-EndUser-Automations/main/Misc/Important%20email%20to%20Teams/postadaptivecard.PNG)
***
### Adaptive card configuration
The card is built with multiple textblocks and action buttons. Some textblocks and buttons contains only text to display, and the others contains objects from earlier actions in our flow. 
Below all textblocks and buttons are highlighted that contains special configuration other then text.

Textblock ID Subject: Contains "Subject" object of the email item that triggered the flow.

Textblock ID From2: Contains "From" object of the email item that triggered the flow.

Textblock ID To2: Contains "To" object of the email item that triggered the flow.

Textblock ID CC2: Contains "CC" object of the email item that triggered the flow.

Textblock ID RecDate: Contains "Received Time" object of the email item that triggered the flow.

Textblock ID Attachments: Contains "Has Attachments" object of the email item that triggered the flow.

Textblock ID From2: Contains "From" object of the email item that triggered the flow.

Textblock ID EmailBody: Contains "The plain text content" object of the "htlm to text" action.

Action button 1 title: Contains text "Chatt with" and "From" object of the email item that triggered the flow.

Action button 1 URL: Contains URL "https://teams.microsoft.com/l/chat/0/0?users=" and "From" object of the email item that triggered the flow.

Action button 2 URL: Contains URL "https://outlook.office.com/mail/".

![Screenshot of posted adaptive card by Flow bot](https://raw.githubusercontent.com/burnwalled/M365-EndUser-Automations/main/Misc/Important%20email%20to%20Teams/postedadaptivecard.PNG)