## Word Choice    
Do not use names that require case sensitivity to be distinguished.   
Avoid using class names that duplicate heavily used namespaces such as the System, Collections, Forms, IO namespaces.    
Avoid using abbreviations in identifiers. Example: UI should be UserInterface.    

## Namespaces    
Namespaces are generally named using company name followed by product or technology name, for example Microsoft.Office.    
Do prefix namespaces with your company name or student id (use S123456)    
Do use Pascal Case and separate logical components using periods for example Murray.Services.CatalogueServices.     
Do use plural namespace names where appropriate. Example: System.Collections for plural use vs. System.Collections.Generic    
Do not have namespaces and classes with the same name     

## Classes    
Do use nouns or noun phrases
Avoid using abbreviations
Do not use any prefixes
Do not use underscores

## Interfaces
Do use nouns, noun phrases, or adjectives describing behaviour    
Avoid using abbreviations    
Do prefix with the letter I    
Do not use underscores    
Do name standard implementation classes and interfaces similarly, for example IComponent and Component.     

## Enumerations   
Avoid using abbreviations   
Do not use Enum, or any other, suffix    
Do use singular names   
Do use plural name for bit fields     
Do' use the Flags attribute if the numeric values are meant to be ORed together    
Do not use enumerations for open sets such as product version, etc.     

## Static Members
Do name static members with noun, noun phrases, or abbreviations for nouns.     
Do not use any prefixes     

## Parameters
Do use descriptive names such that the parameter's name and type clearly identify its purpose    
Do not use prefixes    
Methods    
Do use verbs or verb phrases    
Do not use get and set methods, use properties    

## Properties
Do use nouns or noun phrases   
Do consider using the same name as the property type where appropriate, eg. Color property of type Color enumeration   
Do use indexers to access elements within a container    

## Events   
Do consider naming events with a verb    
Do use a EventHandler suffix for delegates used for event handling     
Do use two parameters named sender and e. The sender is an object that references the object that raised the event. The e parameter contains additional event argument information.     
Do use a EventArgs suffix for event argument classes such as MouseEventArgs.    

## Code Documentation
All non-private members must include XML documentation.

## Type headers
This applies to classes, interfaces, delegates, enumerations, and structures written in C# and Visual Basic .NET.

Public types must include a concise summary that outlines the purpose and use of the type. This should be followed by detailed remarks that describe the function and use of the type. This documentation should aim to include everything a user will need to write code that make use of the type. Sample code may be included in a example section.

## Method headers
All public and protected methods should include an XML comment that includes at least the summary, param, and returns entries. It is strongly recommended that methods include exception tags for exceptions that are expected to be thrown as there is no other way for developers to find this information.

### **while**
The while statement should have the following form:

    while (condition)
    {
        statements;
    }
**for**    

    for (int i = initial; i < max; i++)
    {
        statements;
    }    
**do**     

    do
    {
        statements;
    }
    while (condition);

**if**
The if statement does not require braces where there is a single statement.

    if (condition)
        statement;
 
    //or
 
    if (condition)
    {
         statements;
    }
    if (condition)
         statement;
    else
         statement;
 
    //or
 
    if (condition)
    {
        statements;
    }
    else
    {
        statements;
    }
    if(condition)
        statement;
    else if(condition)
        statement;
    else
        statement;
 
    //or
 
    if (condition)
    {
        statements;
    }
    else if (condition)
    {
        statements;
    }
    else
    {
        statements;
    }
**switch**

    switch (int_expression)
    {
        case int_value_1:
             statement_1;
             statement_2;
             break;
        case int_value_2:
             statements;
             break;
        ...
        default:
        statements;
     }
**exception handling**

    try
    {
        statements;
    }
    catch (exception_class name)
    {
         statements;
    }

If the catch does nothing, treat it like an empty method body, i.e. {} ne comments
Do put short comments on the same line as the code they describe.

## Statement Layout
**Operators**
The operators (+ - =) and the relational operators (== != etc) require a space on either side. The multiplicative operators (* / %) usually have a space on either side. There are circumstances when, to improve readability, some of these spaces are omitted.

**Continuation**
When a statement that is already indented exceeds 80 characters, the statement should be split over more than one line and the continuation lines should be indented by more than the indentation quantum.

The split should be before or after an operator. Preferably align similar parts of expressions under one another.

## Forbidden
The following are forbidden.

goto, ++, -- and = within expressions

## Visibility
Features of classes should have specified visibility (public/private/protected/internal(friend in Visual Basic.NET)/protected internal (protected friend in Visual Basic .NET) as appropriate. Instance variables should be private (use protected properties).

A class is marked as public only when necessary.