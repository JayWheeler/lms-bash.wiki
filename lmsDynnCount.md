### lmsDynnCount  
____  

<dl>
  <dt>lmsDynnCount</dt>
    <dd>Get the number of items in the array being iterated.</dd>
</dl>  

____  

**Description**  

    lmsDynnCount name count  

<ul>
  Get the number of items in the array being iterated.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>count</dt>
      <dd>location to store the integer # of elements</dd>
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
    
    lmsDynnCount testArray count
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnCount failed ($errorCode)."
        exit $errorCode
     }


The script above will store the size (number of elements) of _testArray_ in _count_.  

____  

