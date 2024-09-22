### Basic
* Hint parameters
* ![image](https://github.com/user-attachments/assets/a8536ec9-307f-4939-9312-efb282aa230c)
### Introduction
* kotlin is a statically type language
* ![image](https://github.com/user-attachments/assets/97798e99-0dfc-44b5-8b37-8c463390bc95)
* ![image](https://github.com/user-attachments/assets/babcddbd-4391-4fe1-b02a-24731c781ab2)
### Basic diff b/t java & kotlin
#### Kotlin compilation
* ![image](https://github.com/user-attachments/assets/ae58fd59-5e2f-47e2-81b9-059da49c5a4a)
* "fun" is function which is top level function and do not need a Class
* No import for java classes like Array because Kotlin import lots classes by default as **kotlin standard library**
* ![image](https://github.com/user-attachments/assets/5565b001-7974-485c-a389-4543e3824870)
* ![image](https://github.com/user-attachments/assets/58790462-f9c1-4579-82df-0e27d14cfdf5)
* whenever you distribute the kotlin application you need to distribute **kotlin runtime** along with java runtime
#### Variable declaration in kotlin
* val - immutable like final in java 
* var - mutable
* no need of new keyword **var employee = Employee("hari", 50)**
#### type aliases
* you can assign new name to an existing data type
* ![image](https://github.com/user-attachments/assets/72518bda-557d-4e2d-a6cb-ec4e4d0164d9)
* ![image](https://github.com/user-attachments/assets/511dd106-a39c-4495-b49e-0da72fe97825)
#### diff b/t java and kotlin
* kotlin has wrapper like println() method in kotlin which denotes System.out.Println in java
* java has hard keywords but kotlin has hard and soft keywords
* list can be get as index and map can be used with keys as property
* ![image](https://github.com/user-attachments/assets/fdc8eae0-783b-4788-a29f-d2b04770aa4e)
* Kotlin has its own **String** class - length is a property unlike java as a method
* Kotlin does not raise compilation error for **checked exceptions**
* **All exceptions are unchecked exceptions in kotlin**
* **throws** does not exists in kotlin
* **ternary operator** is not available in kotlin like x ? y : z
* normal **for loop** does not exist in kotlin like for( i=0; i<6; i++)
* kotlin does not have **static** keyword still concept is still there
* there is no **new** keyword like emp = new Emp()
#### equality differently in kotlin
* override equals method
* ![image](https://github.com/user-attachments/assets/e2d17628-44ef-4ef3-b165-0c14ed381146)
* "==" is actually calling ".equals()" method
* for reference equality we need to use "==="
* ![image](https://github.com/user-attachments/assets/e33f4f6b-a68a-4897-ba0a-cc6859dd2a07)
#### bit operators and smart casting in kotlin
* bitwise operator need to spell out like **|=or**, **&=and**,
* instanceof can be replaced with **is** or **!is**
* for casting use **as** keyword
* in kotlin there is no casting is need because kotlin does **smart casting**
* ![image](https://github.com/user-attachments/assets/f66253e3-4e64-44b6-a320-e51fad552d1f)
#### String Templates
* ![image](https://github.com/user-attachments/assets/acceda77-e5ef-4e08-b8c3-dfa0b358757e)
* ![image](https://github.com/user-attachments/assets/d726efc0-832f-42a8-867f-e448ba4f5f8e)
* ![image](https://github.com/user-attachments/assets/9e8f971d-06ed-4308-a793-e9b10d821527)
* ![image](https://github.com/user-attachments/assets/3bb1a32a-131c-48fc-810a-3844df6da8de)
#### Raw Strings in Kotlin ( Triple quoted Strings )
* ![image](https://github.com/user-attachments/assets/93464836-65b1-474a-bcbd-6d958bece2b6)
* ![image](https://github.com/user-attachments/assets/6d04e95a-4760-45ae-86e8-05ca27ef4490)
* **Trim Character* is used to indentation of the code 
* ![image](https://github.com/user-attachments/assets/716d5703-d469-4851-b6d1-e2ab7ab54630)
* default is "|"
* ![image](https://github.com/user-attachments/assets/5cab5bfb-78ca-4ea4-b509-7a5afe46239a)
* ![image](https://github.com/user-attachments/assets/20bd5836-83da-45e7-b930-9d837d414a66)
#### REPL (Read, Eval, Print Loop)
* go to Tools->REPL in intellij

