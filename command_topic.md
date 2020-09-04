## Command Topic
This topic is used to send command to the CloudBrick. \
More information about the commands are in the **JSON command reference** section of the wiki.\
\
If you didn't changed the source code, the command topic has this form: \
`/CloudBrick/BRC_ESP_<name>/Command` \
Where `<name>` is the name of the cloudbrick device you configured in the web panel 

### Example
If you named your CloudBrick device "YELLOW_CARGO_TRAIN" than, to succesfully send command to the device, you need to send messages to the topic : \
`/CloudBrick/BRC_ESP_YELLOW_CARGO_TRAIN/Command`