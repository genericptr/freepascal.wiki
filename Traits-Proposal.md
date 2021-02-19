

# Introduction

*Traits* allow a "composition over inheritance" model which complement the existing single inheritance model introduced in Object Pascal. Traits are similar to multiple inheritance in languages such as C++ and Java, with the difference being an explicit reference to the class (or trait) which is being implemented.

# Similar Implementations in Other Languages

- **PHP** (trait): https://www.php.net/manual/en/language.oop5.traits.php
- **Python** (mixin): https://devtut.github.io/python/mixins.html#mixin
- **Swift** (default protocol):
  - https://nshipster.com/swift-default-protocol-implementations/
  - http://machinethink.net/blog/mixins-and-traits-in-swift-2.0/

General information:
- https://en.wikipedia.org/wiki/Trait_(computer_programming)
- https://en.wikipedia.org/wiki/Mixin

Threads:
- `[fpc-pascal] Traits Proposal` (discussion of this topic) http://free-pascal-general.1045716.n5.nabble.com/Traits-Proposal-td5736607.html
- `[fpc-pascal] mixin feature` https://lists.freepascal.org/fpc-pascal/2009-December/023815.html
- `[fpc-pascal] Interface delegates and the implements property specifier` https://lists.freepascal.org/fpc-pascal/2019-December/057213.html

# Basics

 - Traits are declared as fields inside of structs (`class`, `object`, `record` types).
 - Traits are implemented (i.e. export namespace) using properties.
 - Methods are fields with `public` visibility are exported.

Traits may require some minor syntax additions. Here some proposed options:

 - Traits introduce a new structured type named `trait`.
 - Traits are implemented using properties and the `implements` keyword.
 - For resolving method names conflicts while overriding the `from` keyword is used.

### Example:

```pascal
type
  TSomeTrait = trait
    public
      field: integer;
      procedure DoThis;
  end;
  
  TMyClass = class
    private
      _trait: TSomeTrait;
    public
      property someTrait: TSomeTrait implements _trait;
  end;

var
  c: TMyClass;
begin
  c := TMyClass.Create;
  c.DoThis;
  writeln(c.field):
end;
```

# Trait Inheritance 

```pascal
type
  TBaseTrait = trait
  end;
	 
  TSomeTrait = trait(TBaseTrait)
  end;

begin
end;
```

# Illegal Trait Members/Features 

Traits are implemented based on `object` but have other limitations of what can be exported to implemented classes.

### Allowed:

 - Fields
 - Functions
 - Procedures
 - Class function/procedure

### Allowed but not exported:

- Properties (TODO: this because trait fields are going to implemented via properties)
- Class var
- Type/const sections

### Illegal:

- Constructors
- Destructors
- Class operators
- Implemented properties (`implements`)
- Interfaces

# Namespace Visibility

Only `public` fields/methods are exported to the implementing class.

```pascal
type
  TSomeTrait = trait
    private
      field: integer;
  end;
  
  TMyClass = class
    private
      _trait: TSomeTrait;
    public
      property someTrait: TSomeTrait implements _trait;
  end;

var
  c: TMyClass;
begin
  c := TMyClass.Create;
  // ERROR: identifier doesn't exist
  writeln(c.field):
end;
```

Likewise the property itself must be visible to the caller:

```pascal
type
  TSomeTrait = trait
    public
      field: integer;
  end;
  
  TMyClass = class
    private
      _trait: TSomeTrait;
      property someTrait: TSomeTrait implements _trait;
  end;

var
  c: TMyClass;
begin
  c := TMyClass.Create;
  // ERROR: identifier doesn't exist because trait
  // is implemented in the private section of TMyClass
  writeln(c.field):
end;
```

Trait can only be implemented in the class which they are declared.

```pascal
type  
  TBaseClass = class
    _trait: TSomeTrait;
  end;

  TMyClass = class(TBaseClass)
    // ERROR: _trait is not found in current class
    property someTrait: TSomeTrait implements _trait;
  end;
```

TODO: should traits be required to be part of the `private` section since they are only allowed to be implemented by the class in which they are declared?

# Resolving Conflicts

The simplest approach is to introduce no new syntax and not require the use of virtual/override then simply have the programmer write boilerplate methods:

```pascal
type
  TTraitA = trait
    procedure DoThis;
  end;
  TTraitB = trait
    procedure DoThis;
  end;
  
type
  TMyClass = class
    private
      property traitA: TTraitA implements _traitA;
      property traitB: TTraitB implements _traitB;
    public
      // DoThis now hides traitB.DoThis like it would in normal Object Pascal
      procedure DoThis;
  end;

procedure TMyClass.DoThis;
begin
  // resolve the conflict by directly referencing the trait
  traitB.DoThis;
end;

var
  c: TMyClass;
begin
  c := TMyClass.Create;
  c.DoThis;
end;
```
Another approach is to use the `virtual` and `override` keywords and resolve conflicts using a new `from` keyword. If the programmer does not provide a method body the compiler can generate this for them.

Finally the `inherited` keyword will point to the trait which the method is overriding.

```pascal
type
  TTraitA = trait
    procedure DoThis; virtual;
  end;
  TTraitB = trait
    procedure DoThis; virtual;
  end;
  
type
  TBaseClass = class
    property traitA: TTraitA implements _traitA;
    property traitB: TTraitB implements _traitB;
  end;
  
  TMyClass = class(TBaseClass)
    { overrides DoThis.traitB because "from" is not used
      and traitB takes precedence }
    procedure DoThis; override;
  end;
  
  TOtherClass = class(TBaseClass)
    { explictly overrides DoThis.traitA to resolve conflict }
    procedure DoThis; override from traitA;
  end;

procedure TMyClass.DoThis;
begin
  { calls traitB.DoThis
    inherited is now basically an alias for "traitB." }
  inherited DoThis;
end;

```

# Polymorphism with Traits

Polymorphism can be accomplished by overriding a method implemented by a trait. 

```pascal
type
  TMyTrait = trait
    procedure DoThis; virtual;
  end;

  TBaseClass = class
    private
      _trait: TMyTrait;
    protected
      { trait imports a virtual method and thus a VMT is generated... }
      property myTrait: TMyTrait implements _trait;
  end;

  TMyClass = class(TBaseClass)
    public
      { ...override the virtual method like regular Object Pascal }
      procedure DoThis; override;
  end;

procedure TMyTrait.DoThis;
begin
  writeln('This');
end;

procedure TMyClass.DoThis;
begin
  { call the traits implementation.
    optionally the "inherited" keyword could be mapped to "someTrait." 
    but that is not strictly required. }
  write('Do-');
  myTrait.DoThis;
end;

procedure DoStuff(c: TBaseClass);
begin
  { prints "Do-This" }
  c.DoThis;
end;

var
  c: TMyClass;
begin
  c := TMyClass.Create;
  DoStuff(c);
end;
```

# Ambiguity/Conflicts

Traits should not allow the programmer to write ambiguous code and should follow existing rules of Object Pascal.

### Implementing the same trait more than once:

```pascal
type
  TMyClass = class
    private
      _trait: TSomeTrait;
    public
      property A: TSomeTrait implements _trait;
      property B: TSomeTrait implements _trait;  // ERROR, trait TSomeTrait is already implemented
  end;
```

### Introducing duplicate fields by multiple traits:

```pascal
type
  TTraitA = trait
    field: integer;
  end;
  TTraitB = trait
    field: integer;
  end;

type
  TMyClass = class
    private
      _traitA: TTraitA;
      _traitB: TTraitB;
    public
      property A: TTraitA implements _traitA;
      property B: TTraitB implements _traitB;  // ERROR, duplicate identifier "field" is being introduced
  end;
```

# Declaring Trait as Variables

This is illegal is all cases. Traits can only be declared as fields inside of structs (`class`, `object`, `record` types).

TODO: what about pointers to trait fields?

```pascal
type
  TTrait = trait
  end;
 
// Illegal declaration
procedure DoSomething(t: TTrait);
begin
end;

var
  t: TTrait;	// Illegal declaration
begin
end;
```