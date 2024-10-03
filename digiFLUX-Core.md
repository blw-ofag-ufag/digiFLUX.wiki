![](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/df41dd8e95ef1e5e121e41d3d6e123cb7aa12779/resources/underconstruction.svg)  
_Please note, this page is under construction_

# Shipments
This section explains how shipments of plant protection products, etc. can be administered. The state diagram and the list of business processes cover the whole life cycle of a shipment, i. e. from creation by the sender to acceptance or rejection by the recipient. Four processes are relevant to senders: _add a shipment_, _delete a shipment_, _get shipment set_, and _get shipment details_. The API services supporting these processes are mentioned below.

## Shipment state diagram
![Depiction of a shipments states](https://github.com/blw-ofag-ufag/digiFLUX/blob/main/resources/shipment%20state%20diagram%20with%20rejected%20substates.png)

## Shipment related business processes

### add a shipment
_sender process_  
![BPMN diagram of the process *add shipmemt*](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/43faf590a3d3b37bfd29396a3b79251eccf4f0af/resources/add%20shipment.svg)
A shipment can be added to digiFLUX via the digiFLUX web application, the file upload funcion or the API. It is given the initial state *created*.  

To add a shipment via the API, use `POST {{baseUrl}}/digiflux/core/transactions/v1/shipments`.

### delete a newly created shipment
_sender process_  
![BPMN diagram of the process *delete shipmemt*](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/30a402a897d5a04b2b9605f144b5648b4ffb0e57/resources/delete%20shipment.svg)
Within 30 minutes after creation, a shipment can be deleted by the sender (or anyone else authorised to act on their behalf). In this case the entry is physically deleted, i. e. removed from the digiFLUX data store. 
A shipment can be deleted via the web digiFLUX application or the API.  
To delete a shipment via the API, use `DEL {{baseUrl}}/digiflux/core/transactions/v1/shipments/DIGIFLUX/:id`.

### automatically update state of newly created shipment
_system process_  
![BPMN diagram of the process "automatically update state of newly created shipment"](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/aff15177d32062b95a81d54b2010141e90ff2d87/resources/automatically%20update%20state%20of%20newly%20created%20shipment.svg)
If a newly created shipment isn't deleted within this 30 minutes time window, the digiFLUX backend system automatically sets the shipment state to, respectively, *sent* or *accepted*, depending on whether or not the recipient decided to auto-accept delivieries of the product type in question.

### accept or reject shipment
_recipient process_  
![BPMN diagram of the process "accept or reject shipment"](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/f4baf01b4bfc365c10e8d5149dc93fab8fbfa7e4/resources/accept%20or%20reject%20shipment.svg)
If the recipient decided to accept or reject shipments manually, they can provide the appropriate feedback via the digiFLUX web application or via an API call. If the recipient chose the setting "accept manually with automated acceptance after 15 days" the system will change the state of transactions in the state *sent* to *accepted* after the deadline. A shipment can be accepted or rejected via the web digiFLUX application or the API.  

To accept a shipment via the API, use `PUT {{baseUrl}}/digiflux/core/transactions/v1/shipments/DIGIFLUX/:id/status` with `newStatus` set to `ACCEPTED`.  

To reject a shipment via the API, use `PUT {{baseUrl}}/digiflux/core/transactions/v1/shipments/DIGIFLUX/:id/status` with `newStatus` set to `REJECTED`.  

### auto-accept overdue shipments on 30 January
_system process_  
![BPMN diagram of the process "accept or reject shipment"](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/3b946f916b7d6d8a604ec97e89f19e0895a89211/resources/auto-accept%20overdue%20shipments%20on%2030%20January.svg)  
On January 30th, the digiFLUX system automatically sets all transactions of the preceeding year, which are still in the state *sent* to *accepted*.

### get shipment set
_sender and recipient process_  
The system provides a list of shipments that match given search criteria.  
To search for shipments via the API, use `GET {{baseUrl}}/digiflux/core/transactions/v1/shipments`.

### get shipment details
_sender and recipient process_  
![](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/2d1e03032ed24302a8ad07fb34e7ee0591e5c4ea/resources/get%20shipment%20details.svg)
The system provides the details of a shipment specified by its ID.  
To obtain the details of a shipment via the API, use `GET {{baseUrl}}/digiflux/core/transactions/v1/shipments/DIGIFLUX/:id`.

## Structure of a shipment record in json format

    {  
      "id": {  
        "id": "string",  
        "sourceSystemId": "string"  
      },  
      "alternateId": {  
        "id": "string",  
        "sourceSystemId": "string"  
      },  
      "product": {  
        "id": "string",  
        "sourceSystemId": "string"  
      },  
      "productFamily": "string",  
      "productCategoryCode": "string",  
      "productCategoryDe": "string",  
      "productCategoryFr": "string",  
      "productCategoryIt": "string",  
      "productCategoryEn": "string",  
      "shippedFromStock": {  
        "id": "string",  
        "sourceSystemId": "string"  
      },  
      "shippedToStock": {  
        "id": "string",  
        "sourceSystemId": "string"  
      },  
      "quantity": {  
        "value": 0,  
        "unit": "kg"  
      },  
      "shipmentDate": "YYYY-MM-DD",  
      "productShipmentStatus": {  
        "id": "string",  
        "sourceSystemId": "string"  
      },  
      "comment": "string",  
      "rejectionReason": "string",  
      "lastModifiedAt": "YYYY-MM-DD",  
      "backupToAddress": {  
        "name": "string",  
        "givenName": "string",  
        "zip": "string",  
        "city": "string",  
        "canton": "AG",  
        "email": "string",  
        "dateOfBirth": "YYYY-MM-DD",  
        "phone": "string"  
      },  
      "shippedFromAddress": {  
        "companyName": "string",  
        "firstName": "string",  
        "lastName": "string",  
        "street": "string",  
        "streetNumber": "string",  
        "postalCode": "string",  
        "city": "string",  
        "canton": "AG",  
        "country": "CH",  
        "phoneNumber": "string",  
        "email": "string"  
      },  
      "shippedToAddress": {  
        "companyName": "string",  
        "firstName": "string",  
        "lastName": "string",  
        "street": "string",  
        "streetNumber": "string",  
        "postalCode": "string",  
        "city": "string",  
        "canton": "AG",  
        "country": "CH",  
        "phoneNumber": "string",  
        "email": "string"  
      }  
    }  

### Note
To determine a recipient's BUR number, they can consult the [Business and Enterprise Register](https://www.bfs.admin.ch/bfs/en/home/registers/enterprise-register/business-enterprise-register.html) provided by the Federal Statistical Office. You can apply to use their API to submit queries or obtain data in xml format. For details see the [BURWeb page](https://www.bfs.admin.ch/bfs/de/home/register/unternehmensregister/betriebs-unternehmensregister/burweb.html#1561454613).

## File upload
To add new shipments to digiFLUX via the file upload function, the data must be structured according to this [xlxs template](https://github.com/blw-ofag-ufag/digiFLUX/blob/main/resources/Import-Lieferungen.xlsx). A version with sample data can be found [here](https://github.com/blw-ofag-ufag/digiFLUX/blob/main/resources/Import%20Lieferungen%20-%20Sample.xlsx).




|Column|must|format|example / note|attribute name|eCH std|
|---|---|---|---|---|---|
|Liefer-Nr.<br>*Delivery-No external*||||||
|Kassensystem<br>|||||
|Name Kassensystem<br>*external system name*|||||
|Lieferdatum<br>*Delivery date*|y|YYYY-MM-DD|2024-31-12|shipmentDate|y|
|Kommentar<br>*Comment*|n|text|"Ihre Bestellung vom 20.10.2024"|comment|y|
|Produkt-ID<br>*Product-ID*|y|text|||y|
|Menge<br>*Quantity*|y|num|5.000|quantity.value||
|Einheit<br>*Unit*|y|["KG", "M3", "PC"]|For Farmyard and recycled fertilizer must be declared in "KG" or "M3" |quantity.unit||
|ID Abgeber Vorrat<br>*ID Sender inventory*|y|text||||
|Typ Abgeber Vorrat<br>*Type Sender inventory*|y|["DIGIFLUX", "BUR", "AGATE"]|DIGIFLUX → id is digiFLUX inventory ID<br>BUR → id is a BUR no<br>AGATE → id is Agate no of a person|shippedFromStock.id||
|Vorname Abgeber Vorrat<br>*Firstname Sender inventory*|cond|text|Mandatory for pseudo inventory with private address|shippedToAddress.lastName|n|
|Nachname Abgeber Vorrat<br>*Lastname Sender inventory*|cond|text||shippedToAddress.lastName||
|Firmenname Abgeber Vorrat<br>*Company name Sender inventory*|Cond|text|see above|shippedToAddress.companyName||
|Straße Abgeber Vorrat<br>||||||
|Hausnummer Abgeber Vorrat<br>||||||
|Postleitzahl Abgeber Vorrat<br>||||||
|Stadt Abgeber Vorrat<br>||||||
|Land Abgeber Vorrat<br>||||||
|Kanton Abgeber Vorrat<br>||||||
|Telefonnummer Abgeber Vorrat<br>||||||
|E-Mail Abgeber Vorrat<br>||||||
|ID Empfänger Vorrat<br>||||||
|Typ Empfänger Vorrat<br>||||||
|Vorname Empfänger Vorrat<br>||||||
|Nachname Empfänger Vorrat<br>||||||
|Firmenname Empfänger Vorrat<br>||||||
|Straße Empfänger Vorrat<br>||||||
|Hausnummer Empfänger Vorrat<br>||||||
|Postleitzahl Empfänger Vorrat<br>||||||
|Stadt Empfänger Vorrat<br>||||||
|Land Empfänger Vorrat<br>||||||
|Kanton Empfänger Vorrat<br>||||||
|Telefonnummer Empfänger Vorrat<br>||||||
|E-Mail Empfänger Vorrat<br>||||||
|Backup<br>||||||
|Backup Nachname<br>||||||
|Backup Vorname<br>||||||
|Backup Geburtsdatum<br>||||||
|Backup E-Mail<br>||||||
|Backup Postleitzahl<br>||||||
|Backup Ort<br>||||||
|Backup Kanton<br>||||||
|Backup Telefon<br>||||||

