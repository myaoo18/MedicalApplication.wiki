There are eight API functions in Chat API: **MessagePackageParser**, **InsertMessageToMongoDB**, **FindMessagesByMessageId**, **FindMessagesBySenderId**, **FindMessagesByRecipientId**, **FindMessagesBySenderName**, **DeleteAllMessages**, **FindNumberOfPackages**.

API calling:  "http://127.0.0.1:5000/" (locally and supported) or "http://medicalapplication-env.eba-if3c99xq.us-east-1.elasticbeanstalk.com/" (deprecated due to cost)

## MessagePackageParser
Allows users to validate a json string or file.
1) Create a json string or file in the format of [Chat Package Structure](https://github.com/myaoo18/MedicalApplication/wiki/Device-Package-Structure)
2) Create a response by using request get: ```response = requests.get(BASE + "chat/parser/" + <YOUR_JSON>)```
3) Show response json through printing: ```print(response.json())```

### Sample Result
```{'success': True, 'message': 'Success: message measurements are validated', 'data': {'accessToken': 123, 'messageInfo': {'messageId': 1234, 'sessionId': 4321, 'deviceType': 'ios', 'timestamp': '2022-02-20T09:35:20Z'}, 'sender': {'userId': 111, 'userName': 'mandyyao', 'name': 'Mandy Yao'}, 'recipient': {'userId': 222, 'userName': 'santiagogomez', 'name': 'Santiago Gomez'}, 'text': 'Hello World!', 'attachments': {'videoRecording': 'video.mov', 'voiceRecording': 'voice.mp3', 'picture': 'picture.jpg', 'fileUpload': 'file.pdf'}}}```

## InsertMessageToMongoDB
Allows users to validate a json string or file and store it in a mongoDB.
1) Create a json string or file in the format of [Chat Package Structure](https://github.com/myaoo18/MedicalApplication/wiki/Device-Package-Structure)
2) Create a response by using request post: ```response = requests.post(BASE + "chat/insertMessage/" + <YOUR_JSON>)```
3) Show response json through printing: ```print(response.json())```

### Sample Result
```{'success': True, 'message': 'Successfully written to mongoDB. '}```

## FindMessagesByMessageId
Allows users to find all messages by message id
1) Know the message id that you want to look up for
2) Create a response by using request get: ```response = requests.get(BASE + "chat/findAllByMessageId/" + <YOUR_MESSAGE_ID>)```
3) Show response json through printing: ```print(response.json())```

### Sample Result
```{'success': True, 'data': [{'accessToken': 123, 'messageInfo': {'messageId': 1234, 'sessionId': 4321, 'deviceType': 'ios', 'timestamp': '2022-02-20T09:35:20Z'}, 'sender': {'userId': 111, 'userName': 'mandyyao', 'name': 'Mandy Yao'}, 'recipient': {'userId': 222, 'userName': 'santiagogomez', 'name': 'Santiago Gomez'}, 'text': 'Hello World!', 'attachments': {'videoRecording': 'video.mov', 'voiceRecording': 'voice.mp3', 'picture': 'picture.jpg', 'fileUpload': 'file.pdf'}}]}```

## FindMessagesBySenderId
Allows users to find all messages by sender id
1) Know the sender id that you want to look up for
2) Create a response by using request get: ```response = requests.get(BASE + "chat/findAllBySenderId/" + <YOUR_SENDER_ID>)```
3) Show response json through printing: ```print(response.json())```

### Sample Result
```{'success': True, 'data': [{'accessToken': 123, 'messageInfo': {'messageId': 1234, 'sessionId': 4321, 'deviceType': 'ios', 'timestamp': '2022-02-20T09:35:20Z'}, 'sender': {'userId': 111, 'userName': 'mandyyao', 'name': 'Mandy Yao'}, 'recipient': {'userId': 222, 'userName': 'santiagogomez', 'name': 'Santiago Gomez'}, 'text': 'Hello World!', 'attachments': {'videoRecording': 'video.mov', 'voiceRecording': 'voice.mp3', 'picture': 'picture.jpg', 'fileUpload': 'file.pdf'}}]}```

## FindMessagesByRecipientId
Allows users to find all messages by recipient id
1) Know the recipient id that you want to look up for
2) Create a response by using request get: ```response = requests.get(BASE + "chat/findAllByRecipientId/" + <YOUR_RECIPIENT_ID>)```
3) Show response json through printing: ```print(response.json())```

### Sample Result
```{'success': True, 'data': [{'accessToken': 123, 'messageInfo': {'messageId': 1234, 'sessionId': 4321, 'deviceType': 'ios', 'timestamp': '2022-02-20T09:35:20Z'}, 'sender': {'userId': 111, 'userName': 'mandyyao', 'name': 'Mandy Yao'}, 'recipient': {'userId': 222, 'userName': 'santiagogomez', 'name': 'Santiago Gomez'}, 'text': 'Hello World!', 'attachments': {'videoRecording': 'video.mov', 'voiceRecording': 'voice.mp3', 'picture': 'picture.jpg', 'fileUpload': 'file.pdf'}}]}```

## FindMessagesBySenderName
Allows users to find all messages by sender name
1) Know the sender name (first and last) that you want to look up for
2) Create a response by using request get: ```response = requests.get(BASE + "chat/findAllBySenderName/" + <YOUR_SENDER_NAME>)```
3) Show response json through printing: ```print(response.json())```

### Sample Result
```{'success': True, 'data': [{'accessToken': 123, 'messageInfo': {'messageId': 1234, 'sessionId': 4321, 'deviceType': 'ios', 'timestamp': '2022-02-20T09:35:20Z'}, 'sender': {'userId': 111, 'userName': 'mandyyao', 'name': 'Mandy Yao'}, 'recipient': {'userId': 222, 'userName': 'santiagogomez', 'name': 'Santiago Gomez'}, 'text': 'Hello World!', 'attachments': {'videoRecording': 'video.mov', 'voiceRecording': 'voice.mp3', 'picture': 'picture.jpg', 'fileUpload': 'file.pdf'}}]}```

## DeleteAllMessages
Allows users to delete all messages in mongoDB
1) Create a response by using request post: ```response = requests.post(BASE + "chat/deleteAllMessages")```
2) Show response json through printing: ```print(response.json())```

### Sample Result
```{'success': True, 'message': 'All message packages are deleted from mongoDB. '}```

## FindNumberOfPackages
Allows users to get the number of packages in mongoDB
1) Create a response by using request get: ```response = requests.get(BASE + "chat/findNumberOfPackages")```
2) Show response json through printing: ```print(response.json())```

### Sample Result
```{'packages': '0'}```

