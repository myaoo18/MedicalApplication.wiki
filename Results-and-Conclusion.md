## Design
Both chat and device API can validate JSON string and file, and each function returns output in a listing format of [bool, message or data]. The first index of bool allows developer or user to know if it's successful. The second index would return a message if the first index is 'False' or return data if the first index is 'True' indicating a successful transaction. 

Device API utilizes local database json file and Chat API utilizes mongoDB. Both utilize AWS BeanStalk for API.
**MongoDB**
![](https://raw.githubusercontent.com/myaoo18/MedicalApplication/main/img/mongoDB.png)
**AWS Beanstalk**
![](https://raw.githubusercontent.com/myaoo18/MedicalApplication/main/img/aws.png)
**API Homepage**
![](https://github.com/myaoo18/MedicalApplication/blob/main/img/api_beanstalk.png)
## Results
Calling AWS Beanstalk API gets such results:
![](https://raw.githubusercontent.com/myaoo18/MedicalApplication/main/img/results.png)

However, to avoid AWS from billing, the medical application api is disabled Amazon BeanStalk. Below are proofs that it runs successfully when api_simulation.py is ran. This can also be tested locally by doing ```python3 api_simulation.py```:

## Conclusion and Lessons Learned
This project has taught me how to define project scope, design reasonable timelines, define project plans, create logging messages for debugging, create unit tests to validate my code ideas, handle REST API, create a beanstalk api through AWS and build a database through mongoDB. However, there were set backs and learning curves as I am fairly new to GitHub action and relative paths for directory. I realized that all of my unit tests passed locally and they still failed in GitHub action because of relative paths. I have spent reasonable amount of time on it, but ultimately, I decided to better spend more time on documenting and cleaning up my code.
