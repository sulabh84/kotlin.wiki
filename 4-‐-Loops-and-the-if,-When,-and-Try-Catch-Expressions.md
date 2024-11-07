#### The For Loop
* we can't write loops in kotlin like "for (int i=0; i<10; i++)"
* loops in kotlin has range
* ![image](https://github.com/user-attachments/assets/d4414b50-f212-4033-bc14-7f67b6205272)
* ![image](https://github.com/user-attachments/assets/23987173-7333-46ed-8088-9540aa6c4bfd)
* ![image](https://github.com/user-attachments/assets/04b0ab63-5b00-4351-9573-310d3a82d278)
* ![image](https://github.com/user-attachments/assets/ea632a16-0cf1-4779-8d59-3edb51748ee2)
* ![image](https://github.com/user-attachments/assets/184e937f-59d9-4e4e-8cbf-b34a1d6297a9)
* ![image](https://github.com/user-attachments/assets/afa570eb-9861-4c74-9f1f-aecf81c53f62)
* you can look through string range
* ![image](https://github.com/user-attachments/assets/c659b3ef-a5d5-491a-877c-5ee37895c351)
* we can print each character of a string because iterator is defined
* ![image](https://github.com/user-attachments/assets/239dc6f2-a6ca-4817-abec-296bad4f35b5)
* loop with steps defined
* ![image](https://github.com/user-attachments/assets/c42bfd6e-bb2c-45ba-9262-1fd6f1ce2fb6)
* reverse the loop
* ![image](https://github.com/user-attachments/assets/83b670d3-fdff-4d25-92db-c534b591a2f5)
* ![image](https://github.com/user-attachments/assets/1743f3b1-5b82-430c-8546-d465c84b14c3)
* exclude the last number
* ![image](https://github.com/user-attachments/assets/2089c45c-c7c0-4594-8679-b520c3b76b21)
* ![image](https://github.com/user-attachments/assets/dfa897d7-c6a3-4234-80d9-07c02a5405ac)
* ![image](https://github.com/user-attachments/assets/cc4eb886-ebf2-4967-acdd-3f2df53fe2de)
* we can also use "!in" to check if something is not in array
* ![image](https://github.com/user-attachments/assets/41f23403-2f10-4d2d-8349-95ca8ee9268e)
* ![image](https://github.com/user-attachments/assets/f4e98057-1a19-4675-83fb-c625e7c14304)
* you can use indices to get the index of the loop counter
* ![image](https://github.com/user-attachments/assets/371d916c-5f20-44a9-a104-41bb58f3ecc1)
* we can use "forEach" or "forEachIndex" to iterate
* ![image](https://github.com/user-attachments/assets/d37b448f-ffa0-4e74-b459-b16620d62942)
* we name loops and we can say break which loop
* in below example we want to break "J" loop when "K" loop reach to value 7
* ![image](https://github.com/user-attachments/assets/e8b18dda-fa2b-4d71-afc0-a5484c1a64d0)
* same with "continue" statement
* ![image](https://github.com/user-attachments/assets/8ec6c18a-dab6-411a-a121-82aab52ade16)
#### The If statement
* If in kotlin can be use as a statement or expression
* kotlin dont has ternary operator but we can use "If" expression for the same
* ![image](https://github.com/user-attachments/assets/c04fb0c9-24b5-486d-b0cb-0eeda12f0b63)
* ![image](https://github.com/user-attachments/assets/9bbcf42e-0e00-4888-8c96-e6a549f82d47)
* Note: if we use "If" as an expression then we need to provide both "If" and "Else" otherwise compiler throw error
* ![image](https://github.com/user-attachments/assets/1125c8af-84b3-40b8-b9cf-966581bf880c)
* ![image](https://github.com/user-attachments/assets/b7f546fc-2527-4759-a289-91c3c0a8dfd4)
* we can capture "Unit" class as well in "If" expression
* ![image](https://github.com/user-attachments/assets/8c73b4d5-b61f-45b5-b565-5e40a2b276e7)
#### when Expression
* it is similar to Switch statement in java
* ![image](https://github.com/user-attachments/assets/1dc4682e-3bb7-411d-b6b2-dea12ffc4a5d)
* Note: By default each case has break in Kotlin "When" and we can't remove break, means we can run only one branch at a time
* ![image](https://github.com/user-attachments/assets/2878593b-1a3f-4ced-978a-15e10dde4b9d)
* ![image](https://github.com/user-attachments/assets/a379e04b-0603-4d56-aad6-56861c90008e)
* ![image](https://github.com/user-attachments/assets/99170d7c-1a61-4fe3-a46d-25a7c53dd14d)
* ![image](https://github.com/user-attachments/assets/83751e67-870c-4843-ba41-46278cbad799)
* If we use as an expression then we need to have "else" as default behavior otherwise compiler will through error
* ![image](https://github.com/user-attachments/assets/36309460-7301-4285-a8e4-accfbecdd40d)
* We can write "When" without any param
* ![image](https://github.com/user-attachments/assets/a63334c1-bcc7-47bb-8b7f-db74ace25ee9)
#### Try/Catch expression
* Note: Kotlin does not distinguish between checked and unchecked exceptions
* ![image](https://github.com/user-attachments/assets/bcfebd76-b3bd-4c2e-9909-c45c4e91372d)
* ![image](https://github.com/user-attachments/assets/54d5729d-9572-4e36-ad06-e0e48ab25021)
* Note: value returned in finally block will never be used
* We can use Elvis operator for null value
* ![image](https://github.com/user-attachments/assets/22e79fc8-bc62-460c-8635-4b4e0766512a)
* 