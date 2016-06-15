Welcome to the corgilaunch wiki!
# Hubot with Slack Accessing Images on AWS S3 Bucket # 

## The Issue & The Errors ## 
So if anyone is using **hubot** with a **slack adapter** and hosting **images** on **S3** and is getting error messages like the following when accessing the images on your slack channel:
<Error>
<Code>AccessDenied</Code>
<Message>Access Denied</Message>
<RequestId>some random alphanumeric code</RequestId>
<HostId>
...long ridiculous probably 128-bit encrypted host file info...
</HostId>
</Error>

## S3 Bucket with Images ##  
Below is the fix that allowed our images to FINALLY be accessible:
1. START WITH AN EMPTY BUCKET!
2. Click on the Permissions down arrow.
3. Click on Add Bucket Policy.
4. Click on Policy Generator.
5. The Bucket Policy looks like this and it is CRITICAL that the Actions are ListBucket AND GetObject.  You will need to tweak the policy once created to look like what is listed below.  It is also critical that the Resources are the bucket contents and the bucket itself:
      {
	"Version": "2012-10-17",
	"Id": "Policy1465998820404",
	"Statement": [
		{
			"Sid": "Stmt1465998815859",
			"Effect": "Allow",
			"Principal": "*",
			"Action": [
				"s3:ListBucket",
				"s3:GetObject"
			],
			"Resource": [
				"arn:aws:s3:::<your-bucket-name>/*",
				"arn:aws:s3:::<your-bucket-name>"
			]
		}
	]
}

6. Go into the bucket and click on the blue Upload button. 
7. Add the files and click START UPLOAD.
8. Once uploaded, click on the Permissions down arrow.
9. Grantee = Everyone and checkmark Open/Download.
10. Kill the hubot process
11. Launch the hubot in background mode:
      HUBOT_SLACK_TOKEN=<token info> ./bin/hubot --adapter slack > output.log 2>&1 & 