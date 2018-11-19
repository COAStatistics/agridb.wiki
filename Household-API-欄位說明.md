# Household API  

欄位名稱|中文對照
-------|---------
household_number|戶號
address|地址

範例：  

key|value
---|---
household_number|G100001
address|台北市信義區信義路1號

http://-----api-url-----/?household=G100001&address=台北市信義區信義路1號  

# Role API  

欄位名稱|中文對照
-------|---------
name|稱謂

範例：  

key|value
---|---
name|戶長

http://-----api-url-----/?name=戶長  

# Member API  

欄位名稱|中文對照
-------|---------
houeshold|戶號
role|稱謂
name|姓名
app_id|身分證字號
code|生存代碼
birth|生日(西元年)

範例：  

key|value
---|---
household|G100001
role|戶長
name|王曉明
app_id|Q123456789
code|0
birth|2018-11-19

http://-----api-url-----/?household=G100001&role=戶長&name=王曉明&app_id=Q123456789&code=0&birth=2018-11-19  