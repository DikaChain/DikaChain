# DikaChain

DikaChain is a network of blockchains, each independently managed by its own coin. These coins are uniquely identified by their Coin-ID, short for Coin Identity. A Coin-ID contains the name of the coin and the digital signature of its coiner.

The coin name is an arbitrary string, while the coiner is the creator of the coin.

The network's blockchains are connected by a unified timestamp. This unified timestamp ensures that every blockchain in the network creates its blocks at synchronized intervals.

The coiner is the only address authorized to mint its coins. However, the coiner is not directly involved in the consensus process that determines the state of its coin's blockchain.

Since there is no native coin to incentivize nodes, several protocols are required, including:

- Transaction value.
- Block range.
- Block voting through transactions of the next timestamp.
- Block creation by the creators of transactions included in the current block.
- Staking of individual transactions.
- Other complementary mechanisms.

The idea behind DikaChain is to create a modular network of blockchains that operate independently while remaining connected through a unified timestamp and consensus algorithm.

Rather than relying on a single native coin, which the protocol exclusively accepts for incentivizing validators and paying transaction fees, every blockchain in the DikaChain network independently incentivizes its stakers by distributing transaction fees in its own coin.

DikaChain enables different coins to be exchanged directly and seamlessly without requiring smart contracts, through the use of Conditions. A Condition is a set of instructions that must be fulfilled by the counterparty address before a transaction is confirmed.

Every coin in DikaChain is controlled by a private key rather than a smart contract. This approach aims to prevent security vulnerabilities commonly associated with tokens managed by smart contracts.

This makes every coin native to the network. Furthermore, because every coin is managed through private keys rather than individual smart contracts, DikaChain acts as one global decentralized exchange.

## DikaChain White Paper

Explore the technical architecture, consensus mechanisms, and underlying principles of DikaChain.

**[Read the Official DikaChain White Paper (PDF)](Docs/White-paper/DikaChain-Whitepaper.pdf)**

**[It is also available for download at Zenodo](https://doi.org/10.5281/zenodo.25641538)**

DikaChain is a proposed open-source, decentralized network of blockchain's.

The project is intended to be developed using different high-level and low-level programming languages.

DikaChain is open to both criticism and support. Constructive criticism, technical reviews, and contributions are welcome.

Everyone is welcome to contribute, as expertise across different technical fields is necessary.

To reach out, contact:

- 📧 Email: DikaChain_io@proton.me
- 📧 Email: dikachain.contact@gmail.com
- 💬 Telegram: https://t.me/DikaChain_io
