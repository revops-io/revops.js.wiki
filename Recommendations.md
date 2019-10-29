## Best way to authorize your app
We recommend that you implement the getToken() method for authorization since it is required when making certain requests. It is also managed by the revops.js component, which helps tap into new features without having to change your current auth workflow. 

## Production-ready auth server
The example in, [Building an Auth Server](https://github.com/revops-io/revops.js/wiki/Build-a-Secure-Auth-Token-Server) get the job done but you may want to consider some additional features, including logs and additional security measures.