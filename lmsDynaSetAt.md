### lmsDynaSetAt  
____  

<dl>
  <dt>lmsDynaSetAt</dt>
    <dd>Update an index by position.</dd>
</dl>  

____  

**Description**  

    lmsDynaSetAt name key value  

<ul>
  Update an index by position.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>key</dt>
      <dd>array location (index) to put the value</dd>
    <dt>value</dt>
      <dd>value to insert</dd>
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

    lmsDynaSetAt testArray "load" "testfile.dat"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaSetAt failed ($errorCode)."
        exit $errorCode
     }


The script above will insert the value "testfile.dat" into _testArray_ at the index defined by "load".  

____  

