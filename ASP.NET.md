## Asp.Net Üzerinde AccPo Kullanımı

### Veri Ekleme

```
        HttpWebRequest webRequest = (HttpWebRequest)WebRequest.Create("http://www.netdata.com/AccPo.asmx");
        webRequest.Headers.Add(@"SOAP:Action:http://tempuri.org/InsertRecord");
        webRequest.ContentType = "text/xml;charset=\"utf-8\"";
        webRequest.Accept = "text/xml";
        webRequest.Method = "POST";
        XmlDocument soapEnvelopeXml = new XmlDocument();
        string envelope = "<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'><soap:Body><InsertRecord xmlns='http://tempuri.org/'><APIKey>string</APIKey><InsertList><AccPoKeyValuePair>" //AccPo API KEY
            + "<Key>dc_Plaka_Kodu</Key><Value>" + array[0] + "</Value></AccPoKeyValuePair>"
            + "<AccPoKeyValuePair><Key>dc_Il_Adi</Key><Value>" + array[1] + "</Value></AccPoKeyValuePair>"
            + "<AccPoKeyValuePair><Key>dc_Yuzolcumu</Key><Value>" + array[2] + "</Value></AccPoKeyValuePair>"
            + "</InsertList></InsertRecord></soap:Body></soap:Envelope>";
        soapEnvelopeXml.LoadXml(envelope);

        using (Stream stream = webRequest.GetRequestStream())
        {
            soapEnvelopeXml.Save(stream);
        }
        WebResponse response = webRequest.GetResponse();
```

### Veri Güncelleme
```
        HttpWebRequest webRequest = (HttpWebRequest)WebRequest.Create("http://www.netdata.com/AccPo.asmx");
        webRequest.Headers.Add(@"SOAP:Action:http://tempuri.org/UpdateRecord");
        webRequest.ContentType = "text/xml;charset=\"utf-8\"";
        webRequest.Accept = "text/xml";
        webRequest.Method = "POST";
        XmlDocument soapEnvelopeXml = new XmlDocument();

        string envelope = "<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'>"
          + "<soap:Body>"
          + "<UpdateRecord xmlns='http://tempuri.org/'>"
          + "<APIKey>string</APIKey>"  //AccPo API KEY
          + "<IDNumber>"+id+"</IDNumber>"
          + "<UpdateFieldName>"+column+"</UpdateFieldName>"
          + "<UpdateFieldNewValue>"+value+"</UpdateFieldNewValue>"
          + "</UpdateRecord>"
          + "</soap:Body>"
          + "</soap:Envelope>";
        soapEnvelopeXml.LoadXml(envelope);

        using (Stream stream = webRequest.GetRequestStream())
        {
            soapEnvelopeXml.Save(stream);
        }
        WebResponse response = webRequest.GetResponse();
```
### Veri Silme

```
        HttpWebRequest webRequest = (HttpWebRequest)WebRequest.Create("http://www.netdata.com/AccPo.asmx");
        webRequest.Headers.Add(@"SOAP:Action:http://tempuri.org/DeleteRecord");
        webRequest.ContentType = "text/xml;charset=\"utf-8\"";
        webRequest.Accept = "text/xml";
        webRequest.Method = "POST";
        XmlDocument soapEnvelopeXml = new XmlDocument();

       string envelope=@"<soap:Envelope xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' xmlns:xsd='http://www.w3.org/2001/XMLSchema' xmlns:soap='http://schemas.xmlsoap.org/soap/envelope/'>
        <soap:Body>
        <DeleteRecord xmlns='http://tempuri.org/'>
        <APIKey>string</APIKey>
        <IDNumber>ID</IDNumber>
        </DeleteRecord>
        </soap:Body>
        </soap:Envelope>";
       soapEnvelopeXml.LoadXml(envelope);

       using (Stream stream = webRequest.GetRequestStream())
       {
           soapEnvelopeXml.Save(stream);
       }
       WebResponse response = webRequest.GetResponse();
```
 
>_Yukarıda yer alan kodlar örnek kullanım amacıyla hazırlanmıştır. Envelope kodlarının bulunduğu kısmı kendi projenize uygun halde düzenleyebilirsiniz._