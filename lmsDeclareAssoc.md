### lmsDeclareAssoc  
____  

<dl>
  <dt>lmsDeclareAssoc</dt>
    <dd>Creates a global associative array variable.</dd>
</dl>  

____  

**Description**  

    lmsDeclareAssoc name  

<ul>
  Creates a global associative array variable.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of global variable</dd>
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

    lmsDeclareAssoc "myAssoc"
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDeclareAssoc failed ($errorCode)."
        exit $errorCode
     }


The script above will create a dynamically allocated associative array.  

____  

