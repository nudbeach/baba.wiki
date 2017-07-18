Because there's limitation when I tried to distribute queues and topics across different regions, I tried to config the CDN to work with queues and topics for better connectivity in terms of performance, connection reliability but it doesn't work properly. ServiceException occurs with "MessageNotExist" err code.

`[Error Code]:MessageNotExist, [Message]:Message not exist., [RequestId]: 596DA8957EE6D8DB6B5D3F2C`
	`at com.aliyun.mns.common.http.ExceptionResultParser.parse(ExceptionResultParser.java:42)`
	`at com.aliyun.mns.common.http.ExceptionResultParser.parse(ExceptionResultParser.java:12)`
	`at com.aliyun.mns.common.http.HttpCallback.handleResult(HttpCallback.java:144)`
	`at com.aliyun.mns.common.http.HttpCallback.buildResponseMessage(HttpCallback.java:117)`
	`at com.aliyun.mns.common.http.HttpCallback.completed(HttpCallback.java:77)`
	`at com.aliyun.mns.common.http.HttpCallback.completed(HttpCallback.java:22)`
	`at org.apache.http.concurrent.BasicFuture.completed(BasicFuture.java:119)`
	`at org.apache.http.impl.nio.client.DefaultClientExchangeHandlerImpl.responseCompleted(DefaultClientExchangeHandlerImpl.java:177)`
	`at org.apache.http.nio.protocol.HttpAsyncRequestExecutor.processResponse(HttpAsyncRequestExecutor.java:412)`
	`at org.apache.http.nio.protocol.HttpAsyncRequestExecutor.inputReady(HttpAsyncRequestExecutor.java:305)`
	`at org.apache.http.impl.nio.DefaultNHttpClientConnection.consumeInput(DefaultNHttpClientConnection.java:267)`
	`at org.apache.http.impl.nio.client.InternalIODispatch.onInputReady(InternalIODispatch.java:81)`
	`at org.apache.http.impl.nio.client.InternalIODispatch.onInputReady(InternalIODispatch.java:39)`
	`at org.apache.http.impl.nio.reactor.AbstractIODispatch.inputReady(AbstractIODispatch.java:116)`
	`at org.apache.http.impl.nio.reactor.BaseIOReactor.readable(BaseIOReactor.java:164)`
	`at org.apache.http.impl.nio.reactor.AbstractIOReactor.processEvent(AbstractIOReactor.java:339)`
	`at org.apache.http.impl.nio.reactor.AbstractIOReactor.processEvents(AbstractIOReactor.java:317)`
	`at org.apache.http.impl.nio.reactor.AbstractIOReactor.execute(AbstractIOReactor.java:278)`
	`at org.apache.http.impl.nio.reactor.BaseIOReactor.execute(BaseIOReactor.java:106)`
	`at org.apache.http.impl.nio.reactor.AbstractMultiworkerIOReactor$Worker.run(AbstractMultiworkerIOReactor.java:590)`

in the code, deleteMessage() is the direct reason of the exception listed above

`queue.deleteMessage(msg.getReceiptHandle())`

And this can be done by setting the endpoint with CDN domain when you're trying to initiate an CloudAccount like below

`CloudAccount account = new CloudAccount(keyId, keySecret, endpoint, conf);`
`MNSClient client = account.getMNSClient();`

Which means with CDN config,
* Sending message over CDN works
* Popping a message from queue works
* Deleting a message that safely processed doesn't work

So, the right guide is to 
* For the clients as publishers/providers, it's ok
* For the clients as subscribers/consumers, it's not ok

But if you're server fetches the messages from the queues and topics that sent from the clients out side of Aliyun such as mobile devices, on-prem data centers, CDN perfectly matches with your intention

