Links:
* [Lambda](https://aws.amazon.com/lambda/)
    * [Lambda Docs](http://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
    * [Lambda Python](http://docs.aws.amazon.com/lambda/latest/dg/python-programming-model.html)
    * [Deployment Package S3 Examples](http://docs.aws.amazon.com/lambda/latest/dg/with-s3-example-deployment-pkg.html#with-s3-example-deployment-pkg-python)
* [S3]()
* [Boto3 (python)](https://boto3.readthedocs.io/en/latest/)
* [Spot Instances](https://aws.amazon.com/ec2/spot/)


EC2
* amazon appears to have standardized it's compute power with ECU measurements on their tiers. If it's accurate is another story.

Instance Types and Prices
* C5 compute optimized - Intel xeon 3.0 with advanced vector extension 512 avx-512
* M5 regular non throttled - 2.5 xeon - tiers are pretty close in terms of compute. high tier has alittle less total compute per dollar, but less overhead so might be alright. have to do some benchmarks down the road
    * 2x large - 8vcpu, 32gb ram - $.4/hr
    * 24x large - 96 vcpu, 384 gb ram - $4.6/hr
* 