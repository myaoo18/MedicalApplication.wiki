## Design
Both chat and device API can validate JSON string and file, and each function returns output in a listing format of [bool, message or data]. The first index of bool allows developer or user to know if it's successful. The second index would return a message if the first index is 'False' or return data if the first index is 'True' indicating a successful transaction. 

Device API utilizes local database json file and Chat API utilizes mongoDB. Both utilize AWS BeanStalk for API.
![](https://raw.githubusercontent.com/myaoo18/MedicalApplication/main/img/mongoDB.png)
![](https://raw.githubusercontent.com/myaoo18/MedicalApplication/main/img/aws.png)
![](https://github.com/myaoo18/MedicalApplication/blob/main/img/api_beanstalk.png)
## Results


## Conclusion and Lessons Learned