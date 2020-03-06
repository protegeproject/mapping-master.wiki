## Introduction

> *Note:* This wiki page is for MappingMaster v2.0 and it is not released yet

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

***

### Table of Content

* [Cell Reference](#cell-reference)
   * [Absolute references](#-absolute-references)
   * [Row-relative references](#-row-relative-references)
   * [Column-relative references](#-column-relative-references)
   * [Table-relative references](#-table-relative-references)
* [Directives](#directives)
   * [Prefix assignment](#-prefix-assignment)
   * [Language assignment](#-language-assignment)
   * [Entity indicator](#-entity-indicator)
   * [Value type indicator](#-value-type-indicator)
   * [Datatype casting](#-datatype-casting)
   * [IRI encoding](#-iri-encoding)
   * [Shift direction](#-shift-direction)
   * [Order if cell empty](#-order-if-cell-empty)
* [Built-in Functions](#built-in-functions)
   * [To upper case](#-to-upper-case)
   * [To lower case](#-to-lower-case)
   * [Trim](#-trim)
   * [Printf](#-printf)
   * [Decimal format](#-decimal-format)
   * [Capturing](#-capturing)
   * [Reverse](#-reverse)
   * [Replace](#-replace)
   * [Replace all](#-replace-all)
   * [Replace first](#-replace-first)
   * [Append](#-append)
   * [Prepend](#-prepend)
* [Language Grammar](#language-grammar)
   * [Transformation Rules](#-transformation-rules)
   * [Directives](#-directives)
   * [Builtin Functions](#-builtin-functions) 

***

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
Directives are the special parameterized commands or keywords that will set the behavior of the MappingMaster's data transformation operation. A directive always comes after the use of a cell reference, e.g., `@A2(mm:snakeCaseEncode)`, and users can have none or many directives.

### ■ Prefix assignment
| Symbol                 | Type          | Note                                                                    |
| ---------------------- | ------------- | ------------------------------------------------------------------------|
| `mm:Prefix="<value>"`  | Parameterized | The expected value is a valid prefix that is already known by Protege.  |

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
| `xml:lang="<value>"`   | Parameterized | The expected value is a valid languange code (see [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)).  |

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

### ■ Entity indicator
| Symbol                | Type      | Note                                              |
| --------------------- | --------- | ------------------------------------------------- |
| `Class`               | Keyword   | Indicate the cell as an OWL Class.                |
| `Individual`          | Keyword   | Indicate the cell as an OWL Individual.           |
| `ObjectProperty`      | Keyword   | Indicate the cell as an OWL Object Property.      |
| `DataProperty`        | Keyword   | Indicate the cell as an OWL Data Property.        |
| `AnnotationProperty`  | Keyword   | Indicate the cell as an OWL Annotation Property.  |
| `Literal`             | Keyword   | Indicate the cell as an OWL Literal.              |
| `Datatype`            | Keyword   | Indicate the cell as an OWL Datatype.             |
| `IRI`                 | Keyword   | Indicate the cell as an IRI.                      |

_Transformation rule_:
```
Individual: @A1
   Annotations: schema:image @C3(IRI)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)


_Output_:
```
Class: BiscoffCookie
   Facts: schema:image http://i.imgur.com/E2DQvDy.jpg
```

### ■ Value type indicator
| Symbol            | Type      | Note                                         |
| ----------------- | --------- | -------------------------------------------- |
| `mm:entityIRI`    | Keyword   | Indicate the entity name in an IRI           |
| `mm:entityTerm`   | Keyword   | Indicate the entity name in a prefixed name. |

_Transformation rule_:
```
Class: @A1
   Annotations: @B7(ObjectProperty) @C7(mm:entityIRI)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)


_Output_:
```
Class: BiscoffCookie
   Annotations: isSoldBy <http://example.org/stores/Costco_Palo_Alto>
```

### ■ Datatype casting
| Symbol                | Type      | Note                                       |
| --------------------- | --------- | ------------------------------------------ |
| `xsd:string`          | Keyword   | Cast the cell as a string-typed value.     |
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
## Built-in Functions
The MappingMaster library has a number of functions that are always available for use, and they are called built-in functions. A function always comes after the directives in a cell reference, e.g., `@A2(Class mm:shiftUp mm:append("GO_"))`, and users can only assign a single function at the moment.

## ■ To upper case
| Symbol             | Type          | Description                                                   |
| -------------------| ------------- | --------------------------------------------------------------|
| `mm:toUpperCase`   | Keyword       | Convert the string value to upper case.                       |

_Transformation rule_:
```
Class: @A1(mm:toUpperCase)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BISCOFFCOOKIE
```

### ■ To lower case
| Symbol             | Type          | Description                                                   |
| -------------------| ------------- | --------------------------------------------------------------|
| `mm:toLowerCase`   | Keyword       | Convert the string value to lower case.                       |

_Transformation rule_:
```
Class: @A1(mm:toLowerCase)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: biscoffcookie
```

### ■ Trim
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:trim`   | Keyword       | Remove the leading and trailing spaces from a string          |

_Transformation rule_:
```
Class: @A1(mm:trim)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BiscoffCookie
```

### ■ Printf
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:printf("formatted-string")` | Parameterized | The "formatted-string" must include `%s` format specifier to display the cell value. |

_Transformation rule_:
```
Class: @A1
   Annotations: rdfs:label @C1(mm:printf("%s Item"))
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BiscoffCookie
   Annotations: rdfs:label "BiscoffCookie Item"
```

### ■ Decimal format
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:decimalFormat("decimal-format")` | Parameterized | The "decimal-format" contains a formatting pattern to display a number string is a certain way. The special pattern characters can be found [here](https://docs.oracle.com/javase/8/docs/api/java/text/DecimalFormat.html). |

_Transformation rule_:
```
Individual: @A1
   Facts: hasTotalFat @C4(mm:decimalFormat("###.00"))
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Individual: BiscoffCookie
   Facts: hasTotalFat 6.00
```

### ■ Capturing
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:capturing("regex")` | Parameterized | Extract a sequence of characters that matches the regular expression ("regex").          |

_Transformation rule_:
```
Individual: @A1
   Facts: hasSodium @C6(mm:capturing("([0-9]+)"))
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Individual: BiscoffCookie
   Facts: hasSodium 120
```

### ■ Reverse
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:reverse`   | Keyword       | Reverse the order of characters in a string.         |

_Transformation rule_:
```
Class: @A1(mm:reverse)
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: eikooCffocsiB
```

### ■ Replace
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:replace("old-char", "new-char")` | Parameterized | Replace all occurrence of "old-char" to the "new-char".  |

_Transformation rule_:
```
Class: @A1
   Annotations: rdfs:label @C1(mm:replace("Cookie", "Biscuit"))
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BiscoffCookie
   Annotations: rdfs:label "BiscoffBiscuit"
```

### ■ Replace all
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:replaceAll("regex", "replacement")` | Parameterized | Replace all the sequence of characters matching the regular expression ("regex") with the "replacement" string.  |

_Transformation rule_:
```
Class: @A1
   Annotations: rdfs:label @C1(mm:replaceAll("o", "a"))
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BiscoffCookie
   Annotations: rdfs:label "BiscaffCaakie"
```

### ■ Replace first
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:replaceFirst("regex", "replacement")` | Parameterized | Replace the first sequence of characters matching the regular expression ("regex") with the "replacement" string.  |

_Transformation rule_:
```
Class: @A1
   Annotations: rdfs:label @C1(mm:replaceFirst("o", "a"))
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BiscoffCookie
   Annotations: rdfs:label "BiscaffCookie"
```

### ■ Append
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:append("string")` | Parameterized | Concatenate the cell value after input "string".  |

_Transformation rule_:
```
Class: @A1
   Annotations: rdfs:label @C1(mm:append(" Item"))
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BiscoffCookie
   Annotations: rdfs:label "BiscoffCookie Item"
```

### ■ Prepend
| Symbol      | Type          | Description                                                   |
| ------------| ------------- | --------------------------------------------------------------|
| `mm:prepend("string")` | Parameterized | Concatenate the cell value before the input "string".  |

_Transformation rule_:
```
Class: @A1
   Annotations: rdfs:label @C1(mm:prepend("Pack of "))
```

_Spreadsheet_:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/cell-example.png)

_Output_:
```
Class: BiscoffCookie
   Annotations: rdfs:label "Pack of BiscoffCookie"
```

## Language Grammar
The grammar for the transformation rule language is defined using a standard BNF notation, which is summarized in the table below.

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
***
