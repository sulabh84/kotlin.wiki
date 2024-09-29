#### Nullability when using java from Kotlin
* Kotlin check for @Nullable or @NotNull types as a hint from java and assign the type accordingly in kotlin code
* @NotNull is just for documentation not for the code
* ![image](https://github.com/user-attachments/assets/70001170-ac81-49a2-9555-f7cc46b41d82)
* ![image](https://github.com/user-attachments/assets/ddaca91b-4639-4926-9352-3b1fd0995cc9)
* ![image](https://github.com/user-attachments/assets/0aa809fc-ec7d-495c-a0b6-53777b147221)
#### More about calling java from kotlin
* we can use properties in kotlin from java class if and only if getter/etter both are defined in java class
* ![image](https://github.com/user-attachments/assets/b99bd0b3-4bad-4467-a472-ecd63f681312)
* Kotlin does check for Checked Exception so if java method throw a checked exception then kotlin compiler will not force to write try/catch
* ![image](https://github.com/user-attachments/assets/d6e48c12-c1e9-4564-b3ed-912bc9c7f2fc)
* We can call above method in kotlin
* ![image](https://github.com/user-attachments/assets/4d623da0-ddb3-4f84-b36a-cea0f90b0279)
* When java function return void then kotlin understand it as Unit as kotlin dont have void 
* ![image](https://github.com/user-attachments/assets/5c9bcbb8-2bc3-4caa-887f-c1fb7ddf976d)
* ![image](https://github.com/user-attachments/assets/cac862f2-56f7-4014-ba23-13fc83bdf1de)
* Object class of java is known as Any object in kotlin but it does not have wait, notify methods
* To use wait, notify methods of Object class, we need to cast the Any object to java.lang.Object class
* ![image](https://github.com/user-attachments/assets/164e32d4-ca92-4f19-9e06-1db887e8a149)
* car.anObject.javaClass in kotlin is equal to car.anObject().getClass()
* static fields of java to be used by companion objects
* below x and xString are public static variable and method in java
* ![image](https://github.com/user-attachments/assets/1da86e12-cd48-4704-b62a-430adc647a98)
#### Calling kotlin from java
* calling kotlin top level funtion in java
* below topLevel() function to call in java
* ![image](https://github.com/user-attachments/assets/68a5d793-ec8b-4a0b-9fc3-887ba212771d)
* we need to use a static class with name of the file in java as kotlin create a static class for the top level function
* ![image](https://github.com/user-attachments/assets/3092c198-bd32-4cfd-87e4-33f2d8a24bad)
* But in above if we have a class called CarKt already then we cant use it in java so we need to rename the kotlin static class using below code
* ![image](https://github.com/user-attachments/assets/509cb870-4b8e-47e5-8622-85e0a1914232)
* ![image](https://github.com/user-attachments/assets/25b71086-2b9c-41ff-82b8-da348facc335)
* How to call externsion function written from kotlin in java
* ![image](https://github.com/user-attachments/assets/24b39236-25ea-40c5-808b-8fdc3076e351)
* ![image](https://github.com/user-attachments/assets/d8a60a8b-c84d-4fa6-96ce-cced5f32835c)
* If kotlin generate static set then java updates will not reflect
* ![image](https://github.com/user-attachments/assets/8c10f8d4-444c-4bcb-a140-b86d62673bfd)
* ![image](https://github.com/user-attachments/assets/7988c22f-fcc5-44e3-9f33-1c4a6ddfa0de)
* if we want to use like car.model without getter/setter in java for kotlin field then we need to use @JvmField in kotlin
* ![image](https://github.com/user-attachments/assets/87bef85e-02a4-47ac-9dd4-0e1a390f91d3)
* we can use @JvmField for private properties, overridden properties
#### Annotations when calling kotlin from java
* how to companion object in java?
* we can use Car.companion.carComp() in java, here we cant remove the "comapnion" instance unlike kotlin
* but we can do it as well by using @JvmStatic annotation
* ![image](https://github.com/user-attachments/assets/907c5d17-db4e-4982-9afd-38918105064d)
* Now we can use Car.carComp() directly without "companion" instance
* Accessing the "object" singleton class in java
* ![image](https://github.com/user-attachments/assets/06f4ed21-cc3f-4561-9259-da47d039270e)
* now in java we need to access the instance by SingletonObj.INSTANCE.doSomething() because kotlin will generate a single static instance of the Singleton class
* What if we dont want the "INSTANCE" to be called in java then use @JvmStatic
* ![image](https://github.com/user-attachments/assets/ecd59c92-154f-4838-bcc0-60f05b6698e7)
* now in java we can use like SingletonObj.doSomething()
* ![image](https://github.com/user-attachments/assets/bbfb9e20-890d-466e-83dc-d94c41dafbe2)
* ![image](https://github.com/user-attachments/assets/e38c2621-5b26-4656-bd80-5561ecbf937d)
* ![image](https://github.com/user-attachments/assets/bc4f6157-cbd8-407d-ab09-303f5eadfa4f)
* we will get below error if we pass null from java to a kotlin method which dont except null value
* ![image](https://github.com/user-attachments/assets/2e41e32d-3d90-453d-b02f-c01a07058658)
* we cant catch the thrown exception from a kotlin function in java as compiler says no exception is thrown as per the function declaration
* ![image](https://github.com/user-attachments/assets/7ef0e8f7-685a-4eb6-9157-c785952ed392)
* ![image](https://github.com/user-attachments/assets/5dd47954-dd07-4b49-966e-121024bc6be7)
* To solve this we need to use @Throws annotion in kotlin function to tell java compiler that function can throw exception
* ![image](https://github.com/user-attachments/assets/b4c01e43-0158-4658-9b66-213cdb7c6d4d)
* How to call default params in java
* Here java will get the non default param and require java to pass the value for default param as well
* ![image](https://github.com/user-attachments/assets/eb13fe44-1ecf-4c94-aa11-4b11335dd1bd)
* ![image](https://github.com/user-attachments/assets/11956516-cd58-424c-bd16-f92c1afad0e9)
* to solve this issue we need to use @JvmOverloads annotation to tell compiler to generate all possible function combination
* Below will work in java
* ![image](https://github.com/user-attachments/assets/fabd19b0-562d-491e-bba4-b53f2b0d5280)
