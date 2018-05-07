### lmsDeclareArrayEl  
____  

<dl>
  <dt>lmsDeclareArrayEl</dt>
    <dd>Adds an element to a (global) associative array variable.</dd>
</dl>  

____  

**Description**  

    lmsDeclareArrayEl parent name value 

<ul>
  Adds an element to a (global) associative array variable.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>parent</dt>
      <dd>global array variable</dd>
    <dt>name</dt>
      <dd>element name or index number</dd>
    <dt>value</dt>
      <dd>value to set</dd>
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

	declare key=0
	declare value=22
	
    lmsDeclareArrayEl "myArray" $key $value
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDeclareArrayEl failed ($errorCode)."
        exit $errorCode
     }


The script above will add the index _$key_ with the value _$value_ to the dynamic array _myArray_.  

____  

