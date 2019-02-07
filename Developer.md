## Custom Attributes
A number of Custom Attributes have been defined in the CustomAttributes.cs file. These attributes give specific directions to some APIs, classes and methods. All of the attributes assume that the method in question extends one of the BaseTemplate classes. The attributes are listed below:

### # LowerCase
Applied to a DTO property. This means that any input to this field will be transformed to Lower Case by the Sanitizer. 

### # UpperCase
Applied to a DTO property. This means that any input to this field will be transformed to Upper Case by the Sanitizer. 

