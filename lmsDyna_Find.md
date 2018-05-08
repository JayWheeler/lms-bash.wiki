### lmsDyna_Find  
____  

<dl>
  <dt>lmsDyna_Find</dt>
    <dd>Search for requested value and return it's index.</dd>
</dl>  

____  

**Description**  

    lmsDyna_Find value index  

<ul>
  Search for requested value and return it's index.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>value</dt>
      <dd>value to find</dd>
    <dt>index</dt>
      <dd>Location to store the index of the requested value.</dd>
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

    lmsDynaRegistered "testArray" 
    [[ $? -eq 0 ]] ||
     {
        echo "lmsDynaRegistered failed (2)."
        exit 2
     }
    
    declare key=0
    
    lmsDyna_Find "testfile.dat" key
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDyna_Find failed ($errorCode)."
        exit $errorCode
     }


The script above will search the **currentArray** for the _value_ "testfile.dat" and returns the _key_ (index) of the value, then returns 0.  Returns non-zero if not found, or on error.

____  

