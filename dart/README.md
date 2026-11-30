# Superhero Name Generator API - Dart/Flutter Client

Generate unique superhero names using dynamic templates and word combinations.

[![pub package](https://img.shields.io/pub/v/apiverve_superheroname.svg)](https://pub.dev/packages/apiverve_superheroname)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This is the Dart/Flutter client for the [Superhero Name Generator API](https://apiverve.com/marketplace/superheroname?utm_source=dart&utm_medium=referral&utm_content=readme).

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  apiverve_superheroname: ^1.2.7
```

Then run:

```bash
dart pub get
# or for Flutter
flutter pub get
```

## Usage

```dart
import 'package:apiverve_superheroname/apiverve_superheroname.dart';

void main() async {
  final client = SuperheronameClient('YOUR_API_KEY');

  try {
    final response = await client.execute({
      'style': 'dark'
    });

    print('Status: ${response.status}');
    print('Data: ${response.data}');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "name": "Lord Stalker",
    "style": "dark"
  }
}
```

## API Reference

- **API Home:** [Superhero Name Generator API](https://apiverve.com/marketplace/superheroname?utm_source=dart&utm_medium=referral&utm_content=readme)
- **Documentation:** [docs.apiverve.com/ref/superheroname](https://docs.apiverve.com/ref/superheroname?utm_source=dart&utm_medium=referral&utm_content=readme)

## Authentication

All requests require an API key. Get yours at [apiverve.com](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme).

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with Dart for [APIVerve](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme)
