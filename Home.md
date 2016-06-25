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






