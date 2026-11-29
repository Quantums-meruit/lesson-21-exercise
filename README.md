# Lesson 21 Exercise: Making Database Data Safe

Think of this exercise as a look at what happens when data enters a database. First, we try storing it without any protection. Then we build our own small protection system. After that, we use Mongoose, the real tool MongoDB projects use for this job. We also try SQL with SQLite so we can compare the two approaches.

## The simple idea

An application sends data to a database. The database is not automatically a mind reader, so a typo or wrong type can become bad stored data.

An ORM or ODM is a helper between JavaScript and the database.

- An **ORM** works with SQL tables.
- An **ODM** works with MongoDB documents.
- Mongoose is an ODM.

In this lesson, we used Mongoose and built a mini-ODM. We did not use an ORM in the SQL exercise; we wrote SQL directly.

An ORM or ODM can:

1. Say which fields are allowed.
2. Check whether required values and value lengths are valid.
3. Change `"3"` into the number `3` and fill in missing default values.
4. Turn JavaScript objects into database records and turn queries into the right database language.

## What the JavaScript exercise does

Run it with:

```powershell
npm start
```

### Part A: raw storage

The raw store accepts any JavaScript object. The exercise sends four post requests:

- One valid post.
- One post with `titel` instead of `title`.
- One post with an empty title and likes stored as the string `"3"`.
- One post without content or an author.

The raw store saves all four, even though only the first is valid. This shows the main problems:

- Unknown fields can be accepted.
- Missing fields can become `undefined`.
- Wrong types can cause surprising operations, such as `"3" + 1` producing `"31"`.
- No default likes or published value is added.
- A string ID such as `"1"` does not match the stored number ID.

### Part B: the mini-ODM

The exercise creates a small `Post` model with field rules. Before saving, it:

- Keeps only fields declared in the schema.
- Trims title text.
- Changes `"3"` to the number `3`.
- Adds missing defaults such as `likes: 0` and `published: true`.
- Rejects missing or invalid fields.
- Adds `createdAt` and `updatedAt`.

The same four requests are then tested. One is accepted and three are rejected. A route that bypasses `Post.create()` and calls the raw collection directly is not protected.

### Part C: real Mongoose

Mongoose does the same work without the hand-written functions. It also provides features such as hooks, relationship population, indexes, and a query builder.

The exercise validates the four requests offline, so MongoDB is not required for the first Mongoose checks. It also shows that Mongoose drops an unknown field such as `titel` instead of storing it.

Set `MONGODB_URI` to test a real MongoDB connection:

```powershell
$env:MONGODB_URI="mongodb://127.0.0.1:27017/communityhub"
npm start
```

The database round trip shows that Mongoose can find a document using an ID as a string. It also shows that update validation must be enabled with `runValidators: true`.

The Mongoose rules live in the Node application. If someone changes a document directly in MongoDB Compass or with another database tool, Mongoose does not run. MongoDB also may not enforce the Mongoose rules by itself.

## What the SQL exercise does

The SQL file can be run with Node.js 22 or newer:

```powershell
node -e "const{DatabaseSync}=require('node:sqlite');const fs=require('fs');const db=new DatabaseSync('communityhub.db');const sql=fs.readFileSync('lesson-21-exercise.sql','utf8').split('\n').filter(l=>!l.trim().startsWith('.')&&!l.trim().startsWith('--')&&l.trim()).join('\n');db.exec(sql);console.log(db.prepare('SELECT posts.title, users.email FROM posts JOIN users ON users.id = posts.user_id').all());"
```

The SQL exercise gives us a few useful tools to try:

- `CREATE TABLE` builds a table and defines column rules.
- `NOT NULL` rejects missing required values.
- `DEFAULT 0` supplies a value when `likes` is omitted.
- `WHERE` filters rows.
- `ORDER BY` sorts rows.
- `GROUP BY` groups rows and counts posts per author.
- `UNIQUE` prevents duplicate usernames.
- `JOIN` combines a post with the matching user's email.
- `REFERENCES` describes the relationship between a post and a user.

SQL constraints live inside the database. That means an application written in Python, JavaScript, or another language must follow the same rules. Mongoose does not have to be involved.

## SQL vs. NoSQL

I would choose SQL when my records depend on each other and invalid data should be difficult to save. In this exercise, each post is connected to a user through `user_id`. A post also cannot be saved without a title because `NOT NULL` rejects it.

NoSQL can work better when records are mostly independent or their shape changes often. The best choice depends on how the data is connected and how the application uses it.

## The most important takeaway

Mongoose and SQL both help keep bad data out, but they do it in different places:

- Mongoose checks data in the Node application.
- SQL constraints check data in the database.
- A raw MongoDB driver does not know anything about Mongoose rules.

Using an ODM saves us from writing the same checks everywhere. It does not replace a well-designed database or remove the need to think carefully about the rules.
