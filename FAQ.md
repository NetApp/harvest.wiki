## How do I migrate from Harvest 1.6 to 2.0?
There currently is not a tool to migrate data from Harvest 1.6 to 2.0. The most common workaround is to run both, 1.6 and 2.0, in parallel. Run both, until the 1.6 data expires due to normal retention policy, and then fully cut over to 2.0.
 
Technically, it’s possible to take a Graphite DB, extract the data, and send it to a Prometheus db, but it’s not an area we’ve invested in.
If you want to explore that option, check out the [promtool](https://github.com/prometheus/prometheus/issues/8280) which supports importing, but probably not worth the effort.

## Multi-tenancy
### Question
Is there a way to allow per SVM level user views?  I need to offer 1 tenant per SVM. Can I limit visibility to specific SVMs? Is there an SVM dashboard available?

### Answer
You can do this with Grafana. Harvest can provide the labels for SVMs. The pieces are there but need to be put together.
 
Grafana templates support the $__user variable to make pre-selections and decisions.
You can use that + metadata mapping the user <-> SVM. With both of those you can build SVM specific dashboards. 
 
There is a German service provider who is doing this. They have service managers responsible for a set of customers – and only want to see the data/dashboards of their corresponding customers.

## Harvest Authentication and Permissions
### Question
What permissions does Harvest need to talk to ONTAP?
### Answer
Permissions, authentication, role based security, and creating a Harvest user are covered [here](https://github.com/NetApp/harvest/blob/main/docs/AuthAndPermissions.md).

## ONTAP counters are missing
### Question
How do I make Harvest collect additional ONTAP counters?

### Answer
Instead of modifying the out-of-the-box templates in the `conf/` directory, it is better to create your own custom templates following these [instructions](https://github.com/NetApp/harvest/blob/main/cmd/collectors/zapiperf/README.md#creatingediting-subtemplates).

## Capacity Metrics
### Question
How are capacity and other metrics calculated by Harvest?
### Answer
Each collector has its own way of collecting and post-processing metrics. Check the documentation of each individual collector (usually under section #Metrics). Capacity and hardware-related metrics are collected by the [Zapi collector](https://github.com/NetApp/harvest/tree/main/cmd/collectors/zapi/README.md#Metrics) which emits metrics as they are without any additional calculation. Performance metrics are collected by the [ZapiPerf collector](https://github.com/NetApp/harvest/tree/main/cmd/collectors/zapiperf/README.md#Metrics) and the final values are calculated from the delta of two consequent polls.

## Tagging Volumes
### Question
How do I tag ONTAP volumes with metadata and surface that data in Harvest?
### Answer
See [volume tagging issue](https://github.com/NetApp/harvest/issues/209#issuecomment-879751733) and [volume tagging via sub-templates](https://github.com/NetApp/harvest/issues/309#issuecomment-882553771)

## REST and Zapi Documentation
### Question
How do I relate ONTAP REST endpoints to ZAPI APIs and attributes? 
### Answer
Please refer to the [ONTAPI to REST API mapping document](https://library.netapp.com/ecm/ecm_download_file/ECMLP2874886).

## Sizing
How much disk space is required by Prometheus?

This depends on the collectors you've added, # of nodes monitored, cardinality of labels, # instances, retention, ingest rate, etc. A good approximation is to curl your Harvest exporter and count the number of samples that it publishes and then feed that information into a Prometheus sizing formula.

Prometheus stores an average of 1-2 bytes per sample. To plan the capacity of a Prometheus server, you can use the rough formula: needed_disk_space = retention_time_seconds * ingested_samples_per_second * bytes_per_sample A rough approximation is outlined https://devops.stackexchange.com/questions/9298/how-to-calculate-disk-space-required-by-prometheus-v2-2

## Topk usage in grafana
### Question
How do I read/interpret topk result in grafana? 
### Answer
As per the definition of [topk](https://prometheus.io/docs/prometheus/latest/querying/operators/#aggregation-operators) (largest k elements by sample value) operator from Prometheus, It would return k elements for each given time stamp. 

* If given input is instant vector, it would return exact k elements
* If given input is range vector having multiple time stamps, it could give more than k elements.

#### Example use-case:
If we want to see top k volumes based on the avg_latency in any given time, we can choose the time range this way:

Step1:
- Time range from: X[2022-01-xx 10:xx:xx] to Y[2022-01-xx 20:xx:xx]
- Then sort the result by max in graph
- It would have more records as time range is large

Step2:[For more granular]

If we want to get more granular detail, then narrow down the range within 5 or 10 min where we are interested to see details.
- Time range from: X[2022-01-xx 18:35:xx] to Y[2022-01-xx 18:40:xx]




