### lmsDynaGet  
____  

<dl>
  <dt>lmsDynaGet</dt>
    <dd>Get the dynaArray content.</dd>
</dl>  

____  

**Description**  

    lmsDynaGet name content  

<ul>
  Get the dynaArray content.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>name</dt>
      <dd>array name</dd>
    <dt>content</dt>
      <dd>the location (variable) to store the result</dd>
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

    lmsDynaGet testArray content
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "lmsDynaGet failed ($errorCode)."
        exit $errorCode
     }


The script above will create a list array containing all of the content in the _testArray_ and place the result in _content_.  

____  

