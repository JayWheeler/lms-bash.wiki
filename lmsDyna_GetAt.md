### lmsDyna_GetAt  
____  

<dl>
  <dt>lmsDyna_GetAt</dt>
    <dd>Get the value stored at a specific index in currentArray.</dd>
</dl>  

____  

**Description**  

    lmsDyna_GetAt key value  

<ul>
  Get the value stored at a specific index in currentArray.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>key</dt>
      <dd>array element to get</dd>
    <dt>value</dt>
      <dd>location to store the result</dd>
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

    lmsDynaRegistered "testArray" 
    [[ $? -eq 0 ]] ||
     {
        echo "lmsDynaRegistered failed (2)."
        exit 2
     }
    
    declare value=""
    
    lmsDyna_GetAt "load" value
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDyna_GetAt failed ($errorCode)."
        exit $errorCode
     }


The script above will lookup the index "load" in **currentArray** and store the value in the _value_ variable.  

____  

