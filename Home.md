The CDS-on-FHIR project is the tooling and reference architecture project for the Clinical Quality Improvement Framework Implementation Guide (CQIF IG), a specification project of the Clinical Quality Framework S&I Framework Initiative: <http://cqframework.info>

#CQIF IG

The current version of the guide was balloted in September, and is available as part of the DSTU 2 QA Preview here:

<http://hl7.org/fhir/2015Sep/cqif/cqif.html>

The FHIR infrastructure group is currently in the process of separating IG publishing from the FHIR core publication process, as soon as that is complete, the development of CQIF will switch to using that new publication process, probably as part of the DSTU 2.1 timeframe.

#CQIF Tooling

As part of the development of the CQIF IG, we built tooling to support a simple FHIR server that implements the $guidance operation described in the IG. The tooling is a derivative of Furore's Spark server, and is available here (note the dstu2 branch):

<https://github.com/cqframework/cds-on-fhir/tree/dstu2>

The dstu2 branch is an update to the CQF tooling to support the DSTU2 FHIR release. As part of that, we also had to update the Spark server to DSTU2. As time allows, we will update this tooling to use the Spark Server nuget packages when they become available for DSTU2.

To make things easy, we set up the server so that it just reflects based on the name of the Parameters in the body of the request. So if you post a Parameters with an id of 'cms-price-check-request', you'll get the Parameters with id 'cms-price-check-response' back. And to make that possible to configure without touching the server itself, we exposed Parameters as a resource.

So, for example, this request will retrieve the Parameters resource that is the body of the request for the cms-price-check example:

    [base-url]/Parameters/cms-price-check-request-example

And this will retrieve the Parameters resource that you’ll get back when posting using that example:

    [base-url]/Parameters/cms-price-check-response-example

So, to execute a $guidance operation, use a REST client (such as Postman) to issue a Post with the appropriate Parameters resource as the body of the request:

    [POST]
    [base-url]/$guidance

And you should get the appropriate response reflected back. If you want to create your own examples, just POST the appropriate request/response resources with the right IDs to the server and then you can call your own examples.

