Device API accepts both JSON string and file in the format below. All input that does not contain the mandatory fields will be rejected and return an error message.

## Primary keys
``` 
deviceId: int (0-999999)
patientId: int (0-999999)
patientName: str
gender: str
dob: str
phoneNumber: str
address: obj (check detail below)
measurements: obj (check detail below
```

### address
```
street: str
city: str
state: str (length no greater than 2 char)
zipcode: int (must be 5 number integers)
```

### measurements
```
temperature:obj -> temperature: int (between 50 and 200), unit: str (only F)
bloodPressure: obj -> systolic: int (between 0 and 300), diastolic: int (between 0 and 300), unit: str(only mmHg)
pulse: obj -> pulse: int (between 0 and 300), unit: str (only bpm)
oximeter: obj -> oxygen: int (no negative numbers), unit: str (only %)
weight: obj -> weight: int (no negative weights), unit:str (only lb)
glucometer: obj -> bloodSugarLvl: int (no negative numbers), unit: str (only mg-per-dL)
timestamp: str (only in "%Y-%m-%dT%H:%M:%SZ" format)
```

## Example
Sample valid input json package can be found in src/device/data
```
{
    "deviceId": 1234,
    "patientId": 4321,
    "patientName": "ja mendes",
    "gender": "Male",
    "dob": "01/01/1992",
    "phoneNumber": "123-456-7890",
    "address": {
        "street": "440 Terry Ave N",
        "city": "Seattle",
        "state": "WA",
        "zipcode": 98109
    },
    "measurements": {
        "temperature": {
            "temperature": 100,
            "unit": "F"
        },
        "bloodPressure": {
            "systolic": 120,
            "diastolic": 80,
            "unit": "mmHg"
        },

        "pulse": { 
            "pulse": 70,
            "unit": "bpm"
        },
        "oximeter": {
            "oxygen": 96,
            "unit": "%"
        },
        "weight": {
            "weight": 120,
            "unit": "lb"
        },
        "glucometer": {
            "bloodSugarLvl": 139,
            "unit": "mg/dL"
        },
        "timestamp": "2022-02-20T09:35:20Z"
    }
}
```
