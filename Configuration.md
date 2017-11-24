The Configuration can be provided using `config` property

### Usage
```
<app-ngx-editor [config]="editorConfig" [(ngModel)]="htmlContent"></app-ngx-editor>
```

The config property is a JSON object

```js
{
    "editable": true,
    "spellcheck": false,
    "height": "5rem",
    "minHeight": "2rem",
    "placeholder": "Enter text here...",
    "translate": "no",
    "toolbar": [] // see toolbar options
}
```

See [[Options In Short]] for more information

#### Toolbar Options

Visit [[toolbar]] page for options and customization.