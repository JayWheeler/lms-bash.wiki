### lmsDynaUnset  
____  

<dl>
  <dt>lmsDynaUnset</dt>
    <dd>Unset all indexes then unset the array.</dd>
</dl>  

____  

**Description**  

    lmsDynaUnset name  

<ul>
  Unset all indexes then unset the array.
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

    lmsDynaUnset testArray
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaUnset failed ($errorCode)."
        exit $errorCode
     }


The script above will unset each key in the _testArray_ array, then unset the array itself.  

____  

