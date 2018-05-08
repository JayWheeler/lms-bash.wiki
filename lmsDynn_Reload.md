### lmsDynn_Reload  
____  

<dl>
  <dt>lmsDynn_Reload</dt>
    <dd>Reload the iterator variables from the iterator arrays.</dd>
</dl>  

____  

**Description**  

    lmsDynn_Reload  

<ul>
  Reload the iterator variables from the iterator arrays.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>None</dt>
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

    lmsDynn_Reload
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynn_Reload failed ($errorCode)."
        exit $errorCode
     }


The script above will reload the iterators for _testArray_ if *lmsdyna_dirty* is not 0.

____  

