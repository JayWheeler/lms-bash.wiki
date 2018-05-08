### lmsDynnReset  
____  

<dl>
  <dt>lmsDynnReset</dt>
    <dd>Sets lmsdyna_dirty flag to force call to lmsDynnReload on next function call.</dd>
</dl>  

____  

**Description**  

    lmsDynnReset name  

<ul>
  Sets lmsdyna_dirty flag to force call to lmsDynnReload on next function call.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of the array to iterate</dd>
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

    lmsDynnReset testArray
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnReset failed ($errorCode)."
        exit $errorCode
     }


The script above will set the *lmsdyna_dirty* flag to non-zero, forcing a call to **lmsDynnReload** on the next function call.  

____  

