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
Permissions, authentication, role based security, and creating a Harvest user are covered [here](https://github.com/NetApp/harvest/tree/87012997ce1a69cd8a6ef57ebb8abcfb77eeb61a/cmd/collectors/zapiperf#authentication).

## Capacity Metrics
### Question
### Answer
