# Automatic_messages_python
- Send one-liners or full texts to any contact 
- Choose expecific hours or triggers for your messages

#IMPORTANT NOTES 
- This code will only send messages trough whatsapp web
- It's cmopletely modular so you can change triggers and even send one message to multiple contacts at once
- DO NOT try to send too many messages per second, it may reuslt in BAN

#OTHER CONFIGS 

-SCEDULING
  
  SEND_TIME (or SCHEDULE_HOUR / SCHEDULE_MINUTE): Scheduled time to send the message (hour and minute).

  RETRY_COUNT (or MAX_RETRIES): Number of retry attempts if sending fails.

  INTERVAL: Time interval between repeated sends.

-LISTS & FILES
 
  CONTACTS_FILE (or CSV_PATH): Path to the file containing the contact list (e.g., contacts.csv).

  MEDIA_PATH (or IMAGE_PATH): Path to an image or file to attach to the message.

  LOG_FILE: Name/path of the file where logs and errors are saved (e.g., app.log).


## Configuration

| Variable | Description | Example |
| :--- | :--- | :--- |
| `PHONE_NUMBER` | Recipient's phone number with country and area code | `00000000000000` |
| `MESSAGE_TEXT` | Text content of the message | `"Hello from Python!"` |
| `COUNTRY_CODE` | Country calling code | `+55` |
| `DELAY_SECONDS` | Wait time in seconds between messages | `10` |
| `SEND_TIME` | Scheduled time to send the message (HH:MM) | `14:30` |
| `RETRY_COUNT` | Number of retry attempts if sending fails | `3` |
| `INTERVAL` | Time interval between repeated sends | `60` |
| `CONTACTS_FILE` | Path to the file containing the contact list | `contacts.csv` |
| `MEDIA_PATH` | Path to an image or file to attach | `assets/image.png` |
| `LOG_FILE` | File where logs and errors are saved | `app.log` |
| `HEADLESS` | Run browser in the background (`True` / `False`) | `False` |
| `USER_DATA_DIR` | Folder storing the WhatsApp Web session | `./session` |
| `API_KEY` | Secret API key (if using an external/official API) | `your_api_key_here` |
| `CLOSE_TAB` | Close the browser tab after sending (`True` / `False`) | `True` |
