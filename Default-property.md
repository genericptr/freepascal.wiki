
# Introduction

This proposal for _default properties_ "hoists" some members of the underlying class so that the record can masquerade as the underlying class. They are intended as a record companion to management operators (https://wiki.freepascal.org/management_operators) for automatic reference counting, similar to `std::shared_ptr` in C++ (https://en.cppreference.com/w/cpp/memory/shared_ptr)

## Key points:

* Only class types are allowed
* Assignment are handled via := operator
* Public methods are hoisted (and overloaded with other method in the record)
* Public properties are hoisted
* Public field are hoisted
* Class helpers should work as normal
* `read` vs `write` access only applies to hoisted fields and properties.

(TODO: typed pointers should be allowed?) 

## Implementation details:

Public methods from default property are introduced into the overloading system. If one is chosen as the best match the "self" pointer is replaced with the default property class.

Properties are synthesized as to reference the default property class.

Fields are hoisted by creating a property which references the field in the default property class.



## Example:

```pascal
type
  generic TManaged<T: TObject> = record
  private
    m_object: T;
    refCount: LongInt;
    class operator := (r: T): TManaged;
    class operator Initialize(var r: TManaged);
    class operator Finalize(var r: TManaged);
    class operator Copy(constref aSrc: TManaged; var aDst: TManaged);
    class operator AddRef(var r: TManaged);
  public
    property obj: T read m_object; default;
  end;

type
  TManagedObject = specialize TManaged<TObject>;
var
  obj: TManagedObject;
begin
  obj := TObject.Create;
  writeln(obj.ClassName);
end.
```