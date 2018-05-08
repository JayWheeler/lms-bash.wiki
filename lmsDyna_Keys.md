### lmsDyna_Keys  
____  

<dl>
  <dt>lmsDyna_Keys</dt>
    <dd>Get the keys as a list from currentArray.</dd>
</dl>  

____  

**Description**  

    lmsDyna_Keys keys  

<ul>
  Get the keys as a list from currentArray.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>keys</dt>
      <dd>location to store the string representation of an array's keys</dd>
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
    
    declare keys=""
    
    lmsDyna_Keys keys
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDyna_Keys failed ($errorCode)."
        exit $errorCode
     }


The script above will store a string (list) of keys from _testArray_ in the variable named _keys_.  

____  

