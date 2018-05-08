### lmsDynnReload  
____  

<dl>
  <dt>lmsDynnReload</dt>
    <dd>Reload the specified dynaNode iterator.</dd>
</dl>  

____  

**Description**  

    lmsDynnReload name  

<ul>
  Reload the specified dynaNode iterator.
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

    lmsDynnReload testArray
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnReload failed ($errorCode)."
        exit $errorCode
     }


The script above will reload the iterators for _testArray_ if *lmsdyna_dirty* is not 0, or _testArray_ is not the same as *lmsdyna_currentArray*.  

____  

