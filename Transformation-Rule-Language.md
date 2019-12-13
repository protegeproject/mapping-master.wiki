## Introduction
MappingMaster has a domain-specific language to specify the mapping rule between the cells in the spreadsheet and the OWL axiom construct. The language construct is based on the [OWL2 Manchester Syntax](https://www.w3.org/TR/owl2-manchester-syntax/)

```
Class: Selfie
   SubClassOf: Activity
```
The text above shows an example of an OWL SubClassOf axiom written in the Manchester syntax, stating "selfie is a kind of activity". The Transformation Rule Language extends the Manchester syntax to support reference notations that are used to map cells in the spreadsheet to a position in the OWL axiom.

```
Class: @A1
  SubClassOf: Activity
```
If we apply this transformation rule to a spreadsheet with a value "Selfie" in the cell A1, then we are going to have the same subclass-of axiom shown earlier.

## Syntax

## Directives

## Grammar