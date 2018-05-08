### lmsDyna_DeleteAt - NOT READY FOR USE
____  

<dl>
  <dt>lmsDyna_DeleteAt</dt>
    <dd>Deletes the item at the specified key.</dd>
</dl>  

____  

**Description**  

    lmsDyna_DeleteAt key  

<ul>
  Deletes the item at the specified _key_.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>key</dt>
      <dd>key to delete from the current array</dd>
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
    
    lmsDyna_DeleteAt key
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDyna_DeleteAt failed ($errorCode)."
        exit $errorCode
     }


The script above will delete the specified _key_ and it's associated value from the current array, **lmsdyna_currentArray**.  

____  

