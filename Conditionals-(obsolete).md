**Obsolete**: Please use the [Choose](Choose) formatter instead.


# Conditional Formatting Syntax

The `ConditionalFormatter` provides an easy way to output text based on an argument's value. 

This can be used to specify text based on **gender**, **past/present/future dates**, **boolean values**, **empty strings**, **`null` values**, or even **complex numeric comparisons**.

## Examples 

Each data type has its own logic.  Here are some examples:

**Any Enum**: The choice is made based on the Enum's numeric value:  

    // Assuming the following Enum: Gender{Male=0, Female=1}
    Smart.Format("User is {Gender:male|female} and {Gender:he|she} is logged in.", new{Gender});

**DateTime**: Either `past|future` or `past|present|future`

    Smart.Format("Episode {AirDate:aired|airs} on {AirDate}", new{AirDate});
    Smart.Format("Episode {AirDate:aired {}|airs today|airs on {}}", new{AirDate});

**Boolean**: `true|false`

    Smart.Format("User {LoggedIn:is|is not} logged in", new{LoggedIn});

**Strings**: `not empty|null or empty`

    Smart.Format("Phone number {Phone:{}|is not set}", new{Phone});

All other **objects**: `not null|null`

    Smart.Format("Address {Address:{Street}, {City}, {State} {Zip}|is not set}", new{Address});

## Complex Conditional Syntax

**Integer**, **decimal**, or any other **numeric** values can use the Complex Conditional syntax:

    Smart.Format("{Age::<1?Baby|>=1&<4?Toddler|>=4&<=9?Child|=10/=11/=12?Pre-Teen|<18?Teenager|<20?Young Adult|<20/<=24&<25?Early Twenties|>55&<100?Senior Citizen|>100?Crazy Old|Adult}", new{Age});

The syntax follows this pattern:  

    (condition) ? (result) | (condition) ? (result) | ... | (default)

Conditions are executed in left-to-right order and can contain the following operators:

    <, <=, =, !=, >=, >      (comparison symbols)
    &, /                     (and, or)

