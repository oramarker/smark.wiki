# Smark Architecture
Here is smark builder and application architecture diagram:
![smarkArchitecture](https://github.com/oramarker/smark/blob/master/doc/images/smark_architecture.png)


## Smark Application
A smark application consists of tasks,each task is responsible for either data loading , transforming or persistence. All task configurations are defined in a application XML, the XML is generated from smark builder application, Smark application builder also generates a corresponding task class which allows developers to customize or override the default task behavours.

When smark application starts to run, it loads the XML in and gets a list of task specifications and creates a list of tasks, task executor is responsible to execute the task, developer could provide customized task executor based on business needs, a default task executor is provided to execute tasks with the defined order.

Currently the following task is supported in the smark builder GUI, which the configuration could be specified in GUI interface directly.

1. Loading CSV
2. Load from JDBC
3. SQL transformation;
4. Save to CSV;
5. Save to JDBC;
6. Universal Code Task;

For not supported tasks, developer should be able to create an universal code task and add the customized code directly.

