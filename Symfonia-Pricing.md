# User Guide Docs **Symfonia Pricing**


## **Gambaran Umum** 

---
<p align="justify">
Untuk mengikuti pertumbuhan, Anteraja memiliki tim yang terdiri dari sales support untuk membantu proses onboarding pelanggan dan juga mengelola pembuatan master data di Symphonia untuk setiap pelanggan yang terdaftar secara manual.
Anteraja adalah perusahaan yang menyediakan layanan logistik kepada pelanggan. Saat ini, Anteraja memiliki 4 segmentasi pelanggan :

- Perusahaan (B2B)
- UMKM (Sosio)
- Pengumpul (B2B2C)
- Ritel (C2C) 

Tim Sales Support hanya terdiri dari beberapa orang dan dengan pesatnya pertumbuhan pengguna AnterAja, mereka menemukan bahwa proses manual memakan banyak waktu dan proses manual akan memiliki kemungkinan kesalahan manusia (ketidakkonsistenan data) saat membuat. Untuk mempercepat proses onboarding, sepertinya saat ini adalah waktu yang tepat untuk mengotomatisasi proses registrasi dan master data pelanggan di Symphonia Pricing.

Setiap segmentasi pelanggan dipertahankan dan didaftarkan dalam sistem harga bernama Symphonia. Tujuan utama dari symphonia adalah untuk mendaftarkan customer master dan menyediakan konfigurasi yang berguna untuk menentukan harga dan discount yang akan didapat ketika customer melakukan pemesanan.

Untuk mengakses Aplikasi Symfonia Pricing dapat mengunjungi:

https://symfonia.anteraja.id/auth/login

> _Tampilan halaman utama Symfonia Pricing ketika login ke Aplikasi_

<img width="1500" height="620" alt="image" src="https://github.com/user-attachments/assets/6ac6d707-be43-4fc0-8593-5666dbeceb67" />

</p>


### **Target Audiens**
---

Dokumen ini ditujukan untuk dikonsumsi oleh pihak-pihak berikut:
- Dev Manager
- Project Manager
- Product Owner
- Finance 
- Sales Support

### **Fungsi Menu Aplikasi**
---

Pada aplikasi Symfonia Pricing terdapat banyak modul dengan fungsi masing-masing, berikut penjelasan setiap menunya.


| **Menu Aplikasi**         | **Fungsi**                                                                                      	|
|---------------------------|------------------------------------------------------------------------------------------------	|
| **Bebas Ongkir**          |                                                                                            	|
| BO Config                 | Melakukan konfigurasi Bebas Ongkir untuk customer berdasarkan Quotation type                      |
| BO Rate                   | Melakukan konfigurasi Bebas Ongkir untuk customer berdasarkan coverage area                       |
| **Product Matrix Management** | Melakukan konfigurasi product, service dan handling code untuk master Service Anteraja	|
| **Product Structure Management** | Melakukan konfigurasi product service Anteraja                                          	|
| **Quotation Management**  |                                                                                            	|
| Create Quotation          | Untuk mengelola data yang diberikan pada pelanggan setelah adanya permintaan penawaran harga      |
| Convert to Partner Price  | Melakukan convert data Quotation masuk ke menu partner price                                      |
| **Service Agreement**     | Untuk mengelola data customer berupa form perjanjian kesepakatan harga secara digital, dan menaftarkan customer onboarding atau customer baru yang akan bekerja sama dengan Anteraja         	                                        |
| **Partner Price**         | Untuk mengelola dan melakukan konfigurasi harga kesepakatan customer dengan Anteraja           	|
| **Setting Template**      | Untuk menambahkan konfigurasi template untuk menentukan harga promo dan diskon untuk customer. 	|
| **History Report**        | Untuk menampilkan seluruh data history report yang di download pada aplikasi Symfonia.         	|
| **Check Pricing**         | Untuk melakukan check harga untuk setiap customer                                              	|
| **Insurance**             |                                                                                                   |
| Vendor                    | Master Data untuk melakukan konfigurasi setting harga insurance pada masing-masing vendor         |
| Customer                  | Master Data untuk melakukan konfigurasi setting harga insurance pada masing-masing customer       |
| **Master**                |                                                                                                   |
| Price                     | Master Data untuk membuat harga pada template yang tersedia                                       |
| Coverage                  | Master Data untuk melihat service coverage yang tersedia                                          |
| **Rules for Surcharge**   | Master Data untuk mengelola setting rules untuk pengiriman berdasarkan surcharge                  |
| **Master Coverage Additional** | Master Data untuk menambahkan data coverage berdasarkan origin dan destination               |
| **Customer PayOD**        | Menampilkan data customer yang termasuk PayOD                                                     |
| **Billing**               | Untuk melihat data tagihan partner                                                                |
| **Promotion**             | Untuk menambahkan rencana promo yang akan digunakan                                               |
| **Partner Branch**        | Untuk mengelola data partner branch                                                               |
| **Big Seller Report**     | Untuk mengelola data big Seller Report                                                            |
| **Report PayOD**          | Untuk mengelola data Report PayOD                                                                 |


---

### **Artikel Terkait**

<br>

> [Artikel](https://dev.azure.com/anteraja/Docs/_wiki/wikis/Docs.wiki/2923/User-Guide-Relate-Article)

---

### **Rekomendasi Konten**

<br>

> [Artikel](/Anteraja-Docs/Environment-IT-Dev-Anteraja/Template/Bahan-Template/Tampilan-apa-saja-yang-dapat-dilihat-oleh-user-superadmin?)

----

## Reverse Logistic

### **Gambaran Umum**
---

Menu Reverse Logistic berfungsi untuk upload data pricing dari client dengan format excel. Sehingga user input data customer berdasarkan CMDM, Client Code, Code Origin Destination, Price dan Efective Date. Kemudian file excel diupload pada aplikasi sampai proses selesai. Setelah proses upload maka data akan diproses oleh ETL dan user menunggu status file yang terakhir di upload yaitu sukses atau gagal. 

Untuk semua history upload akan masuk ke menu [History Report](/Anteraja-Docs/Enterprise-App-Dev/Finance-&-Acc-HC-Developer/Symfonia-Pricing/User-Guide-Docs/History-Report) dan jika data gagal, file dapat di download dengan informasi status "Information Failed" sehingga user harus melakukan proses upload ulang.

> _Note :_
> _1. Ketika 1 user masih melakukan upload dengan status "Uploading file" tetap disable._
> _2. User dapat upload lagi ketika status sukses atau gagal._
> _3. Ketika upload file .xlsx harus terdapat nama **"Reverse Logistics."**_

### **Gambaran Fungsional**
---
Untuk mengakses menu ini yaitu klik menu **Reverse Logistic | Upload.**

> _Tampilan dan penjelasan singkat tentang functional yang terdapat pada halaman utama Reverse Logistics Upload._

<img width="1500" height="340" alt="image" src="https://github.com/user-attachments/assets/c65db130-9eda-45c6-abde-27df158c3bbd" />


## **Petunjuk Penggunaan**
### A. Upload Data Reverse
---

> _Halaman utama yang terdapat pada menu Reverse Upload._
> _**Notes!** : Pastikan ketika akan upload file, status "Upload success atau failed"_

<img width="1500" height="340" alt="image" src="https://github.com/user-attachments/assets/a8c3dfba-da2e-4395-96f6-a57d9696aaed" />

<img width="548" height="103" alt="image" src="https://github.com/user-attachments/assets/baea0334-d5a3-4689-b450-81fc16b3ece6" />


> _Template excel dan contoh pengisian file._

1. Klik menu Upload.
2. Download template .xlsx pada aplikasi.
3. Setelah pengisian data sudah sesuai, klik button **Browse** dan pilih file pada PC.

   > _Pastikan nama file dengan terdapat kata Reverse Logistics"_

4. Klik button upload maka status akan berubah menjadi "Uploading File"

   > _Kemudian data akan diproses pada ETL dan informasi sukses dan gagal akan ditampilkan pada status._

### B. Keterangan Status Form Upload
---

#### a. Status Uploading

Proses setelah melakukan upload file, setelah diproses oleh ETL akan menampilkan status sukses atau gagal.

<img width="1379" height="300" alt="image" src="https://github.com/user-attachments/assets/580d17b1-c8df-43c6-97a6-d1f5d48cf966" />

#### b. Status Sukses

Jika status terakhir sukses maka data dapat dilakukan upload file kembali. 

<img width="1382" height="260" alt="image" src="https://github.com/user-attachments/assets/f59a8e16-edd8-407c-8bb5-b34c35e75e85" />

#### c. Status Gagal

Jika proses status gagal, akan menampilkan status failed dan informasi untuk check pada menu history report.

<img width="1380" height="241" alt="image" src="https://github.com/user-attachments/assets/b84fb6f4-5a27-4e06-8c81-d1acea42464f" />

<img width="1526" height="790" alt="image" src="https://github.com/user-attachments/assets/dd97da96-df82-4130-befa-bb3abf6a9d4f" />

Check pada kolom Menu Download dengan nama Reverse Logistics, pilih data yang paling terakhir dan download file excel maka status data yang gagal akan ditampilkan didalam file. 

[link](#a.-status-uploading)


## API DOCS - Melody

### Insurance - postInsuranceCustomer

#### **Insurance Customer**

---

| **API Name** | Insurance Customer | 
|--|:--|
| **Method** | Post |
| **URL** | http://10.170.3.32:8087/api/insurance_customer |

---

#### **Description**

<p align="justify">

Digunakan untuk menampilkan harga insurance.

</p>

---

#### **Headers**

| Key | Value | Description |
|--|:--|--|
| Postman-Token | <calculated when request is sent> |  |
| Content-Type | application/json |  |
| Content-Length | <calculated when request is sent> |  |
| Host | <calculated when request is sent> |  |
| User-Agent | PostmanRuntime/7.29.2 |  |
| Accept | */* |  |
| Accept-Encoding | gzip, deflate, br |  |
| Connection | keep-alive |  |

> ***Note:***
> _1. -_

---

#### **Body Params**

| Field | Type | Default Value | Mandatory | Description | 
|--|--|--|--|--|
|  |  |  |  |  |

> ***Note:***
> _1. -_

---

#### **Query Params**

| Key | Type | Default Value | Description | 
|--|--|--|--|
|  |  |  |  |

> ***Note:***
> _1. -_

---

#### **Body**

```
{
    "cmdm_code": "1000003099",
    "harga_barang": 100000000,
    "kategori_barang": "DOC"
}
```

---

#### **Example**
<details><summary><b>Body or URL</b></summary>

```

```

</details> 

<br>

**Response Success**

```
{
    "response_status": {
        "status": "200 OK",
        "info": "Success Get Insurance Customer From 1000003099"
    },
    "insurance_fee": 200000.0,
    "min_coverage": "0",
    "max_coverage": 100000000,
    "value_coverage": 100000000,
    "mandatory_insurance_flag": true
}
```
Result: 200 (OK)

<br>

**Response Failed**
```
{
    "response_status": {
        "status": "404 NOT_FOUND",
        "info": "Insurance Customer Not Found For CMDM RANDOM and category DOC"
    }
}
```
Result: 404 (NOT_FOUND)

> ***Note:***
> _Nilai CMDM belum di setting harga insurance._

<br>

```

```
Result: [Note (Bad Request)](/Anteraja-Docs/Environment-IT-Dev-Anteraja/References/API-Responses-Code)

---

#### **Success Response Params**

| Field | Type | Description | 
|--|--|--|
|  |  |  |

<BR>

> ***Note:***
> _1. -_
> 

---

### **Insurance Billing - postInsuranceBilling**

---

| **API Name** | Insurance Billing | 
|--|:--|
| **Method** | Post |
| **URL** | http://10.170.3.32:8087/api/insurance_billing |

---

#### **Description**

<p align="justify">

Digunkan untuk menampilkan harga insurance di billing.

</p>

---

#### **Headers**

| Key | Value | Description |
|--|:--|--|
| Postman-Token | <calculated when request is sent> |  |
| Content-Type | application/json |  |
| Content-Length | <calculated when request is sent> |  |
| Host | <calculated when request is sent> |  |
| User-Agent | PostmanRuntime/7.29.2 |  |
| Accept | */* |  |
| Accept-Encoding | gzip, deflate, br |  |
| Connection | keep-alive |  |

> ***Note:***
> _1. -_

---

#### **Body Params**

| Field | Type | Default Value | Mandatory | Description | 
|--|--|--|--|--|
|  |  |  |  |  |

> ***Note:***
> _1. -_

---

#### **Query Params**

| Key | Type | Default Value | Description | 
|--|--|--|--|
|  |  |  |  |

> ***Note:***
> _1. -_

---

#### **Body**

```
{
    "cmdm_code": "1000003099",
    "harga_barang": 100000000,
    "kategori_barang": "DOC"
}
```

---

#### **Example**
<details><summary><b>Body or URL</b></summary>

```

```

</details> 

<br>

**Response Success**

```
{
    "response_status": {
        "status": "200 OK",
        "info": "Success Get Insurance Billing From 1000003099"
    },
    "insurance_fee": 200000.0,
    "insurance_vendor_fee": 100000,
    "min_coverage": "0",
    "max_coverage": 100000000,
    "value_coverage": 100000000,
    "mandatory_insurance_flag": true
}
```
Result: 200 (OK)

<br>

**Response Failed**
```
{
    "response_status": {
        "status": "404 NOT_FOUND",
        "info": "Insurance Billing Not Found For CMDM RANDOM and category DOC"
    }
}
```
Result: 404 (NOT_FOUND)

> ***Note:***
> _Nilai CMDM belum di setting harga insurance._

<br>

```

```
Result: [Note (Bad Request)](/Anteraja-Docs/Environment-IT-Dev-Anteraja/References/API-Responses-Code)

---

#### **Success Response Params**

| Field | Type | Description | 
|--|--|--|
|  |  |  |

<BR>

> ***Note:***
> _1. -_
> 

---

### **Get Rates Reverse**
---


| Status API   | **Masih digunakan**                                                                 |
|--|:--|
| **API Name**     | Get Rates Reverse                                                               |
| **Description**  | Berfungsi untuk Mendapatkan list harga dari reverse pricing                     |
| **Method**       | GET                                                                             |
| **URL**          | /api/v3/rates/reverse                                                           |

---

#### **a. Request Body**

```
{
    "calculation_type": "origin_destination_identifier",
    "cmdm_code": "9700000002",
    "params": {
        "origin": "31.71.01",
        "destination": "31.71.01",
        "weight": 1000,
        "order_date": "2022-01-01"
    }
}
```

> _Tidak menggunakan request body, data didapatkan berdasarkan params_

- **Parameter Request Body**

  | Field           | Type    | Mandatory | Description                                                            |
  |-----------------|---------|-----------|------------------------------------------------------------------------|
  |                 |         |           |                                                                        |



  > _Note: -_


<details><summary><b>Curl</b></summary>

<br>

```

```

</details> 

<br>

> _**Notes** : tidak ada informasi curl pada parameter ini_

---

#### **b. Response**

##### **Response Succes 1**


```
{
    "origin": "31.71.01",
    "destination": "31.71.01",
    "weight": 1000.0,
    "services": [
        {
            "etd": "2-4",
            "time_quantifier": "Day",
            "product_name": "Anteraja Next Day",
            "price": 7150,
            "service_code": "ND",
            "weight": 1.0
        },
        {
            "etd": "2-4",
            "time_quantifier": "Day",
            "product_name": "Anteraja Regular",
            "price": 5150,
            "service_code": "REG",
            "weight": 1.0
        }
    ]
}
```

**Result: [200 (OK)](/Anteraja-Docs/Environment-IT-Dev-Anteraja/References/API-Responses-Code)** 


- **Parameter Response Success**

  | Field           | Type    | Description                                                            |
  |-----------------|---------|------------------------------------------------------------------------|
  | origin          |         |                                                                       |
  | destination     |         |                                                                       |
  | weight          |         |                                                                       |
  | services        |         |                                                                       |
  | etd             |         |                                                                       |
  | time_quantifier |         |                                                                       |
  | product_name    |         |                                                                       |
  | price           |         |                                                                       |
  | service_code    |         |                                                                       |
  | weight          |         |                                                                       |                                                                      


> **Notes:**
> Mendapatkan list harga untuk reverse pricing
> - Untuk config pharma flag dapat harga dari table pvs_reverse_pricing
> - Untuk config non pharma flag mendapatkan harga dari table pvs_reverse_pricing_b2b dan table pvs_rate_template dengan template_id > = **_AA_REVERSE_PRICING_V1_**
> - **_Config pharma bisa dicek pada table pvs_client_config_addon kolom pharma_**

---

##### **Response Failed 1**
```
paymentChannel,awb,payOD,deliveredDate,overdue
```
**Result: [200 (OK)](/Anteraja-Docs/Environment-IT-Dev-Anteraja/References/API-Responses-Code)** 

> **_Notes:_**
> _Data transfer code tidak tersedia/kosong berdasarkan transfer code yang tidak terdapat isinya._

---

#### **c. Header**

| Key          | Value            | Description                         |
|--------------|------------------|-------------------------------------|
| Content-Type | application/json |                                     |

---

#### **d. Query Params**

  | Field             | Type                           | Default Value                      | Description                    |
  |-------------------|--------------------------------|------------------------------------|--------------------------------|
  | transferCode      | String                         | TR-10033949-002X9                  | Untuk mendapatkan data berdasarkan transfercode |

  > ***Note:***
  > - _Data yang diambil yaitu berdasarkan input data transfer code, kemudian akan menampilkan informasiberdasarkan data-data payment channel, awb, payOD, deliverydate dan overdue._
  > - _Data transfer code dapat dilihat pada table ps_ar_satria field transfer_code._


## Database Dictionary 
#### **Pengenalan**
Dokumen ini berisikan list database yang digunakan pada aplikasi Symfonia Pricing.

---

#### **Target Audiens** 
Dokumen ini ditujukan untuk dikonsumsi oleh pihak-pihak berikut: 
- Dev Manager 
- Project Manager
- Product Owner

---

#### **Database List**


| **Documentation** | Symfonia Pricing |
|-------------------|---------|
| **DBMS**          | PostgreSQL|
| **Schema**        | Symfonia |
| **Database**      | Symfonia |

---

#### **Modules**

- [Symfonia Pricing](/Anteraja-Docs/Common-Service/Financial-Services/Symfonia-Pricing)
- [Symfonia Pricing Dictionary Docs](/Anteraja-Docs/Common-Service/Financial-Services/Symfonia-Pricing/Database-Dictionary-Docs)

---

### **Table: app_config**

Berikut adalah penjelasan untuk masing-masing field pada table ini.

| No. | Key         | Column Name        | Data type     | Nullable | Default                                | Auto Increment | Remark | Description                           |
|-----|-------------|--------------------|---------------|----------|----------------------------------------|----------------|--------|---------------------------------------|
| 1   | Primary Key | id                 | bigserial     | v        | nextval('app_config_id_seq'::regclass) |                |        | Berisi id                             |
| 2   |             | config_description | varchar(255)  |          |                                        |                |        | Berisi deskripsi config               |
| 3   |             | config_name        | varchar(255)  |          |                                        |                |        | Berisi nama config                    |
| 4   |             | config_value       | varchar(2000) |          |                                        |                |        | Berisi value config                   |
| 5   |             | created_by         | varchar(255)  |          |                                        |                |        | Berisi pembuat (creator)              |
| 6   |             | created_tm         | timestamp     |          |                                        |                |        | Berisi waktu pembuatan                |
| 7   |             | modified_by        | varchar(255)  |          |                                        |                |        | Berisi perubah/modifikator (modifier) |
| 8   |             | modified_tm        | timestamp     |          |                                        |                |        | Berisi waktu modifikasi               |



## Release Notes 

---

<br>

<details><summary><b>
Version 4.24.0 [BE] 
</b></summary><br><p align="justify">

**24 January 2024**

- **Improvement**

   > _There is no new improvement in this feature_
	 
  	   
<br>

- **What's New**
 
   1. #266540

      Description : Add Validation for Read API before HIT Create Config ond DOIT

   2. #265463

      Description : ( Tracing ) integrasi symfonia dan AMA Pro	  

<br>

- **Bug Fixes**

   > _**There is no bug in this feature**_

<br>

- **List of Features Removed in this Version**

  >_**There is no new feature are removed**_


<br>
</details>

<br>

<details><summary><b>
Version 4.23.0 [BE]
</b></summary><br><p align="justify">

**20 December 2023**

- **Improvement**

  1. #262529

       | Before | Tidak otomatis update value client_code di tb_cod_config ketika ada Update Data service agreement | 
       |--------|------------------------------------------------|
       | After  | Client_code terupdate secara otomatis ketika terdapat perubahan di eb_customer |
  
<br>

- **What's New**
 
   1. #262689
      
	  Description : Add new field on Kafka Topic SYM_Customer


   2. #262690

      
	  Description : Add new Validation for Sync data to DOIT   
	  
 
<br>

- **Bug Fixes**
  
   > _**There is no bug in this feature**_


<br>

- **List of Features Removed in this Version**

  >_**There is no new feature are removed**_


<br>
</details>

<br>


<details><summary><b>
Version 4.22.0 [BE]
</b></summary><br><p align="justify">

**6 Desember 2023**

- **Improvement**

  1. #256396

       | Before | Import Suspend menggunakan Java                | 
       |--------|------------------------------------------------|
       | After  | Sales user bisa import data suspend |

  2. #256397

       | Before | Import White List menggunakan Java  | 
       |--------|-------------------------------------------------------------------------------------------------------|
       | After  | Sales user bisa import data Whitelist  |   

  3. #256398

       | Before | client_code generate diambil dari nama customer   | 
       |--------|-------------------------------------------------------------------------------------------------------|
       | After  | client_code generate menjadi sequence  |   

  4. #260357

       | Before | Masih bisa semua character untuk generate client code | 
       |--------|-------------------------------------------------------------------------------------------------------|
       | After  | Kombinasi Character & Angka saat generate Client Code jika Character dari Customer Name >= 4  |   

  5. #261380

       | Before | Masih bisa semua character untuk generate client code   | 
       |--------|-------------------------------------------------------------------------------------------------------|
       | After  | Kombinasi Character & Angka saat generate Client Code jika Character dari Customer Name >= 4  |   	   
	   
<br>

- **What's New**
 
   1. #256399
      
	  Description : Import data Ekspansi Master Coverage

   2. #258488
      
	  Description : Sales user bisa download sample sebagai referensi untuk import data   
	  
   3. #258489
      
	  Description : Sales user bisa download sample sebagai referensi untuk import data  	  

   4. #258490
      
	  Description : Sales user bisa download sample sebagai referensi untuk import data    

   5. #258491
      
	  Description : Sales user bisa download sample sebagai referensi untuk import data 

   6. #258492
      
	  Description : Sales user bisa download sample sebagai referensi untuk import data 

	  
	  
<br>

- **Bug Fixes**
  
   > _**There is no bug in this feature**_


<br>

- **List of Features Removed in this Version**

  >_**There is no new feature are removed**_


<br>
</details>



<br>

| Apps Name           | ...   |
|---------------------|:------|
| Application Version | 1.0.0 | 
| Document Version    | 1.0.0 |

---