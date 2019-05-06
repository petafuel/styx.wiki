```mermaid
graph TD
    subgraph Styx
        subgraph SCA - Strong Customer Authentication
            sca_re[Redirect]
            sca_oa[OAuth2]
            sca_dc[Decoupled]
            sca_mb[Embedded]
        end

        subgraph Controller
            init[Initialize]
        end

        subgraph Status
            poll[Polling]
        end

        subgraph Consents
            cs[Consents]
            db_t(Token database)
            cs---db_t
        end

        sca_re---init
        sca_oa---init
        sca_dc---init
        sca_mb---init
        init---poll
        init---cs
        cs---poll

        %% PIS engine - Payment initiation service
        subgraph PIS engine
            pis_tbd[*TBD*]
        end

        init---pis_tbd

        %% AIS engine - Account information service
        subgraph AIS engine
            ais_tbd[*TBD*]
        end

        init---ais_tbd

        %% PIIS engine - Funds confimation service
        subgraph PIIS engine
            piis_tbd[*TBD*]
        end

        init---piis_tbd
    end

    db_p(ASPSP database)
    init --- db_p
```