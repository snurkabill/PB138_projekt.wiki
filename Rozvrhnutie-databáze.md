##Databáza : [MongoDB](https://docs.mongodb.org/manual/)

###User : 
- _id
- email
- password

###Word : 
- _id
- word
- typeId

###Vote : 
- _id
- wordId
- userId
- vote
- voteTime
- voteDuration

###Type : 
- _id
- type
- packages [{words : [wordId] }]

###Noise
- _id
- typeId
- word

###Package
- _id
- userId
- words: [ {word, isNoise } ]


####TODO : spôsob vkladania šumu do balíčku