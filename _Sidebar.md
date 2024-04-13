name database
fashion_like

user
 id int primary_key not null auto increment
 username varchar(100) not null
 birthdate date null
 email varchar (60) not null
 password varchar(300) not null
 phone varchar(20) null

post 
 id int primary_key not null auto increment
 url_image text
 body text
 tags text  
 created_at not null 
 status Boolean
 like int
 dislike int
 user_id

comments 
 id int primary_key not null auto increment
 description varchar(200)
 created_at not null
 like int
 dislike int


 


 
 
 