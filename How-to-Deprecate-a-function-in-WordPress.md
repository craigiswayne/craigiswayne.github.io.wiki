Add this to the function:

```
function your_deprecated_function( $args ){
    _deprecated_function( __FUNCTION__, 'the-version-that-deprecates-this-function', 'your-new-function-name-that-replaces-this-function-if-any' );
    return your_new_function_that_replaces_this_function( $args );
}
```

### Optional
Add the following docblock to your function

```
/**
* A description of the function
*
* @deprecated  the-version-it-was-deprecated
* @see         the function / method that replaces this if any
*
* @param       parameters used by this function
*
* @return      return-type-of-the-function e.g. array, int, bool, void
*/
```