Because the ÉTS is a university in Canada we support both English and French languages.

For the internationalizing into the application, we decided to use the recommended way by the Flutter team, you can see more using this [link](https://flutter.dev/docs/development/accessibility-and-localization/internationalization).

The `arb` files contain all the text used by the application and can be found under the `lib/l10n` folder. These files are simple `json` files. 

## Add a text

To add a simple text, follow this format: 
```json
{
 "message_title": "YOUR MESSAGE"
}
```

:warning: Please don't forget to add the french version of your text. :warning:

If your text can be personalized for example "Welcome NAME_OF_THE_USER", use this format:
```json
{
 "message_title": "YOUR MESSAGE {parameter}",
 "@message_title": {
  "placeholders": {
    "parameter": {}
  }
 }
}
```
:warning: Please don't forget to add the french version of your text. :warning:

## Generate classes used for the internalization
If you are using VSCode, Intellij or Android Studio you can use the [Flutter_intl](https://plugins.jetbrains.com/plugin/13666-flutter-intl) plugin! Just modify the `arb` and that's all! 😄 

If you are more the old school type you can run the following command line:
```bash
flutter pub run intl_utils:generate
```

## Use one of the translated text
To use the text you just add or one of the other text already translated, you need to use the `AppIntl` class. You can find an example to get the value of `title_dashboard`:

```dart
import 'package:notredame/generated/l10n.dart'

class ExampleLocalizedWidget extends StatelessWidget {
    @override
    Widget build(BuildContext context) => Text(AppIntl.of(context).title_dashboard);
}
```

## Thanks to
We thanks a lot [Localizeky](https://localizely.com/) for developing and maintaining this plugin and package!