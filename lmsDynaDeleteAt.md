### lmsDynaDeleteAt - NOT READY FOR USE 
____  

<dl>
  <dt>lmsDynaDeleteAt</dt>
    <dd>Delete the value stored at a specific index.</dd>
</dl>  

____  

**Description**  

    lmsDynaDeleteAt name key  

<ul>
  Delete the value stored at a specific index.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>key</dt>
      <dd>array element to delete</dd>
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

    lmsDynaDeleteAt testArray "load"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaDeleteAt failed ($errorCode)."
        exit $errorCode
     }


The script above will delete the index "load" from the specified array _testArray_.  

____  

