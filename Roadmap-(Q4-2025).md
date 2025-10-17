# Roadmap (Q4 2025)
The Unified Connector Service (UCS) is an open-source, processor-agnostic payments integration layer built on gRPC. 
The UCS roadmap is planned quarterly and delivered in fortnightly sprints. We also keep listening to inputs from the community in shaping the roadmap.
Let's start with the core principles and priorities.

## Core Principles
**Simplicity:** The UCS is fully open-source with a simple, unified API for payments. It intends lower barriers for businesses and developers to integrate and switch acquirers without changing the business logic.

**Scalability:** Built for high throughput and portability, UCS can run in any cloud or on-premise environment. Its lightweight gRPC server and extensible framework are optimized for performance to connect with any acquirer

**Community-First:** The project intends to simplify new integration contributions from the community. By being community-driven, UCS aims to cover the broadest set of global acquirers and local acquirers in the long run. Also lower the friction for developers to use and contribute to UCS.

## Themes & Priorities
**Connector Coverage & Parity:** Add support for all of Juspay’s 200+ integrations by migrating popular connectors and in-demand integrations (globally and regionally).
**Agentic tools & Frameworks:** Agentic code generation using [GRACE](https://github.com/juspay/grace) to power connector development from documentation. Also involves enhancing internal framework (Rust traits, code-generation macros, CI tests, etc.,) to minimize bugs, maintain integrity.
**Reliability & Performance:** Improve core platform quality – e.g. optimizing gRPC latency, solidifying webhook processing, and expanding automated tests – so UCS remains reliable as usage grows.

## Roadmap Highlights
### Connector Coverage & Parity
For Q4 2025, we will be migrating/ expanding integration coverage for Card, Applepay and Googlepay payment methods. We intend to increase the connector coverage from 23 to 100.

**Connectors:** Migration of connector integrations from [Juspay hyperswitch](https://github.com/juspay/hyperswitch) to the connector service as below.
* Affirm
* Airwallex
* Amazonpay
* Authipay
* Bambora
* Bamboraapac
* Bankofamerica
* Barclaycard
* Billwerk
* Bitpay
* Blackhawknetwork
* Bluesnap
* Boku
* Breadpay
* Calida
* Celero
* Checkbook
* Coinbase
* Coingate
* Datatrans
* Deutschebank
* Digitalvirgo
* Dwolla
* Facilitapay
* Finix
* Fiservemea
* Flexiti
* Forte
* Getnet
* Globalpay
* Globepay
* Gocardless
* Hipay
* Hyperwallet
* Iatapay
* Inespay
* Itaubank
* JPmorgan
* Katapult
* Klarna
* Loonio
* Mollie
* Moneris
* MPGS
* Multisafepay
* Nexixpay
* NMI
* Nordea
* Nuvei
* Opayo
* Opennode
* Paybox
* Payeezy
* Payload
* Payme
* Paypal
* Paysafe
* Paystack
* Peachpayments
* Placetopay
* Powertranz
* Prophetpay
* Redsys
* Santander
* Shift4
* Silverflow
* Square
* Stax
* Tesouro
* Thunes
* Tokenio
* Trustpayments
* Tsys
* Wellsfargo
* Wellsfargopayout
* Worldline
* WorldpayAccess
* WorldpayVantiv
* WorldpayWPG
* Zen
* ZSL

**Flows:** The interface will be enhanced with more flows to be added.
* AuthorizeSessionToken
* PostSessionTokens
* SessionCreate
* IncrementalAuthorization
* CalculateTax
* ExtendedAuth
* OverCapture
* UpdateMetadata
* PaymentApprove
* PaymentReject