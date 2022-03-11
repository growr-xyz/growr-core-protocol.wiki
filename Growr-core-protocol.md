# Summary
Growr lending protocol is a decentralized smart contract system for funding and consuming loans on top of RSK.
## How it works
The protocol is designed to operate on 2 levels – global lending pools and local lending ponds. Global pools will be funded by institutional investors who then delegate the actual lending activity to local guilds with local lending ponds. A pond can be created in 2 ways – by applying for funds from the global pool (with or without local self-participation) or entirely independent. Each pond includes loan parameters (such as amount range, interest rate, and disbursement fee), strict eligibility criteria and reserve requirements.
The current version of the protocol supports only creation and management of ponds. Ponds can be created in any ERC-20 token.
## How to use the protocol
The easiest way to communicate and test the protocol is by using the default protocol management application:
[growr-protocol-app](https://github.com/growr-xyz/growr-protocol-app)
