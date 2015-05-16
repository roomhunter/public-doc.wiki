# Message Queue Declaration

Address: 121.40.156.23, the port number depends on the protocol of your choice.

Very-Fancy-Monitor: http://121.40.156.23:8161/hawtio/  (userid, password: admin, admin)

Log 在 root@121.40.156.23:/tmp/log/

| Topic | Type | Format |Description |
|:---------:|:----:|:----:|:----:|
|  MATCH   | text  | [[Link|https://github.com/roomhunter/docs/wiki/MQ-messages-declaration#topic-match]] |this topic is used for matching roommates |
| RECOMMEND | text | [[Link|https://github.com/roomhunter/docs/wiki/MQ-messages-declaration#topic-recommend]]|this topic is used for recommending apartments|

##TOPIC: MATCH
<pre><code>
{
"id": "unique id", 
"userId": "xxxx", 
"self":{"clean":"1", "smoke":"0", ... }, 
"target":{"clean":"1", "smoke":"0", ... }
"timestamp": "201405112303"
}
</code></pre>

| Key | Value | Required|
|:---:|:-----:|:-------:|
|id|some unique identity id for this request for tracking purpose| false|
|userid|the id of the user requesting for roommates|true|
|self|a json object that contains the habit of the requesting user|true|
|target|a json object that contains the preference of the requesting user|true|
|timestamp|a timestamp for sync purpose (the format is TDB) | false|

##TOPIC: RECOMMEND
<pre><code>
id
</code></pre>
只需要往message queue里面输入纯文本, 即用户id即可.
