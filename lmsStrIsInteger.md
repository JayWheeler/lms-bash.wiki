### lmsStrIsInteger  
____  

<dl>
  <dt>lmsStrIsInteger</dt>
    <dd>Checks if a string contains ONLY numeric characters.</dd>
</dl>  

____  

**Description**  

    lmsStrIsInteger string  

<ul>
  Checks if a string contains ONLY numeric characters.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>string</dt>
      <dd>string to check</dd>
  </dl>
</ul>  

____  

**Returns**  

<ul>
  <dl>
    <dt>lmsResult</dt>
      <dd>0 = numeric<br>
          non-zero = not numeric only</dd>
  </dl>
</ul>  

____  

**Example(s)**  

    lmsStrIsInteger "145322"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsStrIsInteger is not numeric only."
        exit $errorCode
     }
     
     echo "lmsStrIsInteger is all numeric."
     


The script above will print **lmsStrIsInteger is all numeric**.  

____  

