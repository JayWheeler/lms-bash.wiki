### lmsDynaAdd  
____  

<dl>
  <dt>lmsDynaAdd</dt>
    <dd>Insert at the end of the array or the specified array key.</dd>
</dl>  

____  

**Description**  

    lmsDynaAdd name value key  

<ul>
  Insert at the end of the array or the specified array key.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>value</dt>
      <dd>value to insert</dd>
    <dt>key</dt>
      <dd>(optional) array key</dd>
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

    declare arrayName="testArray"
    declare elementValue="no value"
    declare elementIndex="0"
    
    lmsDynaAdd $arrayName $elementValue $elementIndex
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaAdd failed ($errorCode)."
        exit $errorCode
     }


The script above will set element "0" of _testArray_ to "no value".  

____  

