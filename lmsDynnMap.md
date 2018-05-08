### lmsDynnMap  
____  

<dl>
  <dt>lmsDynnMap</dt>
    <dd>Map the value in the iterator index and return the indexed value.</dd>
</dl>  

____  

**Description**  

    lmsDynnMap name value key  

<ul>
  Map the value in the iterator index and return the indexed value.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of the array being iterated</dd>
    <dt>value</dt>
      <dd>location to place the value at the mapped iterator key</dd>
    <dt>key</dt>
      <dd>(optional) location to place the iterator key</dd>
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
    declare key
    
    lmsDynnMap testArray value key
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnMap failed ($errorCode)."
        exit $errorCode
     }


The script above will store the current iterated value for _testArray_ in _value_ and (optionally) key in _key_.  

____  

