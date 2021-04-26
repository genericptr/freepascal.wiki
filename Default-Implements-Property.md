
# Introduction

Another proposed syntax for implementing traits in FPC via existing interface delegation syntax (https://freepascal.org/docs-html/ref/refse47.html). Preliminarily named "default implements property" Continued from https://github.com/genericptr/freepascal/wiki/Traits-Proposal.

### Key points:

* Introduces `default` to implements property.
* Multiple default properties are allowed.
* Implemented structs can be `classes`, `records` or `objects`.
* The interface being implemented does not need to be included in the declaration (required to make feature would with non-class structs).
* Method resolution must be extended to work with implemented classes (not supported yet in FPC but required for Delphi compatibility).

### Restrictions:

* Records/objects are not allowed because the feature is tied to interfaces, which only classes support.
* Fields are not directly exposed and require the use of wrappers getter/setter methods.
* Interface delegation can not directly affect a classes VMT so overriding is not directly possible.

### Example:

```pascal

{$mode objfpc}
{$interfaces corba}

type
  ICircle = interface
    procedure Draw;
  end;

type
  TCircle = record
    procedure Draw;
  end;

type
  TShape = class(ICircle)
  private
    m_circle: TCircle;
  public
    property Circle: TCircle read m_circle implements ICircle; default;
  end;

var
  shape: TShape;
begin
  shape := TShape.Create;
  shape.Draw;
end.
```