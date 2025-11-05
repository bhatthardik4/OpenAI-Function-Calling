# 🤖 OpenAI Function Calling Bot for a College Database

This project is a powerful demonstration of OpenAI's function calling feature. It's a simple chatbot that can answer natural language questions by securely querying a MySQL database.

Instead of just chatting, the bot can call predefined Python functions to:
* Fetch a student's GPA.
* Calculate the average, min, or max GPA for a semester.
* Check a student's paid, pending, or total fees.

---

## ⚙️ How It Works

The magic is in the workflow:

1.  **User Input:** The user asks a question, like, "What was Peter Pandey's GPA in semester 1?"
2.  **First API Call:** The Python script sends this question to OpenAI, along with a list of available "tools" (the `get_marks` and `get_fees` functions).
3.  **Model Decision:** The OpenAI model analyzes the question and decides that it needs to call a function. It sends back a JSON object with the function name and the arguments, like:
    `{ "name": "get_marks", "arguments": { "student_name": "Peter Pandey", "semester": 1 } }`
4.  **Database Call:** The Python script parses this JSON and calls the `db_helper.get_marks()` function with these arguments.
5.  **MySQL Query:** The `db_helper` script connects to the MySQL database and executes a **stored procedure** (e.g., `get_marks`) to get the data (e.g., `3.5`).
6.  **Second API Call:** The script sends the result (`3.5`) back to OpenAI as "context," along with the full conversation history.
7.  **Final Answer:** The OpenAI model receives the data and formulates a natural, friendly response: "Peter Pandey's GPA in semester 1 was 3.5."

---

## 🚀 How to Run This Project

### 1. Prerequisite: MySQL Database Setup

This bot will not work without the database it's designed to query.

1.  Make sure you have a MySQL server running (e.g., local, MAMP, XAMPP).
2.  Create a database named `college_db`.
3.  Inside `college_db`, you must have your tables (e.g., `marks`, `fees`) and the two **stored procedures** that the code calls:
    * `get_marks(student_name, semester, operation)`
    * `get_fees(student_name, semester, fees_type)`

### 2. Clone the Repository

```bash
git clone [https://github.com/YourUsername/openai-function-calling.git](https://github.com/YourUsername/openai-function-calling.git)
cd openai-function-calling
(Remember to replace YourUsername with your actual GitHub username!)

3. Set Up the Python Environment (with uv)
This project uses uv for package and environment management.

Bash

# 1. Create the virtual environment
uv venv

# 2. Activate the environment (for macOS/Linux)
source .venv/bin/activate
4. Install Dependencies
All dependencies are listed in the pyproject.toml file.

Bash

# 1. Sync your environment with the project's dependencies
uv pip sync

# 2. If you don't have the MySQL package, add it
uv add mysql-connector-python
5. Set Up Your API Keys & DB Password
You must create a .env file to securely store your credentials.

Create a file named .env in the main project folder.

Add your credentials to this file:

# OpenAI API Key
OPENAI_API_KEY="sk-..."

# Your MySQL 'root' user password
DB_PASSWORD="your_mysql_password"
6. Run the Main Bot
You can now run the main script. The default script (openai_helper.py) is set to ask one test question.

Bash

python openai_helper.py
You can change the test question at the bottom of openai_helper.py:

Python

if __name__ == '__main__':
    # Change this line to test different questions!
    print(get_answer("how much was peter pandey's due fees in the first semester?"))
