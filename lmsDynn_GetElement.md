### lmsDynn_GetElement  
____  

<dl>
  <dt>lmsDynn_GetElement</dt>
    <dd>Returns the current iterator <i>Key</i> and <i>Value</i>.</dd>
</dl>  

____  

**Description**  

    lmsDynn_GetElement key value  

<ul>
  Returns the current iterator <i>Key</i> and <i>Value</i>.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>key</dt>
      <dd>location to store the key name</dd>
    <dt>value</dt>
      <dd>location to store the key value</dd>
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

    declare key
    declare value
    
    lmsDynn_GetElement key value
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynn_GetElement failed ($errorCode)."
        exit $errorCode
     }


The script above will store the current array index in _key_ and the associated value in _value_.  

____  

