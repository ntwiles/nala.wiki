Welcome to the nala-rust wiki!

## This Wiki
This wiki is meant to be an exhaustive reference for Nala's features. For a quick look at how nala works, see the `examples` directory in the project repo.

## Language Overview

#### Expressions in Nala

Everything is an expression in Nala, including "statements" like assignment operations. Some expressions resolve 
to values of type [[Void|Void Type]] though, which cannot be assigned.

A function returns the result of the first "uncaptured" expression, which is an expression which resolves to any type other than `Void`. A function always returns the result of the last expression it reaches in execution, regardless of its type. 

