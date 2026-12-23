# Week 11 – Answers

## 1. Why do `findMany` and `count` run in one transaction? What could go wrong if they did not?
In one transaction both queries see the same snapshot of the data. Without it, someone could add or delete an event between the two queries. Then `total` would not match `items`, and the pager would show wrong page numbers, or a last page that is empty.

## 2. A client sends `sort=passwordHash`. What would happen without the `@IsIn` check?
The value would go straight into `orderBy`. Prisma would sort by the secret column, or crash with a 500 if the column does not exist. A client could learn about hidden fields by sorting on them. With `@IsIn`, only `startsAt`, `title` and `createdAt` are allowed, and anything else gets a 400.

## 3. Name three ways to tell a file's type. Which can the client fake, and which does our API trust?
The three ways are the file name, the `Content-Type` header and the first bytes of the file. The client can fake the file name and the `Content-Type` header, because the client writes both. Our API trusts the first bytes, which show what the file really is. So a text file renamed to `photo.png` is refused with 400.

## 4. Why does the request logger not log request bodies or the `Authorization` header?
Bodies hold secrets such as passwords and personal data. The `Authorization` header holds the token, so anyone who can read the log could log in as that user. Logs are often kept for a long time and read by many people. So we only log the method, path, status and time.

## 5. The search box waits 300 ms before it asks the server, and the store ignores out-of-date answers. Describe the bug each one prevents.
The 300 ms wait stops the app sending one request for every key press. Without it, typing "lab" would send three requests, which wastes server work and network. Ignoring out-of-date answers stops a slow, old answer from arriving last and replacing the newer one. Without it, the screen could show results for "la" while the box says "lab".
