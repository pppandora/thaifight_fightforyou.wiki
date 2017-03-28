Name : Thidtawadee Chongwattana.
ID : 59130500208

Question and Answer.

1.  Why is Java called the “Platform Independent Programming Language”?


ANS. Because platform independent programming language is the programming 
language that can used to develop an application.So Java program 
compiled code can run in all operating system.That why Java is call platform 
independent programming.

2. What is the difference between JDK and JRE?


ANS. JRE(Java Runtime Environment) is used to provides environment to only
run an application on your machine.But,JDK(Java Development Kit) is used to develop
Java based applications.

3. What are the primitive data types supported by Java?
 What is “Autoboxing and Unboxing”? 

ANS. There are 8 primitive data types that support by java.
	1.Byte

	2.Short

	3.Int

	4.Long

	5.Float

	6.Double

	7.Boolean

	8.Char 

     Next,is what are autoboxing and unboxing.

	-Autoboxing is an introduced in Java to automatic convert the primitive types
and their corresponding object wrapper classes.

	-Unboxing is the converting an object of a wrapper type(Interger) to its corresponding 
primitive value.

4. What does the “static” keyword as seen in “public static void main(String[] args)” mean?

ANS. It's means the main() in that stagement doesn't belong to a specific object.

5. Why can’t you access “non-static variables” in the “static” context?


ANS. Becaues any non-static method have to acess to static members. 

6. What is a constructor? What does a “default constructor” look like?
ANS. Constructor is a special type of method used to initialize the object.
And a default constructor is look like this

public class Java2(){
	
	public Java2(){

   }

}

7. What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?

ANS.  String s1 = new String(“CSC105”); is using string literal "CSC105" in constructor,creates a new referentially
distinct instance of string object.But, String s2 = “CSC105”; is reuse the instance that already stored value 
in string constant pool.

8. What is the difference between the “==” operator and the “equals” method?


ANS. " A == B " is a method to check that the right hand side is equal the left hand side or not.
But " A = B " is a method to set the value on the left hand side to equal value on the right hand side.

9. What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?


ANS. String is immutable but stringBuffer and stringBuilder are mutable.
And stringBuffer methods are synchronized but stringBuilder methods are not.

10. What is the difference between the “final” keyword and the “finally” keyword?

ANS. Final is used to apply restrictions on class,method,and variable.It can't be inherited
,can't be overrideden ,and can't changed.But, finally is used to place important code.
It will be executed whether exception is handled or not.

11. What are Java’s “enum” classes?

ANS. Enum class is a special kind of Java class used to define collection of constants.And 
Enum class can contain constants,methods ,and etc.


12. What are the basic “Interfaces” of the Java Collections Framework (JCF)?

ANS. 1.Set<>
     2.Queue<>
     3.List<>
     4.SortedSet<>
