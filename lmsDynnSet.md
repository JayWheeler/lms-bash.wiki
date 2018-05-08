### lmsDynnSet  
____  

<dl>
  <dt>lmsDynnSet</dt>
    <dd>Set the specified dynaNode field.</dd>
</dl>  

____  

**Description**  

    lmsDynnSet nodeName field value 

<ul>
  Set the specified dynaNode field.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>nodeName</dt>
      <dd>the name of the dynamic array to create</dd>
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

    lmsDynnSet testArray "load" "testfile.dat"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnSet failed ($errorCode)."
        exit $errorCode
     }


The script above will set the value of the key "load" in _testArray_ to "testfile.dat" (i.e. - testArray["load"]="testfile.dat" ).  

____  

