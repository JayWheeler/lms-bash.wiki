### lmsUIdExists  
____  

<dl>
  <dt>lmsUIdExists</dt>
    <dd>Check if the identifier is in the table of unique values.</dd>
</dl>  

____  

**Description**  

    lmsUIdExists id  

<ul>
  Check if the identifier is in the table of unique values.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>id</dt>
      <dd>id string to check</dd>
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
    
    lmsUIdExists uid
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsUIdExists failed ($errorCode)."
        exit $errorCode
     }


The script above will return 0 if _uid_ is in the table, 1 if it is not.  

____  

