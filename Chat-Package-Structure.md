Chat API accepts both JSON string and file in the format below. All input that does not contain the mandatory fields will be rejected and return an error message. A user can send a text, attachments of video recording, voice recording, picture or file, or all of the above. However, a user cannot send nothing.

## Primary keys
```
accessToken: int (0-999999)
messageInfo: obj
sender: obj
recipient: obj
text: str
attachments: obj
```

### messageInfo
```
messageId: int (0-999999)
sessionId: int (0-999999)
deviceType: str
timestamp: str (only in "%Y-%m-%dT%H:%M:%SZ" format)
```

### sender
```
userId: int (0-999999)
userName: str (no space)
name: str (first and last name)
```

### recipient
```
userId: int (0-999999)
userName: str (no space)
name: str (first and last name)
```

### attachments
```
videoRecording: str (ends in .mov)
voiceRecording: str (ends in .mp3)
picture: str (ends in .jpg)
fileUpload: str (ends in .pdf)
```

## Example
Sample valid input json package can be found in src/device/data
```
{
    "accessToken": 123,
    "messageInfo": {
        "messageId": 1234,
        "sessionId": 4321,
        "deviceType": "ios",
        "timestamp": "2022-02-20T09:35:20Z"
    },
    "sender": {
        "userId": 111,
        "userName": "mandyyao",
        "name": "Mandy Yao"
    },
    "recipient": {
        "userId": 222,
        "userName": "santiagogomez",
        "name": "Santiago Gomez"
    }, 
    "text": "Hello World!",
    "attachments": {
        "videoRecording": "video.mov",
        "voiceRecording": "voice.mp3",
        "picture": "picture.jpg",
        "fileUpload": "file.pdf"
    }
}
```