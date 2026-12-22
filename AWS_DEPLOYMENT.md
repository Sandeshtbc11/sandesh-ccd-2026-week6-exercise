# Week 6 AWS Elastic Beanstalk Deployment Evidence

Fill out every field below after deploying `ServiceCalc` to **AWS Elastic Beanstalk (.NET 8 on Amazon Linux 2023)** and terminating the environment.

- **Student Name:** Sandesh Basnet
- **Student ID:** 77576075
- **AWS Region:** ap-southeast-2
- **Elastic Beanstalk URL:** http://Ccd-week6-servicecalc-env.eba-ne3mvxmc.ap-southeast-2.elasticbeanstalk.com
- **WSDL Endpoint Tested:** http://Ccd-week6-servicecalc-env.eba-ne3mvxmc.ap-southeast-2.elasticbeanstalk.com/Service1.svc?wsdl
- **Cleanup Confirmed (EB Environment Terminated):** Yes. Elastic Beanstalk reported that `Ccd-week6-servicecalc-env` terminated successfully. I deleted the `ccd-week6-servicecalc` application and verified that it was gone from the Applications list in Sydney.

## Reflection & Observations
1. ASP.NET Core serves `wwwroot/default.html` at `/`. A health probe can check that URL for HTTP 200 without invoking a SOAP operation. The lab's single-instance preset has no load balancer, so I used the same endpoint for the local smoke test.
2. `ClientCalc` called the live AWS endpoint with 12 and 3: Add = 15, Subtract = 9, Multiply = 36, Divide = 4, Power = 1728, and SquareRoot(12) = 3.4641016151377544.
3. With .NET 8 and CoreWCF, I can host the SOAP service in ASP.NET Core, build and test it using the `dotnet` CLI, and publish it for Linux. The original WCF server in .NET Framework 4.8 runs on Windows and is commonly hosted in IIS or a Windows process.
4. I published `ServiceCalc` in Release mode and zipped the contents of the publish directory. I verified that `Procfile` and `ServiceCalc.dll` were at the ZIP root and that the ZIP contained `wwwroot/default.html`. The environment reached health Ok; the root page returned HTTP 200 and the WSDL was accessible.
5. Terminating the environment releases resources created for the lab, including the EC2 instance. Leaving it running can continue to consume lab credits and keeps the test endpoint reachable.
