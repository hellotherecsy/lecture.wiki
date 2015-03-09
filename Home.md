Ambari를 이용한 HDP 2.2 설치 ( Ambari-1.7.0 )
============

#### 사전 Software 설치 
>##### 1. Chrome 
    : http://www.google.co.kr/chrome/browser/desktop/
>##### 2. Putty
    :  http://gentooboy.tistory.com/149 

#### Ambari 설치 사전 설정

>##### password-less 설정 
   
    $>cd ~
    $>ssh-keygen 후 엔터키, 엔터키, 엔터키
    $>ssh-copy-id -i .ssh/id_rsa.pub <각 3개 host> 후 연결 확인
      ex) ssh-copy-id -i .ssh/id_rsa.pub bigdata04-01
          ssh-copy-id -i .ssh/id_rsa.pub bigdata04-02
          ssh-copy-id -i .ssh/id_rsa.pub bigdata04-03  
                
>##### ntp 설정(minimal 버전에는 추가 설치가 필요함)
    : 서버 3대 모두 실행 
    service ntpd restart
    chkconfig ntpd on

>##### ntp 설정 (설정 오류시)

    yum install ntp
    vim /etc/ntp.conf 후
    -- 1번 서버에서 기존 server 들은 주석 처리 후 아래를 추가
      server 0.kr.pool.ntp.org
      server 1.asia.pool.ntp.org
      server 2.asia.pool.ntp.org
    -- 2,3번 서버에서는 마찬가지로 다른 server 들은 주석 처리 후 1번 서버 IP혹은 hostname 추가
      server bigdata10-01 (1번 서버 hostname)

>##### selinux disable 
    3대 모두 실행
    setenforce 0
    vim /etc/yum/pluginconf.d/refresh-packagekit.conf 후 enabled=0 으로 수정

>##### iptables off ( 01 ~ 03 모두 실행  )
     : 3대 모두 실행
    chkconfig iptables off
    /etc/init.d/iptables stop
  
>##### openssl upgrade (1.0.1e-15 에서 1.0.1e-e16 으로) --> e30 )
    : 01 ~ 03 
    $>yum upgrade openssl


#### Ambari 서버 설치 - 1번 서버에서 수행
>##### Repos 설정

    $>wget http://public-repo-1.hortonworks.com/ambari/centos6/1.x/updates/1.7.0/ambari.repo
    $>cp ambari.repo /etc/yum.repos.d
    $>yum repolist  
    --> 이후  Ambari 1.7이 나오는지 확인

>##### Ambari Install
    $>yum install ambari-server
     y 선택
    $>ambari-server setup
     0) 
     1) Ambari 계정 ( default : N ) 
     2) JDK ( default : 1 ) 
     2-1 ) download : (default : y ) 
     3) database configuration ( default : n ) 
     엔터, 엔터, 엔터, 엔터

>##### Ambari Start

    ambari-server start
    ps -ef | grep Ambari 로 프로세스 확인    

#### Ambari 서버 설치 - 1번 서버에서 수행
>#####  Login into Amabari
   http://localhost:8080 으로 접속 한다. ( ssh tunneling 필수 ) 
   admin/admin 으로 접속

>##### Choose Cluster 
   cluster이름을 넣어준다. (예: bigdata10)
   HDP 2.2 선택

   Target Host에는 3개 hostname으로 다 넣어준다. 
    (예: bigdata10-01 
         bigdata10-02 
         bigdata10-03)

    SSH Private Key에는 ambari-server가 설치된 서버(1번 서버)의 ~/.ssh/id_rsa 파일 내용을 copy and paste 로 넣어준다.
    $> cat ~/.ssh/id_rsa 
      ( 위의 내용을 복사 붙여넣기한다 ) 
  - 필요한 서비스 선택: HDFS/Yarn/Tez/Nagios/Ganglia/hive/Pig/sqoop/Zookeeper
  
  - Assign Masters
    - 1번 서버: Nagios Server, Ganglia Server, WebHCat Server, Hive Metastore, HiveServer2,Oozie Server,ZooKeeper Server
    - 2번 서버: NameNode, History Server, ResourceManager, App Timeline Server, ZooKeeper Server
    - 3번 서버: SNameNode, ZooKeeper Server, 

  - Assign Slaves and Clients
    - 1번/2번/3번 :DataNode,NodeManager,Client    

  - Customize Services 
    - Hive 탭에서 Database password 설정 : bigdata
    - Nagios 탭에서 Nagios Admin Passwrd와 Hadoop Admin email 설정 bigdata/test@sk.com
    - Yarn 탭에서 yarn.timeline-service.store-class=org.apache.hadoop.yarn.server.timeline.LeveldbTimelineStore


실습 파일 다운로드 
============

#### 1번 서버에 PuTTy접속
>##### Log into hdfs

    su - hdfs
    mkdir example
    
>##### 실습 파일 다운로드

    cd example/data
    wget http://data.dft.gov.uk.s3.amazonaws.com/road-accidents-safety-data/Stats19-Data2005-2013.zip
    unzip Stats19-Data2005-2013.zip    

>##### HDFS 폴더 생성

    hadoop fs -mkdir -p /example/veh

>##### HDFS로 파일 복사

    hadoop fs -put  Vehicles0513.csv  /example/veh

>##### hive tables 생성

$>hive

$hive>

CREATE EXTERNAL TABLE Vehicles  (
cc_Index                              String,
Vehicle_Reference                     String,
Vehicle_Type                      String,
Towing_and_Articulation           String,
Vehicle_Manoeuvre                     String,
Vehicle_Location_Restricted_Lane  String,
Junction_Location                     String,
Skidding_and_Overturning              String,
Hit_Object_in_Carriageway             String,
Vehicle_Leaving_Carriageway           String,
Hit_Object_off_Carriageway            String,
1st_Point_of_Impact                   String,
Was_Vehicle_Left_Hand_Drive       String,
Journey_Purpose_of_Driver             String,
Sex_of_Driver                     String,
Age_Band_of_Driver                    String,
Engine_Capacity              String,
Propulsion_Code                   String,
Age_of_Vehicle                    String,
Driver_IMD_Decile                     String,
Driver_Home_Area_Type             String
)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
LOCATION '/example/veh/'
;

>##### hive select 

$hive> select        * from Vehicles limit 5; 
$hive> select count(*) from Vehicles limit 5; 


    

