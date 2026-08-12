// making a  task managemenrt  system api's 
// only  backend 
//test on postman 
// used  postgerSQL - neon  cloud database 
 
 // we have two table in this  connected with   foregin  key 

 table  one  USER  - have  the  user  info 
 table two  TASK - have the infor about  the task od user  


 requiorements  = npm i express pg dotenv bcrypt cookie-parser jsonwebtoken  


  // i   make  the  db tables form the  db.setup.js  - 


  //  i followed the  standred  strucure of folder  

  secure the  things like  db url and  token  with  .env file 

 1  const token = jwt.sign(
    { id: user.id, email: user.email }, 
    process.env.JWT_SECRET, 
    { expiresIn: "1h" }
);

2 DB  url whihc help tp connect the db - neon 
//
we  user  "select 1 " - to chec the db connected or not it  return  1  un rsult  

// make  a  stepupfile  - to make  the  table  when we start the  server  if alresy exsit  it will ignore  orhterwise run and make /tables 

users
----------------
id
name
email
password


tasks
----------------
id
title
description
status
user_id


id | title        | user_id
1  | Learn Node   | 1
2  | Learn SQL    | 1
3  | Learn React  | 2


learning order  
1. PostgreSQL + Neon connection       ← abhi
2. users table                        ← abhi
3. tasks table + foreign key          ← abhi

4. Auth module
   ├── register
   ├── login
   └── logout

5. JWT middleware

6. User module
   ├── get profile
   ├── update profile
   └── delete profile

7. Task module
   ├── create task
   ├── get all my tasks
   ├── get one task
   ├── update task
   └── delete task

8. Ownership check

9. Filtering

10. Pagination

// | Method | API                  | Protected |
| ------ | -------------------- | --------- |
| POST   | `/api/auth/register` | No        |
| POST   | `/api/auth/login`    | No        |
| POST   | `/api/auth/logout`   | Yes       |
| GET    | `/api/users/profile` | Yes       |
| PUT    | `/api/users/profile` | Yes       |
| DELETE | `/api/users/profile` | Yes       |
| POST   | `/api/tasks`         | Yes       |
| GET    | `/api/tasks`         | Yes       |
| GET    | `/api/tasks/:id`     | Yes       |
| PUT    | `/api/tasks/:id`     | Yes       |
| DELETE | `/api/tasks/:id`     | Yes       |



/// sabse  phle auth  complete kerege 
/register
/login
/logout



/// we  updte the  pofile and get  proifle  and  delte  user    form the  user  module  not  form auth cont 

 // Ab next hum Task Module → Create Task se start karenge:

POST /api/tasks
↓
authVerify
↓
req.user.id
↓
createTask controller
↓
createTask query
↓
tasks table

Aur yahin se authentication + fo