# Short Response

## Question 1

For each scenario, identify whether the relationship is **inheritance** or **composition**, and provide a brief explanation.

For example, a `Song` and a `MediaItem` have an inheritance relationship because "a song is a type of media item". Meanwhile a team and player have a composition relationship because "a team has many players".

1. A `Car` class and an `Engine` class, where a car contains an engine
2. A `Dog` class and an `Animal` class, where a dog is a type of animal
3. A `Classroom` class and a `Student` class, where a classroom contains multiple students
4. A `Rectangle` class and a `Shape` class, where a rectangle is a type of shape
5. A `Computer` class and a `CPU` class, where a computer contains a CPU
6. A `Manager` class and an `Employee` class, where a manager is a type of employee

### Response 1

1. Composition because a `Car` contains an `Engine`.
2. Inheritance because a `Dog` is a type of `Animal`.
3. Composition because a `Classroom` contains `Student`.
4. Inheritance because a `Rectangle` is a type of `Shape`.
5. Composition because a `Computer` contains `CPU`.
6. Inheritance because a `Manager` is a type of `Employee`.

---

## Question 2

In Problem 1, you are asked to implement a `Song`, `Podcast`, and `Audiobook` classes that all extend the `MediaItem` base class. Each class has their own `play()` method. This demonstrates **polymorphism**.

In your own words, explain what polymorphism means and why it is useful. Use the `MediaItem` example from this assignment to support your explanation.

### Response 2

**_Polymorphism_** means different types of **_objects_** that are treated the same because they share the same method name even though each object implements those methods differently. In the `MediaItem` example, the `Song`, `Podcast`, and `Audiobook` classes have a `play()` method but each class use it differently. This is useful because you wouldn't
have to specify which method to use every time you use it. Instead you just call `play()` and get the method that makes sense for each class instance.

---

## Question 3

In JavaScript classes, properties and methods can be either **instance-level** or **static**.

a) What is the difference between an instance property and a static property?

b) Give an example of when you would want to use a static property or method instead of an instance property or method.

### Response 3

a) An **_instance property_** belongs to each **_object_** that is made from a **_class_**. This means that each instance has it's own copy of properties. Whereas a static property belongs to the class and each instance of the class share that property.

b) You would want to use a **_static property_** or **_method_** when that data applies to all instances of the class. For example, you would use a static property if you want to keep track of all objects created from that class or if your method doesn't use specific data from each instance.
