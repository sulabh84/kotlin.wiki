### DataTypes
* Widening the datatype does not work in Kotlin
* ![image](https://github.com/user-attachments/assets/7cdb646c-16ad-4e4e-9676-eb0da75c6022)
* ![image](https://github.com/user-attachments/assets/d4103f81-68de-4f88-8952-da0677eab8a4)
* Number to character and vice versa
* ![image](https://github.com/user-attachments/assets/38454936-0cd8-4893-a95c-22e1751e2ab1)
* **Any** class is root class of all Kotlin object, it includes toString, hashCode, equals
#### Array class
* creating an Array **val names = arrayOf("zbc","sd")**
* ![image](https://github.com/user-attachments/assets/16e6eae2-0742-4dec-b51c-f6fd68991822)
* ![image](https://github.com/user-attachments/assets/6829fd85-c08c-446b-aee6-c1fb76a1b1b3)
* ![image](https://github.com/user-attachments/assets/3044dc88-e2e0-43d7-924c-fa5cf06fb05b)
* ![image](https://github.com/user-attachments/assets/b2f89e0b-5e34-4671-b696-257721d8e157)
* ![image](https://github.com/user-attachments/assets/250c9833-4f10-46ba-ae79-78e641767296)
* Primitive int array like in java "int[]"
* ![image](https://github.com/user-attachments/assets/41179f68-c50a-49bb-ac30-40e0b5937f06)
* Primitive int array in kotlin
* ![image](https://github.com/user-attachments/assets/d7b324c0-e06c-4f29-a3bd-b3da5001237c)
* ![image](https://github.com/user-attachments/assets/828e65a7-4e0e-4a7b-8586-33d0b49ad58f)
* Convert to Int type array to any type array
* ![image](https://github.com/user-attachments/assets/fd0f1321-a748-4d21-baa9-75aa15d05eb0)
#### Null References in Kotlin
* Nullable variable in Kotlin otherwise kotlin compiler through exception for assigning null to a variable
* ![image](https://github.com/user-attachments/assets/4083cbb9-a9ac-4c27-acc2-e28d2984ad6c)
* Once you made variable Nullable then you cannot call its methods until null check is done
* ![image](https://github.com/user-attachments/assets/31b5331e-eeb5-4983-ac73-09eb4ed00bfa)
* safe access expression can reduce null checks, below code call toUpperCase only if str is not null
* ![image](https://github.com/user-attachments/assets/7b62c770-b871-4166-9bc9-edfdbc4fa9f2)
* ![image](https://github.com/user-attachments/assets/d3a0a74b-f88d-46ac-81c8-fa5aed5cc686)
* **Elvis Operator** **?:** assign something if variable is null
* ![image](https://github.com/user-attachments/assets/58ab83b6-48a6-443c-a31a-ad8af8dc8ede)
* ![image](https://github.com/user-attachments/assets/c9ba0640-1ba8-42d9-b67c-8d0857dcf57d)
* ![image](https://github.com/user-attachments/assets/28614491-7c6f-47ae-8127-be40dc39ee62)
* if you want to use everywhere "?" for null check and you know variable cant be null for sure then use "!!". This will throw Kotlin.KotlinNullpointerException if variable is null
* ![image](https://github.com/user-attachments/assets/fb89328d-a6b6-4a5b-a9dd-5b3eb2c406bd)
* Nullable type cannot be passed to Non-Nullable type
* ![image](https://github.com/user-attachments/assets/fe19068a-99c0-46fb-894d-fc4cc580609b)
* use "let" function if you want to call something if variable is not null otherwise do not call the method
* ![image](https://github.com/user-attachments/assets/fbe0897e-0ea5-46d4-829a-151d448b5b43)
#### Arrays and Null References in Kotlin
* Creating array of value null
* ![image](https://github.com/user-attachments/assets/62e9369a-f36c-46ac-bfeb-2a7bb680d10c)


