fields inside classes should have access modifiers.

when objects are created extra methods are added to these new objects which are inherited from java base class.

check access modifiers -public, private, protected

this keyword inside methods in classes.

better to declare variables private inside classes for encapsulation.

Getters and setters in java. advantage: inside setters we can do validations on our fields!, So that invalid objects can’t be created.

Helps in encapsulation by not allowing people to access the fields directly.

But if there are a lot of fields to initialize its better to use a constructor and use this in it to initialize them instead of setting each field.

constructors initialize the objects that you are creating.

we can call one constructor from another constructor. eg: if an empty constructor is called we want to actually call the constructor with all the parameters and we want to issue some default values to these fields. To do that also we use 'this' keyword passed in with some default values. but this should be the very first line to be executed.

It is better to use this.number=number inside constructor rather than using setter.

General rule don't call setters or any other methods inside constructors other than other constructors because if you call other methods object initialization might not have been completed etc.

By using this we can also call a constructor which some parameters initialized and and some of them are default. eg pic in whatsapp. This reduces duplication of code.

Inheritance:

uses extends keyword.

Parsing String: converting string

String num="2018";

int x=Integer.parseInt(num); // Integer is a wrapper class for primitive data type int. it contains static method called parseInt which conerts string into into.



 

 

