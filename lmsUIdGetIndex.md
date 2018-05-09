### lmsUIdGetIndex  
____  

<dl>
  <dt>lmsUIdGetIndex</dt>
    <dd>Get the index of an unique identifier.</dd>
</dl>  

____  

**Description**  

    lmsUIdGetIndex searchResult uniqueId  

<ul>
  Get the index of an unique identifier.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>searchResult</dt>
      <dd>result reference</dd>
    <dt>uniqueId</dt>
      <dd>unique identifier to lookup</dd>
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
    declare result
    
    lmsUIdGetIndex result $uid
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsUIdGetIndex failed ($errorCode)."
        exit $errorCode
     }


The script above will search the unique-id table for _uid_ and return the table index in _result_.  

____  

