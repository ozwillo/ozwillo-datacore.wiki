##JMeter

With [JMeter](https://jmeter.apache.org/) it is possible to load test the datacore by performing request against it. We can specify the number of user, number of iteration and time for a test.

[BlazeMeter](http://blazemeter.com/) proposes JMeter in the cloud.

##VMs

Initial KPI will be required (June).
We need to define a configuration for the beginning of tests, so that, we can improve it by adding more RAM, CPU, replica or shard.

#####Initial Configuration

#####Middle Configuration

#####End Test Configuration

##Defining Tests
According to Kirk Pepperdine in *[The Box](http://www.infoq.com/articles/the-box)*:
> The list of things we need to know in order to create a good simulation includes, the number of users, what they are doing, how often they are doing it, and when they are doing it. We also need to consider scenarios such as; beginning and end of shift activities, seasonal trends, special events, the ever present 2 am backup activity.