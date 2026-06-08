# Vanex Developer API Reference

This is the official developer API reference for integrating custom applications (Laravel, Node.js, Shopify, custom PHP, etc.) with the **Vanex Client Portal**.

---

## 1. Authentication & Base URL

* **API Base URL:** `https://app.vanex.ly/api/v1`
* **Authorization Scheme:** HTTP Bearer Token
* **Required Common Headers:**
  ```http
  Accept: application/json
  Authorization: Bearer <access_token>
  ```

### User Login (Authenticate)
To obtain an access token, make a POST request with your client credentials.

* **Endpoint:** `POST /authenticate`
* **Headers:**
  ```http
  Content-Type: application/json
  ```
* **Request Body:**
  ```json
  {
    "email": "developer@example.com",
    "password": "YOUR_PASSWORD"
  }
  ```
* **Response (200 OK):**
  ```json
  {
    "status_code": 200,
    "message": "تم تسجيل الدخول",
    "data": {
      "access_token": "394752|ZsRfMH8wbycacvASQ5WHXdBWxk7qvuPxQlCmxkJl",
      "token_type": "Bearer",
      "user": {
        "id": 14437,
        "name": "John Doe",
        "email": "developer@example.com",
        "company": 99999
      }
    }
  }
  ```

---

## 2. Local Shipments (الشحنات المحلية)

This section covers creating standalone, custom local shipments where packaging and inventory are managed at your own premises.

### Creating a Custom/Normal Shipment
* **Endpoint:** `POST /customer/package`
* **Headers:** `Content-Type: application/json`
* **Parameters Rules:** Set `packageDetailsType` to `1` for Custom Shipment. The `products` parameter should be passed as an empty array `[]`.

#### Request Payload Example:
```json
{
  "reciever": "John Doe",
  "phone": "0912345678",
  "phone_b": "0921234567",
  "city": 42,
  "address_child": 1139,
  "address": "Airport Road, Tripoli",
  "packageDetailsType": 1,
  "qty": 2,
  "price": 120.00,
  "total_amount": 120.00,
  "description": "2x Blue Shirts",
  "sticker_notes": "Call before delivery",
  "width": "35",
  "leangh": "35",
  "height": "35",
  "insurance": false,
  "breakable": false,
  "payment_methode": "cash",
  "paid_by": "customer",
  "commission_by": "customer",
  "extra_size_by": "customer",
  "is_online_payable": 0,
  "online_payment_by": "customer",
  "inspection_allowed": 1,
  "measuring_is_allowed": 0,
  "heat_intolerance": 0,
  "casing": 0,
  "partial_delivery": 0,
  "products": []
}
```

#### Request Fields Details:

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `reciever` | String | **Yes** | Full name of the package recipient. |
| `phone` | String | **Yes** | Recipient's primary phone number (e.g. `0912345678`). |
| `phone_b` | String | No | Recipient's backup contact phone number. |
| `city` | Integer | **Yes** | Destination City ID (obtained from cities lookup). |
| `address_child` | Integer | No | Destination Region/Sub-City ID. |
| `address` | String | **Yes** | Detailed shipping address for courier routing. |
| `packageDetailsType` | Integer | **Yes** | `1` for Custom/Normal, `2` for Safe Storage items. |
| `qty` | Integer | **Yes** | Total count of items inside the shipment. |
| `price` | Float | **Yes** | Value of package contents. |
| `total_amount` | Float | No | Cash On Delivery (COD) value to collect from recipient (if different or COD). |
| `description` | String | **Yes** | Description of the package contents. |
| `sticker_notes` | String | No | Custom memo printed on the waybill/sticker (max 35 chars). |
| `leangh` / `width` / `height` | String | **Yes** | Package dimensions in cm. Default is `"35"` for each. *(Spelling quirk: `leangh`)* |
| `payment_methode` | String | **Yes** | Payment method. **Always set to `"cash"`** (even if the customer pays online, as online payment capability is separately controlled by the `is_online_payable` parameter). |
| `paid_by` | String | **Yes** | Who pays basic shipping cost (`"customer"` or `"market"`). |
| `commission_by` | String | **Yes** | Who pays the cash collection fee (`"customer"` or `"market"`). |
| `extra_size_by` | String | **Yes** | Who pays oversized package charges (`"customer"` or `"market"`). |
| `is_online_payable` | Integer | **Yes** | Enables/disables online payment option for the customer (`0` or `1`). |
| `online_payment_by` | String | **Yes** | Who pays the online transaction fee (`"customer"` or `"market"`). |
| `inspection_allowed` | Integer | **Yes** | Allow customer to inspect contents before paying (`0` or `1`). |
| `measuring_is_allowed`| Integer | **Yes** | Allow customer to try-on / measure the items (`0` or `1`). |
| `heat_intolerance` | Integer | **Yes** | Mark if contents are sensitive to heat (`0` or `1`). |
| `casing` | Integer | **Yes** | Packaging request type (`0` for none, `1` for active). |
| `partial_delivery` | Integer | **Yes** | Allow partial delivery/returns of package items (`0` or `1`). |
| `breakable` | Boolean | **Yes** | Mark package as fragile (`true`/`false`). |
| `insurance` | Boolean | **Yes** | Request package insurance (`true`/`false`). |
| `products` | Array | **Yes** | Set to empty array `[]` for custom shipments. |

#### Response (201 Created):
```json
{
  "status_code": 201,
  "message": "تم إضافة طلب تجميع جديد.",
  "id": 84612,
  "errors": false
}
```

### Track Package
* **Get Details by Code:** `GET /customer/package/{waybill_code}`
* **Get Tracking Logs:** `GET /customer/package/{waybill_code}/logs`

---

### B. Cities, Sub-Cities & Shipping Prices Lookup
To retrieve the list of delivery cities, their sub-cities (locations/neighborhoods), and their respective shipping prices:

* **Endpoint:** `GET /city/all`
* **Response Sample (200 OK):**
  ```json
  {
    "status_code": 200,
    "message": "قائمة أسماء المدن",
    "data": [
      {
        "id": 1,
        "name": "طرابلس",
        "price": 15,                     // Base shipping price for this city (LYD)
        "branch": 1,
        "code": "TIP",
        "locations": [                   // Sub-cities / Neighborhoods
          {
            "id": 70,
            "name": "السياحية",
            "parent_city": 1,
            "price": 15,                 // Shipping price for this sub-city (LYD)
            "code": "TIP"
          }
        ]
      }
    ]
  }
  ```

---

## 3. International Shipments (الشحنات الدولية)

International shipping allows customers to obtain international delivery addresses at forwarding warehouses to forward items into Libya.

### A. Warehouses & Inbound Addresses
Fetch international warehouse shipping addresses:
* **List Addresses:** `GET /customer/international/address`
* **Show Specific Address:** `GET /customer/international/address/{address_id}`

### B. Track International Packages
* **List Packages:** `GET /customer/international/packages`
* **Get Details by ID:** `GET /customer/international/packages/{package_id}`
* **Get Details by Tracking Code:** `GET /customer/international/packages/code/{package_code}`

### C. Wallet & Rates
* **Get Wallet Balance:** `GET /customer/international/wallet/balance`
* **Get Transactions:** `GET /customer/international/wallet/transactions` (Supports query parameters `page`, `per_page`, `from_date`, `to_date`).
* **Get Shipping Price List:** `GET /customer/international/shipping-prices`

### D. Bind International Package to Local Delivery
When an international forwarding package arrives locally, register it for courier delivery to the customer's house by executing a standard package creation payload `POST /customer/package` containing the `international_package_code`:

* **cURL Command:**
  ```bash
  curl -X POST "https://app.vanex.ly/api/v1/customer/package" \
       -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
       -H "Accept: application/json" \
       -H "Content-Type: application/json" \
       -d '{
         "reciever": "John Doe",
         "phone": "0912345678",
         "address": "Airport Road, Tripoli",
         "packageDetailsType": 1,
         "qty": 1,
         "price": 0,
         "description": "Clothes forwarded from Turkey",
         "width": "35",
         "leangh": "35",
         "height": "35",
         "paid_by": "customer",
         "commission_by": "customer",
         "extra_size_by": "customer",
         "partial_delivery": false,
         "international_package_code": "TR-1234567"
       }'
  ```

---

## 4. Safe Storage (التخزين الآمن)

The Safe Storage system handles items stored in the Vanex fulfillment centers, including stock management, inbound/outbound warehouse requests, and dispatching packages directly from warehouse stock.

### A. Product Catalog Management

#### 1. List Products
* **Endpoint:** `GET /safe-storage/products`
* **Query Parameters:**
  * `instock` (Optional, Integer): Set to `1` to filter items with stock $> 0$.

#### 2. Create Product
Create a product profile in safe storage. This requires a `multipart/form-data` payload to upload files.
* **Endpoint:** `POST /safe-storage/products`
* **Headers:** `Content-Type: multipart/form-data`
* **Payload Fields:**
  * `name` (String, Required): Product name.
  * `product_code` (String, Required): Barcode / SKU code.
  * `storage_product_type_id` (Integer, Required): Category ID (from Product Types lookup).
  * `unit_price` (Float/String, Required): Product unit price.
  * `color_id` (Integer, Required): Color ID (from Colors lookup).
  * `storage_price_id` (Integer, Required): Care type ID (from Storage Prices lookup).
  * `unit` (String, Required): Dimension unit (e.g. `"cm"`, `"m"`).
  * `length` / `width` / `height` (Integer, Optional): Defaults to `35`.
  * `min_stock` (Integer, Optional): Alert threshold when stock drops.
  * `box_qty` (Integer, Optional): Box size capacity. Default `1`.
  * `specs` (String, Optional): JSON stringified array of care specification IDs (e.g. `"[1, 2]"`).
  * `image` (Binary File, Optional): Product photo upload.
  * `notes` (String, Optional): Custom remarks.

#### 3. Update Product
* **Endpoint:** `POST /safe-storage/products?product_id={product_id}`
* **Headers:** `Content-Type: multipart/form-data`
* **Payload Fields:** Same fields as product creation.

#### 4. Delete Product
* **Endpoint:** `DELETE /safe-storage/products/{product_id}`

---

### B. Warehouse Inbound & Outbound Requests (طلبات إدخال وإخراج المخزن)

These requests coordinate shipping batch products into the warehouse (Inbound/Entry), or withdrawing them (Outbound/Exit).

* **Create Storage Order Endpoint:** `POST /safe-storage/orders/store`
* **Headers:** `Content-Type: multipart/form-data`
* **Request Fields:**
  * `type_id` (Integer, Required): Set to:
    * `1` = **Inbound / Entry Request (طلب إدخال منتجات للمخزن)**
    * `2` = **Outbound / Exit Request (طلب إخراج منتجات من المخزن)**
  * `products` (String, Required): JSON string representing selected product IDs and quantities:
    ```json
    "[{\"id\":5641,\"qty\":15}]"
    ```
* **List Inbound/Outbound Storage Orders:** `GET /safe-storage/orders`
* **Cancel/Delete Order:** `DELETE /safe-storage/orders/{order_id}`

---

### C. Inventory List (جرد المخزون)

Retrieve real-time stock balances across all warehouses.
* **Endpoint:** `GET /safe-storage/inventory`
* **Response Sample (200 OK):**
  ```json
  {
    "status_code": 200,
    "data": {
      "data": [
        {
          "store_id": 99999,
          "product": 5641,
          "qty": 102,                 // Physical stock qty in warehouse
          "reserved_qty": 0,          // Quantity allocated to ongoing sales
          "reserved_with_status_1": 99,
          "storage_product": {
            "id": 5641,
            "name": "صنف تجربة",
            "product_code": "SKU-001",
            "unit_price": "10.00",
            "sku": "999995641"
          }
        }
      ]
    }
  }
  ```

---

### D. Lookups & Constants Helpers
Query these lists to obtain valid IDs for category, color, or care-tier fields:
* **Product Categories:** `GET /safe-storage/product-types` (e.g. Household `id=1`, General `id=12`).
* **Product Colors:** `GET /safe-storage/colors` (e.g. White `id=1`, Black `id=2`).
* **Care Specifications:** `GET /safe-storage/storage-specs` (e.g. Fragile `id=1`, Perishable `id=2`).
* **Fulfillment Care Tiers:** `GET /safe-storage/storage-prices` (e.g. Standard Care `id=7`, Special Care `id=8`).

---

### E. Dispatching/Creating a Shipment from Safe Storage

To ship products stored in the Vanex warehouse directly to a customer, make a POST request to `/customer/package` with `packageDetailsType` set to `2`, and specify the product items inside the `products` parameter.

#### Step 1: Calculate Package Totals
1. **Total Quantity (`qty`):** Sum of quantities of all selected products.
   $$\text{qty} = \sum \text{product.qty}$$
2. **Total Price (`price`):** Total COD/Value to collect from the recipient.
   $$\text{price} = \sum (\text{product.qty} \times \text{product.unit\_price})$$

#### Step 2: Send Package Creation Payload
Add the mapped products inside the `products` parameter as a JSON-encoded array string.

* **Endpoint:** `POST /customer/package`
* **cURL Command:**
  ```bash
  curl -X POST "https://app.vanex.ly/api/v1/customer/package" \
       -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
       -H "Accept: application/json" \
       -H "Content-Type: application/json" \
       -d '{
         "reciever": "John Doe",
         "phone": "0912345678",
         "phone_b": "0921234567",
         "city": 42,
         "address_child": 1139,
         "address": "Airport Road, Tripoli",
         "packageDetailsType": 2,
         "qty": 3,
         "price": 30.00,
         "description": "صنف تجربة عدد 3",
         "sticker_notes": "Fragile items",
         "width": "35",
         "leangh": "35",
         "height": "35",
         "insurance": false,
         "breakable": true,
         "payment_methode": "cash",
         "paid_by": "customer",
         "commission_by": "customer",
         "extra_size_by": "customer",
         "products": "[{\"id\":5641,\"qty\":3,\"unit_price\":\"10.00\"}]"
       }'
  ```

---

## 5. Pickup Requests (طلبات التجميع)

Submit request for a Vanex courier driver to pick up packages from the store.

* **List Previous Pickups:** `GET /customer/collects/status` (Params: `status`: `1` for pending, `2` for completed, `3` for cancelled).
* **Cancel Request:** `DELETE /customer/collects/{collect_id}`
* **Book a Pickup Driver:**
  * **Endpoint:** `POST /customer/collects`
  * **cURL Command:**
    ```bash
    curl -X POST "https://app.vanex.ly/api/v1/customer/collects" \
         -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
         -H "Accept: application/json" \
         -H "Content-Type: application/json" \
         -d '{
           "phone": "0912121020",
           "phone_2": "0920000000",
           "num_pkg": 3,
           "address": "Airport Road, Tripoli",
           "notes": "Pick up after 4 PM",
           "services": {
             "sett": 1,
             "returns_request": 0,
             "ready": 1,
             "packaging": 0,
             "has_products": 0
           }
         }'
    ```

> [!WARNING]
> The `services` parameter must be sent as an **Object** containing integer/boolean flags (`0` or `1`). Sending `services` as a flat array of strings (e.g. `["ready", "sett"]`) is invalid and will trigger a **422 Validation Error**: `"services": ["يجب اختيار خدمة واحدة على الأقل."]`.

#### Available Services Keys:
* `sett` (0 or 1): Request Financial Settlement (طلب تسوية مالية).
* `returns_request` (0 or 1): Request Customer Returns (طلب المسترد).
* `ready` (0 or 1): Shipments ready for collection (الشحنات الجاهزة للتسليم).
* `packaging` (0 or 1): Re-packaging request.
* `has_products` (0 or 1): Warehouse inbound entry request.
