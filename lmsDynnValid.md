### lmsDynnValid  
____  

<dl>
  <dt>lmsDynnValid</dt>
    <dd>Return true if the iterator index is valid.</dd>
</dl>  

____  

**Description**  

    lmsDynnValid name valid  

<ul>
  Add input parameter name and (optional) value.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>valid</dt>
      <dd>location to store the result (1 = valid, 0 = not)</dd>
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

    declare valid=0
    
    lmsDynnValid testArray valid
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnValid failed ($errorCode)."
        exit $errorCode
     }


The script above will check the current iterator index for _testArray_ and return the result (1 = valid, 0 = invalid) in _valid_.  

____  

