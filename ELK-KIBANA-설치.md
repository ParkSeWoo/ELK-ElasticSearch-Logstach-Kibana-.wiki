Kibana 설치
cd ~/local
wget https://download.elastic.co/kibana/kibana/kibana-4.5.1-linux-x64.tar.gz
tar xvfz kibana-4.5.1-linux-x64.tar.gz
ln -s kibana-4.5.1-linux-x64 kibana
cd kibana


-- 실행
[ec2-user@ip-172-31-8-105 kibana]$ nohup bin/kibana &

/*nohup 화면 꺼도 백그라운드로 */



