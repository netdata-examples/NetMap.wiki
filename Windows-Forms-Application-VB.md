## Veri Ekleme
```

Dim Content As String = "<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'><soap:Body><InsertRecord xmlns='http://tempuri.org/'><APIKey>string</APIKey><InsertList><AccPoKeyValuePair>" + "<Key>dc_Plaka_Kodu</Key><Value>" + array(0) + "</Value></AccPoKeyValuePair>" + "<AccPoKeyValuePair><Key>dc_Il_Adi</Key><Value>" + array(1) + "</Value></AccPoKeyValuePair>" + "<AccPoKeyValuePair><Key>dc_Yuzolcumu</Key><Value>" + array(2) + "</Value></AccPoKeyValuePair>" + "</InsertList></InsertRecord></soap:Body></soap:Envelope>"
Dim url As String = "http://www.netdata.com/AccPo.asmx"
Dim contentType As String = "text/xml; charset=utf-8"
Dim method As String = "POST"
Dim header As String = "SOAPAction: ""http://tempuri.org/InsertRecord"""

Dim req As HttpWebRequest = DirectCast(WebRequest.Create(url), HttpWebRequest)
req.Method = method
req.ContentLength = Content.Length
req.ContentType = contentType
req.Headers.Add(header)

Dim strRequest As Stream = req.GetRequestStream()
Dim sw As New StreamWriter(strRequest)
sw.Write(Content)
sw.Close()
Dim resp As HttpWebResponse = DirectCast(req.GetResponse(), HttpWebResponse)
Dim strResponse As Stream = resp.GetResponseStream()
Dim sr As New StreamReader(strResponse, System.Text.Encoding.ASCII)
Console.WriteLine(sr.ReadToEnd())
sr.Close()
```

## Veri Güncelleme
```
Dim Content As String = "<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'>" + "<soap:Body>" + "<UpdateRecord xmlns='http://tempuri.org/'>" + "<APIKey>string</APIKey>" + "<IDNumber>" + id + "</IDNumber>" + "<UpdateFieldName>" + column + "</UpdateFieldName>" + "<UpdateFieldNewValue>" + value + "</UpdateFieldNewValue>" + "</UpdateRecord>" + "</soap:Body>" + "</soap:Envelope>"
Dim url As String = "http://www.netdata.com/AccPo.asmx"
Dim contentType As String = "text/xml; charset=utf-8"
Dim method As String = "POST"
Dim header As String = "SOAPAction: ""http://tempuri.org/UpdateRecord"""

Dim req As HttpWebRequest = DirectCast(WebRequest.Create(url), HttpWebRequest)
req.Method = method
req.ContentLength = Content.Length
req.ContentType = contentType
req.Headers.Add(header)

Dim strRequest As Stream = req.GetRequestStream()
Dim sw As New StreamWriter(strRequest)
sw.Write(Content)
sw.Close()
Dim resp As HttpWebResponse = DirectCast(req.GetResponse(), HttpWebResponse)
Dim strResponse As Stream = resp.GetResponseStream()
Dim sr As New StreamReader(strResponse, System.Text.Encoding.ASCII)
Console.WriteLine(sr.ReadToEnd())
sr.Close()
```
## Veri Silme
```
Dim Content As String = "<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'>" + "<soap:Body>" + "<DeleteRecord xmlns='http://tempuri.org/'>" + "<APIKey>string</APIKey>" + "<IDNumber>" + id + "</IDNumber>" + "</DeleteRecord>" + "</soap:Body>" + "</soap:Envelope>"
Dim url As String = "http://www.netdata.com/AccPo.asmx"
Dim contentType As String = "text/xml; charset=utf-8"
Dim method As String = "POST"
Dim header As String = "SOAPAction: ""http://tempuri.org/DeleteRecord"""

Dim req As HttpWebRequest = DirectCast(WebRequest.Create(url), HttpWebRequest)
req.Method = method
req.ContentLength = Content.Length
req.ContentType = contentType
req.Headers.Add(header)

Dim strRequest As Stream = req.GetRequestStream()
Dim sw As New StreamWriter(strRequest)
sw.Write(Content)
sw.Close()
Dim resp As HttpWebResponse = DirectCast(req.GetResponse(), HttpWebResponse)
Dim strResponse As Stream = resp.GetResponseStream()
Dim sr As New StreamReader(strResponse, System.Text.Encoding.ASCII)
Console.WriteLine(sr.ReadToEnd())
sr.Close()
```
> _Yukarıda yer alan kodlar örnek kullanım amacıyla hazırlanmıştır. Envelope kodlarının bulunduğu kısmı kendi projenize uygun halde düzenleyebilirsiniz._