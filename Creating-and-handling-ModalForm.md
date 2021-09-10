ModalForm intended for getting the modal response. Response can be **positive** or **negative**.

Modal form has 4 elements:
- Title
- Text
- Positive button
- Negative button

### Example

```java
new ModalForm("Test modal form", "This is a text.")
    .setPositiveButton("Positive button")
    .setNegativeButton("Negative button")
    .setHandler((p, result) -> {
        // Player p
        // boolean result
        p.sendMessage("Taken " + (result? "positive" : "negative") + " response.");
    }).send(player);
```
<!-- TODO: add image with this example -->

**Note:** _If you didn't set buttons text then they will be empty._

<!-- TODO: add image for note -->
