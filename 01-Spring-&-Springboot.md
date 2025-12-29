## Active Profiles

    --spring.profiles.active=dev

## Rest controller mapping

```
@RestController
@RequestMapping("/api")
public class DelayController2 {

    @GetMapping("/hello/{name}")
    public ResponseEntity<String> hello(
            String name,
            @RequestParam(required = false) String text) throws InterruptedException {
        return ResponseEntity.ok().body(name+text);
    }
}
```

## Swagger 

```
# application.yml
springdoc.swagger-ui.path: /swagger-ui

        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.1.0</version>
        </dependency>
``

