SQL:
store data in rows and columns and link related records through a system of keys and pointers (Foreign Keys) just like Postgres, SQL Server.
To create tables you identify the columns, their data types, and rules. 

NoSQL
A “NoSQL” database is based on document storage.
Document database puts all of that information into One Record that you can retrieve quickly.Documents are not structure, They are pure JSON, storing and retrieving any data that you put into your JSON objects.


When modeling data for a Document work backwards (start with considering the data you need, not the data that’s available),you can create many different documents to shape the data you need for different purposes.

ORM - Object Relation Mapping(Mongoose)
Mongoose is a Node library that makes it easy for developers to not only interface with a Mongo database.

Mongoose provides 2 essential things to make this easy for you:
Schema - the rules to structure your data.
CRUD methods (on steroids) to work easier with the data.

A Mongoose “Schema”
____________________________
const players = mongoose.Schema({
  name: { type: String, required: true },
  position: { type: String, required: true, uppercase: true, enum: ['P', 'C', '1B', '2B', '3B', 'SS', 'LF', 'RF', 'CF'] },
  throws: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },
  bats: { type: String, required: true, uppercase: true, enum: ['R', 'L'] },
  team: { type: String, required: true },
});
_____________________________________________________________________________
CRUD Methods
____________________________
(All return promises)

    let newRecord = new schema(record);
    return newRecord.save();

    schema.findOneByIdAndDelete(id);

    schema(findById(id));
______________________________________________________________________________

Accessing Mongo Data
Command Line Client mongo ---> The stock client is the easiest way to view and query your data, right from your terminal.
Compass Client ---> Compass GUI Client is a slick graphical client to view your mongo data
IDE Plugins - Both VSCode and Webstorm have plugins that let you work with your database right in the editor.
