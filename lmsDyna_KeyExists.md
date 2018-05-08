### lmsDyna_KeyExists  
____  

<dl>
  <dt>lmsDyna_KeyExists</dt>
    <dd>Returns 1 if the Key is valid, 0 if not.</dd>
</dl>  

____  

**Description**  

    lmsDyna_KeyExists key  

<ul>
  Returns 1 if the Key is valid, 0 if not.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>key</dt>
      <dd>key value</dd>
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

    lmsDynaRegistered "testArray" 
    [[ $? -eq 0 ]] ||
     {
        echo "lmsDynaRegistered failed (2)."
        exit 2
     }
    
    lmsDyna_KeyExists "load"
    [[ $? -eq 0 ]] &&    # <==== notice the difference from normal usage
     {
        echo "lmsDyna_KeyExists failed ($errorCode)."
        exit 1
     }


The script above will lookup the specified _key_ and exit in error if it does not exist.  

____  

