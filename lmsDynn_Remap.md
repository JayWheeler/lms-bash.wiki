### lmsDynn_Remap  
____  

<dl>
  <dt>lmsDynn_Remap</dt>
    <dd>Recreate the iterator variables and arrays from <i>lmsdyna_currentArray</i> contents.</dd>
</dl>  

____  

**Description**  

    lmsDynn_Remap   

<ul>
  Recreate the iterator variables and arrays from <i>lmsdyna_currentArray</i> contents.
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

    lmsDynn_Remap
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynn_Remap failed ($errorCode)."
        exit $errorCode
     }


The script above will remap *lmsdyna_currentArray* and create the iterator variables and arrays.  

____  

