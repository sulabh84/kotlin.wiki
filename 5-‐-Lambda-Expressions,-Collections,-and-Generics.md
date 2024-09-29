#### Lambda Expression Basics
* "run" is a library function that runs the lambda
* ![image](https://github.com/user-attachments/assets/2d6adbeb-fc05-4eae-ab1f-0c5d7a1571f5)
* collection "minBy" lambda expression
* ![image](https://github.com/user-attachments/assets/8c32cd45-1c43-4d53-b749-a83f7f4ec225)
* we can use variables which are not final inside a lambda function
* ![image](https://github.com/user-attachments/assets/b9ba7ba6-7327-4142-9d24-8da8a9b95a06)
* you cant change a value inside lambda function if variable is the function argument
* ![image](https://github.com/user-attachments/assets/3f8bf620-a09e-446f-91ba-4b4049b538f1)
* "memeber reference" like "::"
* ![image](https://github.com/user-attachments/assets/ae01448b-e0ee-430b-91d4-e23438f2f2d4)
* ![image](https://github.com/user-attachments/assets/d3b5fdac-904c-4f62-9fe7-e47f2e199d8a)
#### Lambdas With Receivers
* can we reduce the variable name number in below snippet
* ![image](https://github.com/user-attachments/assets/25edbdab-9581-4b74-8f7d-cb026e3e4c6f)
* above version with "with" lambda function
* ![image](https://github.com/user-attachments/assets/ddeb720a-7f37-4d02-a1c1-92a094e36645)
* we can use "apply" lambda as well
* ![image](https://github.com/user-attachments/assets/9d355a8a-da4f-43d2-b15c-5dbbfd54a908)
* We will shorten the below code
* ![image](https://github.com/user-attachments/assets/b39c2dc6-b9b1-48c2-b217-35e90d35da4a)
* Short code with lambda (Note if we need to return only from lambda not from function then we need to use label)
* ![image](https://github.com/user-attachments/assets/53de297d-b791-4d81-a4f6-c6a99c51524d)
* If we need to apply upper case of outer lambda string then we can use label
* ![image](https://github.com/user-attachments/assets/ec280ea2-1ba6-4527-9bd8-7296625a02fd)
#### Lists
* all collection classes can be found in kotlin.collection package
* kotlin has notion of mutable and immutable collections
* immutable collection will return brand new collection on every time any change happen to a collection
* Collection interface has MutableCollection and ImmutableCollection as a child interface
* kotlin creates by default immutable list
* ![image](https://github.com/user-attachments/assets/bcba2b58-4fb3-443a-aa8c-9744b923ec35)
* Non null list
* ![image](https://github.com/user-attachments/assets/4a3620cb-5c6b-488c-b566-2eefbbd25aca)
* java array list creation and it will be a mutable list
* ![image](https://github.com/user-attachments/assets/ac5929d0-69db-4558-a22d-eb54713edfd4)
* ![image](https://github.com/user-attachments/assets/8308dd75-95b2-4f1b-a9fd-931b9bc543a2)
* Convert array to a list
* ![image](https://github.com/user-attachments/assets/8f44fe0d-7ada-4004-897c-e1a13ed2a88e)
* ![image](https://github.com/user-attachments/assets/a001b240-a133-464a-9398-0f1acb4c1265)
* ![image](https://github.com/user-attachments/assets/a0de5e16-eef9-4b4a-aca8-77f9eeeac607)
* ![image](https://github.com/user-attachments/assets/7d2098b2-7a79-4876-8e06-513223359bcd)
#### Kotlin collections functions
* list.last(), list.asReversed(), list.max(), 
* list.getOrNull(5) - get the element if 5 position there otherwise null rather IndexOutOfBound Exception
* list1.zip(list2) create a list of Pair class elements
* ![image](https://github.com/user-attachments/assets/2fdb305f-59e0-4e4c-9561-3db9cc9ca55d)
* to get list of two list
* ![image](https://github.com/user-attachments/assets/f43d3d3b-6a65-4e68-bbb1-e5230203fd55)
* merge two list
* ![image](https://github.com/user-attachments/assets/0b78c5cf-3318-4d73-9340-72f6eb922ecc)
* union means merge two list with no duplicate
* ![image](https://github.com/user-attachments/assets/907f8bdd-9957-48e1-8bd7-0bfbb862a11a)
* remove duplicate from a list
* ![image](https://github.com/user-attachments/assets/d18d8211-d77d-4397-8103-ef5cf6947fbe)
* list.toMutableList() - to get mutable list from a immutable list 
#### Maps and Destructuring Declarations
* ![image](https://github.com/user-attachments/assets/7824e7fe-397e-4794-9494-502ef67d8f6b)
* ![image](https://github.com/user-attachments/assets/676bf0b9-b18c-4b09-8dc1-7893d4ff4069)
* Mutable Map
* ![image](https://github.com/user-attachments/assets/c9d77079-2096-47d0-9da2-28122dc6e61b)
* Above return LinkedHashMap by kotlin
* hashMapOf() - use this function to get java HashMap 
* ![image](https://github.com/user-attachments/assets/8288cf20-646e-41f8-8247-44f8c094a454)
* destructuring declaration
* ![image](https://github.com/user-attachments/assets/7c753118-a802-4a62-9701-f2cef3c6fef1)
* ![image](https://github.com/user-attachments/assets/389f81c4-7bcb-4361-88b1-8db0c7adaeb0)
* we can rewrite the above as 
* ![image](https://github.com/user-attachments/assets/f40b88e6-5f4f-4b0d-957d-55e348e4b991)
* To create destructuring on custom classes then we need to implement "component function", Pair and Map.Entry class has implemented it
* ![image](https://github.com/user-attachments/assets/1021b362-9486-4132-bbce-2d5b45665582)
* ![image](https://github.com/user-attachments/assets/5f17a9e7-69b6-4f48-a638-d6e39c446bda)
* Note: "data" class by default implement "component function" so we can also rewrite it as below
* ![image](https://github.com/user-attachments/assets/ea8a0fe9-81b9-431f-97f8-8cbdba203ff2)
#### Sets in kotlin
* set.plus(value) - to add an element in a set, it will always return the new set regardless of mutable/immutable base set
* set.minus(value) - remove an element from a set
* set.average() - to get an average
* set.drop(3) - drop the first three element from the set
* ![image](https://github.com/user-attachments/assets/e4ae6be3-7024-454f-9bdc-9e8a409f4d60)
* plus, minus function comes from Immutable interface and Mutable Interface is derived from Immutable interface
#### More Collection functions in kotlin
* set.filter { it %2 != 0 }
* ![image](https://github.com/user-attachments/assets/15e3eb0a-3461-4f3f-8222-4b598efe61ce)
* filter function always return a new map and does not update the existing map
* ![image](https://github.com/user-attachments/assets/a3997977-ba53-4118-8746-30e2fcf123a5)
* ![image](https://github.com/user-attachments/assets/eb00bed4-6e2d-491e-b7d5-61ed89132120)
* ![image](https://github.com/user-attachments/assets/9ca05a0e-cfe0-46ec-97f6-e9c4f2d61a65)
* ![image](https://github.com/user-attachments/assets/e06c0cdc-9ce7-47d2-a011-50489ce6cecb)
* ![image](https://github.com/user-attachments/assets/7ca1cb18-d5ae-431f-bc68-723bdd25d021)
* ![image](https://github.com/user-attachments/assets/1343e638-9f4e-4278-bdc1-542fc556347d)
* immutableMap.count { it.value.year > 2014 } - will return all cars with year greater than 2014
* ![image](https://github.com/user-attachments/assets/7f893780-3126-4188-83ac-362fa208976d)
* ![image](https://github.com/user-attachments/assets/f79e14cf-da67-4a97-9451-2de200f68bf1)
* immutableMap.toSortedMap() - it will return the map sorted by its key
* cars.sortedBy { it.year } - sort the list of cars by year
#### Sequences in kotlin
* if collection is too large to run function like filter, map can create multiple collection in between. so we need to use sequence
* "kotlin sequence" is similar to "java streams"
* Note: only use sequences in case of large collection and do not use it for small collection as kotlin collection is really optimized
* In sequence every element is going to be evaluated one by one
* ![image](https://github.com/user-attachments/assets/b350dd2e-db75-43fe-8bfe-ef48290ba00c)
* it has intermediate operation which return a sequence and terminal operation will return the result
* intermediate operation are lazy evaluated
* Below code will not result anything because terminal operation is not given
* ![image](https://github.com/user-attachments/assets/1c692248-8b6b-4772-bf52-017fcc41b752)
* ![image](https://github.com/user-attachments/assets/76d6e47c-a659-4f3d-b5fe-7f128227609e)
* ![image](https://github.com/user-attachments/assets/eff8f2dc-bcf3-4f1f-a660-c78d4a3c6214)
* Above code without Sequence
* ![image](https://github.com/user-attachments/assets/d21bb477-90db-4c62-bdab-1f88d9edcbc9)
* Sequence chain of the method call matter
* ![image](https://github.com/user-attachments/assets/3cb33afb-d5ce-4be5-a163-0ea078b421af)
* With "sequence" sequence of operation does not matter
* ![image](https://github.com/user-attachments/assets/24666a92-ad3f-42f5-9457-cfdc53c36db5)
#### Generics in kotlin
* ![image](https://github.com/user-attachments/assets/30c60fa7-7c7e-4270-afa6-6371a177f854)
* We can use Generics to above issue
* ![image](https://github.com/user-attachments/assets/317a5bd4-ee0a-4921-a359-0b1687cc4bee)
* "<T>" after "fun" is called type parameter declaration
* We can rewrite the above with "extension" function 
* ![image](https://github.com/user-attachments/assets/2fa07530-83fe-45be-812a-9704d3304573)
#### Generics: Functions and Erasure
* Below will have error because with Generics we dont know the type of the variable
* ![image](https://github.com/user-attachments/assets/546db684-ed07-42f4-b9df-fdccfd1ba3ae)
* We can define the above Generic with Number which is parent of all the number classes
* ![image](https://github.com/user-attachments/assets/17c51293-1df8-4029-96d9-baeea6472522)
* Here Number is an upper bound
* we can also define two upper bounds as well like below
* ![image](https://github.com/user-attachments/assets/ebcca350-00d4-4f9b-8838-b54c995cef46)
* Note: When we don't define any upper bound then its "Nullable Any"
* We need to write nullable for Generics if needed
* ![image](https://github.com/user-attachments/assets/c1e85ea1-8fc7-4a82-9337-0ecff0ae3cb1)
* Note: if you need to restrict to take only non-nullable type then specify the type, like below "Any" is defined without "?"
* ![image](https://github.com/user-attachments/assets/16173eb5-759c-4677-93e6-725648d53bc2)
* we can not check Generic type on compile time like "string instanceof List<String>" compiler will throw error in java
* but in kotlin above will work
* ![image](https://github.com/user-attachments/assets/e62d273f-f83d-4b4a-8437-0806db81b596)
* In Kotlin we need to define type of the generics so below is going give compile time error
* ![image](https://github.com/user-attachments/assets/585004ff-6511-4ab6-9fff-c84f92b9b664)
* ![image](https://github.com/user-attachments/assets/304b8287-e89d-4452-885c-f594944b5c5e)
* ![image](https://github.com/user-attachments/assets/1a62524f-77f8-4aba-9707-b551653d0c9c)
* ![image](https://github.com/user-attachments/assets/1105b61b-265c-4df6-9ef4-baa102b25464)
#### Generics: Reified Parameters in Kotlin
* Note: We will use "Reification" only in case we want to check type of a generic inside a function otherwise no need
* Reified can only be used with "inline" functions, not any other place
* Below will have error because until run time compiler wouldn't know what type "T" is
* ![image](https://github.com/user-attachments/assets/e20608fc-bba4-4d51-8f70-ec22dd77ab1e)
* We have to use "Reification" along with "inline function" rectify the above code
* ![image](https://github.com/user-attachments/assets/714586f6-c912-4e8a-aff1-ee66a73508f2)
#### Generics: Covariance
* in java, it is represented by List<? extends Car>
* Immutable collection is Covariant but Mutable collection not Covariant
* Below code has compilation issue while the same code will work with immutable collection
* ![image](https://github.com/user-attachments/assets/c3e27d22-631a-4037-8adc-f98ce028497b)
* we are treating list of short as list of numbers and we were able to do this with immutable list
* we are saying we want list of short is a subtype of list of Number
* if we have to preserve the subtype while working Generics then we need to define the subtype as covariant
* If something is covariant then subtype is preserved otherwise not like immutable collection is Covariant but Mutable Collection is not covariant
* Number type in above example is a "Invariant" and if we want to have all subtype of Number as Generics then we need to make it as "Covariant"
* To make it we need to define Generic type with "out"
* ![image](https://github.com/user-attachments/assets/27408aaf-ac23-46ce-8db7-11cf78acc1ed)
* Cons: Above Garden is a Covariant so we can only use it for "out" positions
* Kotlin has notion of "in" and "out" position
* Function parameters are treated as "in" position and Function return type is a "out" position
* ![image](https://github.com/user-attachments/assets/a4ab30e5-4612-4bf1-a068-d5e7a0702363)
* "in" is restricted here because if "in" is allowed and we have garden to Rose then we can also add Lily as well in Garden of Rose but if "in" is not allowed then only Rose can be added, not any other type of Flower
* Go back to List example
* Mutable list is "Invariant" because there is no "out" position in Mutable list Generic type
* We can use "@UnsafeVariance" annotation to say compiler that we are getting parameter but it is not going to change anything
* So it suppresses the compiler error
* ![image](https://github.com/user-attachments/assets/54dcb5dd-a42e-430c-92a8-e97f68778e3e)
* So if a class has Covariant Generic type then it will not let you add any function with parameter which can change the state
* To solve the MutableList with Covariance, we need to use List type because it is type of Covariance
* But it will not let you change the state of the class so below example you see error while we add float type
* ![image](https://github.com/user-attachments/assets/0a3f5f63-0a4d-49d6-ab44-b6d39ef30003)
* Below example, constructor parameter cannot use T as "var" because it will have setter method as well since Generic type is Covariance so it will not allow in the constructor to have Invariant type which can change the state
* ![image](https://github.com/user-attachments/assets/a66e7092-ade8-4a22-8255-f49d04fd0a36)
* private function does not have "in" and "out" positions, so it can be used for Covariant type of class because it will not change the state
* ![image](https://github.com/user-attachments/assets/044eb67c-85ee-4732-9a49-1d39b5815486)
#### Generics: Contravariance
* in java, it is represented by List<? super Car>
* When you try to pass Parent class object to Child class Generic type like Flower object to a RoseGarden or DeffodilGarden
* Contravariance is an opposite form of Covariance
* Here we are saying we want to accept Rose and if Subclasses
* Contravariance will work with "in" positions because it will accept parent type in a function
* ![image](https://github.com/user-attachments/assets/683ffebb-2ad7-4f2f-bdcd-893a61b19be4)
* Cons: with Contravariance we can only write it and not read it unlike Covariance where we can read it but not write it
* basically Rose can be understood as Flower but Flower cannot be understood as Rose
* Both Covariance and Contravariance are called "Declaration side variance"
#### Generics: Use-Site Variance
* we cannot pass list of Car and list of Ford in copyCars because generics need same type
* But we can have list of car reference but object of list of fords and then it will work but question is why
* ![image](https://github.com/user-attachments/assets/68b8b8bb-ef06-44fd-97b4-99a0937cfd8b)
* we can make covariance for read side and contravariance for write side 
* ![image](https://github.com/user-attachments/assets/9e07ce5a-f8ff-4d82-9483-6f28903e8445)
* This is called "Use-Site" variance or "Type Projection"
* 