### lmsStrBold  
____  

<dl>
  <dt>lmsStrBold</dt>
    <dd>Make the provided string into a bold string.</dd>
</dl>  

____  

**Description**  

    lmsStrBold string  

<ul>
  Make the provided string into a bold string.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>string</dt>
      <dd>string to embolden</dd>
  </dl>
</ul>  

____  

**Outputs**  

<ul>
  <dl>
    <dt>bold</dt>
      <dd>string with bold escape chars</dd>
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

    declare emboldened=""
    
    emboldened=lmsStrBold "not bold - in fact, dull"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsStrBold failed ($errorCode)."
        exit $errorCode
     }
     
     echo "$emboldened"


The script above will print **not bold - in fact, dull**.  

____  

