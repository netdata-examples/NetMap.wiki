## Veri Ekleme

```
string Content = @"<?xml version=""1.0"" encoding=""utf-8""?>
<soap:Envelope xmlns:xsi=""http://www.w3.org/2001/XMLSchema-instance"" xmlns:xsd=""http://www.w3.org/2001/XMLSchema"" xmlns:soap=""http://schemas.xmlsoap.org/soap/envelope/"">
  <soap:Body>
    <InsertRecord xmlns=""http://tempuri.org/"">
      <APIKey>APIKEY</APIKey>
      <InsertList>
        <AccPoKeyValuePair>
          <Key>dc_asd</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
        <AccPoKeyValuePair>
          <Key>dc_dos</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
        <AccPoKeyValuePair>
          <Key>dc_con</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
      </InsertList>
    </InsertRecord>
  </soap:Body>
</soap:Envelope>";
string url = "http://www.netdata.com/AccPo.asmx";
string contentType = "text/xml; charset=utf-8";
string method = "POST";
string header = "SOAPAction: \"http://tempuri.org/InsertRecord\"";

HttpWebRequest req = (HttpWebRequest)WebRequest.Create(url);
req.Method = method;
req.ContentLength = Content.Length;
req.ContentType = contentType;
req.Headers.Add(header);

Stream strRequest = req.GetRequestStream();
StreamWriter sw = new StreamWriter(strRequest);
sw.Write(Content);
sw.Close();
HttpWebResponse resp = (HttpWebResponse)req.GetResponse();
Stream strResponse = resp.GetResponseStream();
StreamReader sr = new StreamReader(strResponse, System.Text.Encoding.ASCII);
Console.WriteLine(sr.ReadToEnd());
sr.Close();
```
## Veri Güncelleme
```
string Content = @"<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <UpdateRecord xmlns="http://tempuri.org/">
      <APIKey>string</APIKey>
      <IDNumber>string</IDNumber>
      <UpdateFieldName>string</UpdateFieldName>
      <UpdateFieldNewValue>string</UpdateFieldNewValue>
    </UpdateRecord>
  </soap:Body>
</soap:Envelope>";
string url = "http://www.netdata.com/AccPo.asmx";
string contentType = "text/xml; charset=utf-8";
string method = "POST";
string header = "SOAPAction: \"http://tempuri.org/UpdateRecord\"";

HttpWebRequest req = (HttpWebRequest)WebRequest.Create(url);
req.Method = method;
req.ContentLength = Content.Length;
req.ContentType = contentType;
req.Headers.Add(header);

Stream strRequest = req.GetRequestStream();
StreamWriter sw = new StreamWriter(strRequest);
sw.Write(Content);
sw.Close();
HttpWebResponse resp = (HttpWebResponse)req.GetResponse();
Stream strResponse = resp.GetResponseStream();
StreamReader sr = new StreamReader(strResponse, System.Text.Encoding.ASCII);
Console.WriteLine(sr.ReadToEnd());
sr.Close();
```
## Veri Silme
```
string Content = @"<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <DeleteRecord xmlns="http://tempuri.org/">
      <APIKey>string</APIKey>
      <IDNumber>string</IDNumber>
    </DeleteRecord>
  </soap:Body>
</soap:Envelope>";
string url = "http://www.netdata.com/AccPo.asmx";
string contentType = "text/xml; charset=utf-8";
string method = "POST";
string header = "SOAPAction: \"http://tempuri.org/DeleteRecord\"";

HttpWebRequest req = (HttpWebRequest)WebRequest.Create(url);
req.Method = method;
req.ContentLength = Content.Length;
req.ContentType = contentType;
req.Headers.Add(header);

Stream strRequest = req.GetRequestStream();
StreamWriter sw = new StreamWriter(strRequest);
sw.Write(Content);
sw.Close();
HttpWebResponse resp = (HttpWebResponse)req.GetResponse();
Stream strResponse = resp.GetResponseStream();
StreamReader sr = new StreamReader(strResponse, System.Text.Encoding.ASCII);
Console.WriteLine(sr.ReadToEnd());
sr.Close();
```
> _Yukarıda yer alan kodlar örnek kullanım amacıyla hazırlanmıştır. Envelope kodlarının bulunduğu kısmı kendi projenize uygun halde düzenleyebilirsiniz._