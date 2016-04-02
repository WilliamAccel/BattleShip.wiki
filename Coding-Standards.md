//Looking good, working on updates. - Billy
//Should we elaborate or include examples from the msdn reference? 

// Check my contributions and see update this please Billy :)

// TODO: Investigate coding standard from DSP, C++ style not completely applicable? So also investigate 
// Microsoft or other conventions maybe from Object Oriented programming (unit done in C#).

### Naming Conventions

######Prefix: name type <br>
l: local <br>
g: global <br>
a: function argument <br>
f: class field <br>
a: arguments <br>
    
Everything else follows the C# coding standard found here
https://msdn.microsoft.com/en-us/library/ff926074.aspx

In summary:
Camel case
Brackets on new lines
Capitalize classes and functions
Implicitly type local variables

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