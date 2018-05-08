### lmsDynaFind  
____  

<dl>
  <dt>lmsDynaFind</dt>
    <dd>Search for requested value and return it's index.</dd>
</dl>  

____  

**Description**  

    lmsDynaFind name value index 

<ul>
  Search for requested value and return it's index.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>value</dt>
      <dd>array value</dd>
    <dt>index</dt>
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

    declare findKey=0
    
    lmsDynaFind testArray "load" findKey
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaFind failed ($errorCode)."
        exit $errorCode
     }


The script above will search _testArray_ for the _value_ "load" and return the location in _findKey_. Returns non-zero if not found or an error occurs. 

____  

