### lmsStrUnquote  
____  

<dl>
  <dt>lmsStrUnquote</dt>
    <dd>Remove leading and trailing quotes.</dd>
</dl>  

____  

**Description**  

    lmsStrUnquote string result  

<ul>
  Remove leading and trailing quotes.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>string</dt>
      <dd>the string to <b>lmsStrUnquote</b></dd>
    <dt>result</dt>
      <dd>(optional) location to place the <b>lmsstr_Unquoted</b> string</dd>
      <dd>if not provided, string is stored in global variable <b>lmsstr_Unquoted</b></dd>  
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

    declare string="\"a string with quotes\""
    declare result
    
    echo "unquoting: $string"
    lmsStrUnquote "${string}" result
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsStrUnquote failed ($errorCode)."
        exit $errorCode
     }
     
     echo $result


The script above will print:  

    unquoting: "a string with quotes"  
    a string with quotes  

____  

