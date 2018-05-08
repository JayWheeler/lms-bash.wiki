### lmsDynnDestruct  
____  

<dl>
  <dt>lmsDynnDestruct</dt>
    <dd>Delete the iteration arrays of the array being iterated.</dd>
</dl>  

____  

**Description**  

    lmsDynnDestruct name  

<ul>
  Delete the iteration arrays of the array being iterated.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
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

    lmsDynnDestruct testArray
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnDestruct failed ($errorCode)."
        exit $errorCode
     }


The script above will unset all iteration arrays used in the iteration of _testArray_.   

____  

