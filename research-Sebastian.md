# 1. Python
[HOWTO Use Python in the web](https://docs.python.org/2/howto/webservers.html)

This document shows how Python fits into the web. It presents some ways to integrate Python with a web server, and general practices useful for developing web sites.

[Python Web Programming](https://wiki.python.org/moin/WebProgramming)

## plotly - [library for Python](https://plot.ly/python/)
Community plan - Open-source (MIT) & free forever

Plotly's Python graphing library makes interactive, publication-quality graphs online. Examples of how to make line plots, scatter plots, area charts, bar charts, error bars, box plots, histograms, heatmaps, subplots, multiple-axes, polar charts, and bubble charts. 

###Cons:
1. You cannot stream data to an offline Plotly plot.

[stream data to an offline plots](http://stackoverflow.com/questions/37934189/streaming-plotly-graph-offline)

## Django - [web framework for Python](https://www.djangoproject.com/)

Django is a high-level Python Web framework that encourages rapid development and clean, pragmatic design. Built by experienced developers, it takes care of much of the hassle of Web development, so you can focus on writing your app without needing to reinvent the wheel. It’s free and open source.

***

# 2. [Grafana] (http://docs.grafana.org/)

Grafana is an open source metric analytics & visualization suite. It is most commonly used for visualizing time series data for infrastructure and application analytics but many use it in other domains including industrial sensors, home automation, weather, and process control.

### Datasource in Grafana
* Graphite 
* Prometheus 
* Elasticsearch 
* InfluxDB
* OpenTSDB 
* AWS CloudWatch 

### Graphing MySQL performance with Prometheus and Grafana [source] (https://www.percona.com/blog/2016/02/29/graphing-mysql-performance-with-prometheus-and-grafana/)

[Prometheus-SQL] (https://github.com/chop-dbhi/prometheus-sql) - Service that exposes Prometheus metrics for a SQL result set.  This service relies on the [SQL Agent] (https://github.com/chop-dbhi/sql-agent) service to execute and return the SQL result sets. SQL Agent is an HTTP service for executing ad-hoc queries on remote databases. 
