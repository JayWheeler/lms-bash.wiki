### lmsDynaCount  
____  

<dl>
  <dt>lmsDynaCount</dt>
    <dd>Get a count of the number of elements in the array.</dd>
</dl>  

____  

**Description**  

    lmsDynaCount name count  

<ul>
  Get a count of the number of elements in the array.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>count</dt>
      <dd>location to store the count.</dd>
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

    declare count=0
    
    lmsDynaCount "testArray" count
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaCount failed ($errorCode)."
        exit $errorCode
     }


The integer number of elements in _testArray_ are returned in the variable _count_.  

____  

