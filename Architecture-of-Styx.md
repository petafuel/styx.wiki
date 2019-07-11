The Styx XS2A client is divided into several modules as shown below.

These modules are:

- The API, which is the main module of Styx and includes the different service interfaces as AIS, PIS or PIIS.
- PIS, AIS and PIIS engines, as mentioned above. They directly interface to the different API services of the ASPSP.
- The Consent Manager which handles the diffrent authentication options and maintains its own token database.
- A Consent Frontend in case you perform an embedded SCA. This frontned uses the same REST calls as the client would when communicating with the Consent Manager.
- Not shown here is an external ASPSP database that contains information about the ASPSP's XS2A interfaces.

[[https://github.com/petafuel/styx/wiki/images/styx-components.png|alt="Styx components"]]

## Using Styx

Below you can find an exemplary sequence of how Styx is used. Styx is running server-based in this example. A client (e.g. browser or app) connects to the Styx Consent Manager to aqquire a consent. After the consent is given the Styx AIS client (called via Styx API) is used to access the XS2A API of the bank and to request the account transactions.

[[https://github.com/petafuel/styx/wiki/images/styx-interaction-overview.png|alt="Styx interaction overview"]]
