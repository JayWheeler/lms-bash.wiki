###lmsStartupInit  
____  

<dl>
  <dt>lmsStartupInit</dt>
    <dd>assist in setting up the lms-bash application for execution.</dd>
</dl>  

____  

**Description**  

    lmsStartupInit lmsscr_Version xmlErrorCodes  

<ul>
  Display the script version and initialize the error code arrays from an XML file.
</ul>  
  
____  

**Parameters**  

<ul>
  <dl>
    <dt>lmsscr_Version</dt>
      <dd>string representing the current script version</dd>
    <br>
    <dt>xmlErrorCodes</dt>
      <dd>path to the errorCode.xml file</dd>
  </dl>
</ul>  

____  

**Returns**  

<ul>
  <dl>
    <dt>lmsResult</dt>
      <dd>0 = no errors</dd>
      <dd>non-zero = error code</dd>
  </dl>
</ul>  

____  

**Example(s)**  

    declare version="0.0.1"
    declare xmlPath="/usr/local/etc/lms-bash/app.xml"
    
    lmsStartupInit ${version} ${xmlPath}
    [[ $? -eq 0 ]] ||
     {
        local errorCode=$?
        echo "StartupInit failed ($errorCode)."
        exit $errorCode
     }
     
    ....
    
    exit 0  


The script above  

1. passes the applications version xml path to the **lmsErrorInitialize** function, to the **lmsStartupInit**,
2. if the returned result is non-zero, an message is displayed and the script exits with an error code. Otherwise,
3. the application setup has completed.

____  

