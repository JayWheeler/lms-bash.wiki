### lmsDyna_SetAt  
____  

<dl>
  <dt>lmsDyna_SetAt</dt>
    <dd>Update the currentArray index by position.</dd>
</dl>  

____  

**Description**  

    lmsDyna_SetAt key value  

<ul>
  Update the currentArray index by position.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>key</dt>
      <dd>element in the currentArray to store <i>value</i>.</dd>
    <dt>pValue</dt>
      <dd>the value to store</dd>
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

    lmsDynaRegistered "testArray" 
    [[ $? -eq 0 ]] ||
     {
        echo "lmsDynaRegistered failed (2)."
        exit 2
     }
    
    lmsDyna_SetAt "name" "mary"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDyna_SetAt failed ($errorCode)."
        exit $errorCode
     }


The script above will set the index "name" with the value "mary" to the **currentArray**.  

____  

