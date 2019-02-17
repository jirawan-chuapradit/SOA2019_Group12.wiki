# end point service หน้าสมัครบัญชีผู้ใช้

![register 01](https://github.com/jirawan-chuapradit/SOA2019_Group12/blob/master/images/service/service%20-%20flow%20%E0%B8%AA%E0%B8%A1%E0%B8%B1%E0%B8%84%E0%B8%A3%E0%B8%9A%E0%B8%B1%E0%B8%8D%E0%B8%8A%E0%B8%B5%E0%B8%9C%E0%B8%B9%E0%B9%89%E0%B9%83%E0%B8%8A%E0%B9%89-01.JPG)
![register 02](https://github.com/jirawan-chuapradit/SOA2019_Group12/blob/master/images/service/service%20-%20flow%20%E0%B8%AA%E0%B8%A1%E0%B8%B1%E0%B8%84%E0%B8%A3%E0%B8%9A%E0%B8%B1%E0%B8%8D%E0%B8%8A%E0%B8%B5%E0%B8%9C%E0%B8%B9%E0%B9%89%E0%B9%83%E0%B8%8A%E0%B9%89-02.JPG)

##  Detailed Actions
| Test Case  |Name| Username |Password |Output | Request |Response|
| ------------- | ------------- | ------------- | ------------- |------------- | ------------- |------------- |
| Login Pass | suttida  |suttida | 12345678 | show "Success message" | User ID | Home Page|
| Login Fail| -| suttida | 87654321 | show "Please provide complete information." | User ID | Fail message|