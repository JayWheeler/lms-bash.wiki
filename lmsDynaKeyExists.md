### lmsDynaKeyExists  
____  

<dl>
  <dt>lmsDynaKeyExists</dt>
    <dd>Returns 0 if the Key is valid, 1 if not.</dd>
</dl>  

____  

**Description**  

    lmsDynaKeyExists name key  

<ul>
  Returns 0 if the Key is valid, 1 if not.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>key</dt>
      <dd>key value</dd>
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

    lmsDynaKeyExists testArray "load"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaKeyExists failed ($errorCode)."
        exit $errorCode
     }


The script above will return 0 if the _key_ "load" exists in _testArray_.  

____  

