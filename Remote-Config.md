# Remote config
Remote configs are used to provide custom easy change to config of the app without impacting a new deployment.

## Chatbot
Two config are needed for making kommunicate works: `chatbot_app_id` and `chatbot_bot_id`. The two values needs to be provided by STI school service.

## Dashboard broadcast

To add a broadcast dashboard message specify 

- `dashboard_message_type`: One of the following types can be provided: `info`, `warning`, `alert`, `link`. The type allow to change the icon used.
- `dashboard_message_color`: Any color provided as an hexdecimal value with ARGB value. Example, `0xff347fc4`
- `dashboard_message_title_en`: A title that will show at the top of the card (English version)
- `dashboard_message_en`: The content of the card to show (English version)
- `dashboard_message_title_fr`: A title that will show at the top of the card (French version)
- `dashboard_message_fr`: The content of the card to show (French version)
- `dashboard_message_url`: [Optional] Url can be null. On click of the card, navigate to the URL. If none provided, won't do anything on click.

<img width="374" alt="image" src="https://github.com/ApplETS/Notre-Dame/assets/25663435/ea16326e-2dfb-4e63-a3ec-c3a37f7cd0de">

## Privacy policy
To change the privacy policy url link, simply provide a new url in the config `privacy_policy_url` .

If you want to toggle the fact that we can see the button in more page, set the `privacy_policy_toggle` to either true or false.

## Service is down
Service is down provide a way to enable a generalised message to any pages of the app saying the app is down and it can't be used.

`service_is_down`: When set to true, will force all user to see a "Service is Down" page on any page of the app.

## Other

`schedule_list_view_default`: define whether the list view is the default set view of the calendar.
