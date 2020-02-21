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
Class: LotusBiscoffCookiesItem
   SubClassOf: GroceryItem, containsFoodStuff some BiscoffCookie
   Annotations: schema:description "For decades, Lotus Biscoff [...] to be served on airplanes."@en,
                schema:image http://i.imgur.com/E2DQvDy.jpg
```
We are going to provide more information about the features of the language in the following sections.

## Cell Reference
Cell references are indicated by the `@` prefix. `@A1` is a cell reference, as is `@B*`, `@*2` and `@**`. The asterisk (*) symbol represents a wildcard to be replaced by a valid character given a cell range. Using these examples, let's talk about the different types of cell references.

### ■ Absolute references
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

### ■ Row-relative references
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

### ■ Column-relative references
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

### ■ Table-relative references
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
Directives are the special parameters or keywords that contain an instruction to alter the default settings of MappingMaster's transformation operation. The parameters include prefix assignment, language selection, IRI encoding selection, and many more.

A directive always comes after the use of a cell reference, e.g., `@A2(mm:snakeCaseEncode)`.

### ■ Prefix assignment
| Symbol                 | Type          | Note                                                                    |
| ---------------------- | ------------- | ------------------------------------------------------------------------|
| `mm:Prefix="<value>"`  | Parameter     | The expected value is a valid prefix that is already known by Protege.  |

_Transformation rule_:
```
Class: @A1(mm:Prefix="ex")
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: ex:BiscoffCookie
```

### ■ Language assignment
| Symbol                 | Type          | Note                                                          |
| -----------------------| ------------- | --------------------------------------------------------------|
| `xml:lang="<value>"`   | Parameter     | The expected value is a valid languange code (see [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)).  |

_Transformation rule_:
```
Class: @A1
   Annotations: schema:description @C2(xml:lang="en")
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)


_Output_:
```
Class: BiscoffCookie
   Annotations: schema:description "For decades, Lotus Biscoff [...] to be served on airplanes."@en,
```

### ■ Entity casting
| Symbol                | Type      | Note                                          |
| --------------------- | --------- | --------------------------------------------- |
| `Class`               | Keyword   | Cast the cell as an OWL Class.                |
| `Individual`          | Keyword   | Cast the cell as an OWL Individual.           |
| `ObjectProperty`      | Keyword   | Cast the cell as an OWL Object Property.      |
| `DataProperty`        | Keyword   | Cast the cell as an OWL Data Property.        |
| `AnnotationProperty`  | Keyword   | Cast the cell as an OWL Annotation Property.  |
| `Literal`             | Keyword   | Cast the cell as an OWL Literal.              |
| `Datatype`            | Keyword   | Cast the cell as an OWL Datatype.             |

_Transformation rule_:
```
Individual: @A1
   Facts: @B7(ObjectProperty) @C7
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)


_Output_:
```
Class: BiscoffCookie
   Facts: isSoldBy CostcoPaloAlto
```

### ■ Value casting
| Symbol                | Type      | Note                                       |
| --------------------- | --------- | ------------------------------------------ |
| `IRI`                 | Keyword   | Cast the cell as an IRI.                   |
| `Literal`             | Keyword   | Cast the cell as a literal value.          |

_Transformation rule_:
```
Class: @A1
   Annotations: schema:image @C3(IRI)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)


_Output_:
```
Class: BiscoffCookie
   Annotations: schema:image <http://i.imgur.com/E2DQvDy.jpg>
```

### ■ Datatype casting
| Symbol                | Type      | Note                                       |
| --------------------- | --------- | ------------------------------------------ |
| `xml:string`          | Keyword   | Cast the cell as a string-typed value.     |
| `xsd:decimal`         | Keyword   | Cast the cell as a decimal-typed value.    |
| `xsd:byte`            | Keyword   | Cast the cell as a byte-typed value.       |
| `xsd:short`           | Keyword   | Cast the cell as a short-typed value.      |
| `xsd:integer`         | Keyword   | Cast the cell as an integer-typed value.   |
| `xsd:long`            | Keyword   | Cast the cell as a long-typed value.       |
| `xsd:float`           | Keyword   | Cast the cell as a float-typed value.      |
| `xsd:double`          | Keyword   | Cast the cell as a double-typed value.     |
| `xsd:boolean`         | Keyword   | Cast the cell as a boolean-typed value.    |
| `xsd:dateTime`        | Keyword   | Cast the cell as a datetime-typed value.   |
| `xsd:time`            | Keyword   | Cast the cell as a time-typed value.       |
| `xsd:duration`        | Keyword   | Cast the cell as a duration-typed value.   |
| `xsd:date`            | Keyword   | Cast the cell as a date-typed value.       |
| `rdf:PlainLiteral`    | Keyword   | Cast the cell as a plain literal-typed value.    |

_Transformation rule_:
```
Individual: @A1
   Facts: hasTotalFat @C4(xsd:integer)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)


_Output_:
```
Individual: BiscoffCookie
   Facts: hasTotalFat 6
```

### ■ IRI encoding
| Symbol                | Type      | Note                                         |
| --------------------- | --------- | -------------------------------------------- |
| `mm:camelCaseEncode`  | Keyword   | Rewrite the value in a camelCase format.     |
| `mm:snakeCaseEncode`  | Keyword   | Rewrite the value in a snake_case format.    |
| `mm:uuidEncode`       | Keyword   | Rewrite the _cell address_ in a UUID format. |
| `mm:hashEncode`       | Keyword   | Rewrite the value in a hash string format.   |

_Transformation rule_:
```
Class: @A1(mm:snakeCase)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: Biscoff_Cookie
```

### ■ Shift direction
| Symbol          | Type      | Note                                           |
| ----------------| --------- | ---------------------------------------------- |
| `mm:shiftUp`    | Keyword   | Move the cursor upward until it finds a value. |
| `mm:shiftDown`  | Keyword   | Move the cursor down until it finds a value.   |
| `mm:shiftLeft`  | Keyword   | Move the cursor left until it finds a value.   |
| `mm:shiftRight` | Keyword   | Move the cursor right until it finds a value.  |

_Transformation rule_:
```
Class: @A6(mm:shiftUp)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BiscoffCookie
```

### ■ Order if cell empty
| Symbol                  | Type      | Note                                                              |
| ----------------------- | --------- | ----------------------------------------------------------------- |
| `mm:createIfCellEmpty`  | Keyword   | Create an entity (using the UUID encoding) when the cursor gets an empty cell. |
| `mm:ignoreIfCellEmpty`  | Keyword   | Don't create any entity when the cursor gets an empty cell.  |
| `mm:warningIfCellEmpty` | Keyword   | Log a warning message when the cursor gets an empty cell.   |
| `mm:errorIfCellEmpty`   | Keyword   | Log an error message and stop the operation when the cursor gets an empty cell. |

_Transformation rule_:
```
Class: @A6(mm:createIfCellEmpty)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: 8de0b2e9-5413-3215-91d0-1cf84a8834fa
```

### ■ Order if entity absent
| Symbol                  | Type      | Note                                                              |
| ----------------------- | --------- | ----------------------------------------------------------------- |
| `mm:createIfEntityAbsent`  | Keyword   | Create a new entity if the cell contains an entity that doesn't exist yet in the ontology.  |
| `mm:ignoreIfEntityAbsent`  | Keyword   | Don't create any entity if the cell contains an entity that doesn't exist yet in the ontology.  |
| `mm:warningIfEntityAbsent` | Keyword   | Log a warning message if the cell contains an entity that doesn't exist yet in the ontology.   |
| `mm:errorIfEntityAbsent`   | Keyword   | Log an error message and stop the operation if the cell contains an entity that doesn't exist yet in the ontology. |

_Transformation rule_:
```
Class: @A1(mm:ignoreIfEntityAbsent)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
(None)
```

## Grammar
The grammar for the transformation rules is defined using a standard BNF notation, which is summarized in the table below.

| Construct            | Syntax            | Example               |
| -------------------- | ----------------- | --------------------- |
| non-terminal symbols | normal font       | `ClassExpression`     |
| terminal symbols     | single-quoted     | `'Class:'`            |
| zero or more         | curly braces      | `{ ClassExpression }` |
| zero or one          | square brackets   | `[ ClassExpression ]` |
| alternative          | vertical bar      | `IRI \| Literal`       |
| grouping             | parentheses       | `( ClassExpression )` |

### ■ Transformation Rules

```
transformationRule ::= ruleExpression

ruleExpression ::= classFrame | individualFrame

classFrame ::= classDeclaration 
      { subClasses
        | equivalentClasses
        | annotationAssertions }

classDeclaration ::= 'Class:' atomicClass

subClasses ::= 'SubClassOf:' classExpression { ',' classExpression }

equivalentClasses ::= 'EquivalentTo:' classExpression { ',' classExpression }

annotationAssertions ::= 'Annotations:' annotation { ',' annotation }

annotation ::= property value

classExpression ::= atomicClass
      | restriction
      | '(' classExpressionList ')'
      | '{' objectList '}'

restriction ::= propertySomeValue
      | propertyOnlyValue
      | propertyHasValue
      | propertyExactCardinalty
      | propertyMinCardinality
      | propertyMaxCardinality

propertySomeValue ::= property 'some' filler

propertyOnlyValue ::= property 'only' filler

propertyHasValue ::= property 'value' value

propertyExactCardinality ::= property 'exactly' cardinalityValue [ filler ]

propertyMinCardinality ::= property 'min' cardinalityValue [ filler ]

propertyMaxCardinality ::= property 'max' cardinalityValue [ filler ]

property ::= iri | prefixedName | cellReference

filler ::= datatype
      | iri
      | prefixedName
      | literal
      | cellReference
      | '(' classExpressionList ')'
      | '{' objectList '}'

classExpressionList ::= unionOfClassExpression | 'not' classExpression

unionOfClassExpression ::= intersectionOfClassExpression { 'or' intersectionOfClassExpression }

intersectionOfClassExpression ::= classExpression { 'and' classExpression }

entityList ::= entity { ',' entity }

entity ::= iri | prefixedName | cellReference

atomicClass ::= iri | prefixedName | cellReference

value ::= iri | prefixedName | literal | cellReference

cardinalityValue ::= integer | cellReference

cellReference ::= '@' cellCoordinate [ '(' { directive } [ builtinFunction ] ')' ]

literal ::= integer | float | string | boolean
```

### ■ Directives
```
directive ::= prefixAssignment
      | languageAssignment
      | entityCast
      | valueCast
      | datatypeCast
      | iriEncoding
      | shiftDirection
      | orderIfCellEmpty
      | orderIfEntityAbsent

prefixAssignment ::= 'mm:Prefix=' string

languageAssignment ::= 'xml:lang=' string

entityCast ::= 'Class'
      | 'Individual'
      | 'ObjectProperty'
      | 'DataProperty'
      | 'AnnotationProperty'
      | 'Literal'
      | 'Datatype'

valueCast ::= 'IRI' | 'Literal'

datatypeCast ::= 'xsd:string'
      | 'xsd:decimal' 
      | 'xsd:byte'
      | 'xsd:short'
      | 'xsd:integer'
      | 'xsd:long'
      | 'xsd:float'
      | 'xsd:double'
      | 'xsd:boolean'
      | 'xsd:dateTime'
      | 'xsd:time'
      | 'xsd:duration'
      | 'xsd:date'
      | 'rdf:PlainLiteral'

iriEncoding ::= 'mm:camelCaseEncode'
      | 'mm:snakeCaseEncode'
      | 'mm:uuidEncode'
      | 'mm:hashEncode'

shiftDirection ::= 'mm:shiftUp'
      | 'mm:shiftDown'
      | 'mm:shiftLeft'
      | 'mm:shiftRight'

orderIfCellEmpty ::= 'mm:createIfCellEmpty'
      | 'mm:ignoreIfCellEmpty'
      | 'mm:warningIfCellEmpty'
      | 'mm:errorIfCellEmpty'

orderIfEntityAbsent ::= 'mm:createIfEntityAbsent'
      | 'mm:ignoreIfEntityAbsent'
      | 'mm:warningIfEntityAbsent' 
      | 'mm:errorIfEntityAbsent'
```

### ■ Builtin Functions
```
builtinFunction ::= 
      ( 'mm:toUpperCase'
        | 'mm:toLowerCase'
        | 'mm:trim'
        | 'mm:printf'
        | 'mm:decimalFormat'
        | 'mm:capturing'
        | 'mm:reverse'
        | 'mm:replace'
        | 'mm:replaceAll'
        | 'mm:replaceFirst'
        | 'mm:append'
        | 'mm:prepend'
      ) [ '(' argumentList ')']

argumentList ::= argument { ',' argument }

argument ::= cellReference | literal
```