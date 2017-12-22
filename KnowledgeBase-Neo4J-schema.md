Cypher statements to **create index and constraint**
```
CREATE CONSTRAINT ON (arc:archive) ASSERT arc.uid  IS UNIQUE
CREATE CONSTRAINT ON (news:newspaper) ASSERT news.uid  IS UNIQUE
CREATE CONSTRAINT ON (iss:issue) ASSERT iss.uid  IS UNIQUE
CREATE CONSTRAINT ON (pag:page) ASSERT pag.uid  IS UNIQUE
CREATE CONSTRAINT ON (art:article) ASSERT art.uid  IS UNIQUE
CREATE INDEX ON :entity(Project)
CREATE INDEX ON :article(Project)
CREATE INDEX ON :entity(df)
```

Which should result after `:schema` cypher query
```
Indexes
   ON :article(Project) ONLINE 
   ON :entity(df) ONLINE 
   ON :archive(uid) ONLINE  (for uniqueness constraint)
   ON :article(uid) ONLINE  (for uniqueness constraint)
   ON :issue(uid) ONLINE  (for uniqueness constraint)
   ON :newspaper(uid) ONLINE  (for uniqueness constraint)
   ON :page(uid) ONLINE  (for uniqueness constraint)

Constraints
   ON ( archive:archive ) ASSERT archive.uid IS UNIQUE
   ON ( article:article ) ASSERT article.uid IS UNIQUE
   ON ( issue:issue ) ASSERT issue.uid IS UNIQUE
   ON ( newspaper:newspaper ) ASSERT newspaper.uid IS UNIQUE
   ON ( page:page ) ASSERT page.uid IS UNIQUE

```