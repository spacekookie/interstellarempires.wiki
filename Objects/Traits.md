# Object Traits

The idea behind object traits is simple. Java has no multiple inheritance. Sometimes objects can be grouped by "type" easily but not by functionality. 

For example, `Asteroid`, `Planet`, `Moon` and `Star` are all celestial types. Thus they are categorised as such. But...Asteroid is not orbitable while the others are. 

Instead of splitting up the objects via sub-classes into groups or Orbitable, Non-Orbitable, we assign a trait that handles functionality (or signals to an object that functionality must be implemented).


### Implementations

Traits are interfaces that dictate what functions need to be available for an object to function properly. Additionally to letting objects implement functions they can however also provide static function bodies shared across all objects that implement the interface type.

That means that shared functionality can be offloaded into the Traits static body.

Sometimes a trait will require new variables to be available in the object itself or the shared static body. Because interfaces can only provide final field definitions the Trait system uses simple function signatures to signal to objects that they need to keep track of a variable (from a config usually) to be available in the rest of the class or the shared functionality of the Trait.

