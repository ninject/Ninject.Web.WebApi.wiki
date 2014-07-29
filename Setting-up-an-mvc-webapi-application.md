This extension is based on Ninject.Web.Common. The documentation of this package contains three chapters about how to setup a web application. Please choose the appropriate link for your project type:
* [Setting up an IIS hosted web application](https://github.com/ninject/Ninject.Web.Common/wiki/Setting-up-an-IIS-hosted-web-application) 
<br>If you are using Nuget install **Ninject.Web.WebApi.WebHost** instead of the package mentioned in that documentation.
* [Setting up a self hosted web application](https://github.com/ninject/Ninject.Web.Common/wiki/Setting-up-a-self-hosted-web-application)
<br>If you are using Nuget install **Ninject.Web.WebApi.SelfHost** instead of the package mentioned in that documentation.
* [Setting up a OWIN hosted WebApi application ](https://github.com/ninject/Ninject.Web.Common/wiki/Setting-up-a-OWIN-WebApi-application)

## Selfhosting Configuration
To configure the NinjectSelfHostBootstrapper for WebApi self hosting you have to initialize it with a [HttpSelfHostConfiguration](http://msdn.microsoft.com/en-us/library/system.web.http.selfhost.httpselfhostconfiguration%28v=vs.108%29.aspx) which is configured for your needs.