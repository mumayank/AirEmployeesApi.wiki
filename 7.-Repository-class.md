- It is an interface
- extends CrudRepository<EntityClass, Long>
- Annotate `@Repository`
- Only define special methods in it if required, like:

```java
UserEntity findUserByEmail(String email);
```