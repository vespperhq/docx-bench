# Working extract — OGC Web Processing Service 2.0.2

Fact extract for the Harborline note. It is not the client paper. Narrative below is compressed from the published standard. Short status lines and exception codes are the operative tokens. Illustrative URLs in the standard use the placeholder host `hostname:port`. That host is not King-Walker's endpoint.

## Document identity

- Title: OGC WPS 2.0.2 Interface Standard: Corrigendum 2
- Category: OGC Implementation Standard
- Specification revision: 2.0.2
- Internal reference number: 14-065r2
- External identifier: http://www.opengis.net/def/IS/wps/2.0.2
- Normative document URL: http://docs.opengeospatial.org/is/14-065/14-065.html
- Submission date: 2014-11-25
- Approval date: 2017-11-16
- Publication date: 2018-02-16
- Editor: Matthias Mueller. Co-editor: Benjamin Pross.

A running header cached in one rendering of the source file reads "OGC 14-065r1". That header is not the internal reference number. The document-control block uses 14-065r2. Cite 14-065r2.

Two different "2.0.0" strings appear. Do not collapse either of them into revision 2.0.2.

1. On RequestBaseType, the service operation parameter `version` is a character string fixed to `2.0.0`. GetCapabilities, DescribeProcess, Execute, GetStatus, and GetResult carry it. It is not the specification revision.
2. The XML schema package delivered with the standard is at http://schemas.opengis.net/wps/2.0.0/ . Do not rewrite that location as 2.0.2.

KVP examples in the standard look like `http://hostname:port/path?service=WPS&version=2.0.0&request=DescribeProcess&identifier=buffer,viewshed`. The host is an example. The `version` query value in those examples is 2.0.0, which matches the request parameter, not revision 2.0.2. A minimal GetCapabilities example is `service=WPS&request=GetCapabilities` on that same placeholder host.

## What a WPS is

A WPS is a web service that executes computing processes and returns metadata describing their purpose and functionality. Processes typically combine raster, vector, and/or coverage data with a defined algorithm and produce new raster, vector, and/or coverage information. Unless the standard says otherwise, "process" means any algorithm, calculation, or model that generates new data or transforms input data into output data.

The standard is organized as a core conceptual model, a process model for description and discovery, a basic data model that allows standard or non-standard formats, a service model and encoding aligned with earlier OGC baseline standards, and a Dismiss extension so a client can end its interest in an asynchronous job.

Synchronous execution is for work that finishes quickly. The client holds the connection until the result returns. Asynchronous execution is for work that may take a long time: the server accepts the request, creates a job, and returns status information immediately. GetStatus and GetResult belong to asynchronous execution. A server that offers only synchronous execution may omit them.

The verb for a requirement in this standard is "shall", not "must".

Conformance is checked against Annex A of the standard, under the OGC Compliance Testing Policies and Procedures. An internal test log is not, by itself, an OGC compliance certificate.

## Conformance classes

| URI | Description | Annex clause |
|---|---|---|
| http://www.opengis.net/spec/WPS/2.0/conf/service/profile/basic-wps | Basic WPS service profile | A.1 |
| http://www.opengis.net/spec/WPS/2.0/conf/service/synchronous-wps | Synchronous WPS | A.2 |
| http://www.opengis.net/spec/WPS/2.0/conf/service/asynchronous-wps | Asynchronous WPS | A.3 |
| http://www.opengis.net/spec/WPS/2.0/conf/process-model-encoding | WPS process model encoding | A.4 |
| http://www.opengis.net/spec/WPS/2.0/conf/service/dismiss-extension | Dismiss extension | A.6 |

There is no conformance class labeled A.5 in this table. Do not invent one.

Basic WPS is an aggregate profile: the WPS service model, the binding extensions, and the native process model. Synchronous WPS and asynchronous WPS are separate classes. A server can implement one execution mode without the other. The Dismiss extension is its own class. It is not implied by asynchronous execution, and it is not a job-status token.

## Normative references named by the standard

Dated references do not pick up later amendments. Undated references mean the edition current when the WPS standard is read, but the WPS standard itself names these:

- OGC 06-121r9, OGC Web Service Common Specification, version 2.0
- OGC 08-131r3, The Specification Model — A Standard for Modular Specifications
- IETF RFC 4646, language tags
- IETF RFC 3986, URI generic syntax
- ISO 8601:2004, representation of dates and times
- XML Schema Part 2: Datatypes, Second Edition, W3C Recommendation 28 October 2004

## Job control and transmission

Each process offering states the job-control options it allows.

| Option | Meaning |
|---|---|
| sync-execute | The offering can or shall be executed synchronously. |
| async-execute | The offering can or shall be executed asynchronously. |

Transmission options:

| Option | Meaning |
|---|---|
| value | The data are delivered by value, inline in the message. |
| reference | The data are delivered by reference. |

`processVersion` on an offering is informative only. An Execute request does not negotiate it. It is the release version of that process, not the WPS specification revision.

An offering also carries `outputTransmission` (by value, by reference, or both). Mixed patterns are allowed: one input by value, another by reference. The standard does not assume the receiver can sniff the format. The encoding attributes are mimetype, encoding, and schema. On the encoding-attribute structure, mimetype is mandatory; encoding and schema are conditional when the item supports more than one and the data are not in the default.

Encoding tokens called out for these payloads: `raw` for plain binary, `base64` for base64-encoded data, and a character-set identifier such as `UTF-8` for text or CSV.

Literal data, when a process input is literal rather than complex or a bounding box, use these type URIs:

| Data type | URI |
|---|---|
| String | http://www.w3.org/2001/XMLSchema#string |
| Integer | http://www.w3.org/2001/XMLSchema#integer |
| Decimal | http://www.w3.org/2001/XMLSchema#decimal |
| Boolean | http://www.w3.org/2001/XMLSchema#boolean |
| Double | http://www.w3.org/2001/XMLSchema#double |
| Float | http://www.w3.org/2001/XMLSchema#float |

## Execute response by mode

The execution mode on a request may be sync, async, or auto.

| Requested response form | sync | async | auto |
|---|---|---|---|
| raw | Raw data | StatusInfo document | The server chooses raw data or a StatusInfo document. The client tells which by inspecting the response type. |
| document | Response document | StatusInfo document | The server chooses a response document or a StatusInfo document. |
| omitted | Response document (default) | StatusInfo document | The server chooses a response document or a StatusInfo document. |

HTTP/GET with keyword-value pairs is defined only for GetCapabilities, DescribeProcess, GetStatus, and GetResult, and only when the resulting URL stays reasonably short. It is not defined for Execute. A KVP response is still the XML document defined for the HTTP/POST + XML binding.

## Operations

- GetCapabilities — the server's capabilities and the processes offered.
- DescribeProcess — detailed metadata for selected processes, including supported data formats. The standard's example uses `identifier=ALL` when the client wants every offering.
- Execute — run one process, given its identifier, the inputs, and the desired output formats.
- GetStatus — status of one processing job. Conditional. Used with asynchronous execution.
- GetResult — results of one processing job. Conditional. Used with asynchronous execution.
- Dismiss — an extension, not a core operation and not a member of the basic status set. The client tells the server it is no longer interested in the results. The server may free associated resources and forget the JobID. A job that is still running may be cancelled. For a job that has already finished, stored status and results may be deleted without further notice, even before the expiration time in the last status report.

A normal client sequence is GetCapabilities, then DescribeProcess, then Execute. GetStatus and GetResult follow only when the job is asynchronous. DescribeProcess uses the exception `NoSuchProcess` when an identifier matches no offered process. That exception is HTTP 400.

## Basic status set

These four tokens are the basic status set. An extension of the standard may define further states. Harborline has not implemented such an extension. Extra log tokens are nonconformant. They are not synonyms.

| Status | Definition | When it is defined |
|---|---|---|
| Succeeded | The job has finished with no errors. | Synchronous or asynchronous execution |
| Failed | The job has finished with errors. | Synchronous or asynchronous execution |
| Accepted | The job is queued for execution. | Asynchronous execution only |
| Running | The job is running. | Asynchronous execution only |

Dismiss, Dismissed, Complete, Completed, Cancelled, and Success are not tokens in this set. Do not map them onto Succeeded or Failed.

## StatusInfo

The StatusInfo document identifies a job and reports its status.

- JobID — mandatory. Unambiguous inside one WPS instance. A UUID or a monotonic identifier such as a unique timestamp is suitable. If privacy of the job matters, the JobID should not be guessable.
- Status — mandatory. A basic status token, unless a real extension defines another state.
- ExpirationDate — optional. ISO-8601 UTC as `YYYY-MM-DDTHH:MM:SS.SSSZ`, with a T separator and a Z suffix. After this instant the server need not keep the job or its results. A client that receives an expiry has to retrieve outputs before the server drops the job.
- EstimatedCompletion — optional. Same date-time form.
- NextPoll — optional. Same date-time form. A client that receives a poll time has to respect it rather than hammer the server.
- PercentCompleted — optional integer from 0 through 100 inclusive.

The same date-time form is used on the Result document when an expiration is included there.

## Execute exceptions and HTTP status

Locator and exception-text details are omitted here. The code and the HTTP status are the part a log review has to get right. Where the standard says to omit the locator, a populated locator in a live fault is still that same code; it does not create a new code.

| exceptionCode | HTTP status | Compressed meaning |
|---|---|---|
| NoSuchProcess | 400 | An identifier matches no process this server offers. |
| NoSuchMode | 400 | The process does not permit the requested execution mode. |
| NoSuchInput | 400 | An input identifier matches no input of this process. |
| NoSuchOutput | 400 | An output identifier matches no output of this process. |
| DataNotAccessible | 400 | A referenced input data set could not be reached. |
| SizeExceeded | 400 | An input was too large for this process. |
| TooManyInputs | 400 | Too many input items were specified. |
| TooManyOutputs | 400 | Too many output items were specified. Used with raw data, where the request must name only one output. |
| ServerBusy | 503 | The server cannot accept and queue the request now. Locator is omitted. |
| StorageNotSupported | 400 | An output was requested by reference, but this server does not offer storage. Locator is omitted. |
| NoSuchFormat | 400 | A requested input or output format is not one defined for that item. |
| WrongInputData | 400 | The service retrieved the data but could not read it. |
| InternalServerError | 500 | The cause is unknown or is not one of the codes above. Exception text is omitted. |

HTTP 400 is Bad Request. HTTP 503 is Service Unavailable. HTTP 500 is Internal Server Error. A log that records NoSuchProcess as 404, or ServerBusy as 500, disagrees with this table.

## Data by value and by reference

By value, the payload is embedded in the Data element, interpreted with the mimetype, encoding, and schema when those are present, otherwise with the relevant defaults. By reference, `href` is an HTTP URI for the remote resource. If a request-body element is present, the client or server uses HTTP/POST to retrieve it; if no request body is present, HTTP/GET is the retrieval. When a request-body structure is used, exactly one of Body or BodyReference is included, not both and not neither.

Security and user authentication may sit in front of the service if they do not change the meaning of the job-control operations. The standard neither specifies nor forbids them.

This extract stops at the service model, the status and exception tokens needed to read an operations log, and the Dismiss extension. It does not reproduce requirement-class prose, UML figures, or the abstract test scripts.
