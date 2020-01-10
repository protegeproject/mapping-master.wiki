## Introduction
MappingMaster has a template processor to combine a template string with values provided in a spreadsheet to produce OWL axioms. The template string is written in [OWL2 Manchester Syntax](https://www.w3.org/TR/owl2-manchester-syntax/) with the addition of having a _cell reference symbol_ to indicate the value's location in the spreadsheet. We often called our template string as the transformation rule.

A typical MappingMaster transformation rule:
```
Class: @A1
   SubClassOf: Activity
```

Given the following spreadsheet:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/selfie-cell-example.png)

Will produce the following:
```
Class: Selfie
   SubClassOf: Activity
```
We are going to provide more information about the features of the language in the following sections.

## Cell Reference
Cell references are indicated by the `@` prefix. `@A1` is a cell reference, as is `@B*`, `@*2` and `@**`. The asterisk (*) symbol represents a wildcard to be replaced by a valid character given a cell range. Using these examples, let's talk about the different types of cell references.

**Absolute references**

The most basic cell reference type is the absolute reference. A `@A1` reference points to a cell in the spreadsheet that is located at the intersection of column A and row 1. The MappingMaster processor will look at this coordinate and fetch the value before it finally replaces the symbol with the value in the rule string.

Transformation rule:
```
Class: @A1
```

Spreadsheet:

![](https://raw.githubusercontent.com/protegeproject/github-wiki-resources/master/mappingmaster/selfie-cell-example.png)

Output:
```
Class: Selfie
```

**Row-relative references**

Relative references need a definition of a _cell range_ to operate. A cell range is ...

**Column-relative references**

**Table-relative references**


## Syntax
The Transformation Rule language supports two constructs: 1) class frame and 2) individual frame, representing the building blocks of [class axioms](https://www.w3.org/TR/owl-ref/#Class) and [individual axioms](https://www.w3.org/TR/owl-ref/#Individual) in OWL, respectively.

### Class Frame

**1. Class Declaration**
```
Class: [ IRI | Literal | CellReference ]
```


## Directives

## Grammar