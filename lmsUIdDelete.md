### lmsUIdDelete  
____  

<dl>
  <dt>lmsUIdDelete</dt>
    <dd>Delete an unique identifier.</dd>
</dl>  

____  

**Description**  

    lmsUIdDelete index  

<ul>
  Delete an unique identifier.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>index</dt>
      <dd>index of UID to delete</dd>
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

    declare uid="a8cF5"
    
    lmsUIdDelete uid
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsUIdDelete failed ($errorCode)."
        exit $errorCode
     }


The script above will delete the specified _uid_.  

____  

