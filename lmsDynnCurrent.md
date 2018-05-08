### lmsDynnCurrent  
____  

<dl>
  <dt>lmsDynnCurrent</dt>
    <dd>Return the current iterator index.</dd>
</dl>  

____  

**Description**  

    lmsDynnCurrent name index  

<ul>
  Return the current iterator index.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of the array being iterated</dd>
    <dt>index</dt>
      <dd>location to store the value of the current iterator index</dd>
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

    declare index=0
    
    lmsDynnCurrent testArray index
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnCurrent failed ($errorCode)."
        exit $errorCode
     }


The script above will store the current iterator for _testArray_ in _index_.  

____  

