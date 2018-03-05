= Elastic search install

* create user other than root
* jdk 8+
*  download zip
*  unzip


[root@middlinf elasticsearch]# sysctl -w vm.max_map_count=262144

*  bin/elasticsearch

* vi /etc/security/limits.conf 
	elasticsearch  soft nofile 85536
	elasticsearch  hard nofile 85536


(default user elastic/middleware2017)
* install x-pack for elasticsearch locally
	bin/elasticsearch-plugin install file:///tmp/x-pack-5.6.2.zip 

* install ingest-user-agent plugin for elasticsearch locally to use with filebeat apache2 module 

 bin/elasticsearch-plugin install file:///data/elasticsearch/binaries/ingest-user-agent-5.6.2.zip 
-> Downloading file:///data/elasticsearch/binaries/ingest-user-agent-5.6.2.zip
[=================================================] 100%   
-> Installed ingest-user-agent

* install ingest-geoip- plugin for elasticsearch locally to use with filebeat apache2 module 

bin/elasticsearch-plugin install file:///data/elasticsearch/binaries/ingest-geoip-5.6.2.zip 
-> Downloading file:///data/elasticsearch/binaries/ingest-geoip-5.6.2.zip
[=================================================] 100%   
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@     WARNING: plugin requires additional permissions     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
* java.lang.RuntimePermission accessDeclaredMembers
See http://docs.oracle.com/javase/8/docs/technotes/guides/security/permissions.html
for descriptions of what these permissions allow and the associated risks.

Continue with installation? [y/N]y
-> Installed ingest-geoip

*  install x-pack for kibana locally
	 ./kibana-plugin install file:///tmp/x-pack-5.6.2.zip 

- changed password for elastic user from managment tab http://middlinf.ote.gr:5601/app/kibana#/management?_g=%28%29

- installed filebeat

[root@middlinf elasticsearch]# rpm -ivh filebeat-5.6.2-x86_64.rpm 
Preparing...                          ################################# [100%]
        package filebeat-5.6.2-1.x86_64 is already installed

wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-5.6.6-x86_64.rpm

[root@middlinf elasticsearch]# 

- downloaded and installed logtash

- Installed Grok Filter Plugin and geoip and x-pack
[elasticsearch@middlinf bin]$ ./logstash-plugin install logstash-filter-geoip
                              ./logstash-plugin install logstash-filter-grok
            		      ./logstash-plugin install x-pack


-----------------------------------------------------
*  To verify your configuration
[elasticsearch@middlinf logstash-5.6.2]$ bin/logstash -f first-pipeline.conf --config.test_and_exit
- Enable automatic config reloading so that you don’t have to stop and restart Logstash every time you modify the configuration file
bin/logstash -f first-pipeline.conf --config.reload.automatic

*  Kibana search example:
host=middlinf.ote.gr AND (status=403 OR status=404)


logstash.conf


* Free licence for x-pack: 
https://www.elastic.co/guide/en/x-pack/5.6/installing-license.html
curl -XPUT -u elastic:middleware2017 'http://middlinf.ote.gr:9200/_xpack/license?acknowledge=true' -H "Content-Type: application/json" -d @x-pack.license 

=  Metricbeat

wget https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-5.6.7-x86_64.rpm
--2018-02-08 14:17:49--  https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-5.6.7-x86_64.rpm

rpm -ivh metricbeat-5.6.7-x86_64.rpm 

From the directory where you installed Metricbeat, run the import_dashboards script.

./scripts/import_dashboards


= Alerting for Elasticsearch (watcher) and machine learning

https://www.elastic.co/subscriptions

= Grafana and elastic search integration
Direct access

If you select direct access you must update your Elasticsearch configuration to allow other domains to access Elasticsearch from the browser. You do this by specifying these to options in your elasticsearch.yml config file.

http.cors.enabled: true
http.cors.allow-origin: "*"





