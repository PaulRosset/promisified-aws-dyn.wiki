# promisified-aws-dyn!

AWS DynamoDB Helper to get started:

Table Creation schema:
 ```
 code goes here...
 ```

Query & Scan schema:
```
code goes here
```

Reserved KeyWord:
AWS DynamoDB book some keyword that we can't use in Schema (insensitive), [all keyword reserved](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ReservedWords.html)
Most of the time we will use query like above:
```
ProjectionExpression: "id, urlRepo, nameRepo, descriptionRepo, #o, appearDate, #l",
KeyConditionExpression: "appearDate = :date",
ExpressionAttributeNames: {
         "#o": "owner",
         "#l": "like"
}
```
Above, `owner` and `like` are reserved, so, in the project expression we will use `#o` and `#l` and then with `ExpressionAttributeNames`, define them properly.