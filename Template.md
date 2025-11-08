Dartshine provides you with a powerful template engine, featuring command tags and variable tags.

## Example

### Command balise
The command tag starts with `<#` and ends with `#>`.

#### Condition
REMARK: The elif tag has not been implemented yet.
You can use a condition to compare one value with another. To do this, you should compare two values using an operator in between. You can also add an else tag. After finishing the condition, you should close it with the endif tag.

```
<# if username == "ZbrDeev" #>
 <p>You are an admin</p>
<# else #>
 <p>Hello, <$ username $>
<# endif #>
```

#### For in
You can use a for-in loop with a list. The for-in loop should be ended with an endfor tag.

```
<# for user in users #>
 <p>User: <$ user.name $></p>
<# endfor #>
```

### Value
There is 5 value types in Dartshine template: integer value, string value, variable, member expression and array expression.
Integer and string value is used only in command tags.
If you want to use variable, member or array expression.

#### Integer value
The integer value is used only in command tags.

```
<# if user.age > 18 #>
 <p>You are major</p>
<# endif #>
```

#### String value
The string value is used only in command tags.

```
<# if user.name == "ZbrDeev" #>
 <p>You are back</p>
<# endif #>
```

#### Variable
To 