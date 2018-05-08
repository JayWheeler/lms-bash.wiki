### lmsDynn_Set  
____  

<dl>
  <dt>lmsDynn_Set</dt>
    <dd>Set the value of the specified field.</dd>
</dl>  

____  

**Description**  

    lmsDynn_Set field value  

<ul>
  Set the value of the specified field.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>field</dt>
      <dd>the name of the field</dd>
    <dt>value</dt>
      <dd>the field's value</dd>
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

    lmsDynn_Set "load" "testfile.dat"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynn_Set failed ($errorCode)."
        exit $errorCode
     }


The script above will store the value "testfile.dat" in the array element "load" of *lmsdyna_currentArray*.  

____  

