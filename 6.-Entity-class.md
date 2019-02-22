- POJO
- implements Serializable
- Annotate as `@Entity(name="tableName")`
- Must have a member as:

```java
@Id
@GeneratedValue
private long id
```
- Constrain other fields:

```java
@Column(nullable=false, length=100)
```

- Constrain boolean fields:
```java
private Boolean email=false
```