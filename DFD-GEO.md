# **GEO**
## Gambaran Umum

---

### **Pengenalan**
Data Flow Diagram (DFD) ini dibuat untuk GEO yang menggambarkan sistem pada suatu jaringan proses fungsional yang dihubungkan satu sama lain dengan menggunakan aliran data.

---

### **Target Audiens** 
Dokumen ini ditujukan untuk dikonsumsi oleh pihak-pihak berikut: 
- Dev Manager 
- Project Manager
- Product Owner

---

### **Data Flow Diagram**
Berikut beberapa diagram yang telah digambarkan dan dibagi menjadi beberapa tingkatan level.

- [Context](/Anteraja-Docs/Common-Service/Internal-Services/GEO/DFD-Docs/Context)

- [Level 0](/Anteraja-Docs/Common-Service/Internal-Services/GEO/DFD-Docs/Level-0)

- [Level 1](/Anteraja-Docs/Common-Service/Internal-Services/GEO/DFD-Docs/Level-1)

---

## **Artikel Terkait di Wiki**

<br>

> [Database Dictionary Docs](/Anteraja-Docs/Common-Service/Internal-Services/GEO/Database-Dictionary-Docs)

> [ERD Docs](/Anteraja-Docs/Common-Service/Internal-Services/GEO/ERD-Docs)

> [FSD Docs](/Anteraja-Docs/Common-Service/Internal-Services/GEO/FSD-Docs)

---

# Context 

## **DFD Context**

---

## **DFD Context**

---

<img width="1419" height="650" alt="image" src="https://github.com/user-attachments/assets/d79f7188-64df-42b8-a6d4-628bc1c307dd" />

:::mermaid
    graph LR
    e1[Customer Service]
    e2[Staging]
    e3[Admin]
    e4[HUB]
    e5[HO]

    pcontext((Geolocation <br> Extended Operation))

    e1 --->| i1, i2, i3, i4, i5, i6, i7 | pcontext
    e1 --->| i8, i9, i10, i11, i12, i13, i14 | pcontext
    e2 --->| i6, i5, i1 | pcontext
    e3 --->| i1, i15, i2, i3, i4, i5, i6, i7, i16, i8 | pcontext
    e3 --->| i9, i17, i10, i11, i18, i12, i13, i19, i14, i20 | pcontext
    e4 --->| i1, i2, i3, i5, i6, i7, i8, i9, i13, i14 | pcontext
    e5 --->| i1, i2, i3, i5, i6, i7, i8, i9, i13, i14 | pcontext
    
    pcontext ---->| o1, o2, o3, o4, o5, o6, o7 o8 | e1
    pcontext ---->| o9, o10, o11, o12, o13, o14, o15, o16 | e1
    pcontext ---->| o17, o18, o19, o20, o21, o22, o23, o24 | e1
    pcontext ---->| o25, o26, 027, o28, o29, o30, o31, o32 | e1
    pcontext ---->| o31, o5, o4 | e2
    pcontext ---->| o32, o31, o33, o34, o35, o30, o29, o28, o36, o37 | e3
    pcontext ---->| o38, o39, o40, o41, 027, 022, o21, o42, o20, o19 | e3
    pcontext ---->| o18, o26, o25, o24, o23, o43, o44, o45, o46, o17 | e3
    pcontext ---->| o16, o47, o15, o14, o48, o49, o13, o50, o51, o12 | e3
    pcontext ---->| o11, o10, o52, o53, o8,  o7,  o6,  o54, o55, o56 | e3
    pcontext ---->| o57, o5,  o4,  o3,  o58, o2,  o59, o60, o61, o1  | e3
    pcontext ---->| o32, o31, o30, o22, o19, 026, o25, o24, o17 | e4
    pcontext ---->| 016, o15, o13, o6, o5, o4, o3, o2 | e4
    pcontext ---->| o32, o31, o30, o22, o19, o26, o25, o24, o17 | e5
    pcontext ---->| o16, o15, o13, o6, o5, o4, o3, o2 | e5
:::

### **Data Flow**

<table>
<tr><td style="border:none", valign="top">

| Flow In | Data                |
|:-------:|---------------------|
|    i1   | Address Owner       |
|    i2   | Cancellation Reason |
|    i3   | End Date            |
|    i4   | Handled By          |
|    i5   | Order Code          |
|    i6   | Order Code Type     |
|    i7   | Order Number        |
|    i8   | Start Date          |
|    i9   | Status              |
|   i10   | Task Source         |
|   i11   | Task Status         |
|   i12   | Type                |
|   i13   | Unit Zone           |
|   i14   | Waybill             |
|   i15   | Agent NIK           |
|   i16   | Role                |
|   i17   | Request Export      |
|   i18   | Task Type           |
|   i19   | Username            |
|   i20   | Waybill Number      |


</td><td style="border:none", valign="top">

| Flow In | Data                     |
|:-------:|--------------------------|
|    o1   | Zip Code                 |
|    o2   | Waiting Time             |
|    o3   | Unit Zone                |
|    o4   | Tokopedia Postcode       |
|    o5   | Tokopedia Geoloc         |
|    o6   | Task Status              |
|    o7   | Task Source Channel      |
|    o8   | Task Source              |
|    o9   | Task Processing Duration |
|   o10   | Task Modify Time         |
|   o11   | Task ID                  |
|   o12   | Task Created At          |
|   o13   | Task Source Channel      |
|   o14   | Shipper Phone Number     |
|   o15   | Shipper Phone            |
|   o16   | Shipper Name             |
|   o17   | Shipper Address          |
|   o18   | Order Number             |
|   o19   | OMS Order Number         |
|   o20   | Old Value                |
|   o21   | New Value                |
|   o22   | Locked By                |
|   o23   | Receiver Phone Number    |
|   o24   | Receiver Phone           |
|   o25   | Receiver Name            |
|   o26   | Receiver Address         |
|   o27   | Handled By               |
|   o28   | Cancel Reason            |
|   o29   | Booking Time             |
|   o30   | AWB                      |
|   o31   | Address Geocoding        |
|   o32   | Action                   |
|   o33   | Agent                    |
|   o34   | Agent Status             |
|   o35   | Avg SLA                  |
|   o36   | Complete At              |
|   o37   | Complete SLA             |
|   o38   | Duration                 |
|   o39   | Enabled                  |
|   o40   | End                      |
|   o41   | Event Time               |
|   o42   | NIK                      |
|   o43   | Report Name              |
|   o44   | Request At               |
|   o45   | Request ID               |
|   o46   | Roles                    |
|   o47   | Download                 |
|   o48   | Start                    |
|   o49   | Status                   |
|   o50   | Task Action              |
|   o51   | Task Completed           |
|   o52   | Task Pending             |
|   o53   | Task Processing Duration |
|   o54   | Task Total               |
|   o55   | Task Type                |
|   o56   | Today Complete SLA       |
|   o57   | Today Total Complete     |
|   o58   | Username                 |
|   o59   | Waybill                  |
|   o60   | Weekly Complete          |
|   o61   | Weekly Complete SLA      |

</td></tr>
</table>

---

## **DFD Level 0**

---

<img width="1822" height="350" alt="image" src="https://github.com/user-attachments/assets/f4ac7a5a-e7ef-4464-9248-98ab2ef76a79" />



:::mermaid
    graph LR
    e1[Customer Service]
    e2[Staging]
    e3[Admin]
    e4[HUB]
    e5[HO]

    s1[[Task]]
    s2[[User]]
    s3[[Report]]

    p1((1.0 <br> &nbsp &nbsp &nbsp Monitoring &nbsp &nbsp &nbsp))
    p2((2.0 <br> &nbsp Address Resolve <br> Service &nbsp))
    p3((3.0 <br> &nbsp &nbsp &nbsp Audit Log &nbsp &nbsp &nbsp))
    p4((4.0 <br> &nbsp &nbsp Manage User &nbsp &nbsp))
    p5((5.0 <br> &nbsp &nbsp &nbsp &nbsp Rerport &nbsp &nbsp &nbsp &nbsp))
    p6((6.0 <br> Download Report))

    e1 ---->| i6, i5, i1, i12, i9, i8, i3, i14, i7, i13, i2 | p2
    e1 -->| i10, i11, i8, i3, i7, i4 | p5

    e2 --->| i6, i5, i1 | p2

    e3 -->| i9, i5, i1, i12, i9, i8, i3, i14, i7, i13, i2 | p2
    e3 -->| i18, i20, i8, i3 | p3
    e3 ---->| i19, i16 | p4   
    e3 -->| i11, i10, i8, i3, i7, i4, i17, i15, | p5 

    e4 --->| i6, i5, i1, i9, i8, i3, i14, i7, i13, i2 | p2

    e5 --->| i6, i5, i1, i9, i8, i3, i14, i7, i13, i2 | p2

    p1 -->| o52, o51, o54, o37, o35, o34, o33, o57, o56, o60, o61 | e3

    p2 -->| o31, o5, o4, o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e1
    p2 -->| o31, o5, o4 | e2
    p2 ---->| o31, o5, o4, o30, o19, o7, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e3
    p2 -->| o25, o24, o26, o17, o3, o6, o2, o22, o32, o31, o5, o4, o30, o19, o13, o16, o15 | e4
    p2 -->| o31, o5, o4, o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26  | e5
    p2 --> s1

    p3 -->| o59, o55, o50, o41, o27, o47 | e3

    p4 -->| o58, o46, o39, o32 | e3
    p4 --> s2

    p5 -->| o11, o18, o7, o16, o14, o17, o1, o3, o20, o21, o28, o27, o53, o6, o29, o12, o10, o8, o25, o23, o26 | e1
    p5 -->| 011, o18, o13, o16, o14, o17, o1, o3, o20, o21, o28, o27, o53, o6, o29,o12, o10, o8, o25, o23, o26, o42, o48, o40, o38, o49 | e3
    p5 --> s3

    p6 ---->| o45, o43, o44, o36, o49, o47 | e3

    s1 --> p1
    s1 --> p2
    s1 ---> p3
    s1 --> p5
    s2 --> p1
    s2 --> p3
    s2 --> p4
    s2 --> p5
    s3 --> p6

    class e1,e2,e3,e4,e5 cssEntity; 
    class p1,p2,p3,p4,p5,p6 cssProcess;
    
    classDef cssEntity width:150px; 
    classDef cssProcess r:70px;
:::

### **Data Flow**

<table>
<tr><td style="border:none", valign="top">

| Flow In | Data                |
|:-------:|---------------------|
|    i1   | Address Owner       |
|    i2   | Cancellation Reason |
|    i3   | End Date            |
|    i4   | Handled By          |
|    i5   | Order Code          |
|    i6   | Order Code Type     |
|    i7   | Order Number        |
|    i8   | Start Date          |
|    i9   | Status              |
|   i10   | Task Source         |
|   i11   | Task Status         |
|   i12   | Type                |
|   i13   | Unit Zone           |
|   i14   | Waybill             |
|   i15   | Agent NIK           |
|   i16   | Role                |
|   i17   | Request Export      |
|   i18   | Task Type           |
|   i19   | Username            |
|   i20   | Waybill Number      |


</td><td style="border:none", valign="top">

| Flow In | Data                     |
|:-------:|--------------------------|
|    o1   | Zip Code                 |
|    o2   | Waiting Time             |
|    o3   | Unit Zone                |
|    o4   | Tokopedia Postcode       |
|    o5   | Tokopedia Geoloc         |
|    o6   | Task Status              |
|    o7   | Task Source Channel      |
|    o8   | Task Source              |
|    o9   | Task Processing Duration |
|   o10   | Task Modify Time         |
|   o11   | Task ID                  |
|   o12   | Task Created At          |
|   o13   | Task Source Channel      |
|   o14   | Shipper Phone Number     |
|   o15   | Shipper Phone            |
|   o16   | Shipper Name             |
|   o17   | Shipper Address          |
|   o18   | Order Number             |
|   o19   | OMS Order Number         |
|   o20   | Old Value                |
|   o21   | New Value                |
|   o22   | Locked By                |
|   o23   | Receiver Phone Number    |
|   o24   | Receiver Phone           |
|   o25   | Receiver Name            |
|   o26   | Receiver Address         |
|   o27   | Handled By               |
|   o28   | Cancel Reason            |
|   o29   | Booking Time             |
|   o30   | AWB                      |
|   o31   | Address Geocoding        |
|   o32   | Action                   |
|   o33   | Agent                    |
|   o34   | Agent Status             |
|   o35   | Avg SLA                  |
|   o36   | Complete At              |
|   o37   | Complete SLA             |
|   o38   | Duration                 |
|   o39   | Enabled                  |
|   o40   | End                      |
|   o41   | Event Time               |
|   o42   | NIK                      |
|   o43   | Report Name              |
|   o44   | Request At               |
|   o45   | Request ID               |
|   o46   | Roles                    |
|   o47   | Download                 |
|   o48   | Start                    |
|   o49   | Status                   |
|   o50   | Task Action              |
|   o51   | Task Completed           |
|   o52   | Task Pending             |
|   o53   | Task Processing Duration |
|   o54   | Task Total               |
|   o55   | Task Type                |
|   o56   | Today Complete SLA       |
|   o57   | Today Total Complete     |
|   o58   | Username                 |
|   o59   | Waybill                  |
|   o60   | Weekly Complete          |
|   o61   | Weekly Complete SLA      |

</td></tr>
</table>

---

## **DFD Level 1**

---

### **Proses 1**

<img width="1789" height="300" alt="image" src="https://github.com/user-attachments/assets/fcda9ac7-21d5-4f5b-8d00-44ab560abac8" />

:::mermaid
    graph LR
    e3[Admin]

    s1[[Task]]
    s2[[User]]
 
    p1.1((1.1 <br> &nbsp &nbsp Monitoring &nbsp &nbsp <br> &nbsp Task &nbsp))
    p1.2((1.2 <br> &nbsp &nbsp Monitoring &nbsp &nbsp <br> &nbsp Agent &nbsp))
    p1.3((1.3 <br> &nbsp Monitoring &nbsp <br> &nbsp Productivity &nbsp))

    p1.1 --->| o52, o51, o54, o37, o35 | e3
    p1.2 --->| o33, o57, o56, o60, o61 | e3
    p1.3 --->| o34 | e3

    s1 ---> p1.1
    s2 ---> p1.2
    s2 ---> p1.3
:::

---

### **Proses 2**

<img width="1842" height="650" alt="image" src="https://github.com/user-attachments/assets/0671e104-9ea1-458f-88e3-ad61c55baefe" />


:::mermaid
     graph LR
    e1[Customer Service]
    e2[Staging]
    e3[Admin]
    e4[HUB]
    e5[HO]

    s1[[Task]]
 
    p2.1((2.1 <br> &nbsp &nbsp Search Order &nbsp &nbsp))
    p2.2((2.2 <br> Resolve Order <br> by Broken Address))
    p2.3((2.3 <br> Resolve Order <br> &nbsp  by Exception 53 &nbsp ))
    p2.4((2.4 <br> Resolve Order <br> by Missing Courier))

    e1 --->| i6, i5, i1 | p2.1
    e1 -->| i12, i9, i8, i3, i14, i7, i13, i2 | p2.2
    e1 -->| i9, i8, i3, i14, i7, i13, i2 | p2.3
    e1 -->| i9, i8, i3, i14, i7, i13, i2 | p2.4        

    e2 --->| i6, i5, i1 | p2.1

    e3 --->| i6, i5, i1 | p2.1
    e3 --->| i12, i9, i8, i3, i14, i7, i13, i2 | p2.2
    e3 -->| i9, i8, i3, i14, i7, i13, i2 | p2.3
    e3 -->| i9, i8, i3, i14, i7, i13, i2 | p2.4    
    
    e4 -->| i6, i5, i1 | p2.1
    e4 --->| i9, i8, i3, i14, i7, i13, i2 | p2.3

    e5 -->| i6, i5, i1 | p2.1
    e5 --->| i9, i8, i3, i14, i7, i13, i2 | p2.3

    p2.1 -->| o31, o5, o4 | e1
    p2.1 -->| o31, o5, o4 | e2
    p2.1 -->| o31, o5, o4 | e3
    p2.1 -->| o31, o5, o4 | e4
    p2.1 -->| o31, o5, o4 | e5
    p2.1 --> s1    

    p2.2 -->| o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e1
    p2.2 -->| o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e3
    p2.2 --> s1

    p2.3 -->| o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e1
    p2.3 -->| o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e3
    p2.3 -->| o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e4
    p2.3 -->| o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e5
    p2.3 --> s1

    p2.4 -->| o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e1
    p2.4 -->| o30, o19, o13, o16, o15, o17, o3, o6, o2, o22, o32, o25, o24, o26 | e3
    p2.4 --> s1
    
    s1 --> p2.1
    s1 --> p2.2
    s1 --> p2.3
    s1 --> p2.4
:::

---

### **Proses 3**

<img width="747" height="241" alt="image" src="https://github.com/user-attachments/assets/7d210083-b512-4b5c-9095-dfe5a15bb37a" />


:::mermaid
    graph LR
    e3[Admin]

    s1[[Task]]
    s2[[User]]
 
    p3.1((3.1 <br> &nbsp &nbsp View Log &nbsp &nbsp))
    p3.2((3.2 <br>  Download Log))
    
    e3 --->| i18, i20, i8, i3 | p3.1
    
    p3.1 --->| o59, o55, o50, o41, o27 | e3
    p3.2 --->| o47 | e3

    s1 --> p3.1
    s1 --> p3.2
    s2 --> p3.2
    s2 --> p3.1
:::

---

### **Proses 4**

<img width="612" height="360" alt="image" src="https://github.com/user-attachments/assets/0b1ebdf6-94ce-4545-9812-2ab869d22cf9" />


:::mermaid
    graph LR
    e3[Admin]

    s2[[User]]
 
    p4.1((4.1 <br> &nbsp &nbsp &nbspAdd User&nbsp &nbsp &nbsp))
    p4.2((4.2 <br> &nbspView User List&nbsp))
    p4.3((4.2 <br> &nbsp Change Role &nbsp))

    e3 --->| i19, i16 | p4.1
    e3 -->| i16 | p4.3

    p4.1 --> s2
    p4.2 -->| o58, o46, o39, o32 | e3
    p4.3 --> s2

    s2 --> p4.2
:::

---

### **Proses 5**

<img width="1481" height="258" alt="image" src="https://github.com/user-attachments/assets/59a8840e-4ff9-42ce-96bd-8ffa17987b0e" />


:::mermaid
 graph LR
    e1[Customer Service]
    e3[Admin]

    s1[[Task]]
    s2[[User]]
    s3[[Report]]
 
    p5.1((5.1 <br> &nbsp &nbsp Task Report &nbsp &nbsp))
    p5.2((5.2 <br> User Productivity))

    e1 --->| i10, i11, i8, i3, i7, i4 | p5.1

    e3 --->| i10, Ti11, i8, i3, i7, i4, i17 | p5.1
    e3 --->| i15, i8, i3, i17 | p5.2    

    p5.1 ---->| o12, o10, o8, o25, o23, o26, o3, o20, o21, o28 | e1
    p5.1 ---->| o27, o9, o6, o29, o11, o18, o13, o16, o14, o17, o1 | e1
    p5.1 ---->| o11, 018, o7, o16, o14, o17, o1 | e3    
    p5.1 ---->| o3, o20, o21, o28, o27, o9, o6, o29 | e3
        p5.1 ---->| o12, o10, o8, o25, o23, o26 | e3
    p5.1 --> s3
    p5.2 -->| o42, o48, o40, o38, o49 | e3
    p5.2 --> s3

    s1 --> p5.1
    s2 --> p5.2
:::

---

### **Proses 6**

<img width="605" height="386" alt="image" src="https://github.com/user-attachments/assets/a1618415-f39a-47c4-a049-f797c93041af" />

:::mermaid
 graph LR
    e3[Admin]

    s3[[Report]]
 
    p6.1((6.1 <br> View Report <br> &nbsp Downloadable List &nbsp))
    p6.2((6.2 <br> &nbsp &nbsp Download Report &nbsp &nbsp ))
    
    p6.1 --->| o45, o43, o44, o36, o49 | e3
    p6.2 --->| o47 | e3
    s3 --> p6.1
    s3 --> p6.2
:::

---

### **Data Flow**

<table>
<tr><td style="border:none", valign="top">

| Flow In | Data                |
|:-------:|---------------------|
|    i1   | Address Owner       |
|    i2   | Cancellation Reason |
|    i3   | End Date            |
|    i4   | Handled By          |
|    i5   | Order Code          |
|    i6   | Order Code Type     |
|    i7   | Order Number        |
|    i8   | Start Date          |
|    i9   | Status              |
|   i10   | Task Source         |
|   i11   | Task Status         |
|   i12   | Type                |
|   i13   | Unit Zone           |
|   i14   | Waybill             |
|   i15   | Agent NIK           |
|   i16   | Role                |
|   i17   | Request Export      |
|   i18   | Task Type           |
|   i19   | Username            |
|   i20   | Waybill Number      |


</td><td style="border:none", valign="top">

| Flow In | Data                     |
|:-------:|--------------------------|
|    o1   | Zip Code                 |
|    o2   | Waiting Time             |
|    o3   | Unit Zone                |
|    o4   | Tokopedia Postcode       |
|    o5   | Tokopedia Geoloc         |
|    o6   | Task Status              |
|    o7   | Task Source Channel      |
|    o8   | Task Source              |
|    o9   | Task Processing Duration |
|   o10   | Task Modify Time         |
|   o11   | Task ID                  |
|   o12   | Task Created At          |
|   o13   | Task Source Channel      |
|   o14   | Shipper Phone Number     |
|   o15   | Shipper Phone            |
|   o16   | Shipper Name             |
|   o17   | Shipper Address          |
|   o18   | Order Number             |
|   o19   | OMS Order Number         |
|   o20   | Old Value                |
|   o21   | New Value                |
|   o22   | Locked By                |
|   o23   | Receiver Phone Number    |
|   o24   | Receiver Phone           |
|   o25   | Receiver Name            |
|   o26   | Receiver Address         |
|   o27   | Handled By               |
|   o28   | Cancel Reason            |
|   o29   | Booking Time             |
|   o30   | AWB                      |
|   o31   | Address Geocoding        |
|   o32   | Action                   |
|   o33   | Agent                    |
|   o34   | Agent Status             |
|   o35   | Avg SLA                  |
|   o36   | Complete At              |
|   o37   | Complete SLA             |
|   o38   | Duration                 |
|   o39   | Enabled                  |
|   o40   | End                      |
|   o41   | Event Time               |
|   o42   | NIK                      |
|   o43   | Report Name              |
|   o44   | Request At               |
|   o45   | Request ID               |
|   o46   | Roles                    |
|   o47   | Download                 |
|   o48   | Start                    |
|   o49   | Status                   |
|   o50   | Task Action              |
|   o51   | Task Completed           |
|   o52   | Task Pending             |
|   o53   | Task Processing Duration |
|   o54   | Task Total               |
|   o55   | Task Type                |
|   o56   | Today Complete SLA       |
|   o57   | Today Total Complete     |
|   o58   | Username                 |
|   o59   | Waybill                  |
|   o60   | Weekly Complete          |
|   o61   | Weekly Complete SLA      |

</td></tr>
</table>

---


---

<br>

| Apps Name        | GEO   | 
|------------------|:-----:|
| Document Version | 1.0.0 | 

---
