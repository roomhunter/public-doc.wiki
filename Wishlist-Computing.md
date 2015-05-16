# Architecture Design 架构设计
![Brother Yao's Strategy](arch-rh.png)

##Direction 方向

We could use [ActiveMQ](http://activemq.apache.org/) as our message queue(MQ) component. And use [STOMP](https://www.npmjs.com/package/stomp-client) protocol communicate between node.js and MQ. Computing component is planned to write in Scala instead of Java. 

This is a good reference for MQ: 

http://java.dzone.com/articles/exploring-message-brokers

我们需要一个消息组件能传递消息,并且能让不同的组件订阅不同的主题. 所以我觉得ActiveMQ是比较好的选择, 既有MQ的功能, 又有一点Kafka的特点. 如果以后我们后端组件增多之后, ActiveMQ 可以帮助在各组件之间传递消息.

(updates 2015-03-16 00:49)

* 目前计划用scala来写计算单元, 考虑到scala并发能力强,可移植性强.

* Nodejs 和 ActiveMQ 间的传输协议有几种选择: mqtt vs stomp, 欢迎讨论.

* scala 和 ActiveMQ 间可以继续用JMS. 

感谢 Jintian 的建议. 欢迎继续讨论.
 
Contact:

Siyao Li

sl3766@columbia.edu

### 讨论

问题1: stomp协议对于可计算的消息来说是不是太重了？如果是一些文本碎片，stomp协议确实是很好的。但是对于可计算组件而言是不是用别的协议比较好？

问题2: java下并发太多会不会使得垃圾回收的任务过重？用erlang或者go是不是更好一些？

by Gao Jintian

contact me in wechat
