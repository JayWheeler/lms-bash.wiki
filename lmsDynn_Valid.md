### lmsDynn_Valid  
____  

<dl>
  <dt>lmsDynn_Valid</dt>
    <dd>Return 1 if the iterator index is valid.</dd>
</dl>  

____  

**Description**  

    lmsDynn_Valid  

<ul>
  Return 1 if the iterator index is valid.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>None</dt>
  </dl>
</ul>  

____  

**Returns**  

<ul>
  <dl>
    <dt>lmsResult</dt>
      <dd>0 = not valid<br>
          1 = valid<br>
          > 1 = error code</dd>
  </dl>
</ul>  

____  

**Example(s)**  

    declare error=0

    lmsDynn_Valid
    error=$?
    
    [[ $error -eq 1 ]] &&
     {
        echo "lmsDynn_Valid is VALID"
        ....
        exit 0
     }
     
     [[ $error -eq 0 ]] &&
      {
         echo "lmsDynn_Valid is INVALID"
         ....
         exit 0
      }
      
     echo "lmsDyn_Valid error: $error"
     exit $error



____  

