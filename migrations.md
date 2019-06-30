title: Migrations
---

# Migrations

Tabel provides support for migrations using [knex.js](http://knexjs.org/). To use db migrations cli tool in your project, do the following

- Create a file `migrate.js` in your project root
- Paste the following in that file:

---

## migrate.js
```js
const migrate = require('tabel/lib/migrate');
const ormConfig = require('orm/config'); // the same config as shown in "Setting up"

migrate(ormConfig);
```

- Next, add the following to the `scripts` tag in your `package.json`:
```js
"scripts": {
  ...
  "migrate": "NODE_PATH=. node migrate.js",
  ...
}
```

- Now run `npm run migrate`

---

## Commands

1. [`make`](/migrations.html#make)
2. [`latest`](/migrations.html#latest)
3. [`rollback`](/migrations.html#rollback)
4. [`version`](/migrations.html#version)
5. [`reset`](/migrations.html#reset)
6. [`refresh`](/migrations.html#refresh)

---

## make
#### `npm run migrate make <MigrationName>`
Makes a new migration with a file-name of the format `<Timestamp>_<MigrationName>.js` in a folder named `migrations/`. This folder will be created at project root level if it doesn't already exist. This file is created using a stub file which looks like this:
```js
function up(knex) {

}

function down(knex) {

}

module.exports = {up, down};
```
Once the migration file is created, you can fill up the `up` and `down` functions with the changes that you need to do to the schema, and their respective reversal operations. You will need to use methods from [`knex.schema`](http://knexjs.org/#Schema) to perform operations like create-table, drop-table, alter-table etc.

Suppose you are using `babel` or something like that so that you have ES6 modules available to you and want to use ES6 style `export` statements in your modules, just create a file named `migration.stub` in your project root, and modify your `migrate.js` to use the newly created `migration.stub` file as the stub for generating your migrations.

__migrate.js__:
```js
import path from 'path';
import migrate from 'tabel/lib/migrate';
import ormConfig from 'orm/config';

migrate(ormConfig, {stub: path.join(__dirname, 'migration.stub')});
```

__migration.stub__:
```js
export function up(knex) {

}

export function down(knex) {

}
```

---

## latest
#### `npm run migrate latest`
Run all the migrations starting from the last-run migration, right upto the latest created migration.

---

## rollback
#### `npm run migrate rollback`
Rollback the last batch of migrations that was run.

---

## version
#### `npm run migrate version`
View the number of current batch of migration.

---

## reset
#### `npm run migrate reset`
Reset all migrations. Removes all tables that were created using `migrate.js`.

---

## refresh
#### `npm run migrate refresh`
Reset all migrations and migrate back to the latest migration.

---

## Example

Let's create two tables named `users` & `posts` using migrations.

Assuming you have set up [`migrate.js`](/migrations.html#migrate.js) as shown in the [migrations](/migrations.html) section, run the following commands:

1. `npm run migrate make CreateUsersTable`
2. `npm run migrate make CreatePostsTable`

Running these two commands will create two files in the folder `migrations`. The path to these two files looks like this:

1. `migrations/<Timestamp>_CreateUsersTable.js`
2. `migrations/<Timestamp>_CreatePostsTable.js`

Let's fill up these two files so that we can run these migrations to create these 2 tables in our database. (Code written for PostgreSQL)

`migrations/<Timestamp>_CreateUsersTable.js`
```js
function up(knex) {
  return knex.schema.createTable('users', (t) => {
    t.uuid('id').primary();
    t.text('username').unique();
    t.text('email').unique();
    t.text('hashed_password');
    t.timestamps();
  });
}

function down(knex) {
  return knex.schema.dropTable('users');
}

module.exports = {up, down};
```

`migrations/<Timestamp>_CreatePostsTable.js`
```js
function up(knex) {
  return knex.schema.createTable('posts', (t) => {
    t.uuid('id').primary();
    t.uuid('author_id');
    t.text('title');
    t.text('body');
    t.text('slug').unique();
    t.timestamps();
  });
}

function down(knex) {
  return knex.schema.dropTable('posts');
}

module.exports = {up, down};
```

Now run the following command to create these two tables in the database:
```bash
npm run migrate latest
```

(PS: We have used UUID columns for our primary key because there are several advantages that UUIDs have over auto-increment IDs. You can read about these advantages [here](https://medium.com/@Mareks_082/auto-increment-keys-vs-uuid-a74d81f7476a). __tabel__ ORM can generate UUIDs for your tables on the fly(see [table definitions](/table-definitions.html). You can use __tabel__ ORM with auto-increment IDs too.)

---

### Next > [Table Definitions](table-definitions)