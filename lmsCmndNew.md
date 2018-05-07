### lmsCmndNew  
____  

<dl>
  <dt>lmsCmndNew</dt>
    <dd>Create a new command entry and node.</dd>
</dl>  

____  

**Description**  

    lmsCmndNew pCmnd  

<ul>
  Create a new command entry and node.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>pCmnd</dt>
      <dd>command entry to create.</dd>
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

    lmsCmndNew "load"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCmndNew failed ($errorCode)."
        exit $errorCode
     }


The script above will create a new command node containing the command "load".  

____  

