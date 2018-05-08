### lmsDynnToStr  
____  

<dl>
  <dt>lmsDynnToStr</dt>
    <dd>Create a printable string representation of the node arrays.</dd>
</dl>  

____  

**Description**  

    lmsDynnToStr name string  

<ul>
  Create a printable string representation of the node arrays.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>the name of the array parent</dd>
    <dt>string</dt>
      <dd>location to store the generated string</dd>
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

    declare string=""
    
    lmsDynnToStr testArray string
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnToStr failed ($errorCode)."
        exit $errorCode
     }


The script above will store a string representation of the iterated dynamic array _testArray_ in _string_.  

____  

