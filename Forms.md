Dartshine provides you with multiple types of forms: TextField, MailField, PasswordField, IntegerField, FloatField, NumberField, ChoiceField, MultipleChoicesField, BooleanField, and FileField. In each field, you can specify a validator with required, min/max length, regex, and one or multiple custom functions that you define.

## Example
To use it, you should create a class that extends from DartshineForms like this:

```dart
class Testation extends DartshineForms {
  @override
  Map<String, Field> get fields => {
        'name': TextField(
            validator: Validator(
                isRequired: true,
                minLength: 3,
                maxLength: 100,
                customFunction: [checkSpace])),
        'mail': MailField(),
        'password': PasswordField(),
        'age': IntegerField(),
        'situation': ChoiceField(choices: {
          'work': 'Currently Working',
          'retirement': 'In Retirement'
        }),
        'sick': BooleanField(checked: false),
        'cv': FileField(uploadTo: 'profil/cv')
      };
}
```