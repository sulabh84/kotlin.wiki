#### Kotlin's Access Modifiers
* kotlin has 4 access modifiers = public, private, protected, internal
* **default** visibility in Kotlin is **Public**
* Kotlin file can have many public classes because it does not require the file name to be same as public class name as in java
* kotlin has modules
* Kotlin we can declare a class as private because in the same file other classes can use it
* ![image](https://github.com/user-attachments/assets/3ad80815-62bc-496b-9e64-1379f884e01d)
* ![image](https://github.com/user-attachments/assets/282d63a5-2508-4de3-b0f8-bdfbcfe56273)
* Note: Java class can see Internal variables of kotlin classes because Internal access is converted to public in jvm
#### declare classes and using constructors in Kotlin
* Kotlin generate a default constructor for us if dont define any
* constructor in kotlin called **primary constructor** which does not have any code
* primary constructor can define properties as well
* other constructor called **secondary constructor**
* **init** block is not a constructor but it runs along with primary constructor
* ![image](https://github.com/user-attachments/assets/7a45fead-df69-455f-bb13-93536109cf98)
* Short form of above as below
* ![image](https://github.com/user-attachments/assets/2e163f74-37d1-43e8-92dd-0311c96e23b0)
* Secondary constructor
* ![image](https://github.com/user-attachments/assets/f3bafa63-3ea0-402e-b74b-c846666ab431)
* Short form of above
* ![image](https://github.com/user-attachments/assets/979e32f2-faea-44e0-9c55-34f38d0d355c)
* Custom Getter/Setter for a field
* ![image](https://github.com/user-attachments/assets/308bd9b8-adc1-4241-8790-2ea911bc106c)
#### Constants and Data Classes
* ![image](https://github.com/user-attachments/assets/77fd05e7-5839-4f00-91fc-f3f993c8362f)
* **Data Class** it is kind of a pojo class in java
* It some functions for free like toString, custom implementation of equals and Hashcode, and a copy function
* It must have atleast one parameter in primary constructor and it should be marked as "val" or "var"
* it cant be Abstract, Sealed or Inner classes
* ![image](https://github.com/user-attachments/assets/eb2790c9-029e-4d74-b65b-9b3ec3026950)
* ![image](https://github.com/user-attachments/assets/a220d401-dc36-41a8-9b50-beb1f1f22ee8)
#### Kotlin Function Basics
* ![image](https://github.com/user-attachments/assets/c4512edc-aec2-4ebf-9034-7b941c45b293)
* Short form
* ![image](https://github.com/user-attachments/assets/4f7b7a4b-0072-40ac-a9ce-3e8c6dc212d9)
* ![image](https://github.com/user-attachments/assets/19ab187f-aaa9-48f1-a3ca-0d11215bbdfa)
* **vararg** is the list/array parameter in a function and it can be only "vararg" parameter in the function 
* it does not need to be last parameter in the argument list
* ![image](https://github.com/user-attachments/assets/7781b1e7-459b-4752-998c-c7eb583855e9)
* **Spread Operator** it will unpack the array and pass in the function argument
* ![image](https://github.com/user-attachments/assets/82c19e79-9fde-4644-b353-c6ce2b1cb815)
#### Extension Functions
* extension function can include new functions in a Class like an illusion
* ![image](https://github.com/user-attachments/assets/edbb28d7-4266-439d-a584-1ffb1cb8757b)
* we can remove this to reduce amount of code
* ![image](https://github.com/user-attachments/assets/eed40f37-f7a9-4b03-8b5b-26549abe28b5)
#### Inline Functions
* function body will be directly converted to the byte code rather than a function call
* ![image](https://github.com/user-attachments/assets/5d24e08b-4db3-4efe-9370-70d6beb2b72b)
#### Inheritance in Kotlin
* Everything in kotlin by default is "public final"
* ![image](https://github.com/user-attachments/assets/0e9b877c-773d-449a-8438-41b24f632bd2)
* Another short way to call super's primary constructor
* ![image](https://github.com/user-attachments/assets/8a2cc31b-0e81-4b5f-8a5d-ae8c01622519)
* Abstract class
* ![image](https://github.com/user-attachments/assets/147399d9-3e8d-4015-90c2-a4f249e2b586)
* Open keyword is redundant in above code
* ![image](https://github.com/user-attachments/assets/a293a808-adec-472d-ac45-e7682e9337b6)
* Overriding methods
* ![image](https://github.com/user-attachments/assets/59d2a956-ab7f-483e-b8db-aa60d69613a0)
* calling secondary constructor in child class
* ![image](https://github.com/user-attachments/assets/5e691592-ff74-441a-a72e-0ae1403102d5)
* you cant extend the "Data" classes like you cant add "open" keyword
#### Interfaces in Kotlin
* ![image](https://github.com/user-attachments/assets/bad54343-dc32-4fbd-83b6-b6b7cc25b176)
* Property initialization is not allowed in interfaces
* ![image](https://github.com/user-attachments/assets/55825528-6ea0-4406-ba2b-90e965ece947)
* To resolve the issue we need to implement get method
* ![image](https://github.com/user-attachments/assets/674f9b2d-654a-4c7f-9801-9ca2a4f4d693)
* we can override the property in child class
* ![image](https://github.com/user-attachments/assets/4a4f9cca-5b17-4c5e-a252-840f21832ebd)
#### Singletons in Kotlin (Object)
* **Object** class will have one only one instance of a class
* ![image](https://github.com/user-attachments/assets/43019326-89c5-4581-833a-6f0c7be61ef1)
* ![image](https://github.com/user-attachments/assets/26413fab-5668-4504-a960-e62f125c5180)
#### Companion Objects in Kotlin
* we can not use static in kotlin
* we use it if we want to call a method inside a class without creating a instance of the class
* ![image](https://github.com/user-attachments/assets/64a51920-9e4d-4d6b-8002-a65e1df63f55)
* ![image](https://github.com/user-attachments/assets/93e20e10-de2b-4bfb-bf29-2377344d506c)
* Can be used as factory pattern
* ![image](https://github.com/user-attachments/assets/59c54b95-bbfd-472e-83c5-9c616daf3f44)
* ![image](https://github.com/user-attachments/assets/938a04ac-db07-4db6-881e-31ed97130233)
* ![image](https://github.com/user-attachments/assets/cb556a57-0ffe-46b8-88b3-7200d359a092)
#### Anonymous Objects in Kotlin
* ![image](https://github.com/user-attachments/assets/a1bb16d4-bd93-4f6d-9864-88d313989ef8)
* ![image](https://github.com/user-attachments/assets/ca75be62-b7ed-423f-9829-734204893e0c)
* Instance is not singleton even if we used "object" keyword
#### Enums in Kotlin
* ![image](https://github.com/user-attachments/assets/03f08d7a-bc39-4193-bba5-8b6596100943)
#### Imports in Kotlin
* its fine in kotlin if package name does not match the directory name 
* kotlin will automatically import top level function package
* "Module" on kotlin
* ![image](https://github.com/user-attachments/assets/d15a9ef6-af08-45e0-8639-5c913ee109db)
* Add Module dependency
* ![image](https://github.com/user-attachments/assets/d6872954-679d-4949-a6e0-c3d774c425e6)
* ![image](https://github.com/user-attachments/assets/2350123b-cc13-4aff-9173-778c60ab30e3)
* ![image](https://github.com/user-attachments/assets/a3117657-8b84-49f3-88f0-7e0a97605b36)
* ![image](https://github.com/user-attachments/assets/ccc92919-8d0f-448d-90f9-edea6bb63ff4)
* Now public final functions and classes from another module can be imported
* we can define aliases as well for imports
* ![image](https://github.com/user-attachments/assets/5af23165-438b-4cb5-b41c-b00861d204f7)
#### Internal access Modifier in Kotlin
* internal marked function can not be accessed out the module
* ![image](https://github.com/user-attachments/assets/22767c78-fcb8-462e-a3bd-16229c354942)
* 