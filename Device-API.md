There are two API functions in Device API: **JsonParser** and **SendToDatabase**.

API calling:  "http://127.0.0.1:5000/" (locally and supported) or "http://medicalapplication-env.eba-if3c99xq.us-east-1.elasticbeanstalk.com/" (deprecated due to cost)

## JsonParser
Allows users to validate a json string or file.
1) Create a json string or file in the format of [Device Package Structure](https://github.com/myaoo18/MedicalApplication/wiki/Device-Package-Structure)
2) Create a response by using request get: ```response = requests.get(BASE + "device/parser/" + <YOUR_JSON>)```
3) Show response json through printing: ```print(response.json())```

### Sample Result
```
{'success': True, 'message': "Success: all of patient's information is validated. ", 'data': {'deviceId': 1234, 'patientId': 4321, 'patientName': 'ja mendes', 'gender': 'Male', 'dob': '01-01-1992', 'phoneNumber': '123-456-7890', 'address': {'street': '440 Terry Ave N', 'city': 'Seattle', 'state': 'WA', 'zipcode': 98109}, 'measurements': {'temperature': {'temperature': 100, 'unit': 'F'}, 'bloodPressure': {'systolic': 120, 'diastolic': 80, 'unit': 'mmHg'}, 'pulse': {'pulse': 70, 'unit': 'bpm'}, 'oximeter': {'oxygen': 96, 'unit': '%'}, 'weight': {'weight': 120, 'unit': 'lb'}, 'glucometer': {'bloodSugarLvl': 139, 'unit': 'mg-per-dL'}, 'timestamp': '2022-02-20T09:35:20Z'}}}
```

## SendToDatabase
Allows users to validate a json string or file and store it in a database.
1) Create a json string or file in the format of [Device Package Structure](https://github.com/myaoo18/MedicalApplication/wiki/Device-Package-Structure)
2) Create a response by using request get: ```response = requests.post(BASE + "device/database/" + <YOUR_JSON>)```
3) Show response json through printing: ```print(response.json())```

### Sample Result
```{'success': True, 'message': 'Successfully written to database. '}```