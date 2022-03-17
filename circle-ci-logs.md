```shell
Python 3.8.12
<?xml version="1.0" encoding="utf-8"?><soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><soap:Body><AddResponse xmlns="http://tempuri.org/"><AddResult>7</AddResult></AddResponse></soap:Body></soap:Envelope>
============================================================
<?xml version="1.0" encoding="utf-8"?><soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><soap:Body><SubtractResponse xmlns="http://tempuri.org/"><SubtractResult>1</SubtractResult></SubtractResponse></soap:Body></soap:Envelope>
============================================================
<?xml version="1.0" encoding="utf-8"?><soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema"><soap:Body><FahrenheitToCelsiusResponse xmlns="https://www.w3schools.com/xml/"><FahrenheitToCelsiusResult>40</FahrenheitToCelsiusResult></FahrenheitToCelsiusResponse></soap:Body></soap:Envelope>
============================================================
<?xml version="1.0" encoding="utf-8"?>

<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">

  <soap:Body>

    <m:NumberToWordsResponse xmlns:m="http://www.dataaccess.com/webservicesserver/">

      <m:NumberToWordsResult>one hundred and eighty nine </m:NumberToWordsResult>

    </m:NumberToWordsResponse>

  </soap:Body>

</soap:Envelope>
Connection: 200 , price: 7 
=== Before namespaces finding
<Element '{http://schemas.xmlsoap.org/soap/envelope/}Body' at 0x7fd3bbfc49f0>
<Element '{http://tempuri.org/}AddResponse' at 0x7fd3bbfc4a40>
<Element '{http://tempuri.org/}AddResult' at 0x7fd3bbfc4ae0>
=== After namespaces finding
7
7
7
```