![image](https://user-images.githubusercontent.com/12964811/230849181-e2e4ee64-0ed8-4b91-9d5b-6e2e148460fc.png)

Link: https://dbdiagram.io/d/642feb568615191cfa8c27f6
```dbml
// Use DBML to define your database structure
// Docs: https://www.dbml.org/docs

Table users {
  id int [pk]
  role enum [note: 'employee / admin']
  email string
  password string [note: 'hashed']
}

Table sessions {
  id int [pk]
  userId int
  createdAt date
  expiresAt date
}

Table destinations {
  id int [pk]
  ownerId int
  visibility enum [note: 'public / private']
  isReviewed boolean
  name string
  latitude float
  longitude float
}

Table bucket_items {
  id int [pk]
  destinationId int
  ownerId int
  startDate date
  endDate date
}

Ref: sessions.userId > users.id

Ref: destinations.ownerId > users.id

Ref: bucket_items.destinationId > destinations.id

Ref: bucket_items.ownerId > users.id
```