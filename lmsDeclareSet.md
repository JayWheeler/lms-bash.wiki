### lmsDeclareSet  
____  

<dl>
  <dt>lmsDeclareSet</dt>
    <dd>Sets the value of a global variable.</dd>
</dl>  

____  

**Description**  

    lmsDeclareSet name value  

<ul>
  Sets the value of a global variable.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of global variable</dd>
    <dt>value</dt>
      <dd>value to set</dd>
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

    lmsDeclareSet "name" "mary"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDeclareSet failed ($errorCode)."
        exit $errorCode
     }


The script above will set the value of _name_ to _mary_.  

____  

