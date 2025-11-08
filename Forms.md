Dartshine provides you with multiple types of forms: TextField, MailField, PasswordField, IntegerField, FloatField, NumberField, ChoiceField, MultipleChoicesField, BooleanField, and FileField. In each field, you can specify a validator with required, min/max length, regex, and one or multiple custom functions that you define.

## Example
To use it, you should create a class that extends from DartshineForms like this:

```dart
String? checkSpace(String name) {
  if (name.split(" ").length < 2) {
    return "Please enter your first and last name.";
  }

  return null;
}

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

### Pass the form to the template
You can pass the form to your template.

```dart
MyForm form = MyForm();
Template(path: "path/to/html").render(variableList: {"my_form": form});
```

### Creating form and validate
You can use your form as a variable, validate it, and access the value directly.

```dart
MyForm form = MyForm();

if (form.isValid()){
  print("the form is valid");
} else {
  print("the form is not valid");
}
```

### Custom check function
You can define your own check function with your custom error handling. If the result is good, you should return a null value; if the result is wrong, you should return your own error message like this:

```dart
String? checkSpace(String name) {
  if (name.split(" ").length < 2) {
    return "Please enter your first and last name."; // here, if it's false, we return the error message
  }

  return null; // Everything is fine here. We return null.
}
```