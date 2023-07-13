![Screen Shot 2023-03-10 at 10 11 02 AM](https://user-images.githubusercontent.com/63930644/224391877-0e0e5ee2-2b97-4767-badd-de517486dd8c.png)

**For development reference (open in edit to copy with proper formatting) 

Table users {
  id int [pk]
  first_name varchar
  last_name varchar
  email varchar
  zip_code int
  password_hash varchar
  created_at timestamp
  updated_at timestamp
}

Table businesses {
  id int [pk]
  name varchar
  category varchar
  address text
  city varchar
  state varchar
  zip_code int
  phone_number varchar
  website varchar
  lat integer
  long integer
  price float
  hours_of_operation varchar
  owner_id int [ref: > users.id]
  created_at timestamp
  updated_at timestamp
}
Table reviews {
  id int [pk]
  review text
  stars int
  owner_id int [ref: > users.id]
  business_id int [ref: > businesses.id]
  created_at timestamp
  updated_at timestamp
}

Table images {
  id int [pk]
  url varchar
  owner_id int [ref: > users.id]
  business_id int [ref: > businesses.id]
  review_id int [ref: > reviews.id]
  created_at timestamp
  updated_at timestamp
}
