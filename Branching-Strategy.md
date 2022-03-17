Branching strategy involves version control for software development. This is very useful in team environment. Since I am the only contributor to this project, I decided not to use more branching other than 'main'. However, in the future, I would like to incorporate branching for bigger projects.

|
+---src
|    +---device
|    |----input_data_parser.py
|    |----test_inputParser.py
|    |----database.json
|    |+---data
|    |-----sample_patient1.json
|
|    +---chat
|    |----chat.py
|    |----test_chat.py
|    |+---data
|    |-----valid_message1.json
|
|---api_simulation.py
|---application.py