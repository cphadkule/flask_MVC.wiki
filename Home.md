Welcome to the flask_MVC wiki!
1) app.py 
Implementing RESTful services in Python and Flask to create TODO 

history
   91  ./app.py
   92  pip install flask
   93  curl -i http://localhost:5000/todo/api/v1.0/tasks
   94  curl -i http://localhost:5000/todo/api/v1.0/tasks/2
   95  curl -i http://localhost:5000/todo/api/v1.0/tasks/3
   96  curl -i -H "Content-Type: application/json" -X POST -d '{"title":"Read a book"}' http://localhost:5000/todo/api/v1.0/tasks
   97  curl -i http://localhost:5000/todo/api/v1.0/tasks
   98  curl -i -H "Content-Type: application/json" -X PUT -d '{"done":true}' http://localhost:5000/todo/api/v1.0/tasks/2
   99  curl -i http://localhost:5000/todo/api/v1.0/tasks
  100  flask/bin/pip install flask-httpauth
  101  install flask-httpauth
  102  pip install flask-httpauth
  103  curl -i http://localhost:5000/todo/api/v1.0/tasks
  104  curl -u cphadkule:python -i http://localhost:5000/todo/api/v1.0/tasks 
  105  history

