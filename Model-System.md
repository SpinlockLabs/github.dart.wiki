GitHub.dart has a model system for making useful objects from JSON data.

Models are just classes with a few annotations for documentation.

## Example

```dart
class SomeModel {
  final GitHub github;

  @ApiName("html_url")
  String url;

  SomeModel(this.github);

  static SomeModel fromJSON(GitHub github, input) {
    if (input == null) return null;
    return new SomeModel(github)
        ..url = input['html_url'];
  }
}
```