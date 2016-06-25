Welcome to the ELK-ElasticSearch-Logstach-Kibana- wiki!

2016-06-25
금일 수업내용 정리

ELK : Elasticsearch(검색엔진) + Logstash(로그수집기) + Kibana(시각화도구)
• Elasticsearch는 Apache Lucene 기반의 실시간 분산 검색 엔진
• Logstash는 각종 로그를 가져와 JSON형태로 만들어 Elasticsearch로 전송
• Kibana는 Elasticsearch에 저장된 Data를 사용자에게 Dashboard 형태로 보여주는 솔루션
• Beats를 추가해 Elastic Stack이라 부름

ELK 특징
• Google Analytics(GA)는 사이트 접속 통계를 구할 경우 원하는 대로 데이터를 획득하기
어렵다. (시간별, IP별, 등)
• 자체 서버의 모든 로그를 100% 수집할 수 있기 때문에 데이터에 대한 신뢰성이 높다.
• 파라미터 값별로 통계를 볼 수 있기 때문에 정확한 데이터 분석이 가능하다.
• 검색엔진(lucene)이 포함되어 있어, 빠르게 데이터를 검색할 수 있다.
• 모두 오픈소스이며 자유롭게 사용이 가능하다.

----- 실습 ------
1) 아마존에서 서버 생성 [추후 작성]
2) GIT-BASH 키기
3) kosta@kosta-HP MINGW64 ~
   $ mkdir ~/elkdev
  
   kosta@kosta-HP MINGW64 ~
   $ cd ~/elkdev/  [ 요기에 키복사 ]

   kosta@kosta-HP MINGW64 ~/elkdev

   $ pwd
   /c/Users/kosta/elkdev

   kosta@kosta-HP MINGW64 ~/elkdev
   $ explorer .

[맥북일 경우 권한 변경해야 합니다.]
kosta@kosta-HP MINGW64 ~/elkdev
$ ssh -i ~/elkdev/doldol-key.pem ec2-user@52.78.61.62
The authenticity of host '52.78.61.62 (52.78.61.62)' can't be established.
ECDSA key fingerprint is SHA256:vGktI12h0FggWHlqZk82U+IITfNHWbDk0yrIWfy5lW4.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '52.78.61.62' (ECDSA) to the list of known hosts.

       __|  __|_  )
       _|  (     /   Amazon Linux AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-ami/2016.03-release-notes/
1 package(s) needed for security, out of 3 available
Run "sudo yum update" to apply all updates.
[ec2-user@ip-172-31-8-105 ~]$ 


4) sudo yum update -y


[ec2-user@ip-172-31-8-105 ~]$ mkdir local
[ec2-user@ip-172-31-8-105 ~]$ ls
local
[ec2-user@ip-172-31-8-105 ~]$ cd local/
[ec2-user@ip-172-31-8-105 local]$ ls
[ec2-user@ip-172-31-8-105 local]$ sudo yum install nginx -y
curl -i http://localhost
sudo chown -R ec2-user:ec2-user /var/log/nginx /usr/share/nginx/html
echo "<h1>Hello World</h1>" > /usr/share/nginx/html/hello.htmlLoaded plugins: priorities, update-motd, upgrade-helper
amzn-main/latest                                                            | 2.1 kB     00:00
amzn-updates/latest                                                         | 2.3 kB     00:00
Resolving Dependencies
--> Running transaction check
---> Package nginx.x86_64 1:1.8.1-3.27.amzn1 will be installed
--> Processing Dependency: gd for package: 1:nginx-1.8.1-3.27.amzn1.x86_64
--> Processing Dependency: GeoIP for package: 1:nginx-1.8.1-3.27.amzn1.x86_64
--> Processing Dependency: libprofiler.so.0()(64bit) for package: 1:nginx-1.8.1-3.27.amzn1.x86_64
--> Processing Dependency: libGeoIP.so.1()(64bit) for package: 1:nginx-1.8.1-3.27.amzn1.x86_64
--> Processing Dependency: libgd.so.2()(64bit) for package: 1:nginx-1.8.1-3.27.amzn1.x86_64
--> Running transaction check
---> Package GeoIP.x86_64 0:1.4.8-1.5.amzn1 will be installed
---> Package gd.x86_64 0:2.0.35-11.10.amzn1 will be installed
--> Processing Dependency: libXpm.so.4()(64bit) for package: gd-2.0.35-11.10.amzn1.x86_64
---> Package gperftools-libs.x86_64 0:2.0-11.5.amzn1 will be installed
--> Processing Dependency: libunwind.so.8()(64bit) for package: gperftools-libs-2.0-11.5.amzn1.x86_64
--> Running transaction check
---> Package libXpm.x86_64 0:3.5.10-2.9.amzn1 will be installed
---> Package libunwind.x86_64 0:1.1-10.8.amzn1 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

===================================================================================================
 Package                  Arch            Version                      Repository             Size
===================================================================================================
Installing:
 nginx                    x86_64          1:1.8.1-3.27.amzn1           amzn-updates          558 k
Installing for dependencies:
 GeoIP                    x86_64          1.4.8-1.5.amzn1              amzn-main             783 k
 gd                       x86_64          2.0.35-11.10.amzn1           amzn-main             155 k
 gperftools-libs          x86_64          2.0-11.5.amzn1               amzn-main             570 k
 libXpm                   x86_64          3.5.10-2.9.amzn1             amzn-main              54 k
 libunwind                x86_64          1.1-10.8.amzn1               amzn-main              72 k

Transaction Summary
===================================================================================================
Install  1 Package (+5 Dependent packages)

Total download size: 2.1 M
Installed size: 4.9 M
Downloading packages:
(1/6): GeoIP-1.4.8-1.5.amzn1.x86_64.rpm                                     | 783 kB     00:00
(2/6): gd-2.0.35-11.10.amzn1.x86_64.rpm                                     | 155 kB     00:00
(3/6): gperftools-libs-2.0-11.5.amzn1.x86_64.rpm                            | 570 kB     00:00
(4/6): libXpm-3.5.10-2.9.amzn1.x86_64.rpm                                   |  54 kB     00:00
(5/6): libunwind-1.1-10.8.amzn1.x86_64.rpm                                  |  72 kB     00:00
(6/6): nginx-1.8.1-3.27.amzn1.x86_64.rpm                                    | 558 kB     00:00
---------------------------------------------------------------------------------------------------
Total                                                               18 MB/s | 2.1 MB  00:00:00
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : libXpm-3.5.10-2.9.amzn1.x86_64                                                  1/6
  Installing : gd-2.0.35-11.10.amzn1.x86_64                                                    2/6
  Installing : libunwind-1.1-10.8.amzn1.x86_64                                                 3/6
  Installing : gperftools-libs-2.0-11.5.amzn1.x86_64                                           4/6
  Installing : GeoIP-1.4.8-1.5.amzn1.x86_64                                                    5/6
  Installing : 1:nginx-1.8.1-3.27.amzn1.x86_64                                                 6/6
  Verifying  : gperftools-libs-2.0-11.5.amzn1.x86_64                                           1/6
  Verifying  : GeoIP-1.4.8-1.5.amzn1.x86_64                                                    2/6
  Verifying  : 1:nginx-1.8.1-3.27.amzn1.x86_64                                                 3/6
  Verifying  : libunwind-1.1-10.8.amzn1.x86_64                                                 4/6
  Verifying  : gd-2.0.35-11.10.amzn1.x86_64                                                    5/6
  Verifying  : libXpm-3.5.10-2.9.amzn1.x86_64                                                  6/6

Installed:
  nginx.x86_64 1:1.8.1-3.27.amzn1

Dependency Installed:
  GeoIP.x86_64 0:1.4.8-1.5.amzn1                      gd.x86_64 0:2.0.35-11.10.amzn1
  gperftools-libs.x86_64 0:2.0-11.5.amzn1             libXpm.x86_64 0:3.5.10-2.9.amzn1
  libunwind.x86_64 0:1.1-10.8.amzn1

Complete!
[ec2-user@ip-172-31-8-105 local]$ sudo service nginx start
Starting nginx:                                            [  OK  ]
[ec2-user@ip-172-31-8-105 local]$ curl -i http://localhost
HTTP/1.1 200 OK
Server: nginx/1.8.1
Date: Sat, 25 Jun 2016 02:22:09 GMT
Content-Type: text/html
Content-Length: 3770
Last-Modified: Mon, 13 Jun 2016 20:43:06 GMT
Connection: keep-alive
ETag: "575f1ada-eba"
Accept-Ranges: bytes

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN" "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
    <head>
        <title>Test Page for the Nginx HTTP Server on the Amazon Linux AMI</title>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
        <style type="text/css">
            /*<![CDATA[*/
            body {
                background-color: #fff;
                color: #000;
                font-size: 0.9em;
                font-family: sans-serif,helvetica;
                margin: 0;
                padding: 0;
            }
            :link {
                color: #c00;
            }
            :visited {
                color: #c00;
            }
            a:hover {
                color: #f50;
            }
            h1 {
                text-align: center;
                margin: 0;
                padding: 0.6em 2em 0.4em;
                background-color: #294172;
                color: #fff;
                font-weight: normal;
                font-size: 1.75em;
                border-bottom: 2px solid #000;
            }
            h1 strong {
                font-weight: bold;
                font-size: 1.5em;
            }
            h2 {
                text-align: center;
                background-color: #3C6EB4;
                font-size: 1.1em;
                font-weight: bold;
                color: #fff;
                margin: 0;
                padding: 0.5em;
                border-bottom: 2px solid #294172;
            }
            hr {
                display: none;
            }
            .content {
                padding: 1em 5em;
            }
            .alert {
                border: 2px solid #000;
            }

            img {
                border: 2px solid #fff;
                padding: 2px;
                margin: 2px;
            }
            a:hover img {
                border: 2px solid #294172;
            }
            .logos {
                margin: 1em;
                text-align: center;
            }
            /*]]>*/
        </style>
    </head>

    <body>
        <h1>Welcome to <strong>nginx</strong> on the Amazon Linux AMI!</h1>

        <div class="content">
            <p>This page is used to test the proper operation of the
            <strong>nginx</strong> HTTP server after it has been
            installed. If you can read this page, it means that the
            web server installed at this site is working
            properly.</p>

            <div class="alert">
                <h2>Website Administrator</h2>
                <div class="content">
                    <p>This is the default <tt>index.html</tt> page that
                    is distributed with <strong>nginx</strong> on
                    the Amazon Linux AMI.  It is located in
                    <tt>/usr/share/nginx/html</tt>.</p>

                    <p>You should now put your content in a location of
                    your choice and edit the <tt>root</tt> configuration
                    directive in the <strong>nginx</strong>
                    configuration file
                    <tt>/etc/nginx/nginx.conf</tt>.</p>

                </div>
            </div>

            <div class="logos">
                <a href="http://nginx.net/"><img
                    src="nginx-logo.png"
                    alt="[ Powered by nginx ]"
                    width="121" height="32" /></a>

                <a href="http://aws.amazon.com/amazon-linux-ami/"><img
                    src="poweredby.png"
                    alt="[ Powered by the Amazon Linux AMI ]"
                    width="88" height="31" /></a>
            </div>
        </div>
    </body>
</html>
[ec2-user@ip-172-31-8-105 local]$ sudo chown -R ec2-user:ec2-user /var/log/nginx /usr/share/nginx/html
[ec2-user@ip-172-31-8-105 local]$ echo "<h1>Hello World</h1>" > /usr/share/nginx/html/hello.html
[ec2-user@ip-172-31-8-105 local]$ ls




