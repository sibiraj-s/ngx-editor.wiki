### Usage

```html
<app-ngx-editor [placeholder]="'Enter text here...'" [spellcheck]="true" [(html)]="htmlContent"></app-ngx-editor>
```

***

### Properties
The options provided directly will be considered as the primary option. In order to enable two-way data binding with these properties use `Banana Brackets [()]`

Example: `[(spellcheck)]="spellCheckValue"`

#### Placeholder

The placeholder attribute specifies a short hint that describes the expected value of an editor field (e.g. a sample value or a short description of the expected format).

In short, a hint is displayed in the editor field before the user enters a value.

```
placeholder: string
```
Default: `Enter text here...`

#### Spellcheck

The spellcheck attribute specifies whether the editor is to have its spelling and grammar checked or not.

```
spellcheck: boolean
```
Default: `true`

#### Editable

The Editable attribute specifies whether the editor to be editable or not.

```
editable: boolean
```
Default: `true`

#### Translate

The translate attribute specifies whether the content of an editor should be translated or not. This is an experimental technology and not supported by any browsers yet. Check [here][translate] for regular updates.

```
translate: string
```
Default: `yes` <br>
Accepted values: `yes|no`

***

### HTML binding

`[(html)]="htmlContent"` provides two-way binding with the editor, where `htmlContent` is the scope variable that will hold editor's HTML content.


[translate]:https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/translate