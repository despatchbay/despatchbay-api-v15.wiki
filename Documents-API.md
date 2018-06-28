> **The Documents API is not part of the Despatch Bay SOAP API but acts as a companion API to it**

> The Documents API supersedes the PDF Labels Webservice. It provides all the features of the old service whilst adding support for manifests.
The Despatch Bay Documents API provides a means of programatically requesting label and manifest documents relating to shipments and collections in Despatch Bay.



## Endpoints
The Documents API is composed of two endpoints.
### Labels
`https://api.despatchbay.com/documents/v1/labels`

The labels endpoint allows a client to obtain one or more shipping labels relating either to one or more shipments or to a single collection. For more information about labels see [Working with Labels](#working-with-labels).

### Manifest
`https://api.despatchbay.com/documents/v1/manifest`

The manifest endpoint allows a client to obtain a manifest document relating to a single Despatch Bay collection. For more information about manifests see [Working with Manifests](#working-with-manifests).

## Working with Labels

The labels endpoint supports the fetching of labels relating to either:

* [A single shipment](#obtaining-labels-for-a-single-shipment)
* [Multiple shipments](#obtaining-labels-for-multiple-shipments)
* [A single collection](#obtaining-labels-for-a-single-collection)

### Document IDs
A document ID identifies either a shipment or a collection and can be used to obtain labels and/or manifest documents.

Document IDs are obtained from the Despatch Bay API's [Shipping Service](Shipping-Service).

Document IDs are only generated once a shipment has been booked and paid for, eg. using the [BookShipments](Shipping-Service#bookshipments) call in the Despatch Bay API's [Shipping Service](Shipping-Service).

> **Important:** Your document IDs must be considered secret. You should never reveal your document IDs to an end user or send an end user directly to a Documents API endpoint. Rather the Documents API should be used internally by your application to obtain documents for use by you or your end user indirectly.

### Label Parameters

| Parameter | Accepted values       | Required | Description                                                                                                            |
|-----------|-----------------------|:--------:|------------------------------------------------------------------------------------------------------------------------|
| format    | `pdf` or `base64`     |     Y    | `pdf` returns an `application/pdf` document <br> `base64` returns a base64 string encoding of an `application/pdf` document |
| layout    | `1A6`, `1A4` or `2A4` |     N    | `1A6` produces an A6 label on an A6 page <br> `1A4` produces a document with one A6 label image set within each A4 landscape page <br> `2A4` produces a document with two A6 label images set within each A4 landscape page <br> **If this parameter is omitted then the default layout preference for the Despatch Bay account will be used.** We would always recommend explicitly setting the layout parameter as the default preference can be changed by the account owner at any time through the Despatch Bay control panel         |

> **Tip:** It is important to note that shipment can contain multiple parcels and that some international services may actually return more than one label per parcel. Therefore the number of pages returned should never be assumed.

### Obtaining labels for a single shipment

To obtain the labels for a single shipment you must pass the Document ID of the shipment to the labels endpoint. This method of obtaining labels is most suited to a use case whereby labels are printed one at a time immediately or soon after booking. It is necessary to pass a `format` parameter, either `pdf` or `base64` and you may pass a `layout` parameter if you wish to specify a particular layout option.

**Example URL:**

`https://api.despatchbay.com/documents/v1/labels/{shipment_document_id}?format=pdf&layout=1A6`

### Obtaining labels for multiple shipments

To obtain the labels for multiple shipment you can pass a comma-separated list of Document IDs to the labels endpoint. Please note however that this method is not recommended for large numbers of document ids as you may run into maximum URL length issues.

It is necessary to pass a `format` parameter, either `pdf` or `base64` and you may pass a `layout` parameter if you wish to specify a particular layout option.

**Example URL:**

`https://api.despatchbay.com/documents/v1/labels/{shipment_document_id},{shipment_document_id},{shipment_document_id}?format=pdf&layout=1A6`

### Obtaining labels for a single collection

To obtain all the labels for a single collection you can pass the Document ID of a collection to the labels endpoint. This method of obtaining labels is most suited to a use case where labels are booked throughout the day and printed en masse before collection.

It is necessary to pass a `format` parameter, either `pdf` or `base64` and you may pass a `layout` parameter if you wish to specify a particular layout option.

**Example URL:**

`https://api.despatchbay.com/documents/v1/labels/{collection_document_id}?format=pdf&layout=1A6`

### Important Notes on Label Usage

The labels generated by Despatch Bay are approved courier shipping labels and should not be modified in any way. Care should be taken to ensure that labels are printed at 100% scale.

> **Each label image should be physically printed at A6 size (105 x 148mm).**

Any deviation from the specified dimensions may cause scanning errors causing your shipments to be delayed or misrouted by our partner couriers.

It is acceptable to store generated labels for future use but care should be taken so that
no label is inadvertently used more than once. Once a label has been printed and used
it should be put beyond use. 

> **Warning:** Neither Despatch Bay nor our partner couriers will be held responsible for issues arising from duplicate labels entering the network. Duplicate labels may cause delayed, misrouted or lost items and upon detection by our partner couriers your account may be subject to penalties or closure.

## Working with Manifests

A manifest document is an itemised list of parcels included in a single collection. For some couriers this document may act as a collection receipt whilst for others it is merely for your own reference. The manifests endpoint supports the fetching of manifest documents relating to a single collection.

### Manifest Parameters

| Parameter | Accepted values       | Required | Description                                                                                                            |
|-----------|-----------------------|:--------:|------------------------------------------------------------------------------------------------------------------------|
| format    | `pdf` or `base64`     |     Y    | `pdf` returns an `application/pdf` document <br> `base64` returns a base64 string encoding of an `application/pdf` document |

### Obtaining a manifest for a single collection

To obtain the manifest document for a single collection you can pass the Document ID of a collection to the manifests endpoint. 

It is necessary to pass a `format` parameter, either `pdf` or `base64`

**Example URL:**

`https://api.despatchbay.com/documents/v1/manifests/{collection_document_id}?format=pdf`