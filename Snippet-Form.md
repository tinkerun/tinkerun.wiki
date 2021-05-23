## Introduce

Snippet Form is a feature that can convert the code snippets into forms

## Why

For example, in the case where a customer needs to reset his password, after a period of time, another customer needs me to manually reset his password. 

Then I will open Tinkerun to modify some parameters in the code editor for resetting the password. 

So I was thinking if I could have a Form to reset the password, it would be great.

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

You can also write more complicated, such as adding a label and description to the previous line of code:

```php
$field_word = [
    'value' => 'Magic',
    'label' => 'A magic word',
    'description' => 'this is a magic description',
]
```

<img width="600" src="https://user-images.githubusercontent.com/1612364/119246857-87ff5900-bbb7-11eb-9512-1037a496a272.png" alt="for example 1"/>

Of course, it can be more complicated, let me show you.

### select

Use the following code you can create a `select` field, something like `<select>` tag

```php
$field_language = [
    'value' => 'php',
    'label' => 'Language',
    'description' => 'Select a language you like, follow your heart.',
    'type' => 'select',
    'options' => [
        [
            'label' => 'Go',
            'value' => 'go',
        ],
        [
            'label' => 'Rust',
            'value' => 'rust',
        ],
        [
            'label' => 'PHP',
            'value' => 'php',
        ],
        [
            'label' => 'Javacript',
            'value' => 'js',
        ],
    ]
];

$field_language['value']
```

<img width="600" src="https://user-images.githubusercontent.com/1612364/119247234-78354400-bbba-11eb-866e-b55e30a9637a.gif" alt="for example select"/>

### checkbox

Use the following code you can create a `checkbox` field, something like `<input type="checkbox">` tag

```
$field_is_admin = [
    'value' => false,
    'label' => 'Is Admin',
    'description' => 'is that user an admin',
    'type' => 'checkbox',
];

$field_is_admin['value']
```

<img width="600" src="https://user-images.githubusercontent.com/1612364/119247358-55eff600-bbbb-11eb-8f13-440f7c800718.png" alt="checkbox"/>

### switch

Use the following code you can create a `switch` field

```
$field_is_admin = [
    'value' => false,
    'label' => 'Is Admin',
    'description' => 'is that user an admin',
    'type' => 'switch',
];

$field_is_admin['value']
```

<img width="600" src="https://user-images.githubusercontent.com/1612364/119247398-9b142800-bbbb-11eb-9c56-8fbcce965d8b.png" alt="switch"/>

### textarea

Use the following code you can create a `textarea` field, something like `<textarea>` tag

```
$field_introduce = [
    'value' => 'a long text',
    'label' => 'Introduce',
    'description' => 'a description for introduce',
    'type' => 'textarea',
];

$field_introduce['value']
```

<img width="600" src="https://user-images.githubusercontent.com/1612364/119247528-d4996300-bbbc-11eb-959c-4b98c2856fe9.png" alt="textarea"/>

### others

`text` field is created by default, something like `<input>` tag, it means the following three usage methods are the same
```php
$field_word = 'Magic';


$field_word = [
    'value' => 'Magic',
];


$field_word = [
    'value' => 'Magic',
    'type' => 'text',
];
```
and if you set the `type` as `number`, Tinkerun will create a field like `<input type="number">` tag,
`email` for `<input type="email">` tag

## API

Properties supported by the `Snippet Form`

| Property | Description | Type | Default | Required|
|----------|-------------|------|---------|---------|
| value | The value you want to modify through the form| string \| int \| float \| bool || required|
| label | field label | string |||
| description | field description| string|||
| type |field type|`text` \| `select` \| `checkbox` \| `switch` \| `textarea` \| `number` \| `email`|text||
| options |if the type is `select`, for more detail see section [select](#select)|array||required if `type` is `select`|

## Custom Prefix

The default prefix for Snippet Form is `field_`, you can custom it by open the `Preferences` window

<img width="400" src="https://user-images.githubusercontent.com/1612364/119248059-1fb57500-bbc1-11eb-8aa3-8b52370ff45f.png" alt="Custom Prefix"/>

Enjoy!

 