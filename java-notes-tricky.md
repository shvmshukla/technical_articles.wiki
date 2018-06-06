Predict the output of following Java Program

// file name: Main.java
`public class Main {`
    `public static void main(String args[]) {`
         `Integer x = 400, y = 400;`
         `if (x == y)`
            `System.out.println("Same");`
         `else`
            `System.out.println("Not Same");`
    `}`
`}`

Output:
Not Same
//Since x and y refer to different objects, we get the output as “Not Same”

The output of following program is a surprise from Java.

// file name: Main.java
`public class Main {`
    `public static void main(String args[]) {`
         `Integer x = 40, y = 40;`
         `if (x == y)`
            `System.out.println("Same");`
         `else`
            `System.out.println("Not Same");`
    `}`
`}`

Output:

Same
In Java, values from -128 to 127 are cached, so the same objects are returned. The implementation of valueOf() uses cached objects if the value is between -128 to 127.

***
class Test {  }
 
class Main
{
    public static void main(String[] args)
    {
        Test tobj = null
 
        // A simple case
        if (tobj instanceof Test)
           System.out.println("tobj is instance of Test");
        else
           System.out.println("tobj is NOT instance of Test");
    }
}

Output 
tobj is NOT instance of Test