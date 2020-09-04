## Status Topic
This topic is used from the CloudBrick device to send status messages and acknowledges back to the broker for control reason.
Every command sent to the CloudBrick is echoed back from the thing when received and processed.\
You could subscribe to that topic to receive the status messages from the CloudBrick device. \
\
If you didn't changed the source code, the status topic has this form: \
`/CloudBrick/BRC_ESP_<name>/Status` \
Where `<name>` is the name of the CloudBrick device you configured in the web panel.

### Example
If you named your CloudBrick device "YELLOW_CARGO_TRAIN" then you could successfully subscribe to the  `/CloudBrick/BRC_ESP_YELLOW_CARGO_TRAIN/Status` topic to receive the status messages and the echoed command received and processed.\
This is very useful for debugging purposes or to update a GUI on a display.\

### Troubleshooting
If you send on the command topic a "change direction backward" command : `{ "O1_dir":1 }` \
On the _Status_ topic you will receive `{ "O1_dir" : 1 }`\
**Note** : please note that the value returned is not simply the Command payload message, but the current value after processing the command (so, in case of a fault or a mispelled command, you could check back the value received and interpreted by the device).
