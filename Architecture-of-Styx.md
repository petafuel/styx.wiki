The Styx XS2A client is divided into several modules as shown below.

These modules are:

- The API, which is the main module of Styx and includes the different service interfaces as AIS, PIS or PIIS.
- PIS, AIS and PIIS engines, as mentioned above. They directly interface to the different API services of the ASPSP.
- The Consent Manager which handles the diffrent authentication options and maintains its own token database.
- A Consent Frontend in case you perform an embedded SCA. This frontned uses the same REST calls as the client would when communicating with the Consent Manager.
- Not shown here is an external ASPSP database that contains information about the ASPSP's XS2A interfaces.

[[https://github.com/petafuel/styx/wiki/images/styx-components.png|alt="Styx components"]]
