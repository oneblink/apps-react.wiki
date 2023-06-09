# Namespace: PDFTypes

## Table of contents

### Type Aliases

- [GeneratePDFOptions](../wiki/PDFTypes#generatepdfoptions)

## Type Aliases

### GeneratePDFOptions

Ƭ **GeneratePDFOptions**: `Object`

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `body` | { `html`: `string`  } | The HTML to render as a pdf |
| `body.html` | `string` | - |
| `footer?` | { `html`: `string`  } | The HTML to render at the bottom of every page |
| `footer.html` | `string` | - |
| `header?` | { `html`: `string`  } | The HTML to render at the top of every page |
| `header.html` | `string` | - |
| `page?` | { `margins?`: { `bottom?`: `string` ; `left?`: `string` ; `right?`: `string` ; `top?`: `string`  } ; `orientation?`: ``"Portrait"`` \| ``"Landscape"`` ; `size?`: ``"Letter"`` \| ``"Legal"`` \| ``"Tabloid"`` \| ``"Ledger"`` \| ``"A0"`` \| ``"A1"`` \| ``"A2"`` \| ``"A3"`` \| ``"A4"`` \| ``"A5"`` \| ``"A6"``  } | - |
| `page.margins?` | { `bottom?`: `string` ; `left?`: `string` ; `right?`: `string` ; `top?`: `string`  } | - |
| `page.margins.bottom?` | `string` | How much space between the right of each page and the content. Supported dimension units are: `'mm'`, `'cm'`, `'in'`, `'px'` |
| `page.margins.left?` | `string` | How much space between the left of each page and the content. Supported dimension units are: `'mm'`, `'cm'`, `'in'`, `'px'` |
| `page.margins.right?` | `string` | How much space between the right of each page and the content. Supported dimension units are: `'mm'`, `'cm'`, `'in'`, `'px'` |
| `page.margins.top?` | `string` | How much space between the top of each page and the content. Supported dimension units are: `'mm'`, `'cm'`, `'in'`, `'px'` |
| `page.orientation?` | ``"Portrait"`` \| ``"Landscape"`` | `'Portrait'` or `'Landscape`'. Default is `'Portrait'` |
| `page.size?` | ``"Letter"`` \| ``"Legal"`` \| ``"Tabloid"`` \| ``"Ledger"`` \| ``"A0"`` \| ``"A1"`` \| ``"A2"`` \| ``"A3"`` \| ``"A4"`` \| ``"A5"`` \| ``"A6"`` | `'Letter'`, `'Legal'`, `'Tabloid'`, `'Ledger'`, `'A0'`, `'A1'`, `'A2'`, `'A3'`, `'A4'`, `'A5'` or `'A6'`. Default is `'A4'` |

#### Defined in

node_modules/@oneblink/types/typescript/pdf.d.ts:1
