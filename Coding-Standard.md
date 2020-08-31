# [CODING STANDARD pdf drive link](https://drive.google.com/file/d/1iIJyd7-_jSl6QdmfIxEE1hV1-V7_IuC7/view?usp=sharing)
# Indentation: 

Four spaces should be used as the unit of indentation. The indentation pattern should be consistently followed throughout.

## Example:

Indentation used in a loop construct. Four spaces are used for indentation.

           for    (   int  i  =  0  ;  i  <  numberOfEmployees  ;   ++i   )

           {

           totalWages   +=   employee [ i ] . wages   ; 

           }

***

# Naming Conventions:

## 1. Package Names: 

* Package Names  Typed in lowercase.

##  Example:

## Acceptable:

* javax.sql. 

* java.lang.

* com.newpackage. 

## Not Acceptable:

* Com.newPackage.

* Com.new_Package. 

***

## 2. Class Names: 

* Typed in Camel Case.

## Example:

## Acceptable:

* homePage.

* register.

* landLordPage.

## Not Acceptable:

* demopage.

* Log_Out.

***

## 3. Interface Names:

* Interface Names typed in Upper Camel Case.

## Example:

## Acceptable:

* addNumbers().

* Person.

 ## Not Acceptable:

* 
	
***

## 4. Methods Names:

* Methods names typed in a lower Camel Case.

## Example:

## Acceptable:

* isNull().

* locationListener().

* googleMap.

## Not Acceptable:

* demopage.

* Log_Out. 

***

## 5. Constants: 

* Constants are types in uppercase.

* Constants separated by an underscore.

## Example:

## Acceptable:

* MAX_VALUE.

* MIN_VALUE.

## Not Acceptable:

* Size_number.

* Log_Out .

***
## 6. Variables :

* Variables are typed in lower Camel Case.

## Example: 

## Acceptable:

* phoneNumber.

* birthdate.

* email.

## Not Acceptable: 

* PassWord.

* Logout.

***

# Comments:

## 1. Block Comments: 

Block comments are used to provide descriptions of files, methods, data structures and algorithms. It should be used at the beginning of each file.

Documentation comments delimited by /*…*…*/.

## For Example,

/* 

* Here is a block comment.
 
*/

***

## 2. Single-Line & Trailing Comment: 

Short comments can appear on a single line indented to the level of the code that follows.

Documentation comments delimited by /*…..*/.

## For Example,

if (condition) 

{ 

/* Handle the condition. */ 

}

***

## 3. Commenting Codes:

It can comment out a complete line or only a partial line and it should not be used on consecutive multiple lines for text comments, however, it may be 
used in single or consecutive multiple lines for commenting out sections of code.

## For Example,

Documentation comments delimited by //.

***

## 4. Documentation Comment:

Documentation comments are meant to describe the specification of the code, for developers who might not necessarily have the source code at hand. 

## For Example,

Documentation comments delimited by /**...*/.

***

# Use of Braces:  

Braces should be used to delimit the bodies of conditional statements, control constructs, and blocks of scope.

## Acceptable:

               for   (    int    j  =   0  ;   j  <   maxNum   ;   ++j    )

               { 

               System.out.printf( “Show the Max number’);

               }

## Not Acceptable: 

              for   ( int  j= 0; j < maxNum  ;  ++j ){ 

              System.out.printf( “Show the Max number’);

              }

Braces shall be used even when there is only one statement in the control block.

## Example: 

## Bad:

              if (j == 0) 

              printf (“j is zero.\n”); 

## Better:

             if (j == 0) 

             {

             printf (“j is zero.\n”); 

             }

***

# Member Order:

Member order should be first public members after then protected members and lastly private member.

## For Example,

public static properties

public properties

protected properties

private properties


public constructors

protected constructors

private constructors


static methods

non-static method

***
