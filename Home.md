#An experimental study with the MODAClouds multi-cloud load balancing
In the following subsections, we report the results of an experimental study that we conducted in order to highlight the necessity of the MODAClouds multi-cloud load balancing reasoner in conjunction with the intra-cloud load balancing reasoner. We also provide recommendations on the best policies to use for multi-cloud load balancing. Note that more details about the results and the configuration files that we used for deploying the multi-cloud application can be found in the Git repository.
##Experiment setup
The main objective of this experiment was to demonstrate that a self-adaptive global routing mechanism is needed for multi-cloud application deployment. Therefore, we designed 4 experiments (see Table \ref{tab:setup}) with both proportional weights (policies 1, 4) and unproportioned weights (policies 5, 6). The proportional weights show recommended weights according to CPU, memory and costs, while unproportioned ones demonstrate arbitrary weights markedly shifted toward either cloud. 

In order to perform the experiment, we employed the intra-cloud load balancer reasoner for local clouds (cf. Figure \ref{fig:mclb}). Therefore, we set this environment in order to demonstrate that even though there might be some optimal load balancing at the local levels in place, if we set unproportioned weights at the global level it leads to poor performance. Each experiment lasts for 60 minutes and the sampling interval is set to 60 seconds in which we monitor the application. For each experiment, we generated the load according to two different classes of users. The detailed composition of the sessions set in MDload is shown in Table \ref{tab:userclass}. The number of users is set to 60 and the think time between requests is set to 1 second. In overall, we conducted 4 different experiments, setup details can be found in Table \ref{tab:setup}. 

Experiment | LB policy | User classes | Number of users	| Experiment period | Sampling interval
------- |------- |------- |------- | ---- | ----
1 | 6 | 2 | 60 | 60 min | 60 sec
2 | 5 | 2 | 60 | 60 min | 60 sec
3 | 4 | 2 | 60 | 60 min | 60 sec
4 | 1 | 2 | 60 | 60 min | 60 sec


First Header | Second Header
------------ | -------------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column