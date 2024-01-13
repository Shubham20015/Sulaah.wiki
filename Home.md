Welcome to the Sulaah wiki!

# Learnings while creating this project
- ## application.properties
  > `spring.sql.init.mode=always`
  
  This setting is to tell spring that data is initialized using script files (`data.sql` or `schema.sql`). For embedded databases such as H2, this is set to `always` by default.<br>
  Or use `INSERT IGNORE INTO ...` to ignore duplicate error.
  
  > `spring.jpa.defer-datasource-initialization=true`
  
  This is used to defer the data initialization after hibernate creates all of the tables.
  [Reference article](https://www.baeldung.com/spring-boot-data-sql-and-schema-sql)

- ## Spring Annotations
  - `@CreationTimestamp`:- 
  - `@UpdateTimestamp`:- 
  - `@JsonIgnore`:- This is required to prevent serialization of child object. As jackson serializer ignores fetchType and uses getters directly to get them.

