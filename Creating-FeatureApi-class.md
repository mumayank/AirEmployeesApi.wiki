```java
@RestController
@RequestMapping("feature") // http://localhost:8080/users
public class FeatureApi {

  @GetMapping
  public String getX() {
    return "";
  }
  
  // Post, Put, Delete
}
```