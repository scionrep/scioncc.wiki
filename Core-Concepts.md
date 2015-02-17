== Capability Container

A capability container is an application server that hosts service and other processes. The container provides an inversion of control (IoC) callback model for service code, provides secure communications and authorization.
The container provides basic capabilities, such as access to the resource registry (see below), the directory, the events subsystem, data steaming and others. It also provides a directory backed configuration system and centralized logging.

SciON process business logic is written in Python 2.7 with gevent concurrency.

== Resources

Resources are typed data objects with an identity and associated data attributes. Resources represent real-world assets (equipment, devices), data and platform entities (users, organizations). The Resource Registry is the basic capability and service that provides resource management and query.

The type definition of a resource object is specified in a YAML interface language. Resource types can extend more basic resource types in order to provide some form of object polymorphy, e.g. common attributes about a set of related resource types are shared and can be augmented for special types.

Resources have a visibility (i.e. which users can see which resources), lifecycle state (i.e. is the resource in draft, ready or production state) and authorization (i.e. which users can read and modify the resource).
Associations are relationships between 2 resources with a defined predicate, e.g. User "has a" Device, or Device "is of type" DeviceModel. Associations belong to neither of the source and target resources and can be defined independently. Associations follow a defined schema and can be queried very flexibly similar to a graph database or an ontology/RDF store.

== Services

Services present scalable functionality accessible via secure network endpoints. Each service has a defined interface and provides a number of service operations with defined input arguments and outputs. The underlying messaging system provides for reliable, scalable, secure service execution and delivery of service responses. Service interfaces are defined in a YAML interface language.
Service worker processes, hosted by capability containers, consume service requests from a shared service queue, thereby enabling transparent scalability to demand as needed. New service workers can be provisioned as demand rises and can be recycled as demand shrinks or containers need to be taken offline.
The service gateway is a SciON capability that provides a HTTP/REST to messaging interface to services. It makes backend services accessible to the public Internet (e.g. browser Ajax calls) and provides actor authentication, boundary protection and a first level of authorization.
Messaging

SciON processes communicate via asynchronous messaging, provided via an AMQP broker. All messages have defined headers and content schemas, such that they can be inspected for authenticity and validated against the schema. The actions conveyed in messages (e.g. a service invocation) are subject to policy, auditing and real-time analysis.

Messages are of type service request/response, event message, and data stream message.
Organization Model

Organizations are groups of member users providing access to resources shared within the organization. Users can be member of multiple organizations and resources can be shared in multiple organizations. Organizations provide roles (some basic roles and additional roles) that determine the authorization level of member users. Users acquire a role within an organization. Resource visibility and access is scoped to user membership in organizations.

Organizations also maintain a list of commitments that users have towards individual resources, e.g. the permission to control a specific resource. Organization moderators can grant these commitments on behalf of the organization.

== Persistence

SciON persists resource information in its PostgreSQL database, using a flexible generic schema. The PostGIS extension provides an efficient way of managing geospatial information and perform geospatial queries against resources.

Structured data and content blobs, referenced from resource metadata, can be maintained in PostgreSQL, a third party blob store (e.g. Amazon S3), a key-value store (e.g. Cassandra) or as files in a shared virtual file system (e.g. HDF files)