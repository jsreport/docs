
`xlsx` recipe generates excel xlsx reports based on the uploaded xlsx template with [handlebars](/learn/handlebars) tags filled inside using Excel application.

1.  Open Excel and create xlsx file using handlebars templating engine.
2.  Upload created xlsx file as an asset to the jsreport studio
3.  Create template, select xlsx recipe and link the previously uploaded asset
4.  Attach sample input data or scripts if needed
5.  Run the template, you get back dynamically assembled xlsx report

![xlsx](/learn/static-resources/xlsx.png)

## Considerations

If you use these special characters (`"`, `'`, `<`, `>`, `&`) directly in your document and you plan to use them as part of some parameter
for a handlebars helper, please be aware that what you may receive in the handlebars helper as parameter may be the xml/html encoded version of the character.

example:

somewhere in your .xlsx file
```handlebars
{{isEqual data "Day & Night"}}
```

data
```json
{
    "data": "Day & Night"
}
```

helpers

```js
function isEqual (a, b) {
    // what you may receive in "b" parameter may be an xml/html escaped
    // version of the string "Day & Night" which is "Day &amp; Night".
    // so the logic bellow will return false if you don't unescape the
    // value. please always ensure to unescape a literal value you pass
    // from the document
    return a === b
}
```

## Basics

There are two steps that are executed for generating xlsx. The first phase is used for generating basic xlsx reports. We call it generation. The second phase, we call transformation, can be used to modify the `xlsx` file source described in [Office Open XML SpreadsheetML](http://msdn.microsoft.com/en-us/library/dd922181%28v=office.12%29.aspx) at the lower level. The transformation requires deeper understanding of the `xlsx` format but is irreplaceable when you need to do advanced things.

## Generation

> The `xlsx` recipe originally implemented just the second phase while this generation phase is very new.  The second phase is very stable with the same API running for years. The generation phase API can be unstable and maybe changed in the future.

The principle is simple and works the same in other office based recipes like [docx](/learn/docx) and [pptx](/learn/pptx). You simply type using Excel application to the cells [handlebars](/learn/handlebars) tags like

|   |    |
| - | - |
| `{{someVariableToReplace}}`  | |

The recipe transforms these tags using the handlebars engine and produces output xlsx with filled data. Using this approach, you can create dynamic tables with auto determined cell data types and formulas. Using the supported built-in helpers, you can even create charts.

### Loops

`{{#each}}` inside a single cell works as in any handlebars template, it changes only the text of the cell.

|   |    |
| - | - |
| `{{#each colors}}{{name}} {{/each}}`  | |

A loop can also span cells. For each item, the loop renders a copy of its cells, and the content after them moves down or right, the same as when you insert cells in Excel. Four forms of loops are supported.

#### Row loop

The loop starts and ends in the same row.

|   |  |  |
| - | - | - |
| Name | Lastname | Age |
| `{{#each items}}{{name}}` | `{{lastname}}` | `{{age}}{{/each}}` |

Each item renders a row, and the rows below move down.

#### Block loop

The loop starts and ends in different rows.

|   |  |  |
| - | - | - |
| `{{#each items}}` | | |
| | Name | Lastname |
| | `{{name}}` | `{{lastname}}` |
| `{{/each}}` | | |

Each item renders all the rows from the start to the end of the loop, and the rows below move down.

#### Vertical loop

The loop uses `vertical=true`, and starts and ends in the same column.

|   |  |
| - | - |
| Name | `{{#each items vertical=true}}{{name}}` |
| Lastname | `{{lastname}}` |
| Age | `{{age}}{{/each}}` |

Each item renders a column, and the cells to the right of the loop in the same rows move right.

#### Dynamic cells

The loop uses `cells=`, and the whole loop is in a single cell. The data is an array of rows, and each row is an array of cell values, so the data decides the number of rows and columns produced.

|   |    |
| - | - |
| `{{#each cells=items}}{{this}}{{/each}}`  | |

with data

```json
{
  "items": [
    ["Name", "Lastname", "Score"],
    ["Boris", "Matos", 50],
    ["Alexander", "Smith", 32],
    ["John", "Doe", 25]
  ]
}
```

will generate the following cells

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Lastname</th>
            <th>Score</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Boris</td>
            <td>Matos</td>
            <td>50</td>
        </tr>
        <tr>
            <td>Alexander</td>
            <td>Smith</td>
            <td>32</td>
        </tr>
        <tr>
            <td>John</td>
            <td>Doe</td>
            <td>25</td>
        </tr>
    </tbody>
</table>

You can also use the following Handlebars data variables inside the loop for dynamic cells:

- `@first` - a `boolean` that will be `true` for the first row being generated
- `@last` - a `boolean` that will be `true` for the last row being generated
- `@rowIndex` - a `number` that will contain the current row index being generated, starting from 0
- `@firstColumn` - a `boolean` that will be `true` for the first column in the row being generated
- `@lastColumn` - a `boolean` that will be `true` for the last column in the row being generated
- `@columnIndex` - a `number` that will contain the current column index in the row being generated, starting from 0

A cell value can also be an object with a `value` property, for example `{ "value": 50 }`.

#### Empty data

When the array has no items, the loop renders its cells once, empty, and nothing moves.

#### Data variables and block params

Inside row, block and vertical loops you can use the usual handlebars data variables (`@index`, `@first`, `@last`), `../` to reach the data outside the loop, and block params, for example `{{#each items as |item|}}{{item.name}}` in the first cell of the loop and `{{item.age}}{{/each}}` in the last one.

#### Cells outside the loop

Cells in the rows of a loop, but outside it, are rendered only once, with the data from outside the loop:

- row loop and dynamic cells: the cells left and right of the loop stay in the first row
- block loop: the cells left of `{{#each}}` in the start row stay with the first item, the cells right of `{{/each}}` in the end row stay with the last item

|   |  |  |  |
| - | - | - | - |
| Total: `{{items.length}}` | `{{#each items}}{{name}}` | `{{price}}{{/each}}` | `{{currency}} |

#### Nesting and conditions

You can nest loops. Block loops can hold row, block, vertical and dynamic loops, and row loops can hold row loops.

|   |  |  |
| - | - | - |
| `{{#each categories}}{{name}}` | | |
| `{{#each posts}}{{name}}` | `{{words}}` | `{{author}}{{/each}}` |
| `{{/each}}` | | |

Row loops nested in the same row render one row for each item of the inner loop, and the cells of the outer loop repeat in each of these rows.

|   |  |  |  |  |
| - | - | - | - | - |
| `{{#each categories}}{{name}}` | `{{#each posts}}{{name}}` | `{{author}}` | `{{/each}}` | `{{/each}}` |

Loops can also hold [conditions](#conditions), and conditions can hold loops.

#### Formulas and merged cells

A formula inside the loop is copied for each item, and its references move with it: `=F3*G3` becomes `=F4*G4` in the next row. Lock a reference with `$` to keep it fixed, `=F3*G$3` becomes `=F4*G$3`.

Formulas outside the loop are updated too. A range that covers the loop cells grows to cover all the rendered cells, `=SUM(E3:E3)` becomes `=SUM(E3:E5)` for three items. A reference to a single loop cell points to the cell of the last item.

Merged cells inside the loop are copied for each item, and merged cells after the loop move with the rest of the content.

#### Limitations

- `{{else}}` is not supported in loops that span cells
- loops that are not one inside the other can not share a row
- a vertical loop must start and end in the same column, and it can not hold other loops (only vertical conditions)
- dynamic cells can not be in a row that holds a row loop

The recipe throws an error that explains the problem when the template breaks one of these rules.

> Hint: Speed up your template development with the [same trick you can use for docx](/learn/docx#development)

### Conditions

`{{#if}}` and `{{#unless}}` inside a single cell work as in any handlebars template, they change only the text of the cell.

|   |    |
| - | - |
| `Boris{{#if showLastname}} {{lastname}}{{/if}}`  | |

A condition can also span cells. When the condition is false, its cells are removed and the content after them moves up or left, the same as when you delete cells in Excel. Three forms of conditions are supported.

#### Row condition

The condition starts and ends in the same row.

|   |  |  |
| - | - | - |
| `{{#if show}}{{name}}` | `{{lastname}}` | `{{age}}{{/if}}` |

When false, the cells to the right of the condition move left. If no other cells remain in the row, the row is removed and the rows below move up.

#### Block condition

The condition starts and ends in different rows.

|   |  |  |
| - | - | - |
| `{{#if show}}` | | |
| | Name | Lastname |
| | `{{name}}` | `{{lastname}}` |
| `{{/if}}` | | |

When false, the rows from the start to the end of the condition are removed and the rows below move up. Cells left of `{{#if}}` in the start row and cells right of `{{/if}}` in the end row are not part of the condition, so they stay.

#### Vertical condition

The condition uses `vertical=true`, and starts and ends in the same column.

|   |  |
| - | - |
| Name | `{{#if show vertical=true}}{{name}}` |
| Lastname | `{{lastname}}` |
| Age | `{{age}}{{/if}}` |

When false, the cells to the right of the condition in the same rows move left. Use it, for example, to hide a column of a table.

#### Options

- `includeZero=true` - treat `0` as true, the same as in [handlebars](https://handlebarsjs.com/guide/builtin-helpers.html#if)
- `keepCells=true` - when the condition is false, keep its cells empty instead of removing them, so nothing moves. The value can come from data (`keepCells=keepEmptyCells`), and it must be a boolean

|   |  |  |
| - | - | - |
| Name | `{{#if showPrice vertical=true keepCells=true}}Price` | Qty |
| `{{name}}` | `{{price}}{{/if}}` | `{{qty}}` |

#### Nesting and loops

You can nest conditions, put conditions inside loops and loops inside conditions.

|   |  |
| - | - |
| `{{#if showItems}}Items` | |
| `{{#each items}}{{name}}` | `{{price}}{{/each}}` |
| `Count: {{items.length}}{{/if}}` | |

A condition that covers all the cells of a row loop renders only the rows of the items that meet it.

|   |  |
| - | - |
| Name | Price |
| `{{#each items}}{{#if (eq type 'food')}}{{name}}` | `{{price}}{{/if}}{{/each}}` |
| Total | |

#### Formulas

Formulas that point to cells moved by a condition are updated. When a formula points to a cell the condition removed, its reference becomes `#REF!`, and a range shrinks to the cells that remain, the same as in Excel.

#### Limitations

- `{{else}}` and `{{else if}}` are not supported in conditions that span cells, we plan to introduce in the future a more easy way to define conditionals blocks of content. until then, use `{{#unless}}` or a second condition instead
- `{{#if}}` must be at the start of its cell and `{{/if}}` at the end of its cell
- inside a vertical loop, use only vertical conditions (`vertical=true`)
- merged cells can not cross the start or end of a condition
- a condition can not start or end in a row that holds a loop the condition doesn't contain

The recipe throws an error that explains the problem when the template breaks one of these rules.

### Examples generation

- [Invoice](https://playground.jsreport.net/w/admin/Lh8Kjc~f)
- [Chart](https://playground.jsreport.net/w/admin/uNizDuc4)

### Built-in generation helpers

#### xlsxCType

By default, when a cell only contains a handlebars tag/expression, the return value of the Handlebars tag/expression will be used to determine the cell type. If the value is a number, the cell type will be set to a number, if it is a boolean, the cell type will be set to boolean, and so on. However, there may be cases when controlling the exact cell type is needed, for this cases you can use the `xlsxCType` helper.

The `xlsxCType` expects the `t` parameter to be set, it accepts one of the following values:

- `s` - the cell type will be set to string
- `b` - the cell type will be set to boolean
- `n` - the cell type will be set to number

Usage: You just need to call this helper anywhere in the cell, whatever value the cell ends containing in the output will be treated as the type specified by the `t` parameter.

```html
{{xlsxCType t="n"}}{{value}}
```

#### xlsxChart

Create a chart inside the desktop Excl application and use `xlsxChart` helper call inside the chart title.

The helper call in a title can look like this:

```html
A title{{xlsxChart data=fruits}}
```

With the following data on the input:
```js
{
    "fruits": {
        "labels": ["Q1", "Q2", "Q3", "Q4"],
        "datasets": [{
            "label": "Apples",
            "data": [100,50,10,70]
        }, {
            "label": "Oranges",
            "data": [20,30,20,40]
        }]
    }
}
```

The `data.labels` describes labels on the X axis. The `data.datasets` includes values for the Y axis.

Each dataset need to contain a label, and the data associated with it, additionally (only for `scatterChart` type) it can also define some labels for each specific unit of data (dataLabels)

```js
{
    "fruits": {
        "labels": ["Q1", "Q2", "Q3", "Q4"],
        "datasets": [{
            "label": "Apples",
            "data": [100,50,10,70],
            "dataLabels": [
                "Full",
                "Medium",
                "Low",
                {
                    "value": "Medium",
                    // possible values are: "left", "right", "center", "top", "bottom"
                    "position": "left"
                }
            ]
        }, {
            "label": "Oranges",
            "data": [20,30,20,40]
        }]
    }
}
```

You can also pass some options to the chart that control the way the chart display, limit the information.

```
{{xlsxChart data=fruits options=options}}
```

the supported options are:

- scales (`object`) -> Options to control the display of the chart axis
    - scales.xAxes (`array`) -> Options to control the display of the x axes
    - scales.yAxes (`array`) -> Options to control the display of the y axes
    Axis options
        - display (`boolean`) -> wheter to show or hide the axis
        - ticks.stepSize (`number`) -> the step size to use to separate the axis's ticks
        - ticks.min (`number`) -> the min value to show in the axis's ticks
        - ticks.max (`number`) -> the max value to show in the axis's ticks

```js
// example options
{
    "scales": {
        "xAxes": [{
              "display": true,
              "ticks": {
                  "stepSize": 2,
                  "min": 1,
                  "max": 15
              }
        }]
    }
}
```

#### xlsxColAutofit

When you double click a column's right border in desktop excel, it automatically fits the width of the cells to the widest content. The same thing can be achieven using the `xlsxColAutofit` helper. The helper call `{{xlsxColAutofit}}` needs to be placed to the first cell's note of the column you want to autofit. The note is Excel feature you can find in the section "Revision" and "Notes" or "Comments". In case you want to autofit all columns, you can place to the first cell call `{{xlsxColAutofit all=true}}`.

### Custom helpers
You can implement also your own custom helpers and use them in the word templates. The helpers section can be toggled in the studio using the "show helpers" button.

### Child templates
The recipe doesn't support using [child templates](/learn/child-templates) or [assets](/learn/assets) to insert another xlsx file into one template. Both can be used just to insert text.


![office helpers](/learn/static-resources/office-helpers.png)

## Transformation

Excel files are defined by several xml files zipped into one with xlsx extension. This recipe employs templating engine to directly modify these source files and produces excel files.

The excel source xml follows up quite verbose and complicated [Office Open XML SpreadsheetML File Format](http://msdn.microsoft.com/en-us/library/dd922181%28v=office.12%29.aspx) specification and it would be difficult to create one from the scratch. That's why the recipe rather replaces or adds just particular pieces to particular places.

The modification of source XML is used by several predefined helpers the recipe provides. There is for example helper `xlsxAdd` which adds piece of xml into particular file and its particular path. The following code is the most simple example using handlebars for creating excel with one row and cell.

```html
{{#xlsxAdd "xl/worksheets/sheet1.xml" "worksheet.sheetData[0].row"}}
    <row>
        <c t="inlineStr"><is><t>Hello world</t></is></c>
    </row>
{{/xlsxAdd}}

{{{xlsxPrint}}}
```

The parameter `xl/worksheets/sheet1.xml` is the physical path to the file representing the sheet. You can always verify the path by unzipping the xlsx file and observing its content.  The parameter `worksheet.sheetData[0].row` is then javascript based path into the particular xml. We use here javascript instead of XPath because we anyway keep in memory javascript representation of xml because it is more practical. Check [this helper](https://playground.jsreport.net/studio/workspace/ryaUvq21e/3) if you are not sure how is the xml path constructed. Finally the value inside the `xlsxAdd` helper is xml which is added.

At the end of the template, there always must be called helper `xlsxPrint` which prints the internal json representation into xml which is by recipe zipped into xlsx.

Using other provided helper you should be able to manipulate the source xml into every desired shape.

Unfortunately [Office Open XML SpreadsheetML File Format](http://msdn.microsoft.com/en-us/library/dd922181%28v=office.12%29.aspx) is not very well documented and quite hard to handle, but you can look [here](http://officeopenxml.com/SScontentOverview.php) for a general overview of what tags and attributes are supported. When you are lost, it is always good idea to create a test xlsx file in excel, unzip it and analyze its content. Another approach we recommend is to create the whole excel the first, upload it into jsreport and then only replace its data, which is simple.

### Examples transformation

- [Add row](https://playground.jsreport.net/studio/workspace/r1vaurbw/3)
- [Using xlsxMerge to rename sheet](https://playground.jsreport.net/studio/workspace/BJa5OBWD/2)
- [Log and debug](https://playground.jsreport.net/studio/workspace/ryaUvq21e/3)
- [Conditional formatting](https://playground.jsreport.net/studio/workspace/H1BHqBZw/9)
- [Merged cells](https://playground.jsreport.net/studio/workspace/rkX89bHD/2)
- [Add sheet](https://playground.jsreport.net/studio/workspace/SyL6aErP/2)
- [Add multiple sheets](https://playground.jsreport.net/w/jan_blaha/wFq~T2U1)
- [Clone sheet](https://playground.jsreport.net/studio/workspace/rJWIm-2Rg/3)
- [Pivot table tutorial](https://jsreport.net/learn/dynamic-excel-pivot-table)
- [Chart](https://playground.jsreport.net/studio/workspace/rJftqRaQ/10)
- [Table](https://playground.jsreport.net/studio/workspace/Hy_V2BSh/4)
- [Update cell](https://playground.jsreport.net/studio/workspace/Hkr4xanxg/7)
- [Formulas](https://playground.jsreport.net/studio/workspace/rkWcRiHog/27)
- [Recalculate formulas](https://playground.jsreport.net/studio/workspace/BkcNMahxg/6)
- [Freeze rows](https://playground.jsreport.net/w/anon/nJiWyZq9)


### Built-in transformation helpers

#### xlsxPrint
The must be the call to `xlsxPrint` at the end of every template.

#### xlsxReplace
```html
{{#xlsxReplace filePath xmlPath}}...{{/xlsxReplace}}
```
Replace the whole xml in `filePath` and `xmlPath` with the xml produced by the block helper.

#### xlsxMerge
```html
{{#xlsxMerge filePath xmlPath}}...{{/xlsxMerge}}
```
Merges the xml in `filePath` at `xmlPath` with content generated by block helper.

> Hint -> you can calculate the xmlPath string dynamically using [handlebars subexpressions](https://handlebarsjs.com/guide/expressions.html#subexpressions).
```html
{{#each  items}}
{{#xlsxMerge  "xl/worksheets/sheet1.xml"  (replace  "worksheet.sheetData[0].row[@value].c[0]"  "@value"  @index)}}
<c  t="inlineStr"><is><t>{{this}}</t></is></c>
{{/xlsxMerge}}
{{/each}}
```

```js
function replace(str, pattern, value)  {
  return str.replace(pattern, value)
}
```

#### xlsxAdd
```html
{{#xlsxAdd filePath xmlPath}}...{{/xlsxAdd }}
```
Add xml provided by block helper into `filePath` and collection found at `xmlPath`.


#### xlsxRemove

```html
{{#xlsxRemove filePath  xmlPath index}}...{{/xlsxRemove }}
```
Remove element from collection in `filePath` at `xmlPath` at `index`.

#### xlsxAddImage

```html
{{#xlsxAddImage "test" "sheet1.xml" 0 0 1 1}}
{{asset "myImage.png" "base64"}}
{{/xlsxAddImage}}
```

Add an base64 encoded image provided by the block helper content into the sheet cell. Arguments are `imageNameOrOptions`, `sheet id`,  `column from`, `row from`, `column to`, `row to`.

Only the png images are supported.

When `imageNameOrOptions` argument is object, it can contain the following properties:
- `name` - name of the image
- `altText` - alternative text for the image (used for accessibility)

#### custom
You can always write your custom helpers. The best is to get started by checking the [source of the standard ones](https://github.com/jsreport/jsreport/tree/master/packages/jsreport-xlsx/blob/master/static/helpers.js)

### Troubleshooting

The common problem is that excel signals the file is corrupted and offers it will fix it. There are two options in this case.

You can let excel fix the file, save it and decompress it. Then compare the source xmls with the corrupted one and find out what to do to fix your code. This takes time but should lead to the identification of the problem.

The second approach is problem isolation. Try to remove code block by block and identify the minimal part causing the problem. Now you can either let excel fix it and use the first approach, but you most likely get to the problem source just by isolating it.

## Preview in studio
See general documentation for office preview in studio [here](/learn/office-preview).

## API

You can specifty template the standard way using name/shortid or you can also send it fully in the API call:
```js
{
  "template":  {
    "recipe":  "xlsx",
    "engine":  "handlebars",
    "content": "{{{xlsxPrint}}}",
    "xlsx":  {
      "templateAssetShortid":  "xxxx"
    }
  },
  "data":  {}
}
```
In case you don't have the xlsx template stored as an asset you can send it directly in the API call.

```js
{
  "template":  {
    "recipe":  "xlsx",
    "engine":  "handlebars",
    "content": "{{{xlsxPrint}}}",
    "xlsx":  {
      "templateAsset":  {
        "content": "base64 encoded word file",
        "encoding":"base64"
       }
    }
  },
  "data":  {}
}
```

## Configuration

```js
"extensions": {
  "xlsx": {
    // default is to escape & into &amp;amp;
    "escapeAmp": true,
    // recipe stops parsing xlsxAdd output into json after the following is reached
    "numberOfParsedAddIterations": 50,
    // huge reports are flushed into buffered files with the following size
    "addBufferSize": 50000000,
  }
}
```
