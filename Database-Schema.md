**Users**

Name, Type, Constraint

id, integer, not null

email/username, string, not null

password_digest, string, not null

session_token, string, not null


**Comments** 

Name, Type, Constraint

photo_id, integer, not null

author_id, integer, not null

body, text, not null

**Follows**

Name, Type, Constraint

follower_id, integer, not null

followee_id, integer, not null


**Photos**

Name, Type, Constraint

title, string, not null

description, text

image_file_name, string, 

image_content_type, string

image_size, integer, string

author_id, integer, not null

comment_id, array
