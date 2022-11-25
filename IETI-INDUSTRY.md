Welcome to the Ieti Industry wiki!



## Database tables

On our Database we currently have the following tables:

### Users tables

Users:
Which has 3 fields, "name" which will be the username name that will store the diferent users, the name can't be repeated as it is a NOT NULL UNIQUE field.
Also the user will need to a "password" to succesfully log into the app.

Salts:
Has 2 fields, its id and the salt that will be added to make the password safer. 

Peper:
Same as salts table, has 2 fields, its id and the peper that will be added to make the password safer. 
![image](https://user-images.githubusercontent.com/73888235/203278661-7c93bb3b-427b-4a6b-b18c-ec81a082a076.png)

### Snapshots Table

Snapshots only has 4 fields, "id" the identifier, "json" where the component data is saved, "date" the date and time of saving and "name" which is the name that the user himself gives it.

![image](https://user-images.githubusercontent.com/79162240/204033280-982ab8ca-96ea-463f-9800-da484060e84d.png)

