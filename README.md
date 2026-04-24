app.py 

from flask import Flask, request

app = Flask(__name__)
students = []

@app.route('/add')
def add():
    name = request.args.get('name')
    students.append(name)
    return f"{name} added"

@app.route('/view')
def view():
    return str(students)

app.run(debug=True)

http://5000/add?name=abc

