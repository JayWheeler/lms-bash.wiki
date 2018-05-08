### lmsDynaKeys  
____  

<dl>
  <dt>lmsDynaKeys</dt>
    <dd>Location to store the string representation of an array's keys.</dd>
</dl>  

____  

**Description**  

    lmsDynaKeys name keys  

<ul>
  Location to store the string representation of an array's keys.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>keys</dt>
      <dd>Location to store the string representation of an array's keys.</dd>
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

    declare keys
    
    lmsDynaKeys testArray keys
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaKeys failed ($errorCode)."
        exit $errorCode
     }


The script above will copy the array indexes from _testArray_ to the _keys_ list (string).  

____  

