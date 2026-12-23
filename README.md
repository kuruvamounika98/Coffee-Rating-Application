\# Coffee Rating Application



Coffee Rating is a simple web application where users can vote for their favourite coffee. It displays coffee names and vote counts, automatically sorting coffees by the highest votes.



\## Application Screenshot



![Coffee Rating Application](./screenshot.png)



\## Built With

\- Python

\- Flask

\- SQLite

\- HTML

\- CSS

\- JavaScript (Fetch API)



\## Features

\- Displays different coffee options.

\- Allows users to vote for their favourite coffee.

\- Updates vote counts automatically.

\- Sorts coffees based on votes.

\- Saves votes in the SQLite database.

\- Handles simultaneous votes safely.



\## How to Run



\*\*Requirements:\*\* Python 3.10 or newer.



\### Windows



```cmd

python -m venv .venv

.venv\\Scripts\\python -m pip install -r requirements.txt

.venv\\Scripts\\python app.py

```



\### macOS / Linux



```bash

python3 -m venv .venv

.venv/bin/python -m pip install -r requirements.txt

.venv/bin/python app.py

```



Open http://127.0.0.1:5000 in your browser.



\## API Endpoints



| Method | Endpoint | Description |

|---|---|---|

| GET | `/items` | Returns all coffees with vote counts |

| POST | `/items/<id>/vote` | Adds one vote to a coffee |



\## Testing



The application was tested using `check\_votes.py`.



\*\*Main checker:\*\*

\- 7 passed, 0 failed.

\- Tested 100 simultaneous votes.

\- Verified correct vote counting.

\- Verified invalid coffee ID returns 404.



\*\*After restart checker:\*\*

\- 2 passed, 0 failed.

\- Verified votes remain saved after restarting the server.



\*\*Total: 9 passed, 0 failed.\*\*



\## Project Structure



```text

Coffee-Rating-Application/

├── app.py

├── schema.sql

├── requirements.txt

├── README.md

├── screenshot.png

└── static/

&#x20;   ├── index.html

&#x20;   ├── app.js

&#x20;   ├── style.css

&#x20;   └── icons/

```



\## What I Learned

\- Creating REST APIs using Flask.

\- Connecting Python with SQLite.

\- Using JavaScript Fetch API.

\- Handling simultaneous votes using atomic SQL updates.

\- Testing API endpoints and database persistence.



\## Credits



The starter files, coffee data and icons were provided by VirtualWorks for Task 3.

