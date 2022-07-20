## Summary

As mentioned in [KB article](https://kb.netapp.com/Advice_and_Troubleshooting/Data_Storage_Software/ONTAP_OS/What_is_the_difference_in_latency_of_the_same_volume_between_statistics_volume_show_and_qos_statistics_volume_latency_show_commands), the ONTAP CLI command, `qos statistics volume latency show` should be used to monitor volume latency. In Harvest, the same metrics are collected by uncommenting the `workload_volume.yaml` line in your `conf/zapiperf/default.yaml` file.

***

### TestCase

<details>
    <summary>Setup Steps</summary>

On client machine
```
mount -t nfs 10.193.48.24:/vol_rahul /tmp/foo
```

Create volume traffic
```
rsync -ah --progress /tmp/foo/ /tmp
```
    
</details>

A large file was read from an NFS mounted directory that was created as a flexgroup with six constituents.
While the file was being copied locally, we compared the read latencies reported by ONTAP via:

* ONTAP CLI
* Performance ZAPIs gathered by Harvest for volume and workload_volume templates
* ONTAP archive files

To make it easier to compare values across the same interval of times, we changed the ZAPI templates to collect performance metrics every minute instead of the out-of-the-box schedule of every three minutes.

### Volume Read Latency Metric

The `volume_read_latency` metric is collected by the `conf/zapiperf/cdot/9.8.0/volume.yaml` template and closely matches what ONTAP reports via the CLI command `statistics volume show -interval 60 -iterations 10` as shown below.

#### Perf Zapi Output

![image](https://user-images.githubusercontent.com/25551691/179908309-79f93995-0c20-4343-8362-8fbbd19d7213.png)

#### ONTAP CLI Output

`statistics volume show -interval 60 -iterations 10`

Below are the first three samples from the CLI. We're interested in the latency, which is the last column. As you can see, the first sample has a latency of 70 microseconds and corresponds to A in the graph above collected by Harvest. 

```
umeng-aff300-05-06::> statistics volume show -interval 60 -iterations 10

umeng-aff300-05-06 : 7/20/2022 11:43:51
                        *Total Read Write Other     Read Write  Latency 
         Volume Vserver    Ops  Ops   Ops   Ops    (Bps) (Bps)     (us) 
--------------- ------- ------ ---- ----- ----- -------- ----- -------- 
vol_rahul__0001 vs_test    728  727     0     1 47645782     0       70


umeng-aff300-05-06 : 7/20/2022 11:44:50                                                                    
                        *Total Read Write Other     Read Write  Latency 
         Volume Vserver    Ops  Ops   Ops   Ops    (Bps) (Bps)     (us) 
--------------- ------- ------ ---- ----- ----- -------- ----- -------- 
vol_rahul__0001 vs_test    972  970     0     1 63596134     0       98


umeng-aff300-05-06 : 7/20/2022 11:45:52
                        *Total Read Write Other     Read Write  Latency 
         Volume Vserver    Ops  Ops   Ops   Ops    (Bps) (Bps)     (us) 
--------------- ------- ------ ---- ----- ----- -------- ----- -------- 
vol_rahul__0001 vs_test    468  467     0     1 30620603     0       78
```

***

### QOS Volume Read Latency Metric

The `qos_volume_read_latency` metric is collected by `conf/zapiperf/cdot/9.8.0/workload_volume.yaml` template and closely matches what ONTAP reports via the CLI command `qos statistics volume latency show -volume vol_rahul`

#### Perf Zapi Output

![image](https://user-images.githubusercontent.com/25551691/179908496-10a29481-95bd-49dc-add7-2b0357fc4409.png)

#### ONTAP CLI Output

`qos statistics volume latency show -volume vol_rahul -vserver vs_test`

**NOTES**: 
- prometheus is in different timezone to cluster hence the time difference in image vs cli
- the `qos statistic` command won't print anything for workloads without activity
- this command updates every second - rows at the top happen before rows at the bottom (time flows down)
- these values match closely with the Perf ZAPI values shown in Prometheus above 

Below are the first three seconds of output from the CLI. We're interested in the latency, which is the third column. As you can see, the first sample has a latency of 124 microseconds and corresponds to A in the graph above collected by Harvest. 

```
umeng-aff300-05-06::> qos statistics volume latency show -volume vol_rahul -vserver vs_test
Workload            ID    Latency    Network    Cluster       Data
--------------- ------ ---------- ---------- ---------- ----------
vol_rahul-wid..   6824   124.00us    51.00us        0ms    73.00us
vol_rahul-wid..   6824   121.00us    53.00us        0ms    68.00us
vol_rahul-wid..   6824   156.00us    93.00us        0ms    63.00us
```

### Archive Files

Below is a data sample collected for constituent 1 from an archive file for the same period of time shown above.

`read_latency = delta(read latency raw)/ delta(iops raw)`

![image](https://user-images.githubusercontent.com/25551691/179806626-9e10434a-8b7a-4740-a25a-f5b501190b84.png)
