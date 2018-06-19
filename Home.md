Welcome to the hello-world wiki!



# 1. Section1

[# 2. Section 2 click on this link](#2-section-2)
[## 2.1. Sub Section abc click on this link](#21-sub-section-abc)
## Sub-heading 1.1

### Another deeper heading

Some text with a reference-1  [^1]  
Some text with a reference-2  [^2]  

Some text with hidden reference-3 [3]

##Below is puml-1

![alternative text](http://www.plantuml.com/plantuml/proxy?src=https://raw.githubusercontent.com/hsa1970/hello-world/master/hud.puml?ttl=3)


The following is `System.out.println("Java");`  Java code.

**Below is code block with java syntax highlighting;**
```java
import abc;
class MyClass {
  public static void main(String[] args) {
    System.out.println("Hello World");
  }
}
```



**Below is quoted text**
>
> quoted text
>   >quoted quoted
> 1. quoted list item 1
> 2. quoted list item 2
>`  asasas ` code in quoted text
>

**Below is definition list**

WordPress
:  A semantic personal publishing platform

Markdown
:  Text-to-HTML conversion tool

---
Markdown
: Text-to-HTML conversion tool


![Horizon](https://github.com/hsa1970/hello-world/blob/master/sysadmin_now.png)

Two spaces at the end of a line leave a asasas askjaskjas askasaksj asaskjahs kasjkash asasaskjh asasaskjh asasasas khakjshas asasaskjh asasas line break.




[Markdown2](markdown2.md)

```mermaid
graph TD
A-->|abc|B{aa}
B-->|ok|C[asasasa]
B-->|not ok|D(bu da boyle)
```


**PLantUML**

```plantuml
skinparam handwritten true
start
if (multiprocessor?) then (yes)
  fork
    :Treatment 1;
  fork again
    :Treatment 2;
  end fork
else (monoproc)
  :Treatment 1;
  :Treatment 2;
endif

```

**PLantUML-2**

```plantuml
skinparam handwritten true
start

while (data available?)
  :read data;
  :generate diagrams;
endwhile

stop
```



```plantuml
skinparam handwritten true
Class Car {
  String brand;
  int year;
  String getBrand();
  int getYear();
}

Driver "1" .> "1" Car : drives >
(Driver,Car) .. CertificateofOwenership
Car "1" *- "4" Wheel : have >
Car -- Person : < owns


Class01 <|-- Class02
Class03 *-- Class04
Class05 o-- Class06
Class07 .. Class08
Class09 -- Class10

```

engine can be dot, circo, neato, osage twoapi

```dot {"engine":"dot"}
digraph G {
  D [shape=box];
  A [label="this is\n2line", shape=box, color=lightblue, style=filled, fontcolor=red ]
  C [shape=polygon, sides=3]
  A -> B [style=dotted, label="abc"];
  A -> C [color=blue, style=bold];
  A -> D ;
  B -> B1;
  B -> B2;
}
```

AAAA

```dot {"engine":"neato"}
digraph G {
  A -> B ;
  A -> C ;
  A -> D ;
  B -> B1;
  B -> B2;
}
```



```puml
@startsalt
{+
{* File | Edit | Source | Refactor
 Refactor | New | Open File | - | Close | Close All }
{/ <b>General</b> | Fullscreen | Behavior | Saving }
{
	{ Open image in: | ^Smart Mode^ }
.
	[X] Smooth images when zoomed
	[X] Confirm image deletion
	[ ] Show hidden images
}
.
[Close]
}
@endsalt
```
# 2. Section 2

Text attributes _italic_, *italic*, __bold__, **bold**, `monospace`.

Horizontal rule:

___

## 2.1. Sub Section abc

\[
\sqrt{x^2+1}  
\]

| Header One     | Header asxasasasas     |
| :------------- | :-------------       |
| Item One       | Item Two               |
| Item One       | Item Two asdasas              |
| Item One       | Item Two               |
| Item One       | Item Two               |
| Item One       | Item Two               |

**asas**
*ascascas*


```
asasas
```



Bullet list:

  * apples
  * oranges
  * pears

Numbered list:

  1. apples
  2. oranges
  3. pears

A [link](http://example.com).

# References

[^1]: http://example.com/ "Title Ref 1"
[^2]: http://example.com/ "Title Ref 2"



[3]: http://www.google.com/ "Title Ref 3"