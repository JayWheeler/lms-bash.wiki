### lmsDyna_Get  
____  

<dl>
  <dt>lmsDyna_Get</dt>
    <dd>Get the contents of the currentArray.</dd>
</dl>  

____  

**Description**  

    lmsDyna_Get content  

<ul>
  Get the contents of the currentArray.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>content</dt>
      <dd>location to place the string of <i>values</i></dd>
    <dt>pValue</dt>
      <dd>(optional) parameter value</dd>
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
    
    declare content
    
    lmsDyna_Get content
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDyna_Get failed ($errorCode)."
        exit $errorCode
     }


The script above will store a string of values from the **currentArray** in _content_.  

____  

