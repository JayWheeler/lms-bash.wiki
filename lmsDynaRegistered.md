### lmsDynaRegistered  
____  

<dl>
  <dt>lmsDynaRegistered</dt>
    <dd>Makes the specified array the currentArray and restores working variables.</dd>
</dl>  

____  

**Description**  

    lmsDynaRegistered name  

<ul>
  Makes the specified array the currentArray and restores working variables.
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

    lmsDynaRegistered "testArray"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaRegistered failed ($errorCode)."
        exit $errorCode
     }


If _testArray_ is registered, the script above will make _testArray_ the current array, restore working values for _testArray_, and return 0, returns 1 if not registered.  

____  

