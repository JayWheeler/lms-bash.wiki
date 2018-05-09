### lmsStrSplit  
____  

<dl>
  <dt>lmsStrSplit</dt>
    <dd>Splits a string into name and value at the specified seperator character.</dd>
</dl>  

____  

**Description**  

    lmsStrSplit string parameter option separator  

<ul>
  Splits a string into name and value at the specified seperator character.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>string</dt>
      <dd>string to split</dd>
    <dt>parameter</dt>
      <dd>parameter name</dd>
    <dt>option</dt>
      <dd>option information</dd>
    <dt>separator</dt>
      <dd>(optional) parameter-option separator, defaults to '='</dd>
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

    declare string="Text=\"Quoted text\""
    declare parameter=""
    declare options=""
    
    lmsStrSplit $string parameter options "|" 
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsStrSplit failed ($errorCode)."
        exit $errorCode
     }


The script above will create 2 strings and place the first into _parameter_ and the second into _options_ around the split character "|":  

    parameter="Text"  
    options="Quoted text"  


____  

