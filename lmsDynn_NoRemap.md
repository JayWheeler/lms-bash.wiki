### lmsDynn_NoRemap  
____  

<dl>
  <dt>lmsDynn_NoRemap</dt>
    <dd>Reload the dynaNode iterators from the associated arrays.</dd>
    <dd>Does NOT modify the <i>lmsdyna_valid</i> flag.</dd>
</dl>  

____  

**Description**  

    lmsDynn_NoRemap   

<ul>
  Reload the dynaNode iterators from the associated arrays.
  <br>
  Does NOT modify the <i>lmsdyna_valid</i> flag.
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

    lmsDynn_NoRemap 
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynn_NoRemap failed ($errorCode)."
        exit $errorCode
     }


The script above will reload all iterators for *lmsdyna_currentArray*.  

____  

