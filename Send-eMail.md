This information can be generated from the main script:
```PowerShell
$AttachedFile   = 'C:\temp\menu.csv'
$EmailMessage   = ' "EmailMessageBody" must be a string that specifies the content of the email message.'
# $EmailMessage  = $EmailMessage + $MessageString 
# $EmailMessage  = "C:\Users\New User\Desktop\test-html.html"
# $EmailMessage  = "C:\Users\New User\Desktop\test-test.txt"

$MessageString = (@'

DoD Visitor restarted on {0}

Process status BEFORE restart
{1}

Service status BEFORE restart
{2}

Process status AFTER restart
{3}

Service status AFTER restart
{4}

END OF TIMESTAMP
'@ -f ($env:computername), ($bproc), ($bsrvc), ($aproc), ($asrvc))




<# 
    The region below is portable.  
    In other words, it has been written to be used in many differnet scripts.
    If you choose to do that, then;
    1. Copy the "Function Send-Email" and paste it into your script.
    2. Copy and modify the "SplatSendEmail" hashtable as needed
    3. Make sure the command "Send-eMail @SplatSendEmail" line is located below the function and the Splat

    The "SplatSendEmail" is only to ease the "loading" of the parameters 
    by moving the customization to the top of the script.
#>
```
