### lmsDynn_Destruct  
____  

<dl>
  <dt>lmsDynn_Destruct</dt>
    <dd>Unset the iteration arrays of <i>lmsdyna_currentArray</i>.</dd>
</dl>  

____  

**Description**  

    lmsDynn_Destruct  

<ul>
  Unset the iteration arrays of <i>lmsdyna_currentArray</i>.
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

    lmsDynn_Destruct 
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynn_Destruct failed ($errorCode)."
        exit $errorCode
     }


The script above will unset the *lmsdyna_currentArray* iterator arrays and set the *lmsdyna_dirty* flag, forcing a call to **lmsDynnReset** on the next function call.  

____  

