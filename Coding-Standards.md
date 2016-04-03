#### Naming Conventions

We will adhere to camelCase name formatting, except for capitalized classes and functions.

To add clarity we will use a familiar name suffix system as used by Markus Lumpe in COS30008 Data Structures and Patterns. 
######Prefix: name type <br>
l: local <br>
g: global <br>
f: class field <br>
a: arguments <br>
 
#### Common convention for C#   
Everything else follows the C# coding standard found here
https://msdn.microsoft.com/en-us/library/ff926074.aspx

In summary:<br>
Camel case <br>
Brackets on new lines<br>
Capitalize classes and functions<br>
Implicitly type local variables<br>

eg.

```cs

var char gGlobal = 'c';

    public class Class
    {
        public int fField = 0;

        void MemberFunction(string astringArgument)
        {
            var lLocal = new SomeOtherClass();
        }
    };

```