# วิธีการใช้ flogging 

ติดตั้ง flogger.core และ floger.web

เพิ่ม app setting ที่ web config ดังต่อไปนี้

 `<appSettings>`
	   `<add key="logConnectionString" value="Server=liuDesktop;Database=sandbox;User Id=sa;Password=11;" />`
	   `<add key="batchPostingLimit" value="20" />`
	   `<add key="appName" value="sandBox" />`
   `</appSettings>`


logConnectionString คือ connection string ของ log

batchPostingLimit คือ จำนวน record ของ batch ที่จะใส่ลง database ในแต่ละครั้ง

appName  คือชื่อของ app ที่จะไปปรากฏบนคอลัม product ใน log
