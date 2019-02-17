![](https://github.com/jirawan-chuapradit/SOA2019_Group12/blob/master/images/End%20Point%20-%20comment.PNG)
 
# Detailed Action   
* ไปหน้ารวมบทความ

Endpoint: GET /article/all <br>
Service: Article Service

| Case | Input | Output | Request | Response |
|------|-------|--------|---------| --- |
| Pass | - | หน้ารวมบทความ| All article page | All article page |
| Fail | - | Error Page | All article page | Error message |
---
* เลือกบทความที่สนใจ

Endpoint: GET /article <br>
Service: Article Service

| Case | Input | Output | Request | Response |
|------|-------|--------|---------| -------- |
| Pass | บทความ | หน้าบทความ | Article page | Article page |
| Fail | บทความ | Error Page | Article page | Error message |
---
* เพิ่มรายละเอียด

Endpoint: POST /article/comment <br>
Service: Article Service

| Case | Input | Output | Request | Response |
|------|-------|--------|---------| -------- |
| Pass | ความคิดเห็น | ความคิดเห็นในบทความ | Comment | Comment created |
| Fail | ความคิดเห็น | Error Page | Comment | Error message |
--- 