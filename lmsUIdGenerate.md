### lmsUIdGenerate  
____  

<dl>
  <dt>lmsUIdGenerate</dt>
    <dd>Generate an unique identifier of specified length.</dd>
</dl>  

____  

**Description**  

    lmsUIdGenerate varName idLength  

<ul>
  Generate an unique identifier of specified length.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>varName</dt>
      <dd>place to store the result</dd>
    <dt>idLength</dt>
      <dd>length (characters) of id</dd>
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

    declare uid
    declare len=8
    
    lmsUIdGenerate uid $len
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsUIdGenerate failed ($errorCode)."
        exit $errorCode
     }  


The script above will generate a unique identifier (in the realm of the executing application) of 8 chracters, returned in _uid_.  

____  

