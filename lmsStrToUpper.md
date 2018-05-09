### lmsStrToUpper  
____  

<dl>
  <dt>lmsStrToUpper</dt>
    <dd>Converts a string into all upper-case printable characters.</dd>
</dl>  

____  

**Description**  

    lmsStrToUpper string  

<ul>
  Converts a string into all upper-case printable characters.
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
      <dd>string converted to uppercase</dd>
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

    declare ucase=""
    ucase=lmsStrToUpper "This Is A mixed UppErCaSe."
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsStrToUpper failed ($errorCode)."
        exit $errorCode
     }
     
     echo $ucase


The script above will convert the original message to:

    THIS IS A MIXED UPPERCASE.
    
.  

____  

