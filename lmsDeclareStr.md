### lmsDeclareStr  
____  

<dl>
  <dt>lmsDeclareStr</dt>
    <dd>Creates a global string variable and sets it's value.</dd>
</dl>  

____  

**Description**  

    lmsDeclareStr name value  

<ul>
  Creates a global string variable and sets it's value.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>parameter name</dd>
    <dt>value</dt>
      <dd>parameter value</dd>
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

    lmsDeclareStr "name" "mary"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDeclareStr failed ($errorCode)."
        exit $errorCode
     }


The script above will set the value of "name" with the value "mary".  

____  

