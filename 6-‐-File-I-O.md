#### Reading Text Files
* Kotlin does not have its own IO classes but they did is they have written extension function to the existing classes
* ![image](https://github.com/user-attachments/assets/b74cc4f4-f12e-4144-936a-07df188e6be8)
* ![image](https://github.com/user-attachments/assets/d7c6f674-f838-4892-9da5-fe63244495fd)
* Read all the lines of the files in list<string>
* ![image](https://github.com/user-attachments/assets/680942a4-75b9-4bcd-830b-893c20f62e06)
* ![image](https://github.com/user-attachments/assets/d92857c4-1765-4b33-a289-a80673e22a36)
* use function closes a resource for us regardless exception thrown or not
* ![image](https://github.com/user-attachments/assets/85217362-f74b-4ea6-9d22-04380a729a81)
* ![image](https://github.com/user-attachments/assets/123647b1-2c19-48d6-8e26-f79ed54aa884)
* ![image](https://github.com/user-attachments/assets/10f7ddd2-34c9-4c68-9456-07fb1c832f86)
* If we need to read few lines or we dont want read the entire file then use below
* ![image](https://github.com/user-attachments/assets/e14e3eeb-934e-4848-8433-b3d6f430795e)
#### Reading Binary Files & Try with Resources
* ![image](https://github.com/user-attachments/assets/d345e31b-46f6-4f28-9d3e-e5ada2a31588)
* Kotlin does not have try with resources but we use extension functions of kotlin that do the job
#### Walking the File Tree
* File(".").walkTopDown() - will read all files and directory in sequence from top to bottom
* ![image](https://github.com/user-attachments/assets/72292e45-7bc6-47b7-8377-c6bfe425e9de)
* ![image](https://github.com/user-attachments/assets/5e209fec-9ec6-4605-846d-444cad7ee4f7)