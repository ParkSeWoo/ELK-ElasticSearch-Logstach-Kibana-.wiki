wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.3.3/elasticsearch-2.3.3.tar.gz
tar xvfz elasticsearch-2.3.3.tar.gz
--2016-06-25 02:32:20--  https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.3.3/elasticsearch-2.3.3.tar.gz
ln -s elasticsearch-2.3.3 elasticsearch
Resolving download.elastic.co (download.elastic.co)... cd elasticsearch
107.21.211.77, 174.129.215.42, 174.129.225.219, ...
Connecting to download.elastic.co (download.elastic.co)|107.21.211.77|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 27542289 (26M) [application/gzip]
Saving to: ‘elasticsearch-2.3.3.tar.gz’

elasticsearch-2.3.3.tar. 100%[=================================>]  26.27M  2.15MB/s    in 24s

2016-06-25 02:32:45 (1.10 MB/s) - ‘elasticsearch-2.3.3.tar.gz’ saved [27542289/27542289]

[ec2-user@ip-172-31-8-105 local]$ tar xvfz elasticsearch-2.3.3.tar.gz
elasticsearch-2.3.3/README.textile
elasticsearch-2.3.3/LICENSE.txt
elasticsearch-2.3.3/NOTICE.txt
elasticsearch-2.3.3/modules/
elasticsearch-2.3.3/modules/lang-groovy/
elasticsearch-2.3.3/modules/reindex/
elasticsearch-2.3.3/modules/lang-expression/
elasticsearch-2.3.3/modules/lang-groovy/plugin-security.policy
elasticsearch-2.3.3/modules/lang-groovy/plugin-descriptor.properties
elasticsearch-2.3.3/modules/lang-groovy/groovy-2.4.6-indy.jar
elasticsearch-2.3.3/modules/lang-groovy/lang-groovy-2.3.3.jar
elasticsearch-2.3.3/modules/reindex/plugin-descriptor.properties
elasticsearch-2.3.3/modules/reindex/reindex-2.3.3.jar
elasticsearch-2.3.3/modules/lang-expression/plugin-security.policy
elasticsearch-2.3.3/modules/lang-expression/plugin-descriptor.properties
elasticsearch-2.3.3/modules/lang-expression/asm-commons-5.0.4.jar
elasticsearch-2.3.3/modules/lang-expression/lucene-expressions-5.5.0.jar
elasticsearch-2.3.3/modules/lang-expression/antlr4-runtime-4.5.1-1.jar
elasticsearch-2.3.3/modules/lang-expression/asm-5.0.4.jar
elasticsearch-2.3.3/modules/lang-expression/lang-expression-2.3.3.jar
elasticsearch-2.3.3/config/elasticsearch.yml
elasticsearch-2.3.3/config/logging.yml
elasticsearch-2.3.3/bin/plugin.bat
elasticsearch-2.3.3/bin/elasticsearch.in.bat
elasticsearch-2.3.3/bin/service.bat
elasticsearch-2.3.3/bin/elasticsearch.bat
elasticsearch-2.3.3/bin/elasticsearch-service-mgr.exe
elasticsearch-2.3.3/bin/elasticsearch-service-x64.exe
elasticsearch-2.3.3/bin/elasticsearch-service-x86.exe
elasticsearch-2.3.3/bin/elasticsearch.in.sh
elasticsearch-2.3.3/bin/elasticsearch
elasticsearch-2.3.3/bin/plugin
elasticsearch-2.3.3/lib/lucene-core-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-backward-codecs-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-analyzers-common-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-queries-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-memory-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-highlighter-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-join-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-queryparser-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-sandbox-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-suggest-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-misc-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-grouping-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-spatial-5.5.0.jar
elasticsearch-2.3.3/lib/lucene-spatial3d-5.5.0.jar
elasticsearch-2.3.3/lib/spatial4j-0.5.jar
elasticsearch-2.3.3/lib/guava-18.0.jar
elasticsearch-2.3.3/lib/securesm-1.0.jar
elasticsearch-2.3.3/lib/hppc-0.7.1.jar
elasticsearch-2.3.3/lib/joda-time-2.8.2.jar
elasticsearch-2.3.3/lib/joda-convert-1.2.jar
elasticsearch-2.3.3/lib/jackson-core-2.6.6.jar
elasticsearch-2.3.3/lib/jackson-dataformat-smile-2.6.6.jar
elasticsearch-2.3.3/lib/jackson-dataformat-yaml-2.6.6.jar
elasticsearch-2.3.3/lib/snakeyaml-1.15.jar
elasticsearch-2.3.3/lib/jackson-dataformat-cbor-2.6.6.jar
elasticsearch-2.3.3/lib/netty-3.10.5.Final.jar
elasticsearch-2.3.3/lib/compress-lzf-1.0.2.jar
elasticsearch-2.3.3/lib/t-digest-3.0.jar
elasticsearch-2.3.3/lib/HdrHistogram-2.1.6.jar
elasticsearch-2.3.3/lib/commons-cli-1.3.1.jar
elasticsearch-2.3.3/lib/jsr166e-1.1.0.jar
elasticsearch-2.3.3/lib/elasticsearch-2.3.3.jar
elasticsearch-2.3.3/lib/jts-1.13.jar
elasticsearch-2.3.3/lib/compiler-0.8.13.jar
elasticsearch-2.3.3/lib/log4j-1.2.17.jar
elasticsearch-2.3.3/lib/apache-log4j-extras-1.2.17.jar
elasticsearch-2.3.3/lib/jna-4.1.0.jar
[ec2-user@ip-172-31-8-105 local]$ ln -s elasticsearch-2.3.3 elasticsearch
[ec2-user@ip-172-31-8-105 local]$ cd elasticsearch
[ec2-user@ip-172-31-8-105 elasticsearch]$

vi config/elasticsearch.yml
  # `# network.host: 192.168.0.1`의 주석을 풀고 `network.host: 0.0.0.0`으로 변경
  # 모든 IP에서 접근 가능
bin/elasticsearch -d
  # 데몬(백그라운드)로 실행. 옵션 -d를 빼면 터미널 접속해 있는 동안만 실행
