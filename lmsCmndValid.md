### lmsCmndValid 
____  

<dl>
  <dt>lmsCmndValid</dt>
    <dd>Returns 0 if the command is valid, non-zero if not.</dd>
</dl>  

____  

**Description**  

    lmsCmndValid cmnd  

<ul>
  Returns 0 if the command is valid, non-zero if not.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>cmnd</dt>
      <dd>Command to validate</dd>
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

    lmsCmndValid "load"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsCmndValid is invalid."
        exit $errorCode
     }


The script above will return 0 if the command is valid, non-zero if invalid.  

____  

