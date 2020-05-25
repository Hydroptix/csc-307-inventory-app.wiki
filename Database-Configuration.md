# MongoDB Atlas Config

## IP address
`theinventorydb-xajse.mongodb.net`

## Sample connection string for python
```
client = pymongo.MongoClient("mongodb+srv://<username>:<password>@theinventorydb-xajse.mongodb.net/test?retryWrites=true&w=majority")
db = client.test
```

## Database layout
* Database: `inventoryapp`
    * Collection: `users`
    * Collection: `inventories`
    * Collection: `items`