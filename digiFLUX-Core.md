# Shipments
This section explains how shipments of plant protection products, etc. can be administered via the digiFLUX API.
## Shipment state diagram
![Depiction of a shipments states](https://github.com/blw-ofag-ufag/digiFLUX/blob/main/resources/shipment%20state%20diagram%20with%20rejected%20substates.png)

After creation, a shipment is in the state *created*. Within 30 minutes it can be deleted by the provider (or anyone else authorised to administer the same inventory, In this case the entry is physically deleted, i. e. removed from the digiFLUX data store.

If a newly created shipment isn't deleted within 30 minutes, the digiFLUX backend system automatically sets the shipment state to, respectively, *sent" or *accepted", depending on whether or not the recipient decided to auto-accept delivieries of the product type in question.

If the recipient decided to accept or reject shipments manually, they can do so.