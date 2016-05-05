## General ##
Property's are a mechanism to include user-changeable values into scenegraph objects. They behave fundamentally like member-variables, but can be queries by external applications and set using Lua scripts. Each property encapsulates a single value of different types. For example an `IntProperty` represents a single integer value.

Property's belong to PropertyOwner's, which maintain a list of all properties that are owned by the PropertyOwner. PropertyOwner can own subowners, which have properties themselves. Each Property and PropertyOwner must have a name that is unique to the owner that it belongs to, so that it can be uniquely identified by a URI of the form `owner1.{owner_n}.property`. These URIs are then used in Lua scripts to identify a specific property and set its value.

## Class Inheritance ##
All properties are derived from the Property abstract base class, while in most cases, a specialization of the TemplateProperty class is used instead.

### Writing a New Property Subclass ###
The following methods have to be reimplemented to have the full functionality for the Property:
- `className` Returns a `std::string` that describes the class name of the new Property
- `get()` Returns a `ghoul::any` object that represents the value the new Property encapsulates. `get()` and `set()` must be implemented in such a way that the returned value from `get()` can directly be inserted into `set()` with correct behavior.
- `set(ghoul::any)` Sets the encapsulated value by extracting the value from the passed `ghoul::any` parameter. The method is not required to do a type checking, but the default implementation catches any exceptions thrown by the `ghoul::any`
- `type()` Returns the type of values that is returned by `get()` and accepted by `set(ghoul::any)`. It is the Property-implementers responsibility to make sure that the `ghoul::any` used in `set(ghoul::any)` and `get()` is of the same type which is returned from this method
- `getLua(lua_State*)` This method must place a valid representation of the encapsulated value onto the passed Lua stack. The method of serialization is up to the implementer, but it must be consistent and done in such a way that a following call to `setLua(lua_State*)` succeeds. Furthermore, only a single value can be placed on the stack in this method
- `setLua(lua_State*` This method takes the top-most element from the passed Lua stack, decodes that element and sets the encapsulated value to this decoded value. Only the top element is used (and must be consumed) in this process. The details of the deserialization are up to the implementer of the new Property
- `typeLua()` Returns the Lua type of the object that is produced in the `getLua(lua_State*)` method and consumed in the `setLua(lua_State*)` method.

### Writing a New TemplateProperty Specialization ###
The `templateproperty.inl` file defines two macros `REGISTER_TEMPLATEPROPERTY_HEADER` and `REGISTER_TEMPLATEPROPERTY_SOURCE` that can be used to define new specializations of TemplateProperty. For an example of usage, look at the `scalarproperty.h` and `scalarproperty.cpp` files and the BoolProperty definitions or the `stringproperty.h` and `stringproperty.cpp` files.
