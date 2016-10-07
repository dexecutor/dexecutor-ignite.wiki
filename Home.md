To distribute the execution of tasks using Apache Ignite, you have to use `IgniteExecutionEngine`, and follow this steps : 

### Step 1: Add dexecutor-ignite dependency

```xml
    <dependency>
     <groupId>com.github.dexecutor</groupId>
     <artifactId>dexecutor-ignite</artifactId>
     <version>LATEST_RELEASE</version>
   </dependency>
```

### Step 2 : Start Ignite

```java
   IgniteConfiguration cfg = new IgniteConfiguration();
   cfg.setGridName(nodeName);

   Ignite ignite = Ignition.start(cfg); 
``` 
### Step 3 : Create Dexecutor using Ignite

```java

DefaultDependentTasksExecutor<Integer, Integer> dexecutor = newTaskExecutor(ignite.compute());

private DefaultDependentTasksExecutor<Integer, Integer> newTaskExecutor(final IgniteCompute igniteCompute) {
		DependentTasksExecutorConfig<Integer, Integer> config = new DependentTasksExecutorConfig<Integer, Integer>(
				new IgniteExecutionEngine<Integer, Integer>(igniteCompute), new SleepyTaskProvider());
		return new DefaultDependentTasksExecutor<Integer, Integer>(config);
	}
``` 
### Step 4: Execution
![](https://s6.postimg.org/4hq57mbrl/dexecutor_ignite_execution.png)

Refer [this example](https://github.com/dexecutor/dexecutor-ignite/blob/master/src/test/java/com/github/dexecutor/ignite/Node.java) for more detail.