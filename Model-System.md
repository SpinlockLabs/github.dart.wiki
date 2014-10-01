GitHub.dart has a model system for making useful objects from JSON data.

Models are just classes with a few annotations for documentation.

## Example

```dart
class SomeModel {

  @ApiName("html_url")
  String htmlUrl;

  static SomeModel fromJSON(input) {
    if (input == null) return null;

    return new SomeModel()
        ..htmlUrl = input['html_url'];
  }
}
```