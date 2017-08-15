Why is Java labeled as a “secure” language?
***
I guess this is a general question, but I am going through introductory courses to java (SE/ME) and the study material claims that java is often used for "security purposes". It does not explain however what they mean by claiming that java incorporates good security.
Is it hacker proof? Does it produce highly stable software? What?

**ANSWER** - IMHO, that's a very misleading statement. In Java, you cannot access out-of-bound arrays, and you don't have pointers, and thus several security flaws like stack corruption or buffer overflow is impossible to exploit in Java. But Java is not inherently more secure than any other language; it's just there is less chance to make mistakes that can cause security flaws. In effect, this reduces security flaws, but it's totally misleading to say Java is secure.

_**NOTE**_ about C platform independency :C is platform dependent

To be precise, languages are always platform independent, but the platform in which the framework runs matters. That is the framework is platform dependent. 
C programs executable file .exe runs​ only in windows OS (where .net frameworks available).
> Though the compiled code in platform independent languages are independent, their run time environments are not platform independent.
