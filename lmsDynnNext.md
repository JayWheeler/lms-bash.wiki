### lmsDynnNext  
____  

<dl>
  <dt>lmsDynnNext</dt>
    <dd>Move the iterator to the next key.</dd>
</dl>  

____  

**Description**  

    lmsDynnNext name  

<ul>
  Move the iterator to the next key.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of the array being iterated</dd>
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

    lmsDynnNext testArray
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnNext failed ($errorCode)."
        exit $errorCode
     }


The script above will advanced the iterator for _testArray_ to the next item.  

____  

