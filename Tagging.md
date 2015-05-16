In order to specify how fields of a structure should be validated, fields must be tagged with the *validate* tag.

## Syntax

    method_name                    // no parameters, same as method_name()
    method_name()                  // no parameters, same as method_name
    method_name(param1)            // unbounded string parameter, same as ´param1´, results in "param1"
    method_name(´bounded param1´)  // bounded string parameter, results in "bounded param1"
    method_name(´par\´am1´)        // bounded and escaped string parameter, results in "par´am1"
    method_name(param1, param2)    // multiple parameters
    method_name(123, 123.456)      // numeric parameter
    method_name(true, false)       // boolean parameter
    method_name(nil)               // nil parameter
    method_name,other_method_name  // validator method AND operator, same as (method_name AND other_method_name)
    method_name|other_method_name  // validator group OR operator, same as ((method_name) OR (other_method_name))

## Examples

#### Validating

    Value int     `validate:"not_empty,max(10)"`
    Value string  `validate:"empty,regex(^[a-z_]*$),max(64)"`
    Value *string `validate:"not_empty,func"`