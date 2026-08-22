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
