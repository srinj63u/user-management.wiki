Welcome to the user-management wiki!
----------------------------------------------------------

How to run the application

1. install mysql
2. create database usermgmt_db
3. configure mysql username and password in the db.properties file for the properties
usermgmt.db.user=root
usermgmt.db.password=opelin
4. for sending outbound mail configure valid accounts in the outmail.properties file for
usermgmt.outmail.username=x@gmail.com
usermgmt.outmail.password=xxxxx
5. configure sender, subject etc., in the server.properties file for 
usermgmt.from.address = noreply@gmail.com
usermgmt.subject = test mail


Testing the application rest-api

1. create user api
method: post 
url: http://localhost:8080/userMgmt/users
header: content-type: application/json
request body:
{
"name":"k",
"email":"a@yahoo.co.in",
"pincode":"5"
}

response body:
{"name":"k","email":"a@yahoo.co.in","pincode":"5","links":[{"rel":"/login/7","type":"login"}]}

2. create login link. this sends login link to the user emailaddress
method: post 
url: http://localhost:8080/userMgmt/login/7

3. pick the url sent to a@yahoo.co.in and call that api
method: get
url: http://localhost:8080/userMgmt/users/7?token=HHHC5kVVS2dAtPywqTC3dDWYAdkJCWyCF+FXk1e2gp8=
response body:
{"name":"k","email":"a@yahoo.co.in","pincode":"5","links":[{"rel":"/login/7","type":"login"}]}