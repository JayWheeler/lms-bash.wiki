### lmsDeclarePwd  
____  

<dl>
  <dt>lmsDeclarePwd</dt>
    <dd>Creates a global string password variable and sets it's value.</dd>
</dl>  

____  

**Description**  

    lmsDeclarePwd name value  

<ul>
  Creates a global string password variable and sets it's value.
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

    lmsDeclarePwd pwd "xpbZ45.2JJ"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDeclarePwd failed ($errorCode)."
        exit $errorCode
     }


The script above will set the value of the dynamically declared variable _pwd_ to the specified password.  

____  

