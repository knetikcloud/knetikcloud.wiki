## Postman for Development
We strongly recommend using [Postman](https://www.getpostman.com/) to test your REST calls directly. Postman allows for a direct import of Swagger JSON specifications and will create all the collections on your behalf, ready to use. You can get sample data from Swagger UI to copy/paste in the body of the Postman request.

## SDKs
KnetikCloud provides [a number of REST wrappers](https://github.com/knetikcloud) to use with your favorite language and library. The SDKs conveniently provide all the request and response objects (resources) used by the various endpoints.

If you are using maven for a Java or Android project, you can add our repository and include the appropriate sdk as a dependancy. Add the following to your pom:

```xml
<dependencies>
  <dependency>
    <groupId>com.knetikcloud</groupId>
    <artifactId>knetikcloud-java-client</artifactId>
    <version>3.0.8</version>
  </dependency>
</dependencies>
	
<repositories>
  <repository>
    <id>repo.swagger.knetik.com</id>
    <url>http://repo.swagger.knetik.com.s3-website-us-east-1.amazonaws.com/release</url>
  </repository>
</repositories>
```

You can also generate your own SDKs and customize them by using the [Swagger JSON specification document](https://sandbox.knetikcloud.com/swagger-doc) and the [Swagger CodeGen](https://github.com/swagger-api/swagger-codegen) project.

You can troubleshoot API calls and results by consulting our [error code page](https://sandbox.knetikcloud.com/errors.html).

## Further Learning

If you're following this guide as a new user and want to go through it step-by-step, head over to the [Authentication](https://github.com/knetikcloud/knetikcloud/wiki/Authentication) page for a walkthrough of different authentication methods.