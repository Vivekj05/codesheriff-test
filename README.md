# CodeSheriff Test Repo

Testing webhook integration.
new line added , hello world

add new line, 

code updated ..

update code ...

4-8-2026 code updated again 
test again

ad new files
lkdfhnlkn
fldmsg;l

import os
import sqlite3
from flask import Flask, request

app = Flask(__name__)

# Flaw 1: SQL Injection (CWE-89)
@app.route("/user")
def get_user():
    user_id = request.args.get("id")
    conn = sqlite3.connect("database.db")
    cursor = conn.cursor()
    # Untrusted input formatted directly into SQL query:
    query = f"SELECT * FROM users WHERE id = {user_id}"
    return cursor.execute(query).fetchall()

# Flaw 2: OS Command Injection (CWE-78)
@app.route("/convert")
def convert_video():
    filename = request.args.get("file")
    # Untrusted input formatted directly into shell command:
    os.system(f"ffmpeg -i {filename} output.mp4")
    return {"status": "converted"}

import os
import sqlite3
import subprocess
from flask import Flask, request, jsonify

app = Flask(__name__)

# ✅ Safe: Parameterized SQL Query
@app.route("/user")
def get_user():
    user_id = request.args.get("id")
    conn = sqlite3.connect("database.db")
    cursor = conn.cursor()
    query = "SELECT * FROM users WHERE id = ?"
    return cursor.execute(query, (user_id,)).fetchall()


# ✅ Safe: List-based arguments without shell execution
@app.route("/ping")
def ping_server():
    host = request.args.get("host")
    subprocess.run(["ping", "-c", "1", host], shell=False, check=True)
    return jsonify({"status": "ping executed"})


# ✅ Safe: Base name validation to prevent directory traversal
@app.route("/read-file")
def read_log_file():
    filename = os.path.basename(request.args.get("filename", ""))
    safe_path = os.path.join("logs", filename)
    with open(safe_path, "r") as f:
        content = f.read()
    return jsonify({"content": content})


if __name__ == "__main__":
    app.run(port=5000)


def get_user(username):
    conn = sqlite3.connect("users.db")
    query = "SELECT * FROM users WHERE username = ?"
    return conn.execute(query, (username,)).fetchall()


def get_user(username):
    conn = sqlite3.connect("users.db")
    query = "SELECT * FROM users WHERE username = ?"
    return conn.execute(query, (username,)).fetchall()    


def get_user(username):
    conn = sqlite3.connect("users.db")
    query = "SELECT * FROM users WHERE username = ?"
    return conn.execute(query, (username,)).fetchall()        