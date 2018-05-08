### lmsDynaType  
____  

<dl>
  <dt>lmsDynaType</dt>
    <dd>Return the type of a registered array.</dd>
</dl>  

____  

**Description**  

    lmsDynaType name type  

<ul>
  Return the type of a registered array.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>type</dt>
      <dd>location to put the array type</dd>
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

    declare type=""
    
    lmsDynaType testArray type
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaType failed ($errorCode)."
        exit $errorCode
     }


The script above will return the type of the array named _testArray_ in the variable named _type_ and return 0 if the array exists.  

____  

