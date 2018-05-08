### lmsDynnInit  
____  

<dl>
  <dt>lmsDynnInit</dt>
    <dd>Initialize/Reset the specified dynaNode iterators.</dd>
</dl>  

____  

**Description**  

    lmsDynnInit name  

<ul>
  Initialize/Reset the specified dynaNode iterators.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>the name of the array being iterated</dd>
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

    lmsDynnInit testArray 
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnInit failed ($errorCode)."
        exit $errorCode
     }


The script above will initialize/re-initialize _testArray_ iterators.  

____  

