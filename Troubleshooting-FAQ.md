* **Problem** : what requests to send to Datacore ?
   * => see playground Swagger at https://data.ozwillo-preprod.eu
* **Problem** : when calling Datacore, it answers an error : "Could not extract response: no suitable HttpMessageConverter found for response type [class org.oasis_eu.spring.datacore.model.DCResource] and content type [text/html;charset=iso-8859-1]"
   * => Response should rather be of JSON content type, by setting HTTP Accept header to application/json (otherwise it could be JSON-LD, RDF etc.)
