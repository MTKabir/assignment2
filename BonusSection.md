### What is PostgreSQL?
PostgreSQL hosche akta open source relational database management system .
### What is the purpose of a database schema in PostgreSQL?
Database schema holo ekta logical framework ba structure, ja database er bibhinno objects jemon table, view, function, index etc ke group kore organize kore rakhe. Eta muloto ekta namespace ba container er moto kaj kore.
### Explain the Primary Key and Foreign Key concepts in PostgreSQL.
Primary Key holo kono table er oi key jaita kono table ar each row ke uniquely identify kore rahe and foreign key hosche akta table ar primary key jokhon onno koto table ah referrence hoya kaj kore seitake foreign key bole . For example,

amader duita table ache  student (studentId(pk) , name) and class(classId(pk), studentId(fk) , classname) . So aikhane class table ah student id ta foreign key hisabe kaj kortache . Meaning amra ai duita table ke join kore sob info retrieve korte parbo.

### What is the difference between the VARCHAR and CHAR data types?
Ai duta data type ar moddhe kisu difference ache . Varchar aita memory nai jototuku dorkar tototuku but char full memory ta nai .For example , amra jodi varchar(20) declare kori and use kori only 7 char then memory use hobe 7 char ar jonno . But for char memory ta total use hobe.

### What are the LIMIT and OFFSET clauses used for?
LIMIT query ta hosche kotogula row display kore hobe seita define kora jai and OFFSET clause diye apni result-er moddhe theke koto gula row skip kore tar por theke data dakhate chan seta define kora jai.