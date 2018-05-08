### lmsDynnKey  
____  

<dl>
  <dt>lmsDynnKey</dt>
    <dd>Return the current iterator key.</dd>
</dl>  

____  

**Description**  

    lmsDynnKey name key  

<ul>
  Return the current iterator key.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of the array being iterated</dd>
    <dt>key</dt>
      <dd>location to store the mapped value of the current iterator index</dd>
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
    
    lmsDynnKey testArray key
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnKey failed ($errorCode)."
        exit $errorCode
     }


The script above will store the current iterator key for _testArray_ in _key_.  

____  

