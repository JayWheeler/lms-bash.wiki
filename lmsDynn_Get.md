### lmsDynn_Get  
____  

<dl>
  <dt>lmsDynn_Get</dt>
    <dd>Get the specified value from <i>lmsdyna_currentArray</i>.</dd>
</dl>  

____  

**Description**  

    lmsDynn_Get field value  

<ul>
  Get the specified value from <i>lmsdyna_currentArray</i>.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>field</dt>
      <dd>name of the field</dd>
    <dt>value</dt>
      <dd>location to store the value of the specified field</dd>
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

    declare value=""
    
    lmsDynn_Get "load" value
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynn_Get failed ($errorCode)."
        exit $errorCode
     }


The script above will copy the value at array index "load" in *lmsdyna_currentArray* to _value_.  

____  

