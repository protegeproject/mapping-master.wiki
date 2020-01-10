## Introduction
MappingMaster has a template processor to combine a template string with values provided in a spreadsheet to produce OWL axioms. The template string is written in [OWL2 Manchester Syntax](https://www.w3.org/TR/owl2-manchester-syntax/) with the addition of having a _cell reference symbol_ to indicate the value's location in the spreadsheet. We often called our template string as the transformation rule.

An example of a MappingMaster transformation rule:
```
Class: @A1
   SubClassOf: GroceryItem, containsFoodStuff some @B1
   Annotations: schema:description @C1(xml:lang="en"),
                schema:image @D1(IRI)
```

Given the following spreadsheet:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/introduction-rule-example.png)

Will produce the following axioms:
```
Class: :LotusBiscoffCookiesItem
   SubClassOf: GroceryItem, containsFoodStuff some BiscoffCookie
   Annotations: schema:description "For decades, Lotus Biscoff Cookies [...] to be served on airplanes."@en,
                schema:image http://i.imgur.com/E2DQvDy.jpg
```
We are going to provide more information about the features of the language in the following sections.

## Cell Reference
Cell references are indicated by the `@` prefix. `@A1` is a cell reference, as is `@B*`, `@*2` and `@**`. The asterisk (*) symbol represents a wildcard to be replaced by a valid character given a cell range. Using these examples, let's talk about the different types of cell references.

### Absolute references
The most basic cell reference type is the absolute reference. A `@A1` reference points to a cell in the spreadsheet that is located at the intersection of column A and row 1. The MappingMaster processor will look at this coordinate and fetch the value before it finally replaces the symbol with the value in the rule string.

_Transformation rule_:
```
Class: @A1
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cellref-absolute-reference.png)

_Output_:
```
Class: Wheat
```

### Row-relative references
_Relative_ references need a _cell range_ to operate. A cell range is a collection of selected cells and is defined by the reference of the upper-left cell (minimum value) and the reference of the lower-right cell (maximum value). MappingMaster supports only symmetrical ranges (square-shaped) instead of irregular ranges.

An asterisk (*) is used to indicate relative references. A row-relative reference puts the asterisk sign in the row position.

_Transformation rule_:
```
Class: @A*
```

_Cell range_: A1 to A4

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cellref-row-relative-reference.png)

_Output_:
```
Class: Wheat
Class: Egg
Class: Flour
Class: Bean
```

### Column-relative references
Similarly, a column-relative reference puts the asterisk sign in the column position.

_Transformation rule_:
```
Class: @*1
```

_Cell range_: A1 to D1

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cellref-column-relative-reference.png)

_Output_:
```
Class: ChiaFlour
Class: OatFlour
Class: RiceFlour
Class: WheatFlour
```

### Table-relative references
A table-relative reference puts the asterisk in both row and column positions. MappingMaster will scan the cell range by taking a column, iterating over its cells, and repeat until reaching the last column.

_Transformation rule_:
```
Class: @**
```

_Cell range_: A1 to C3

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cellref-table-relative-reference.png)

_Output_:
```
Class: Wheat
Class: Bean
Class: Egg
Class: Oat
Class: Millet
Class: Rice
Class: Salt
Class: Sugar
Class: Honey
```
## Directives
TBA

## Syntax
The Transformation Rule language supports two constructs: 1) _class frame_ and 2) _individual frame_, representing the building blocks of [class axioms](https://www.w3.org/TR/owl-ref/#Class) and [individual axioms](https://www.w3.org/TR/owl-ref/#Individual) in OWL, respectively.

### Class frame

#### CLASS DECLARATION AXIOM

```
Class: [ IRI | Literal | CellReference ]
```

#### SUBCLASSOF AXIOM

_1. With an atomic class_

```
Class: [ IRI | Literal | CellReference ]
   SubClassOf: [ IRI | Literal | CellReference ]
```

_2. With a property-some-values expression_
```
Class: [ IRI | Literal | CellReference ]
   SubClassOf: [ IRI | Literal | CellReference ] some [ IRI | Literal | CellReference ]
```

_3. With a property-all-values expression_
```
Class: [ IRI | Literal | CellReference ]
   SubClassOf: [ IRI | Literal | CellReference ] only [ IRI | Literal | CellReference ]
```

_4. With a property-has-values expression_
```
Class: [ IRI | Literal | CellReference ]
   SubClassOf: [ IRI | Literal | CellReference ] value [ IRI | Literal | CellReference ]
```

_5. With a property-exact-cardinality expression_
```
Class: [ IRI | Literal | CellReference ]
   SubClassOf: [ IRI | Literal | CellReference ] exactly [ Integer | CellReference ] 
```

_6. With a property-min-cardinality expression_
```
Class: [ IRI | Literal | CellReference ]
   SubClassOf: [ IRI | Literal | CellReference ] min [ Integer | CellReference ]
```

_7. With a property-max-cardinality expression_
```
Class: [ IRI | Literal | CellReference ]
   SubClassOf: [ IRI | Literal | CellReference ] max [ Integer | CellReference ]
```