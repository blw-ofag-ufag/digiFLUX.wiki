![](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/df41dd8e95ef1e5e121e41d3d6e123cb7aa12779/resources/underconstruction.svg)  
NOTICE: THE API AND THE XLS STRUCTURE FOR THE FILE UPLOAD FEATURE ARE WORK IN PROGRESS. PLEASE CONSIDER THE INFORMATION BELOW AS AN ORIENTATION GUIDE. DETAILS ARE HOWEVER SUBJECT TO CHANGE.  

# Introductionary notes

## access to digiFLUX

Access to the digiFLUX portal and its API is granted via the [Agate IAM](https://www.blw.admin.ch/de/anwendung-agate). For all calls mentioned below the base URL is thus https://agate.ch/.

## identifiers for digiFLUX entities

Shipments and other digiFLUX entities are identified via the complex (and [eCH](https://www.ech.ch/de) compliant) attribute `id`. Every entry is assigned an internal id by the digiFLUX system. It is composed of two elements, the source system reference and the actual identifier.

The `sourceSystemId` of the internal identifier is always "DIGIFLUX".

	{
	  "id": {
            "id": "10038",
            "sourceSystemId": "DIGIFLUX"
	  }
	}


Every instance of a core digiFLUX entity can additionally have one or more alternateIds. They have the same structure, i. e. they are also composed of a source system reference and the actual identifier. This e. g. allows vendors to mark their shipment entries with an identier that is meaningful to their own system landscape. For shipments, the `sourceSystemId` will be the sender's Swiss company ID (the UID) written in the compact form.

	{
	  "alternateId": {
            "id": "A1010-10",
            "sourceSystemId": "CHE319737446"
	  }
	}

For API calls that refer to a single shipment (e. g. to obtain its details), the `sourceSystemId` and the `id` are added to the URL in the following manner: `GET {{baseUrl}}/digiflux/core/transactions/shipments/{sourceSystemId}/{id}`.


# Shipments

In digiFLUX, reportable sales of plant protection products, fertilisers, etc. are called shipments.
This section introduces the concept and shows how the API can be used to submit shipments, to change their state, and to retrieve information about existing shipments.

## Shipment life cycle
The state diagram and the list of business processes cover the whole life cycle of a shipment, i. e. from creation by the sender to acceptance or rejection by the recipient. Four processes are relevant to senders: _add a shipment_, _delete a shipment_, _get shipment set_, and _get shipment details_. The API services supporting these processes are mentioned below.

### Shipment state diagram
![Depiction of a shipments states](https://github.com/blw-ofag-ufag/digiFLUX/blob/main/resources/shipment%20state%20diagram%20with%20rejected%20substates.png)

## Shipment related business processes

### add a shipment
_sender process_  
![BPMN diagram of the process *add shipmemt*](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/43faf590a3d3b37bfd29396a3b79251eccf4f0af/resources/add%20shipment.svg)
A shipment can be added to digiFLUX via the digiFLUX web application, the file upload funcion or the API. It is given the initial state *created*.  

To add a shipment via the API, use `POST {{baseUrl}}/digiflux/core/transactions/b2b/shipments`.

The shipment details are provided as ProductShipmentCreationType structure in the request body.

	{
	  "shippedFromStock": {
	    "id": "string",
	    "sourceSystemId": "string"
	  },
	  "shippedToStock": {
	    "id": "string",
	    "sourceSystemId": "string"
	  },
	  "product": {
	    "id": "string",
	    "sourceSystemId": "string"
	  },
	  "productFamily": "PLANT_PROTECTION_PRODUCT",
	  "quantity": {
	    "value": 0,
	    "unit": "kg"
	  },
	  "shipmentDate": "2022-03-10",
	  "alternateId": {
	    "id": "string",
	    "sourceSystemId": "string"
	  },
	  "deliveryNumber": "string",
	  "comment": "string",
	  "shippedFromAddress": {
	    "organisationName": "string",
	    "firstName": "string",
	    "lastName": "string",
	    "street": "string",
	    "houseNumber": "string",
	    "zipCode": "string",
	    "town": "string",
	    "canton": "AG",
	    "country": "AD",
	    "phoneNumber": "string",
	    "emailAddress": "string"
	  },
	  "shippedToAddress": {
	    "organisationName": "string",
	    "firstName": "string",
	    "lastName": "string",
	    "street": "string",
	    "houseNumber": "string",
	    "zipCode": "string",
	    "town": "string",
	    "canton": "AG",
	    "country": "AD",
	    "phoneNumber": "string",
	    "emailAddress": "string"
	  },
	  "proxyAddress": {
	    "lastName": "string",
	    "firstName": "string",
	    "swissZipCode": "string",
	    "town": "string",
	    "canton": "AG",
	    "emailAddress": "string",
	    "phoneNumber": "string"
	  },
	  "specialDeliveryType": "RETURN",
	  "affectedDelivery": {
	    "id": "string",
	    "sourceSystemId": "string"
	  }
	}

### description of ProductShipmentCreationType structure
|attribute|meaning|type|cardinality|unique|
|---|---|---|---|---|
|shippedFromStock|default form to specify the stock of the sender (typically identified by their BUR)|structure|0-1|-|
|- sourceSystemId|`BUR`/`DFLID`|text|1|-|
|- id|the sender's BUR|text|1|-|
|shippedToStock|default form to specify the stock of the recipient(typically identified by their DFLID)|structure|0-1|-|
|- sourceSystemId|`BUR`/`DFLID`|text|1|-|
|- id|the sender's BUR|text|1|-|
|product|the product being delivered|structure|1|-|
|- sourceSystemId|system that generated the identifier(`INFOFITOZ`/`RPC`, etc. see below)|text|1|-|
|- id|identifier of the product "e. g. "W-2070"|text|1|-|
|productFamily|enum value specifying the product family (see below)|text|1|-|
|quantity|enum value specifying the product family (see below)|structure|1|-|
|- value|the amount delivered|number with max 6 decimal places|1|-|
|- unit|measurement unit, in which the quantity is specified|enum; one of `kg`/`t`/`l`/`m3`/`pc`|1|-|
|shipmentDate|send date of the shipment|text; format YYYY-MM-DD|1|-|
|alternateId|3rd party identifier for a shipment|structure|0-1|yes|
|- sourceSystemId|your company's UID|text in the format CHE123456789|1|-|
|- id|identifier of delivery form your own ERP system|text|1|-|
|deliveryNumber|informational text, e. g. the delivery slip no|text|0-1|-|
|shippedFromAddress|sender information if shippedFromStock cannot be used|structure|0-1|-|
|- organisationName|to be used if sender is a legal entity|text|*|-|
|- firstName|to be used if sender is an individual|text|*|-|
|- lastName|to be used if sender is an individual|text|*|-|
|- street|street of the sender address, with or w/o house number|text|1|-|
|- houseNumber|can be omitted ff house number is provided in the `street` attribute|text|0-1|-|
|- zipCode|postal code of the sender address|text|1|-|
|- town|location of the sender address|text|1|-|
|- canton|canton of the sender address (optional also for Swiss addresses)|one of the official abbreviations `AG`, `AR`...`ZG`, `ZH`|0-1|-|
|- country|postal code of the sender address|text|0-1|-|
|- phoneNumber |the sender's phone #|text|0-1|-|
|- emailAddress |postal code of the sender address|text (valid email format)|0-1|-|
|shippedToAddress|recipient information if shippedToStock cannot be used|structure|0-1|-|
|- *substructe*|identical to the one of `shippedFromAddress`|see `shippedFromAddress`|0-1|-|
|proxyAddress|recipient details if shipmentis to a (Switzerland-based) proxy|structure|0-1|-|
|- firstName|-|text|1|-|
|- lastName|-|text|1|-|
|- swissZipCode|-|4 digit # as text|1|-|
|- town|location of the sender address|text|1|-|
|- canton|-|one of the official abbreviations `AG`, `AR`...`ZG`, `ZH`|0-1|-|
|- phoneNumber|-|text|0-1|-|
|- emailAddress|-|text (valid email format)|0-1|-|
|specialDeliveryType|signifies shipment as return or cancellation|`RETURN`/`CANCELLATION`|0-1|-|
|affectedDelivery|reference to shipment being returned or cancelled|structure|0-1|-|
|- sourceSystemId|`BUR`/`DFLID`/`DIGIFLUX`|text|0-1|-|
|- id|the if of the affected shipment|text|0-1|-|


\* if `shippedFromAddress` or `shippedToAddress` are used to specify, respectively, the following conditions apply:
- shipment's sender or the recipient either `organisationName` or `firstName` and `lastName` must be provided.
- either phoneNumber or emailAddress must be provided (or both)


### delete a newly created shipment
_sender process_  
![BPMN diagram of the process *delete shipmemt*](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/30a402a897d5a04b2b9605f144b5648b4ffb0e57/resources/delete%20shipment.svg)
Within 30 minutes after creation, a shipment can be deleted by the sender (or anyone else authorised to act on their behalf). In this case the entry is physically deleted, i. e. removed from the digiFLUX data store. 
A shipment can be deleted via the web digiFLUX application or the API.  
To delete a shipment via the API, use `DEL {{baseUrl}}/digiflux/core/transactions/b2b/shipments/{sourceSystemId}/{id}`.

### automatically update state of newly created shipment
_system process_  
![BPMN diagram of the process "automatically update state of newly created shipment"](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/aff15177d32062b95a81d54b2010141e90ff2d87/resources/automatically%20update%20state%20of%20newly%20created%20shipment.svg)
If a newly created shipment isn't deleted within this 30 minutes time window, the digiFLUX backend system automatically sets the shipment state to, respectively, *sent* or *accepted*, depending on whether or not the recipient decided to auto-accept delivieries of the product type in question.

### accept or reject shipment
_recipient process_  
![BPMN diagram of the process "accept or reject shipment"](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/5d756c0f17f144b3e174b3d237cb3e5717951f14/resources/accept%20or%20reject%20shipment.svg)
If the recipient decided to accept or reject shipments manually, they can provide the appropriate feedback via the digiFLUX web application or via an API call. If the recipient chose the setting "accept manually with automated acceptance after 15 days" the system will change the state of transactions in the state *sent* to *accepted* after the deadline. A shipment can be accepted or rejected via the web digiFLUX application or the API.  

To accept a shipment via the API, use `PUT {{baseUrl}}/digiflux/core/transactions/shipments/{sourceSystemId}/{id}/status` with `newStatus` set to `ACCEPTED`.  

	{
	 "newStatus": "ACCEPTED"
	}

To reject a shipment via the API, use `PUT {{baseUrl}}/digiflux/core/transactions/shipments/{sourceSystemId}/{id}/status` with `newStatus` set to `REJECTED` and provide the rejection reason:

	{
	 "newStatus": "REJECTED",
	 "rejectionReason": "wrong product"
	}

### auto-accept overdue shipments on 30 January
_system process_  
![BPMN diagram of the process "accept or reject shipment"](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/3b946f916b7d6d8a604ec97e89f19e0895a89211/resources/auto-accept%20overdue%20shipments%20on%2030%20January.svg)  
On January 30th, the digiFLUX system automatically sets all transactions of the preceeding year, which are still in the state *sent* to *accepted*.

### get shipment set
_sender and recipient process_  
The system provides a list of shipments that match given search criteria.  
To search for shipments via the API, use `GET {{baseUrl}}/digiflux/core/transactions/shipments`.

### get shipment details
_sender and recipient process_  
![](https://raw.githubusercontent.com/blw-ofag-ufag/digiFLUX/b4edd85a0b0e353644f71c694668036714bff86b/resources/get%20shipment%20details.svg)
The system provides the details of a shipment specified by its ID.  
To obtain the details of a shipment via the API, use `GET {{baseUrl}}/digiflux/core/transactions/shipments/{sourceSystemId}/{id}`.





#using third party product identifiers
|product family|sourceSystemId|id|
|PLANT_PROTECTION_PRODUCT|approval # (INFOFITOZ|typically W-nnnn|
|FERTILISER|RPC|CPID|
|TRADE_PRODUCT|GTIN|12-digit GTIN|
|FEEDSTUFF|your UID|your own article no|



### enum values

**productFamily**
* PLANT_PROTECTION_PRODUCT
* FERTILISER
* FARM_MANURE_RECYCLING
* FEEDSTUFF
* TRADE_PRODUCT _(for products identified by their GTIN)_
* DRESSED_SEED _(currently not in use)_

**unit** (of delivered quantities)
Delivery amounts have to be classified with a unit for mass, volume or countable entities. The following units are permissible:



|type of product|accepted units|note|
|---|---|---|
|solids|kg and t|quantities are always stored in kg - delivery notifications in tonnes are thus multiplied by 1000. (1.2 t is stroed as 1200 kg.)|
|liquids and suspensions|m3 and l|quantities are always stored in m3 - delivery notifications in liters are thus divided by 1000 (1.2 l is stored as 0.0012 m3)|
|countable items|pc|products that are sold e. g. as tabs and for which kg or m3 aren't meaningful.

**valid units by product family**
|product family|kg , t|m3, l|pc|
|---|---|---|---|
|PLANT_PROTECTION_PRODUCT|✅|✅|❌|
|FERTILISER|✅|✅|❌|
|FARM_MANURE_RECYCLING|✅|✅|❌|
|FEEDSTUFF|✅|✅|❌|
|TRADE_PRODUCT|❌|❌|✅|


Canton

[ AG, AI, AR, BE, BL, BS, FR, GE, GL, GR, JU, LU, NE, NW, OW, SG, SH, SO, SZ, TG, TI, UR, VD, VS, ZG, ZH ]

Country
[ AD, AE, AF, AG, AI, AL, AM, AO, AQ, AR, AS, AT, AU, AW, AX, AZ, BA, BB, BD, BE, BF, BG, BH, BI, BJ, BL, BM, BN, BO, BQ, BR, BS, BT, BV, BW, BY, BZ, CA, CC, CD, CF, CG, CH, CI, CK, CL, CM, CN, CO, CR, CU, CV, CW, CX, CY, CZ, DE, DJ, DK, DM, DO, DZ, EC, EE, EG, EH, ER, ES, ET, FI, FJ, FK, FM, FO, FR, GA, GB, GD, GE, GF, GG, GH, GI, GL, GM, GN, GP, GQ, GR, GS, GT, GU, GW, GY, HK, HM, HN, HR, HT, HU, ID, IE, IL, IM, IN, IO, IQ, IR, IS, IT, JE, JM, JO, JP, KE, KG, KH, KI, KM, KN, KP, KR, KW, KY, KZ, LA, LB, LC, LI, LK, LR, LS, LT, LU, LV, LY, MA, MC, MD, ME, MF, MG, MH, MK, ML, MM, MN, MO, MP, MQ, MR, MS, MT, MU, MV, MW, MX, MY, MZ, NA, NC, NE, NF, NG, NI, NL, NO, NP, NR, NU, NZ, OM, PA, PE, PF, PG, PH, PK, PL, PM, PN, PR, PS, PT, PW, PY, QA, RE, RO, RS, RU, RW, SA, SB, SC, SD, SE, SG, SH, SI, SJ, SK, SL, SM, SN, SO, SR, SS, ST, SV, SX, SY, SZ, TC, TD, TF, TG, TH, TJ, TK, TL, TM, TN, TO, TR, TT, TV, TW, TZ, UA, UG, UM, US, UY, UZ, VA, VC, VE, VG, VI, VN, VU, WF, WS, YE, YT, ZA, ZM, ZW ]

The applicable transaction unit for a specific product is specified in its entry in the digiFLUX product catalogue.

> [!NOTE]
> For trade products (products sold in containers such as bottles or bags and labelled with a GTIN bar code) the product definition contains information about the contents. If a vendor sells e. g. two 3.5 liter bottles of a specific plant protection product, the recipient's inventory of said product will be increased by 7 liters.

<table>
  <tr>
    <th>Header 1</th>
    <th>Header 2</th>
  </tr>
  <tr>
    <td style="background-color: rgb(255, 99, 71);">Cell a</td>
    <td style="background-color: green;">Cell b</td>
  </tr>
</table>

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




|Column|must|format|example / note|corresponding API attribute|eCH std|
|---|---|---|---|---|---|
|Liefer-Nr.<br>*Delivery-No external*||||||
|Kassensystem<br>|||||
|Name Kassensystem<br>*external system name*|||||
|Delivery date<br>*Lieferdatum*|y|YYYY-MM-DD|2024-31-12|shipmentDate|y|
|Comment<br>*Kommentar*|n|text|"Ihre Bestellung vom 20.10.2024"|comment|y|
|Product-ID<br>*Produkt-ID*|y|text|||y|
|Quantity<br>*Menge*|y|num|5.000|quantity.value||
|Unit<br>*Einheit*|y|["KG", "M3", "PC"]|farmyard & recycled fertilisers must be declared in "KG" or "M3" |quantity.unit||
|ID Sender inventory<br>*ID Abgeber Vorrat*|y|text||||
|Typ Abgeber Vorrat<br>*Type Sender inventory*|y|["DIGIFLUX", "BUR", "AGATE"]|DIGIFLUX → id is digiFLUX inventory ID<br>BUR → id is a BUR no<br>AGATE → id is Agate no of a person|shippedFromStock.id||
|Firstname Sender inventory<br>*Vorname Abgeber Vorrat*|cond|text|mandatory for pseudo inventory with private address|shippedToAddress.lastName|n|
|<br>*Nachname Abgeber Vorrat*|cond|text||shippedToAddress.lastName||
|Lastname Sender inventory<br>*Company name Sender inventory*|Cond|text|see above|shippedToAddress.companyName||
|Street Sender inventory<br>*Straße Abgeber Vorrat*|cond|text|see above|||
|House number Sender inventory<br>*Hausnummer Abgeber Vorrat*|cond|text|see above|||
|Postal code Sender inventory<br>*Postleitzahl Abgeber Vorrat*|cond|text|see above|||
|City Sender inventory<br>*Stadt Abgeber Vorrat*|cond|text|see above|||
|Country Sender inventory<br>*Land Abgeber Vorrat*|cond|text|see above|||
|Canton Sender inventory<br>*Kanton Abgeber Vorrat*|cond|text|see above|||
|Phone number Sender inventory<br>*Telefonnummer Abgeber Vorrat*|cond|text|see above|||
|Email Sender inventory<br>*E-Mail Abgeber Vorrat*|cond|text|see above|||
|ID Recipient inventory<br>*ID Empfänger Vorrat*|cond|text|see above|||
|Type Recipient inventory<br>*Typ Empfänger Vorrat*||||
|Firstname Recipient inventory<br>*Vorname Empfänger Vorrat*|cond|text|mandatory if type recipient inventory|||
|Lastname Recipient inventory<br>*Nachname Empfänger Vorrat*|cond|text|see above|||
|Company name Recipient inventory<br>*Firmenname Empfänger Vorrat*|cond|text|see above|||
|Street Recipient inventory<br>*Straße Empfänger Vorrat*|cond|text|see above|||
|House number Recipient inventory<br>*Hausnummer Empfänger Vorrat*|cond|text|see above|||
|Postal code Recipient inventory<br>*Postleitzahl Empfänger Vorrat*|cond|text|see above|||
|City Recipient inventory<br>*Stadt Empfänger Vorrat*|cond|text|see above|||
|Country Recipient inventory<br>*Land Empfänger Vorrat*|cond|text|see above|||
|Canton Recipient inventory<br>*Kanton Empfänger Vorrat*|cond|text|see above|||
|Phone number Recipient inventory<br>*Telefonnummer Empfänger Vorrat*|cond|text|see above|||
|Email Recipient inventory<br>*E-Mail Empfänger Vorrat*|cond|text|see above|||
|Proxy <br>*Backup*|yes|bool|[TRUE, FALSE]|TRUE if backup address is used||
|Proxy Lastname<br>*Backup Nachname*|cond|text|mandatory of Backup is set to TRUE|backupToAddress.name||
|Proxy Firstname<br>*Backup Vorname*|cond|text|see above|backupToAddress.givenName||
|Proxy Birthdate<br>*Backup Geburtsdatum*|cond|YYYY-MM-DD|see above|backupToAddress.dateOfBirth||
|Proxy Email<br>*Backup E-Mail*|cond|text|see above|backupToAddress.email||
|Proxy Postalcode<br>*Backup Postleitzahl*|cond|text|see above|backupToAddress.zip||
|Proxy City<br>*Backup Ort*|cond|text|see above|backupToAddress.city||
|Proxy Canton<br>*Backup Kanton*|cond|text|see above|backupToAddress.canton||
|Proxy Phone<br>*Backup Telefon*|cond|text|see above|backupToAddress.phone||

