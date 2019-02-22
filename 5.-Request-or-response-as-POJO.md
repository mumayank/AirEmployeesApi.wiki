- Sending response as Object -> Use POJO
- Receiving response as Object -> Use POJO and `@RequestBody` as:

```java
@PostMapping
public String createEmployee(@RequestBody EmployeeCreateRequest employeeCreateRequest) {
  //
}
```