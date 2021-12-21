* _Open **my.ini** file by clicking **MySQL** --> Config from **XAMPP**._


![](https://camo.githubusercontent.com/082358217dd74e068dd0287a52253bc0def9f401102b5e9f6d9f641bbf9cf876/68747470733a2f2f692e696d6775722e636f6d2f696d59456e66782e706e67)

* _We press **CTRL + F** keys in the opened text document and search for the value **log-bin=mysql-bin**._
* _If there is **#** at the beginning of the first result, we remove it and add the value of **binlog_format=row** to the bottom line 1. The final version should be as in the screenshot._

![](https://camo.githubusercontent.com/47fe3b46168abf3a784a63bccea895b433166d8dd90eced1a79d0030c13b0974/68747470733a2f2f692e696d6775722e636f6d2f456b65336a4a782e706e67)

* _This will allow the bot to log the database._
* _Then, after creating discord webhooks and entering their URLs in **config.json**, the log system will be ready!_