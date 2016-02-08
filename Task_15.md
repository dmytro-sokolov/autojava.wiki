##Задание

####Теория
Напиши что такое интерфейс в Java и для чего используется

Разберись что такое структуры данных в Java
Напиши что такое: Collection, List, Set, SortedSet

Изучи методы которые есть в интерфейсе List
http://docs.oracle.com/javase/7/docs/api/java/util/List.html

Напиши что такое LinkedList , ArrayList и какая между ними разница.
Напиши что такое Iterator и ListIterator

####Практика
Создай "магазин компьютеров" (можеш назвать етот класс ComputerStore).

Пускай в этом магазине будет пока  три разных компьютера.
Для этого в классе ComputerStore создай коллекцию ArrayList для объектов класса Computer (можешь назвать ее CatalogComputersList).
Создай три компьютера с разной конфигурацией и помести их в коллекцию CatalogComputersList.

Вывести в консоль информацию о конфигурации каждого из компьютеров что находятся в коллекции CatalogComputersList тремя способами:
1) используя чтение по индексу (с использованием цикла for);
2) используя итератор (ListIterator) (с использованием цыкла while);
3) используя цикл for each

##Ответ (ru)

####Теория

####Практика

##Ответ (en)

####Теория
1. Collections

 - Collections are objects which group multiple elements into a single unit.

2. What is an Interface

 - An interface is a reference type in Java, it is similar to class, it is a collection of abstract methods. A class implements an interface, thereby inheriting the abstract methods of the interface.Interface is different from a class in several ways, including:

 * You cannot instantiate an interface.
 * An interface does not contain any constructors.
 * All of the methods in an interface are abstract.
 * An interface cannot contain instance fields. The only fields that can appear in an interface must be declared both static and final.
 * An interface is not extended by a class; it is implemented by a class.
 * An interface can extend multiple interfaces.

3. What is Collection Interface

 - The Collection interface is the foundation upon which the collections framework is built. It declares the core methods that all collections will have. Because all collections implement Collection, familiarity with its methods is necessary for a clear understanding of the framework.

4. What is List Collection interface:

 - A List is an ordered Collection (sometimes called a sequence). Lists may contain duplicate elements. The Java platform contains two general-purpose List implementations. ArrayList, which is usually the better-performing implementation, and LinkedList which offers better performance under certain circumstances.

5. What is Set Collection Interface

 - A Set is a Collection that cannot contain duplicate elements. It models the mathematical set abstraction. The Set interface contains only methods inherited from Collection and adds the restriction that duplicate elements are prohibited.

6. What is SortedSet Collection interface:

 * The SortedSet interface extends Set and declares the behavior of a set sorted in ascending order. In addition to the normal Set operations, the SortedSet interface provides operations for the following:
 * Range view — allows arbitrary range operations on the sorted set
 * Endpoints — returns the first or last element in the sorted set
 * Comparator access — returns the Comparator, if any, used to sort the set

7. ArrayList, LinkedList and difference between them:

 - ArrayList and LinkedList both implements List interface and maintains insertion order. Both are non synchronized classes.
There are some differences:

 *  a. ArrayList internally uses dynamic array to store the elements. LinkedList internally uses doubly linked list to store the elements.
 *  b. Manipulation with ArrayList is slow because it internally uses array. If any element is removed from the array, all the bits are shifted in memory. Manipulation with LinkedList is faster than ArrayList because it uses doubly linked list so no bit shifting is required in memory.
 *  c. ArrayList class can act as a list only because it implements List only. LinkedList class can act as a list and queue both because it implements List and Deque interfaces.
 *  d. ArrayList is better for storing and accessing data. LinkedList is better for manipulating data.

8. Iterator & ListIterator.

 - The easiest way to cycle through elements in collection is to employ an iterator, which is an object that implements either the Iterator or the ListIterator interface.

 - Iterator enables you to cycle through a collection, obtaining or removing elements. ListIterator extends Iterator to allow bidirectional traversal of a list, and the modification of elements.

####Практика
