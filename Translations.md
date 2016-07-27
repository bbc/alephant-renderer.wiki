Currently there is a simple implementation of the [i18n](https://github.com/svenfuchs/i18n) library that allows templates to be translated.

## Translation files

Set up the following directory structure inside of the folder that relates to the `base_path`:

```bash
components
├── locale
│   ├── en.yml
│   ├── cy.yml
```

By default, yaml files are used, which will be discussed here. Yaml configs must have the extension `.yml`.

### File structure

The yaml translations files have the following structure:

```yaml
en:
  template_name:
    key: 'foo'
    sub:
      key: 'bar'

  another_template:
    key: 'baz'
```

The top level nodes are the language code. The next level of nodes are the names of the template file names that the translations apply to. Only the key is needed to reference the string in the models without prefixing the name of the template.

## Using Translations

### Model

Strings are translated using this method:

```ruby
t 'my_key'
```

A model can set the default language by overriding the `locale` method:

```ruby
class TestModel < Alephant::Views::HTML
  def locale
      :en
  end
end
```
If multiple alternative translations are needed, extend the base model (e.g. `TestModelCy < TestModel`) and override `locale()`, for each language that's being translated. This means that the html snippets are rendered for each language needed.

### End-to-end example

Assume there's a renderer, `TestTemplate` (in `test_template.rb`), and that has a template called `test_template.mustache`. Add the following in the model `test_template.rb`:

>test_template.rb

```ruby
def my_translation
  t 'key'
end
```

>test_template.mustache

```mustache
{{ my_translation }}
```

>locale/en.yml

```yaml
en:
  test_template:
    key: 'A translation!'
```

## Other options

The `t()` method takes a second hash argument for accessing other I18n features. Below are a few of the more common uses of this argument.

### Default string when there's no translation

By default, if the translation key doesn't exist then the translation key is used as the translation. An explicit default can be specified to override this behaviour:

```ruby
def my_translation
  t 'missing_key', default: 'Some default'
end
```

### Plurality

Plurality can also be handled, including support for languages with multiple pluralities. The translation in the yaml file might look like this:

```yaml
en:
    test_template:
        pluralized_key:
            one: 'Singular string'
            other: 'Plural string'
```
and the code would look like:
```ruby
t 'pluralized_key', count: @num_of_things
```

### Use a different locale

A specific locale can be used for a single translation, overriding the class' default:
```ruby
t 'some_key', locale: :cy
```

### Using strings from other sections

Strings that are defined in other subsections of the translations can be accessed. E.g. if a model was currently _myRenderer_ and the translations yaml looked like this:
```yaml
en:
    myRenderer:
        'some_key': 'some string'
    general:
        'another_key': 'another string'
```
This can be done in the model:
```ruby
t 'another_key', scope: 'general'
```

### Variable substitution

Simple variable substitution is available, as often dynamic data can be in a different position in different strings. The yaml might look like:
```yaml
en:
    myRenderer:
        'some_key': 'some %{insert} string'
```
and the code looks like:
```ruby
t 'some_key', insert: 'text inserted into a'
```

## JSON translation files

It is also possible to have translations loaded from JSON-formatted files. The file structure and location are exactly the same, but the file extension must be `.json`.

To use JSON-loaded translations in View::HTML-derived models, you need to use a different translations system. This can be invoked by overriding the method that invokes that system:
```ruby
def translator
  Alephant::Renderer::I18n::Json.new(locale, template_name, translations_path)
end
```