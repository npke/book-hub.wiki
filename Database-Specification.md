# Book Hub - Database Specification

###Book
* id: ObjectId,
* author: String,
* title: String,
* publisher: String,
* owner: String,
* photos: [String]

###User
* id: ObjectId,
* email: String,
* firstName: String,
* lastName: String,
* address: String,
* location: {x: Double, y: Double}
* phoneNumber: String,
* avatarURL: String

###Transaction
* id: ObjectId,
* from: UserId,
* to: UserId,
* datetime: DateTime


