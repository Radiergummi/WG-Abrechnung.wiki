# Index
1.  [Working with translations](#working-with-translations)
2.  [Usage in templates (serverside)](#usage-in-templates-serverside)
3.  [Simple usage](#simple-usage)
4.  [String placeholder replacement](#string-placeholder-replacement)
5.  [String placeholder replacement using template variables](#string-placeholder-replacement-using-template-variables)
6.  [Nested translations](#nested-translations)
7.  [Usage in scripts (clientside)](#usage-in-scripts-clientside)
8.  [Simple usage](#simple-usage-1)
9.  [Translating to a specific language](#translating-to-a-specific-language)

# Working with translations
Flatm8 includes a translation system to support multiple languages. This consists of a default installation language (via `config.json`) and user-specific language (via the database document).

# Usage in templates (serverside)

## Simple usage
To import a translated string, use the following sytax:

    lorem ipsum [[foo:bar_baz]] amet.

The according translation section would look like this:

````json
"foo": {
  "bar_baz": "dolor sit"
}
````

This will result in the following text:

    lorem ipsum dolor sit amet.

## String placeholder replacement
To use variables in the strings, use the following syntax:

    you have [[foo:message_count, 123, invitations]].

The values after commas are available in the order of their appearance:

````json
"foo": {
  "message_count": "%1 new %2"
}
````

This will result in the following text:

    you have 123 new invitations.

## String placeholder replacement using template variables
Translation is performed after the template rendering. Therefore, you can use template variables in the translations.
To insert template variables into the translations, use the following syntax:

    [[foo:welcome, {firstTemplateVar}, {secondTemplateVar}]]

The according translation section would look like this:

````json
"foo": {
  "welcome": "Welcome, user %1 %2!"
}
````

This will result in the following text:

    Welcome, user foo bar!

## Nested translations
You can also nest translation strings like this:

    [[foo:bar, [[foo:baz]]]]

The according translation section would look like this:

````json
"foo": {
  "bar": "Testing %1 nesting",
  "baz": "placeholder"
}
````

This will result in the following text:

    Testing placeholder nesting

# Usage in scripts (clientside)
Flatm8's global `app` object exposes the translator object which has one method of interest: `app.translator.translate()`.  
It will fetch the translation files once from the server automatically when they are requested for the first time.
This asynchronous method requires three parameters:  

| Parameter | Type       | Description                                                     | Default    |
|-----------|------------|-----------------------------------------------------------------|------------|
| text      | `string`   | the text to translate                                           | `''`       |
| language  | `string`   | the language to translate into                                  | (required) |
| callback  | `function` | a callback receiving the translated text as its first parameter | (required) |

To avoid having to specify the current language each time, the helper method `app.translate()` is in place. It omits the `language` parameter and uses the `lang` attribute on the `<html>` DOM element.

## Simple usage
To import a translated string, use the following sytax:

````javascript
app.translate('lorem ipsum [[foo:bar_baz]] amet.', function(translated) {
  console.log(translated); // -> lorem ipsum dolor sit amet.
});
````

## Translating to a specific language
To translate to a specific language, use the following syntax:

````javascript
var language = 'de_DE';
app.translator.translate('[[foo:knock_knock]]', language, function(translated) {
  console.log(translated); // -> zis is ze germanz!
});
````