### lmsDeclareNs  
____  

<dl>
  <dt>lmsDeclareNs</dt>
    <dd>Creates a global variable namespace.</dd>
</dl>  

____  

**Description**  

    lmsDeclareNs name  

<ul>
  Creates a global variable namespace.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>name of namespace</dd>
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

    lmsDeclareNs library
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDeclareNs failed ($errorCode)."
        exit $errorCode
     }


The script above will create a namespace named _library_.  

____  

