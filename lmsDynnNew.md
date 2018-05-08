### lmsDynnNew  
____  

<dl>
  <dt>lmsDynnNew</dt>
    <dd>Create the node.</dd>
</dl>  

____  

**Description**  

    lmsDynnNew nodeName  

<ul>
  Create the node.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>nodeName</dt>
      <dd>the name of the dynamic array to create</dd>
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

    lmsDynnNew nodeName
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynnNew failed ($errorCode)."
        exit $errorCode
     }


The script above creates a new dynamic array iterator for _nodeName_.  

____  

