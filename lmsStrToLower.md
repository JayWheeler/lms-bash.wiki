### lmsStrToLower  
____  

<dl>
  <dt>lmsStrToLower</dt>
    <dd>Converts a string into all lower-case printable characters.</dd>
</dl>  

____  

**Description**  

    lmsStrToLower string  

<ul>
  Converts a string into all lower-case printable characters.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>string</dt>
      <dd>string to be converted</dd>
  </dl>
</ul>  

____  

**Output**  

<ul>
  <dl>
    <dt>converted</dt>
      <dd>string converted to lowercase</dd>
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

    declare lcase=""
    lcase=lmsStrToLower "This Is A mixed UppErCaSe."
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsStrToLower failed ($errorCode)."
        exit $errorCode
     }
    
     echo $lcase

The script above will convert the original message to:

    this is a mixed uppercase.
    
.  

____  

