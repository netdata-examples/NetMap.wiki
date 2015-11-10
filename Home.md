## Net Map Uygulaması Wiki Sayfasına Hoşgeldiniz!

Bu uygulama ile netdata üzerinde oluşturduğunuz bir projeyi harita uygulamasına çevirebilirsiniz. Bunun için tek yapmanız gereken [Buradan](http://www.netdata.com) netdata'ya üye olarak yeni bir proje oluşturmak. Proje oluşturduktan sonra aşağıdaki ekranla karşılaşacaksınız ve verilerinize dışardan erişmek ve AccPo ile düzenleme yapmak için projenizi dışardan erişime açmanız gerekmektedir.

![](http://i63.tinypic.com/juwcxz.png)

Projenizi dışardan erişime açtıktan sonra aşağıdaki ekranla karşılaşacaksınız ve buradan bir AccPo oluşturabilirsiniz. Oluşturma işleminde sizden bu AccPo'yu ne için kullanacağınız sorulacaktır(Ekleme/Silme/Güncelleme) gibi seçimlerinizi yaptıktan sonra projeniz için bir API KEY otomatik olarak yaratılacaktır. Bu api key sayesinde verileriniz üzerinde istediğiniz işlemi gerçekleştirebilirsiniz.

![](http://i64.tinypic.com/ortt9g.png)

### Veri Ekleme
```
POST /AccPo.asmx HTTP/1.1
Host: www.netdata.com
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/InsertRecord"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <InsertRecord xmlns="http://tempuri.org/">
      <APIKey>APIKEY</APIKey>
      <InsertList>
        <AccPoKeyValuePair>
          <Key>dc_Plaka_Kodu</Key>
          <Value>string</Value>
        </AccPoKeyValuePair>
      </InsertList>
    </InsertRecord>
  </soap:Body>
</soap:Envelope>
```

Yukarıda örnek bir uygulama için AccPo oluşturduktan sonra veri eklemek istediğinizde kullanmanız gereken soap envelope kodu yer almaktadır. Farklı programlama dillerinde bu kodu dilediğiniz gibi kullanabilirsiniz. Bunun için tek yapmanız gereken projenizde bir AccPo oluşturmak ve uygulamanız üzerinden bir WebRequest oluşturmak.

### Veri Güncelleme
AccPo sayesinde ekleme yapabildiğiniz gibi güncelleme işlemlerinide yalnızca bir Request ile gerçekleştirebilirsiniz. Projeniz için bir AccPo oluşturduktan sonra aşağıdaki kod size verilecektir. Bu kod sayesinde ID parametresiyle belirlenen satırın bir sütununu değiştirebilirsiniz. Birden fazla sütunda değişiklik yapmak isterseniz tek yapmanız gereken dinamik bir request oluşturmak.
```
POST /AccPo.asmx HTTP/1.1
Host: www.netdata.com
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/UpdateRecord"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <UpdateRecord xmlns="http://tempuri.org/">
      <APIKey>string</APIKey>
      <IDNumber>string</IDNumber>
      <UpdateFieldName>string</UpdateFieldName>
      <UpdateFieldNewValue>string</UpdateFieldNewValue>
    </UpdateRecord>
  </soap:Body>
</soap:Envelope>
```
### Veri Silme
AccPo ile veri silmek ekleme ve güncelleme gibidir. Projeniz için bir AccPo oluşturmanız ve uygulamanız içerisinde aşağıdaki kod bloğunu bize request olarak göndermeniz yeterlidir.

```
POST /AccPo.asmx HTTP/1.1
Host: www.netdata.com
Content-Type: text/xml; charset=utf-8
Content-Length: length
SOAPAction: "http://tempuri.org/DeleteRecord"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <DeleteRecord xmlns="http://tempuri.org/">
      <APIKey>string</APIKey>
      <IDNumber>string</IDNumber>
    </DeleteRecord>
  </soap:Body>
</soap:Envelope>
```
## ASP.NET 
Asp.Net üzerinden AccPo kullanımına [Buradan](https://github.com/netdata-admin/NetMap/wiki/ASP.NET) ulaşabilirsiniz.
