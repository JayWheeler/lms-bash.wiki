### lmsDynaNew  
____  

<dl>
  <dt>lmsDynaNew</dt>
    <dd>Create a new dynamic array.</dd>
</dl>  

____  

**Description**  

    lmsDynaNew name type  

<ul>
  Create a new dynamic array.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>new array name</dd>
    <dt>type</dt>
      <dd>array type - 'a' ==> sequential, 'A' ==> associative</dd>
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

    lmsDynaNew testArray "A"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaNew failed ($errorCode)."
        exit $errorCode
     }


The script above will create an **associative array** named _testArray_.  

____  

