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

## Syntax

## Directives

## Grammar