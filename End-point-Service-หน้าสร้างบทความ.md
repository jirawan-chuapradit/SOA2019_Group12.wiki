![](https://github.com/jirawan-chuapradit/SOA2019_Group12/blob/master/images/End%20Point%20-%20New%20Article.PNG)

# Detailed Action
* ไปหน้าสร้างบทความใหม่

| Case | Input | Output | Request | Response |
|------|-------|--------|---------| --- |
| Pass | - | หน้าสร้างบทความใหม่ | create new article page | create new article page |
| Fail | - | Error Page | create new article page | Error message |
---
* เลือกหมวดหมู่ 

Endpoint: GET /subject <br>
Service: Article Service

| Case | Input | Output | Request | Response |
|------|-------|--------|---------| -------- |
| Pass | หมวดหมู่ของวิชา | - | - | - |
| Fail | หมวดหมู่ของวิชา | Error Page | - | - |
---
* เพิ่มรายละเอียด

Endpoint: POST /article <br>
Service: Article Service

| Case | Input | Output | Request | Response |
|------|-------|--------|---------| --- |
| Pass | รายละเอียดบทความ | แสดงหน้าบทความ | create new article | created article |
| Fail | รายละเอียดบทความ | Error Page | create new article | cannot create article|