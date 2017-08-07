When you try to run Get Object with Range 

``GET /ObjectName HTTP/1.1``
``Host: BucketName.oss-cn-hangzhou.aliyuncs.com``
``Date: GMT Date``
``Authorization: SignatureValue``
``Range: bytes=ByteRange (Optional)``

"If the range requirement is not met, the system transfers the entire file and does not include Content-Range in the result."
See https://www.alibabacloud.com/help/doc-detail/31980.htm 

This oftenly causes the issue when you try to access data randomly from Maxcompute. So, the right guide is 

1. To investigate data file size by running getObjectMetadata first
2. Fetch data by running getObject with Range properly


