### lmsDynaRegistered  
____  

<dl>
  <dt>lmsDynaRegistered</dt>
    <dd>Checks that the array name is a registered array.</dd>
</dl>  

____  

**Description**  

    lmsDynaRegistered name  

<ul>
  Checks that the array name is a registered array.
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


The script above will return 0 if _testArray_ is registered, 1 if not.  

____  

