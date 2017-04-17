

======================		
elasticsearch install 
	
	startup:
		bin/elastic
		
	port info:
	 publish_address {127.0.0.1:9300}, bound_addresses {[::1]:9300}, {127.0.0.1:9300}
	 publish_address {127.0.0.1:9200}, bound_addresses {[::1]:9200}, {127.0.0.1:9200}
	 
	 

		 
		 
	
	
======================		
logstash
	refer:
		1. https://www.elastic.co/guide/en/logstash/current/installing-logstash.html
		2. https://www.elastic.co/downloads/logstash
		3. https://www.elastic.co/guide/en/logstash/current/configuration.html
	
	startup:
		bin/logstash -f config/lokia/logstash-es.conf 
	port info:
		Successfully started Logstash API endpoint {:port=>9600}
		
	current: 
		input: stdin
		status: close