# Numeric Edit
MFC CEdit derived control to input only numeric values.
The control filters any invalid character and prevent the user to enter invalid or badly formatted numbers.
Numbers can be inserted in exponential format.

## AttachEdit
Use this function to subclass from a standard Edit Control resource, specifying control's ID and parent window.
You have to call this function prior to any other call.

## SetData
Use this function to set data in the control. Data is usually specified as double but it also possible to pass a string.
Do not use SetWindowText directly, use this function instead.

## GetData
Use this function to get double or float value. You can then cast this value to any type you need.
Avoid using GetWindowText directly unless you need the raw value entered by the user (without any check).

## Set/Get/NegativeInput
Default is TRUE.
Use this function to let or do not let the user enter negative numbers.

## Set/Get/DecimalInput
Default is TRUE.
Use this function to let or do not let the user enter decimal numbers.

## Set/Get/DefaultValue
Default is 0.0
Use this function to set the default value used when the control's text is left blank by the user.

## Set/Get/FormatString
Default is "%g"
Use this function to set the desired format. Format string is used only when setting the value through SetData function.

## SetMaxValue
Default is HUGE_VAL.
Use this function to set the maximum allowed value.

## SetMinValue
Default is -HUGE_VAL.
Use this function to set the minimum allowed value.
