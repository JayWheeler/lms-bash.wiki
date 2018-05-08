### lmsDyna_Count  
____  

<dl>
  <dt>lmsDyna_Count</dt>
    <dd>Get a count of the number of elements in <i>lmsdyna_currentArray</i>.</dd>
</dl>  

____  

**Description**  

    lmsDyna_Count count  

<ul>
  Get a count of the number of elements in <i>lmsdyna_currentArray</i>.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>count</dt>
      <dd>number of elements in the current array</dd>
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
    
    lmsDynaRegistered "testArray" 
    [[ $? -eq 0 ]] ||
     {
        echo "lmsDynaRegistered failed (2)."
        exit 2
     }
    
    lmsDyna_Count count
    [[ $? -eq 0 ]] ||
     {
        echo "lmsDyna_Count failed (1)."
        exit 1
     }


The script above will return the number of elements in the current array, **lmsdyna_currentArray**.  

____  

