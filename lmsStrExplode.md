### lmsStrExplode  
____  

<dl>
  <dt>lmsStrExplode</dt>
    <dd>Explodes a string into an array of lines split at the specified separator.</dd>
</dl>  

____  

**Description**  

    lmsStrExplode string separator copy  

<ul>
  Explodes a string into an array of lines split at the specified separator.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>string</dt>
      <dd>string to explode</dd>
    <dt>separator</dt>
      <dd>(optional) parameter-option separator, defaults to ' '</dd>
    <dt>copy</dt>
      <dd>(optional) location (array) to copy the exploded data</dd>
      <dd>puts copy in *lmsstr_Exploded* if this field is empty</dd> 
  </dl>
</ul>  

____  

**Returns**  

<ul>
  <dl>
    <dt>lmsResult</dt>
      <dd>0 = no errors<br>
          non-zero = error code</dd>
  </dl>
</ul>  

____  

**Example(s)**  

	declare -A fields=()
	
    lmsStrExplode "load=testfile.dat" "=" fields
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsStrExplode failed ($errorCode)."
        exit $errorCode
     }


The script above will split the string "load=testfile.dat" into two strings using "=" as a separator and return the results in the array _fields_:  

    fields[0]=name
    fields[1]=testfile.dat  
    
.  

____  

