### lmsDynnGet  
____  

<dl>
  <dt>lmsDynnGet</dt>
    <dd>Get the specified dynaNode field value.</dd>
</dl>  

____  

**Description**  

    lmsDynnGet nodeName field value  

<ul>
  Get the specified dynaNode field value.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>nodeName</dt>
      <dd>name of the dynamic array</dd>
    <dt>field</dt>
      <dd>name of the field</dd>
    <dt>value</dt>
      <dd>location to place the value of the specified field</dd>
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

    declare value
    
    lmsDynnGet testArray "load" value
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnGet failed ($errorCode)."
        exit $errorCode
     }


The script above will get a copy of the value in element "load" of _testArray_ and store it in _value_.  

____  

