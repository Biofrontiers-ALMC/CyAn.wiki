**Table of Contents**

[[_TOC_]]

## Classes and Objects

### Classes, properties, and methods

The basic design principle in Object-Oriented Programing is to model the code around an object. For example. For example, imagine trying to write code to describe a cat.

The basic code, stored in an m-file, is called a *class*. This code acts as a template: All objects derived from this class will have the same functions and variable names (their values can be different) defined in the code.

<p align="center">
 <img src="https://biof-git.colorado.edu/palmer-lab/zns-cell-tracking/wikis/img/intro_to_oops_cat_class.png" height=250/>
 <br>
 <i>Fig 1: Example of a Cat class</i>
</p>

A cat could have certain pieces of information attached to it, for example its name, color, weight, breed, and hunger level. These bits of information are called *properties*.

A cat would also have to be able to do something, such as walk around, eat food, or (most importantly) purr. These actions are coded as functions and are collectively called *methods*.

### Implementing the Cat class in MATLAB

Let's look at how our Cat class would look like in MATLAB.

```matlab
classdef Cat
  %CAT  Class describing a cat
  %
  %  This file would be saved as Cat.m

  properties

    Name
    Color
    Weight
    Breed = 'Not Specified'
    Hunger = 0
    IsPurring = false

  end

  methods

    function obj = Walk(obj, distance)
      ...
    end

    function obj = Eat(obj)
      ...
    end

    function obj = Purr(obj)

       %If the object is not purring, then set IsPurring to true.
       if obj.IsPurring == false
          obj.IsPurring = true;
       end

    end

  end

end
```

There are several things you should note:

1. The code starts with the command ``classdef``. This command tells MATLAB that the file defines the ``class``.

2. Looking at the ``properties``, you can see that the initial `Breed` and `Hunger` values have been specified. When you create an object in MATLAB, that object will start off with those values. You can think of these as being the default values for those properties. For the other properties (``Name``, ``Color``, and ``Weight``), their values will be initially empty.

## Objects

When you want to start using the class, you have to create an *object*. The object should represent a specific item.

For example, using our cat example, we could create two new cat *objects* from the initial Cat class. Our new objects are called *Mimi* and *Cheetah*. Both these object will have their own properties (e.g. Mimi is a 'Siamese' cat, while Cheetah is a 'Bengal'). However, they share the same *methods* as the original Cat class.

<p align="center">
  <img src="https://biof-git.colorado.edu/palmer-lab/zns-cell-tracking/wikis/img/intro_to_oops_cat_objects.png" height="550"/>
  <br/>
  <i>Fig 2: Example of cat objects</i>
</p>

### Creating an object in MATLAB

Now that we have our ``Cat`` class, we can create objects. In MATLAB, this is done by assigning a variable to the class. For example, we could type the following into the Command Window:

```matlab
>> mimi = Cat;
```

We can look at the new Cat object we created:

```matlab
>> mimi

mimi =

  Cat with properties:

      Name: []
     Color: []
    Weight: []
     Breed: 'Not Specified'
    Hunger: 0
```

As mentioned in the Section above, some of the properties were not specified in the class, and are therefore empty.

### Changing the object property values

In general, you can change the value of an object using *dot indexing*. The basic syntax looks like:

```
  object.PropertyName = Value
```


 For example, to set ``mimi``'s ``Name``:

```matlab
>> mimi.Name = 'Mimi'

mimi =

  Cat with properties:

       Name: 'Mimi'
      Color: []
     Weight: []
      Breed: 'Not Specified'
  IsPurring: 0
     Hunger: 0
```
**Note:** This syntax is used to set the tracking options in a ``FRETtracker`` object.

We can do the same for ``cheetah``:

```matlab
>> cheetah = Cat;
>> cheetah.Name = 'Cheetah'

cheetah =

  Cat with properties:

      Name: 'Cheetah'
     Color: []
    Weight: []
     Breed: 'Not Specified'
 IsPurring: 0
    Hunger: 0
```

### Calling a method on an object

Calling a method takes on a very similar syntax as changing the object's value:

```
  output = object.Method(input variables)
```

Looking at the Cat class code above, the ``Purr()`` method will change the object's ``IsPurring`` variable from ``false (0)`` to ``true (1)``. To call the ``Purr()`` method on ``mimi``, you would type:

```matlab
>> mimi = mimi.Purr

mimi =

  Cat with properties:

         Name: 'Mimi'
        Color: []
       Weight: []
        Breed: 'Not Specified'
    IsPurring: 1
       Hunger: 0
```

Note that calling this method only affects ``mimi``. This is one of the major advantages of using object-oriented programming: We can reuse the same class code, but have objects with different data.

## Summary

### Glossary

* Class - m-file, acts as a template for objects
* Object - A specific realization of a class
* Properties - Data, usually specific to an object
* Methods - Functions which operate on an object

### Syntax

#### Creating an object
```
  objName = ClassName;
```

#### Displaying information about an object
```
  objName
```

or

```
   disp(objName)
```

#### Changing object properties
```
  objName.PropertyName = Value
```

#### Calling a method on an object
```
  output = objName.Method(input variables)
```
