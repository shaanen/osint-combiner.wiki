## Building osint combiner
The following picture is a visualization of the osint-combiner.

![Visualization of osint-combiner](https://github.com/sjorsng/osint-combiner/blob/master/docs/osint-combiner.PNG)

Follow the next steps to build the osint-combiner environment:

* (Command examples are based on software installations via APT in Ubuntu)  
* The second VM (or even more VMs) is not mandatory, but could be useful for stability and redundancy. All the other VMs only need Elasticsearch installed.

1. Get a VM (or use a dedicated computer) with a [supported OS](https://www.elastic.co/support/matrix) (we used Ubuntu).
1. Git clone this project.  
1. It is advised to put Kibana behind a proxy for security reasons. Check de wiki page ["Component: NGINX reverse proxy"](https://github.com/sjorsng/osint-combiner/wiki/Component:-NGINX-reverse-proxy)
1. Install Logstash, Elasticsearch and Kibana and configure them with the help of the wiki page ["Component: Logstash, Elasticsearch, Kibana"](https://github.com/sjorsng/osint-combiner/wiki/Component:-Logstash,-Elasticsearch,-Kibana)
1. Configure and use the scripts with wiki page ["Component: Python scripts"](https://github.com/sjorsng/osint-combiner/wiki/Component:-Python-scripts)    




