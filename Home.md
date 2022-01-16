
sudo docker login 

```
With your docker hub account / password
```

sudo docker pull store/oracle/database-enterprise:12.2.0.1-slim

sudo docker run -dit --name oracle -p 1521:1521 -P store/oracle/database-enterprise:12.2.0.1-slim

sudo docker exec -it oracle bash
```
	sqlplus sys/Oradoc_db1@ORCLCDB as sysdba

	alter session set "_ORACLE_SCRIPT"=true;
	
	create user dbuser1 identified by dbuser1;
	
	grant connect, resource, dba to dbuser1;
```
	
	
sudo docker exec -it oracle bash -c "cat /home/oracle/.bashrc"

sudo docker exec -it oracle bash -c "echo \"export TZ='Asia/Seoul'\" >> /home/oracle/.bashrc"
	
sudo docker exec -it oracle bash -c "source /home/oracle/.bashrc; sqlplus sys/Oradoc_db1@ORCLCDB as sysdba"
```
	update sys.props$ set value$='KOREAN_KOREA.UTF8' where name='NLS_LANGUAGE';
	
	update sys.props$ set value$='UTF8' where name='NLS_CHARACTERSET';
	
	update sys.props$ set value$='UTF8' where name='NLS_NCHAR_CHARACTERSET';
	
	
        // 3 bytes --> 2 bytes 
	update sys.props$ set value$='KO16MSWIN949' where name='NLS_CHARACTERSET';
	update sys.props$ set value$='KO16MSWIN949' where name='NLS_NCHAR_CHARACTERSET';
	update sys.props$ set value$='AMERICAN_AMERICA.KO16MSWIN949' where name='NLS_LANGUAGE';
	
	commit;
	
	
	shutdown immediate;
	
	conn / as sysdba;
	
	startup;
 ```
 
Connect With DBEAVER
```
Host: 192.168.1.4 (Your server ip)
Service Name: ORCLPDB1.localdomain
User: SYS
Role: AS SYSDBA
Password: Oradoc_db1
```

 