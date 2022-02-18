```shell
Python 3.8.12
<?xml version="1.0" encoding="utf-8"?><soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><soap:Body><AddResponse xmlns="http://tempuri.org/"><AddResult>7</AddResult></AddResponse></soap:Body></soap:Envelope>
Connection: 200 , price: 7 
=== Before namespaces finding
<Element '{http://schemas.xmlsoap.org/soap/envelope/}Body' at 0x7feea0472950>
<Element '{http://tempuri.org/}AddResponse' at 0x7feea04729a0>
<Element '{http://tempuri.org/}AddResult' at 0x7feea0472a40>
=== After namespaces finding
7
7
7
```