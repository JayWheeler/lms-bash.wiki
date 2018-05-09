### lmsUIdRegister  
____  

<dl>
  <dt>lmsUIdRegister</dt>
    <dd>Register an unique identifier.</dd>
</dl>  

____  

**Description**  

    lmsUIdRegister uniqueId  

<ul>
  Register an unique identifier.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>uniqueId</dt>
      <dd>unique identifier to register</dd>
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
    
    lmsUIdRegister $uid
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsUIdRegister failed ($errorCode)."
        exit $errorCode
     }


The script above will register the new _uid_ in the unique-id table. A non-zero result will be returned if the value is not unique.  

____  

