title: Mutating Data
---

# Mutating Data

"Mutating" is a fancy word for "Changing", and this section deals with how to __insert__, __update__, and __delete__ data from the database using __tabel__ ORM.

## `.insert`
#### `.insert(...args)`
Can be used to insert either a single row, or an array of rows in a table. Returns a `Promise` that resolves to the inserted row in the case of single insert, and an array of rows in the case of multiple inserts. If the `timestamps` prop of the table is set to `true`, or to custom timestamps(see [table-definitions-full-config](/table-definitions.html#Full-Config)), timestamps will be appended to the supplied values. If you have set `autoId` table-prop to `true`, or are generating primary-keys at database level using auto-increment ids, the returned row will also contain the primary-key.

---

__Insert One:__
```js
const post = await table('posts').insert({title: 'foo', body: ...});
```

__Insert Many:__
```js
const posts = await table('posts').insert([
  {title: 'foo', body: ...},
  {title: 'bar', body: ...},
  {title: 'baz', body: ...}
]);
```

---

## `.update`
#### `.update(...args)`
Used to update either a single row, or to perform a batch-update on the set of rows scoped by the [query-chain](/qeury-building.html) preceding the `.update(...)` method call. If the `timestamps` prop of the table is set to `true`, will take care of updating the `updated_at` column(or whatever custom timestamp field you have set for this purpose in the [table-definition](/table-definitions.html#Full-Config)). Examples below:

__Update using key-condition:__ `.update(keyCondition, values={})`
Appends a [`whereKey`](/query-building.html#whereKey) clause to the query chain before performing an update-query. Returns a `Promise` that resolves to the updated row scoped by the supplied `keyCondition`.
```js
async function updatePost(post, data={}) {
  return await table('posts').update(post.id, data);
}
```

__Batch Update:__ `.update(values={})`
Performs an update on all the rows scoped by the query-chain that precedes the call to `.update(values={})`. Returns a `Promise`.
```js
async function archivePostsBeforeDate(date) {
  return await table('posts').where('created_at', '<', date).update({is_archived: true});
}
```

---

## `.delete`
#### `.delete(...args)`
#### `.del(...args)` (shorthand, kept for legacy reasons)
Used to delete rows from the database. Returns a `Promise`. Can be called in several different ways.

__Delete set of rows scoped by the query-chain__: `.delete()`
```js
async function deletePostsOlderThan(date) {
  return await table('posts').where('created_at', '<', date).delete();
}
```

__Delete using primary key__: `.delete(keyCondition)`
The `keyCondition` argument is same as the one used in [`.whereKey`](/query-building.html#whereKey) clause.
```js
async function deletePostById(postId) {
  return await table('posts').delete(postId);
}
```

__Delete using `.where` arguments__: `.delete(...args)`
```js
async function deleteArchivedPosts() {
  return await table('posts').delete('is_archived', true);
}
```

---

### Next > [Processing Data](processing-data)