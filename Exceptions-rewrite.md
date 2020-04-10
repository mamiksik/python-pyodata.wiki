# Group 1 - _Invalid_ operation
### PyODataModelError
* Cannot access this association. An error occurred during parsing association metadata due to that annotation has been omitted.
* Cannot access this type. An error occurred during parsing type stated in xml({self.name}) was not found, therefore it has been replaced with NullType.
Cannot replace {0} of {1} by {2}
{0} cannot be the type of {1}


#Group 2 - Invalid input
### PyODataException
* Cannot encode value {} without complex type information
* Cannot decode value {} without complex type information
* Bad format: invalid list value {}
* Bad format: invalid list value {}

### PyODataModelError
Malformed value {0} for primitive Edm type. Expected format is {1}'value'
Malformed value {0} for primitive Edm type. Expected format is /Date(value)/
Cannot decode datetime from value {}.
Cannot decode datetime from value {}.
Scale value ({}) must be less than or equal to precision value ({})


# Group 3 - type error:
### PyODataModelError
Cannot convert value of type {} to literal. Datetime format is required.