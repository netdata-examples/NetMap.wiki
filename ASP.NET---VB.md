## Veri Ekleme
```
Dim webRequest As HttpWebRequest = DirectCast(WebRequest.Create("http://www.netdata.com/AccPo.asmx"), HttpWebRequest)
webRequest.Headers.Add("SOAP:Action:http://tempuri.org/InsertRecord")
webRequest.ContentType = "text/xml;charset=""utf-8"""
webRequest.Accept = "text/xml"
webRequest.Method = "POST"
Dim soapEnvelopeXml As New XmlDocument()
Dim envelope As String = "<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'><soap:Body><InsertRecord xmlns='http://tempuri.org/'><APIKey>string</APIKey><InsertList><AccPoKeyValuePair>" + "<Key>dc_Plaka_Kodu</Key><Value>" + array(0) + "</Value></AccPoKeyValuePair>" + "<AccPoKeyValuePair><Key>dc_Il_Adi</Key><Value>" + array(1) + "</Value></AccPoKeyValuePair>" + "<AccPoKeyValuePair><Key>dc_Yuzolcumu</Key><Value>" + array(2) + "</Value></AccPoKeyValuePair>" + "</InsertList></InsertRecord></soap:Body></soap:Envelope>"
soapEnvelopeXml.LoadXml(envelope)

Dim stream As Stream = webRequest__1.GetRequestStream()
soapEnvelopeXml.Save(stream)
Dim response As WebResponse = webRequest__1.GetResponse()
```
## Veri Güncelleme
```
Dim webRequest As HttpWebRequest = DirectCast(WebRequest.Create("http://www.netdata.com/AccPo.asmx"), HttpWebRequest)
webRequest.Headers.Add("SOAP:Action:http://tempuri.org/UpdateRecord")
webRequest.ContentType = "text/xml;charset=""utf-8"""
webRequest.Accept = "text/xml"
webRequest.Method = "POST"
Dim soapEnvelopeXml As New XmlDocument()
Dim envelope As String = "<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'>" + "<soap:Body>" + "<UpdateRecord xmlns='http://tempuri.org/'>" + "<APIKey>string</APIKey>" + "<IDNumber>" + id + "</IDNumber>" + "<UpdateFieldName>" + column + "</UpdateFieldName>" + "<UpdateFieldNewValue>" + value + "</UpdateFieldNewValue>" + "</UpdateRecord>" + "</soap:Body>" + "</soap:Envelope>"
soapEnvelopeXml.LoadXml(envelope)

Using stream As Stream = webRequest__1.GetRequestStream()
	soapEnvelopeXml.Save(stream)
End Using
Dim response As WebResponse = webRequest__1.GetResponse()
```
## Veri Silme
```
Dim webRequest As HttpWebRequest = DirectCast(WebRequest.Create("http://www.netdata.com/AccPo.asmx"), HttpWebRequest)
webRequest.Headers.Add("SOAP:Action:http://tempuri.org/DeleteRecord")
webRequest.ContentType = "text/xml;charset=""utf-8"""
webRequest.Accept = "text/xml"
webRequest.Method = "POST"
Dim soapEnvelopeXml As New XmlDocument()

Dim envelope As String = "<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'>" & vbCr & vbLf & "        <soap:Body>" & vbCr & vbLf & "        <DeleteRecord xmlns='http://tempuri.org/'>" & vbCr & vbLf & "        <APIKey>string</APIKey>" & vbCr & vbLf & "        <IDNumber>ID</IDNumber>" & vbCr & vbLf & "        </DeleteRecord>" & vbCr & vbLf & "        </soap:Body>" & vbCr & vbLf & "        </soap:Envelope>"
soapEnvelopeXml.LoadXml(envelope)

Using stream As Stream = webRequest__1.GetRequestStream()
	soapEnvelopeXml.Save(stream)
End Using
Dim response As WebResponse = webRequest__1.GetResponse()
```
> _Yukarıda yer alan kodlar örnek kullanım amacıyla hazırlanmıştır. Envelope kodlarının bulunduğu kısmı kendi projenize uygun halde düzenleyebilirsiniz._