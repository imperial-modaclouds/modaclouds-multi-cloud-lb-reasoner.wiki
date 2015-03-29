# An experimental study with the MODAClouds multi-cloud load balancing

In the following subsections, we report the results of an experimental study that we conducted in order to highlight the necessity of the MODAClouds multi-cloud load balancing reasoner in conjunction with the intra-cloud load balancing reasoner. We also provide recommendations on the best policies to use for multi-cloud load balancing. 

![multi-cloud setting](https://github.com/imperial-modaclouds/modaclouds-multi-cloud-lb-reasoner/blob/master/experiments/Multi-cloud-LB.png)


## Experiment setup

The main objective of this experiment was to demonstrate that a self-adaptive global routing mechanism is needed for multi-cloud application deployment. Therefore, we designed 4 experiments (see Table \ref{tab:setup}) with both proportional weights (policies 1, 4) and unproportioned weights (policies 5, 6). The proportional weights show recommended weights according to CPU, memory and costs, while unproportioned ones demonstrate arbitrary weights markedly shifted toward either cloud. 

Cloud| VM | Zone | Type | No CPU | Memory (GB) | Cost
--- | --- | --- | --- | --- | --- | ---
EC2 | Ofbiz1 | eu-west-1a | m1.medium | 1 | 3.75 | 0.087 /hr
EC2 |	Ofbiz2 | eu-west-1a | m1.medium | 1 | 3.75| 0.087 /hr
EC2 |	Ofbiz3 | eu-west-1a | c3.large | 2 | 3.75 | 0.105 /hr
Azure | Ofbiz1 | West Europe | Standard_D1 | 1 | 3.5 | 0.171 /hr
Azure | Ofbiz2 | West Europe | Standard_D1 | 1 | 3.5 | 0.171 /hr
Azure | Ofbiz3 | West Europe | Standard_D2 | 2 | 7 | 0.342 /hr

Policy No. | LB policy | Weights (EC2, Azure)
--- | --- | ---
1 | CPU | 1,1
2 | Memory | 1,1.3
3 | Cost | 1,6
4 | Consolidated (3*CPU+2*Mem+0.5*Cost)/5.5 | 1,1.5
5 | Favor EC2 | 10,1
6 | Favor Azure | 1,10


Function | Class I | Class II
--- | --- | ---
home | 1 | 1
login |	1 | 1
quick add | 1 | 3
cart add | 1 | 3
main | 1 | 3
checkout | 1 | 1
payment | 1 | 1
order history | 1 | 4
logout | 1 | 1


In order to perform the experiment, we employed the intra-cloud load balancer reasoner for local clouds. Therefore, we set this environment in order to demonstrate that even though there might be some optimal load balancing at the local levels in place, if we set unproportioned weights at the global level it leads to poor performance. Each experiment lasts for 60 minutes and the sampling interval is set to 60 seconds in which we monitor the application. For each experiment, we generated the load according to two different classes of users. The detailed composition of the sessions set in MDload is shown in the above table. The number of users is set to 60 and the think time between requests is set to 1 second. In overall, we conducted 4 different experiments, setup details can be found in the following table. 


Experiment | LB policy | User classes | Number of users	| Experiment period | Sampling interval
------- |------- |------- |------- | ---- | ----
1 | 6 | 2 | 60 | 60 min | 60 sec
2 | 5 | 2 | 60 | 60 min | 60 sec
3 | 4 | 2 | 60 | 60 min | 60 sec
4 | 1 | 2 | 60 | 60 min | 60 sec

## Results

In the 4 experiments, we looked at the application-level performance in terms of response time and throughput. In the first two experiments we set unproportioned weights, while in the last two ones are proportioned weights according to consolidated and CPU policy. The results are presented in the first figure  below (per minute average response time for each backend VM, the first three are EC2 VMs while the last three are Azure VMs in each experiment) and the second figure (request served per second) in terms of mean response time and throughput for each VM at the backend and also summarized by calculating the mean response time (rt) and throughput (th) as well as their respective confidence intervals (CI) for all VMs in the table below. In order to provide a clear recommendation, we also needed a metric to rank the policies for multi-cloud load-balancing. For this purpose, we used the ratio of mean response time to mean throughput. According to this metric, a lower value demonstrates a better policy as it shows a lower response time and a higher throughput as a result of that multi-cloud load balancing policy that is in place as the controlled variable in the experiments. 
From the bar chart in the first figure below we can see that the response time remains stable for each VMs in each cloud and roughly similar for each VM in both clouds for proportioned weights, while it shows there are a big variance for unproportioned weights between VMs in the two clouds and also between the VMs in the cloud that is under high load (e.g., in the first experiment Azure instances are under high load).
From the bar chart in the second figure below we can observe that there exists a noticeable variance between requests that has been served by the VMs in the both clouds and this shows an interesting observation. For example, in the first experiment in which the high load is on Azure instances, the mean throughput is very poor (i.e., around $9$ request/s), while the mean throughput for the second experiment is quite high. This shows that if the weights has been chosen in a unproportioned weights, even though the specification of VMs may be similar (as this is the case in our setting), the quality of services might be different in different clouds leading to either good or poor performance, while proportioned weights for global load balancer lead to a good performance as it is shown for experiments 3 and 4. 

![Mean response time](https://github.com/imperial-modaclouds/modaclouds-multi-cloud-lb-reasoner/blob/master/experiments/rt-4experiments.png)

![Mean throughput](https://github.com/imperial-modaclouds/modaclouds-multi-cloud-lb-reasoner/blob/master/experiments/th-4experiments.png)

Experiment | Mean response time (mrt) | Confidence interval for mrt | Mean throughput (mth) | Confidence interval for mth | mrt/mth
--- | --- | --- | ---- | ---- | ----
1 | 3.8868 | [-2.43,10.20] | 9.7577 | [-4.57,24.09] | 0.3983
2 | 1.7108 | [-0.30,3.72] | 17.4831 | [1.40,33.56] | 0.0978
3 | 0.3531 | [0.12,0.58] | 14.3971 | [-0.31,29.10] | 0.0245
4 | 0.2880 | [0.14,0.43] | 15.6201 | [4.09,26.93] | 0.0184


## Conclusions

Based on the summary of the results presented in Table \ref{tab:resultsummary}, the load balancing policy based on the number of CPU and consolidated weighting (i.e., policies 1 and 4) is recommended. The observation with multi-cloud load-balancing experimental study can be summarized as the following:

* _Flexible load balancing_. Multi-cloud local balancing enabled adaptive changes in the weights according to the heterogeneity of the resources in each cloud.
* _Reduce application downtime_. Multi-cloud load balancing improved the availability of cloud-based applications by automatically directing user access to a new location anytime there is a congestion in a cloud. MODAClouds multi-cloud load balancing facilitate this but simply changing the weights of the haproxy load balancing via the pyharapi APIs. 
* _Improved performance (average response-time, throughput)_. Multi-cloud load balancing made application more responsive and improved content delivery times by directing access to an application according to the weights that is calculated proportionally to the capacity available in each cloud for that particular application. We also observed good throughput for multi-cloud application when the weights has been set proportionally according to VM characteristics in each cloud. 