### lmsDynaGetAt  
____  

<dl>
  <dt>lmsDynaGetAt</dt>
    <dd>Get the value stored at a specific index.</dd>
</dl>  

____  

**Description**  

    lmsDynaGetAt name key value  

<ul>
  Get the value stored at a specific index.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>key</dt>
      <dd>array element (index)</dd>
    <dt>value</dt>
      <dd>location to store the value of the indexed item</dd>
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
    
    lmsDynaGetAt testArray "load" value
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaGetAt failed ($errorCode)."
        exit $errorCode
     }


The script above will copy the data with the index "load" in _testArray_ to _value_.  

____  

