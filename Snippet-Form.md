## Introduce

Snippet Form is a feature that can convert the code snippets into forms

## How

Use a specific variable name prefix to define variables, Tinkerun will recognize these variables and convert them into forms,
By default, the variable name prefix is `field_`.

For example, if you write the following code：

```php
$field_word = 'Magic';
```

Then click the button `Snippet Form` in the upper right corner 🌟, Tinkerun will convert the code into a form.

<img width="600" src="https://user-images.githubusercontent.com/1612364/119246715-66ea3880-bbb6-11eb-98fd-72d710fa0f9b.gif" alt="for example"/>

Now you can modify the value of this variable in the form. 

Isn’t it simple?

Of course, you can also write more complicated, such as adding a label and description to the previous line of code:

```php
$field_word = [
    'value' => 'Magic',
    'label' => 'A magic word',
    'description' => 'this is a magic description',
]
```

<img width="600" src="https://user-images.githubusercontent.com/1612364/119246857-87ff5900-bbb7-11eb-9512-1037a496a272.png" alt="for example 1"/>

