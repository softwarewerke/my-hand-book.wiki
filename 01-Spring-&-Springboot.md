## Active Profiles

    --spring.profiles.active=dev

## Restcontroller mapping

<code>
@RestController
public class DelayController {

    @GetMapping("/delay")
    public ResponseEntity<?> delay(@RequestParam(required = false) Integer delayMs) throws InterruptedException {
        Thread.sleep(delayMs == null ? 0 : delayMs);
        return ResponseEntity.ok().build();
    }
}
</code>