![image](https://user-images.githubusercontent.com/12964811/230593073-4831a44d-da87-418f-a8a6-5827bcb384f8.png)

Link: https://dbdiagram.io/d/642feb568615191cfa8c27f6
```dbml
// Use DBML to define your database structure
// Docs: https://www.dbml.org/docs

Table users {
  id int [pk]
  type enum [note: 'employee / admin']
  email string
  password string [note: 'hashed']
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
  startDate date
  endDate date
}

Ref: destinations.ownerId > users.id

Ref: bucket_items.destinationId > destinations.id

```