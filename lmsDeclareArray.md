### lmsDeclareArray  
____  

<dl>
  <dt>lmsDeclareArray</dt>
    <dd>Creates a global array variable.</dd>
</dl>  

____  

**Description**  

    lmsDeclareArray name  

<ul>
  Creates a global array variable.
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

    lmsDeclareArray arrayName
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDeclareArray failed ($errorCode)."
        exit $errorCode
     }


The script above will create an ordinary (a.k.a. sequential) global array named _arrayName_.  

____  

