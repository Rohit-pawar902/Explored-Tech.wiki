**Kafka (Stream-Based-Async-Queue)**

* Its an stream based structure.

* It consists of Topic and partitions ,Topic a perticular task and partitions decide how many consumer can concurrently execute/process same topic/task  no-of-partition = no of concurrent user of same type(Homogeneous).

* Kafka supports Hetrogenous types of Consumers 

* Tasks in Kafka-stream has some predefined life-time.

* Consumers consumes tasks in iterative approach in Kafka-stream ,benifit is that we have multiple type of consumer and on same data-task might we need to apply analytics + process&store.

 