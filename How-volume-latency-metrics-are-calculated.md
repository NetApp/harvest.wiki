### 1. How latency counter would be cooked
The perf metric values are calculated from two consecutive polls (therefore,
no metrics are emitted after the first poll). The calculation algorithm depends on the `property` and `base-counter`
attributes of each metric, the following properties are supported:

| property | formula                                                                         | description                                                       |
|----------|---------------------------------------------------------------------------------|-------------------------------------------------------------------|
| raw      | x = x<sub>i</sub>                                                               | no post-processing, value **x** is submitted as it is             |
| delta    | x = x<sub>i</sub> - x<sub>i-1</sub>                                             | delta of two poll values, **x<sub>i<sub>** and **x<sub>i-1<sub>** |
| rate     | x = (x<sub>i</sub> - x<sub>i-1</sub>) / (t<sub>i</sub> - t<sub>i-1</sub>)       | delta divided by the interval of the two polls in seconds         |
| average  | x = (x<sub>i</sub> - x<sub>i-1</sub>) / (y<sub>i</sub> - y<sub>i-1</sub>)       | delta divided by the delta of the base counter **y**              |
| percent  | x = 100 * (x<sub>i</sub> - x<sub>i-1</sub>) / (y<sub>i</sub> - y<sub>i-1</sub>) | average multiplied by 100                                         |

`latency_io_reqd` special field used for latency only.

| parameter          | type                           | description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | default |
|--------------------|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| `latency_io_reqd`  | int, optional                  | threshold of IOPs for calculating latency metrics (latencies based on very few IOPs are unreliable)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | `10`    |

In case of latency calculation, base-counter is the mandatory for further processing. This belongs to the case of `average` from the above table.

**Step1:**

We first take delta of latency counter of current poll with the previous poll. 

**Step2:**

Take delta of base-counter of current poll with previous poll. There is slight change as thresholds also involved in the calculation. 

**Step3:**

There is `latency_io_reqd` optional field which used for controlling threshold value, default value is 10. 

Based on the `latency_io_reqd` field value, `minimumBase` value has been decided and if delta of base-counter is greater than this `minimumBase`, then only current latency counters are being processed further else set as 0(zero) because latencies based on very few IOPs are unreliable.

**Step4:**

If Step3 condition fulfilled then apply `average` formula as delta of latency counter/ delta of base-counter and export latency counters.

**Step5:**

In case, delta of latency counter value is less than 0 or delta of base-counter value is less than 0 or any other case than Step4, latency counters are not exported.


### 2. Applying the thresholding where any counter ends with `latency` and it has a property of `average` or `percent`
Latency calculation would belongs to `average` case as per the above table. Also, instead of normal delta division for average, here it's applying delta division with thresholds `DivideWithThreshold` function. As mentioned in section1, `latency_io_reqd` field would be used for deriving `minimumBase` and based on that it will decide latency counters need to be processed or not as latencies based on very few IOPs are unreliable

These are the links where this logic would be used in all perf collectors .

[ZapiPerf](https://github.com/NetApp/harvest/blob/2c01f97758b73cfc127dfcc53ea89488693727a4/cmd/collectors/zapiperf/zapiperf.go#L866),
[RestPerf](https://github.com/NetApp/harvest/blob/2c01f97758b73cfc127dfcc53ea89488693727a4/cmd/collectors/restperf/restperf.go#L1261),
[KeyPerf](https://github.com/NetApp/harvest/blob/2c01f97758b73cfc127dfcc53ea89488693727a4/cmd/collectors/keyperf/keyperf.go#L464)



### 3. Special case as applying minimum number of iops as threshold
There are some special case for thresholds while calculating the latencies where `minimumBase` value would not help because there would be some objects like `ontaps3_svm` and few latency metrics like `optimal_point_latency` and `scan_latency` where base counter would be always has a few IOPS. So, intentionally we have made `minimumBase` as 0 to ensure it should proceed further and calculate the latencies appropriately.

This is the [link](https://github.com/NetApp/harvest/blob/9d2818989352fcfd01977fbd7296798c5bb59468/pkg/matrix/matrix.go#L476) where this logic would be used in Harvest codeflow.

### 4. Comparison of Prometheus and/or Grafana, ONTAP CLI statistics, PAS, and System Manager screenshots for the same time period

Prometheus:
<img width="1768" alt="image" src="https://github.com/user-attachments/assets/443c47a5-bcc5-4f73-ab5e-8f082c9a2d3f" />


Grafana:
<img width="1394" alt="image" src="https://github.com/user-attachments/assets/6b677c7e-c313-4b9e-aeb4-4725dee5d800" />

<img width="1723" alt="image" src="https://github.com/user-attachments/assets/fee66385-d3b7-43d3-823a-73ad37e5fe78" />


ONTAP CLI:
```
umeng-aff300-01-02::> statistics volume show -interval 60 -iterations 10 -max 25 -volume osc_vol01

umeng-aff300-01-02 : 2/4/2025 22:48:52
                                                                            
                            *Total Read Write Other      Read Write Latency 
   Volume Vserver Aggregate    Ops  Ops   Ops   Ops     (Bps) (Bps)    (us) 
--------- ------- --------- ------ ---- ----- ----- --------- ----- ------- 
osc_vol01     osc     test1   3732 3007     0   723 197101255     0      66 

umeng-aff300-01-02 : 2/4/2025 22:49:51
osc_vol01     osc     test1   5988 5741     0   244 376288846     0      46 

umeng-aff300-01-02 : 2/4/2025 22:50:50
                                                                            
                            *Total Read Write Other      Read Write Latency 
   Volume Vserver Aggregate    Ops  Ops   Ops   Ops     (Bps) (Bps)    (us) 
--------- ------- --------- ------ ---- ----- ----- --------- ----- ------- 
osc_vol01     osc     test1   6195 5560     0   634 364411261     0      57 

umeng-aff300-01-02 : 2/4/2025 22:51:50
osc_vol01     osc     test1   6082 5506     0   574 360875076     0      57 

umeng-aff300-01-02 : 2/4/2025 22:52:49
                                                                            
                            *Total Read Write Other      Read Write Latency 
   Volume Vserver Aggregate    Ops  Ops   Ops   Ops     (Bps) (Bps)    (us) 
--------- ------- --------- ------ ---- ----- ----- --------- ----- ------- 
osc_vol01     osc     test1   5327 4540     0   786 297565652     0      55 

umeng-aff300-01-02 : 2/4/2025 22:53:48
osc_vol01     osc     test1   4453 3587     0   864 235095404     0      45 

umeng-aff300-01-02 : 2/4/2025 22:54:47
                                                                            
                            *Total Read Write Other      Read Write Latency 
   Volume Vserver Aggregate    Ops  Ops   Ops   Ops     (Bps) (Bps)    (us) 
--------- ------- --------- ------ ---- ----- ----- --------- ----- ------- 
osc_vol01     osc     test1   4537 3660     0   874 239907301     0      45 

```

System Manager:

<img width="873" alt="image" src="https://github.com/user-attachments/assets/711ab25f-ac26-4c3c-a40f-62bedc53b21c" />



