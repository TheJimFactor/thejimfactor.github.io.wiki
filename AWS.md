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
* C5 compute optimized - Intel xeon 3.0 with advanced vector extension 512 avx-512 - cheaper than m5 as it has less ram, same compute, doesn't go up as high in vcpu count
    * 2x large 8vcpu, 16gb ram - $0.34/hr
    * 18x large 72vcpu, 144gb ram - $3.06/hr
* M5 regular non throttled - 2.5 xeon - tiers are pretty close in terms of compute. high tier has alittle less total compute per dollar, but less overhead so might be alright. have to do some benchmarks down the road
    * 2x large - 8vcpu, 32gb ram - $.4/hr
    * 24x large - 96 vcpu, 384 gb ram - $4.6/hr
* x1E - memory optimized - probably not useful in most cases, but recommended for databases if you setup your own?

Cluster
* you can launch instances into groups that have low latency high throughput, not needed for blender cloud render, but for other applications maybe