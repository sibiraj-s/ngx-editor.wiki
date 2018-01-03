## Usage

```html
<app-ngx-editor [placeholder]="'Enter text here...'" [spellcheck]="true" [(ngModel)]="htmlContent"></app-ngx-editor>
```

***

## Properties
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

#### Show/Hide Toolbar
Show or hide toolbar

```
showToolbar: boolean
```
Default: `true`

#### Height

The height property sets the height of the editor.

```
height: string
```
Default: `auto`<br>
Accepted values: check [here][height]

#### MinHeight

The min-height property sets the minimum height of the editor.

```
minHeight: string
```
Default: `0r`<br>
Accepted values: check [here][mh]

#### Width

The width property sets the width of the editor.

```
width: string
```
Default: `auto`<br>
Accepted values: check [here][width]

#### MinWidth

The min-width property sets the minimum width of the editor.

```
minWidth: string
```
Default: `0`<br>
Accepted values: check [here][mw]

***

## HTML binding

`[(ngModel)]="htmlContent"` provides two-way binding with the editor, where `htmlContent` is the scope variable that will hold editor's HTML content.


[translate]:https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/translate
[height]:https://www.w3schools.com/cssref/pr_dim_height.asp
[width]:https://www.w3schools.com/cssref/pr_dim_width.asp
[mw]:https://www.w3schools.com/cssref/pr_dim_min-width.asp
[mh]:https://www.w3schools.com/cssref/pr_dim_min-height.asp