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
There is 5 value types in Dartshine template: integer value, string value, variable value, member expression and array expression.

#### 