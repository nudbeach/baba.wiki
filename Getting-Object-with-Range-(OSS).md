When you try to run Get Object with range 

"If the range requirement is not met, the system transfers the entire file and does not include Content-Range in the result."

See https://www.alibabacloud.com/help/doc-detail/31980.htm 

This oftenly causes the issue when you try to access data randomly from Maxcompute. So, the right guide is 

1. To investigate data file size by running getObjectMetadata first
2. Fetch data by running getObject with Range properly

Or 

1. Try to fetch data by running getObject with Range
2. Check if content length is right as expected or Content-Range is not null. It returns nothing on Content-Range for the wrong range requests. Which's null on your code


