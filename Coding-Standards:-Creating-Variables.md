Hello. Here you will learn how to declare all types of variables used in IC-Drilldown code.  

Here are the variable types, how to declare then, used and what they are used for  

type| declaration | usage
:-- | :-- | :--
string | myVar$ | a chain of ascii characters, typically a name, word, phrase, label, filepath, etc.
boolean | myVar As Boolean | True or False, used for logical indicators
double| myVar# | a discreet number, with 15 digits of precision. Typically used for representing results of calculations, pixel positions on the screen, factors and multipliers. Used when long is not big enough
long | myVar& | a quantized number, that you are not sure how big it will be. Also used for color values.
byte | myVar As Byte | a quantized number, that you for sure know will be small, typical for counters
variant | myVar As Variant | a not-type. It takes anything, so use this only for results you don't know what will be, and special array structures.

__Some FAQ you may have so far.__

__Q__ | Why do some types have a shortcut for declaration and others do not?   
__A__ | VBA enables to have shortcut in declaration for those types only.  

__Q__ | Why use declaration shortcuts?  
__A__ | Because they save space and are faster to type  

__Q__ | How come no one posting VBA solutions use shortcuts?  
__A__ | Because they are old farts who get stuck in conventions or try anything new or read.

When declaring variables, please __do not__ do this.

Dim i As Long  
Dim j As Long  
Dim k As Long  
Dim r As Long  
Dim s As Long  

__Do this instead__ - it is so much easier to read and write, and takes up a lot less space.

__Dim i&, j&, k&, r&, s&__

We use types because they are efficient memory containers for the kind of data that you pass to it. If you do not declare the type of a variable, it will be a Variant and not be memory-efficient. Memory is measured in # of bits or bytes. A byte is a series of 8 bits. A bit is an on/off switch.
This is what a byte looks like with all 8 bits off | __00000000__  
This is what a byte looks like with all 8 bits on  | __11111111__  
For numerics, each bit on is equivalent to summing 2 to the power of the bit position (base 0) to the total. For example: __11111111 = 1+2+4+8+16+32+64+128 = 255__ and also __00000000 = 0+0+0+0+0+0+0+0 = 0__

The smallest addressable memory slot in a physical memory scheme is 1 byte. Some data types have to use more bytes than they need the bits for some reason. Color codes as longs would need at least 3 bytes to get the 2x 0-255 RGB values in a memory address.
Here is the memory usage of each type, and the limitations of assigning data to them.

type| size | limitations
:-- | :-- | :--
string | 1 byte per char | < 2 billion characters. The longest strings used in IC Drilldown are SQL scripts.
boolean | 2 bytes | True or False, or results of numeric comparisons
double| 8 bytes (64 bit) | we're not doing chemistry or astronomy calculations, so stay between -1E100 and 1E100 please
byte | 1 byte | 0 to 255 (2^0+2^1+...+2^7), hence the explanation in above paragraph. Cannot be negative.
long | 4 bytes (32 bit) | -2,147,483,648 to 2,147,483,647 (2^0+2^1+...+2^30)
variant | 16-22+ bytes | no limit

There are some data types not listed here, mainly because they are not needed/used.

As you can see, avoid strings and variants if you don't need to use them. All of LM uses laptops with bottlenecked physical memory. If we limit memory requirements with good coding of data structures, we will get less swaps to page memory, better performance, and happier users.

**SOME CUSTOMS, GOOD AND BAD**

* **BAD** - When searching for solutions online, often you will see the type name in the variable like below, as a reminder of what type it is when reusing it while building the method.  
  Dim lngMyVar as Long  
This is not done in this project, because it is redundant and takes up space. The type of the variable should be apparent by its own declaration. Please do this instead:  
  Dim MyVar&  

* **BAD** - Avoid using Byte unless absolutely clear its bounds will not exceed the limit. Also avoid using Byte when needing to perform math operations with it other than +1.  


* **BAD** - Do not use multiple lines for multiple declarations when you don't have to:    
  Dim R&  
  Dim C as byte  
  Dim i&  
  Dim j&  
  Dim k&  

* **GOOD** - Chain simple declarations on the same line, or those which can be grouped:    
  Dim R&, C as byte, Dim i&, Dim j&, Dim k&  
  Dim ser as Series, cht as Chart, sht as Worksheet  

* **GOOD** - When declaring counters or bounds, use very short words or letters. A counter for rows and columns can be declared as R and C respectively. Indexes through arrays can be declared as i, j, k, etc. Stored bounds for arrays can be declared as LB and UB. When looping through chart series points, use P, pt, or Pts. In general, use variables that make sense for representing these values.  

* **GOOD** - When declaring references to objects, use a generic name that reflects what is being defined, without duplicating the spelling of the type. Examples are as follows:  
  Dim Anchor as Range  
  Dim ser as Series  
  Dim cht as Chart  
  Dim Tile as Summary_Tile  
  Dim Axs as Axis  

The bottom line is, keep the variable name short and sweet.

