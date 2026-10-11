# Post-Quantum Substrate Solochain

This repository contains a modified version of the Substrate **Solochain Template** used to evaluate **post-quantum signature schemes** (ML-DSA, Falcon512 and Falcon1024) in a blockchain environment.

The runtime integrates Falcon alongside the standard Substrate signature algorithms:

- `sr25519`
- `ecdsa`
- `ML-DSA (Dilithium)`
- `FN-DSA (Falcon512)`
- `FN-DSA (Falcon1024)`

The node is used together with a custom client to benchmark:

- key generation latency
- transaction signing latency
- on-chain verification latency
- transaction lifecycle latency
- extrinsic size
- extrinsic weight

---

# Fork Notice: Polkadot SDK
This repository was forked from https://github.com/bsaviozz/polkadot-sdk-solochain-template. The author bsaviozz forked the repo from https://github.com/paritytech/polkadot-sdk-solochain-template and modified it to integrate Dilithium (ML-DSA) signature schemes for experimental evaluation of post-quantum cryptography in a Substrate-based blockchain. After that, I integrated Falcon 512 and Falcon 1024 Digital Signature Algorithms (DSA) on top of that. 

These changes are intended for research and benchmarking purposes and are not part of the official Polkadot SDK. The codes are written for experiment purpose and may not be ready for a production environment. All the changes are done in sp-core and sp-runtime. The Falcon 512 and Falcon 1024 DSA are made available as the "falcon" branch of this repo.  
Contact: Raman Singh, Raman.Singh@ieee.org or Raman.Singh@uws.ac.uk

# Node Variants

Two versions of the node are provided.

## Standard Node

This version uses the normal Substrate consensus setup:

- **Aura** for block production
- **GRANDPA** for finality

Blocks are produced periodically and finalised after consensus.
There are two branches: the master branch uses the normal Substrate block generation mechanism and generates a block every 6 seconds. The falcon-instant branch is for benchmarking purposes. If you use this branch, the block generation will be instant, almost always one transaction per block. The block will be generated if there are any transactions or extrinsics to finalise.

Run with:

```bash
Build the node: cargo build --release

Run the node:
./target/release/solochain-template-node --dev
```

## Instant Node (falcon-instant)

This version enables instant block inclusion.

Each transaction immediately produces a block. This removes the block production delay and allows measuring pure runtime and cryptographic costs without consensus latency.

- Checkout/Switch to the "falcon-instant" branch.
- Build the node: bcargo build --release
- Run with:

```bash
./target/release/solochain-template-node --dev
```

## ⚡ Summary
This repo is part of a four-component experiment. Component 1 is Polkadot-sdk, which is a modular blockchain development framework for building scalable, interoperable, and customizable Web3 networks powered by Substrate and Polkadot. I have modified this framework to add the Falcon DSA. The second component is Polkadot-sdk-solochain-template. It is a starter template in the Polkadot SDK for building an independent, standalone blockchain (solochain) with customizable runtime logic, networking, and consensus features. I have added the Falcon 512 in the solochain template, which is available as a repo Polkadot-sdk-solochain-template-falcon (https://github.com/singhraman84/polkadot-sdk-solochain-template-falcon). The solochain template is used to run the Blockchain node using the modified Polkadot-sdk. 
The third component is the Subxt library, which is a Rust library for interacting with Substrate- and Polkadot-based blockchains through type-safe APIs, enabling developers to query chain data and submit transactions programmatically. The signer of Falcon512 and Falcon1024 is added in addition to Dilithium, ecdsa and sr25519. The repo is available at (https://github.com/singhraman84/subxt). Finally, the fourth component is a custom client written to use the modified Subxt library and can interact with the node created by the modified solochain template. The custom subxt client can be found at (https://github.com/singhraman84/subxt-myclient-falcon). 

Subxt-myclient-falcon --------------> Subxt -------------> polkadot-sdk-solochain-template-falcon ------------> Polkadot-sdk (branch = falcon)


## Experiment Summary and How to Run

The main aim of the experiment is to investigate the usage of Falcon 512 and Falcon 1024 DSA in the Substrate Blockchain. The User accounts are created who can use available DA algorithms, for example, sr25519, ecdsa, ML-DSA, Falcon512 and Falcon 1024. Initially, these accounts are created with no balance, and an amount is transferred from Alice's account. After that, each user account transferred a nominal amount back to Alice. All these transactions are signed using relevant DSA algorithms. 

## How to Run
**Step 1: Run the Blockchain node using the modified Solochain node**
Clone the polkadot-sdk-solochain-template-falcon repo and run the commands:

- **Clone the repo:**
https://github.com/singhraman84/polkadot-sdk-solochain-template-falcon

- **Build:**
cargo build --release

- **Run the node:**
./target/release/solochain-template-node --dev

There is no need to clone polkadot-sdk because the solochain-template will access the required dependency from GitHub directly. 

**Step 2: Explore the running node data using Polkadot.js.org**
Open a web browser and browse the website: https://polkadot.js.org/apps. Now configure the custom endpoint with 127.0.0.1:9944, which will read the local node's metadata and display all statistics, including blocks, inside the browser for easy viewing and navigation. 

- Navigate to Polkadot/Substrate Portal in your web browser.
- Click the Network Selector dropdown in the top-left corner.
- Scroll down to the Development section.
- Select Local Node (ws://127.0.0.1:9944) and click Switch.

Also, because we have made changes in sp-core, we will need to tell the UI how to decode them:

- In the top navigation bar, go to Settings > Developer.
- Paste your Solochain’s custom JSON types (as given below) into the text area and click Save & Apply.
  
```json
{
  "MultiSignature": {
    "_enum": {
      "Ed25519": "[u8;64]",
      "Sr25519": "[u8;64]",
      "Ecdsa": "[u8;65]",
      "Eth": "[u8;65]",
      "Dilithium": "DilithiumMultiSig",
      "Falcon512": "Falcon512MultiSig",
      "Falcon1024": "Falcon1024MultiSig"
    }
  },
  "DilithiumMultiSig": {
    "signature": "Vec<u8>",
    "public": "Vec<u8>"
  },
  "Falcon512MultiSig": {
    "signature": "[u8;809]",
    "public": "[u8;897]"
  },
  "Falcon1024MultiSig": {
    "signature": "[u8;1577]",
    "public": "[u8;1793]"
  }
}
```


**Step 3: Run the experiments using the custom Subxt client**
Clone the Subxt-myclient-falcon repo and run the commands. There are two branches: the master branch is a normal branch that generates blocks as per standard Substrate configuration, like 6-second block finalisation. The other branch is Falcon-instant, which generates blocks instantly. This instant block generation avoids network latency and other delays and is hence preferred for benchmarking. So, it is advised to run the node using the Falcon-instant branch. 

This client can create accounts using a seed, submit balance transfer transactions, measure various performance parameters like time to inclusion in a block, time to finalisation, signing time, extrinsic size and weight. This client also writes results to CSV for later analysis.

- **Clone the repo:**
git clone https://github.com/singhraman84/subxt-myclient-falcon

Three files: solochain_metadata.scale, chain.rs and chain_readable.rs are running node-specific and should be replaced by newly created files for your specific running node.

- **Generate the running node-related metadata required to run the client**
Generate metadata (You should have subxt-cli installed):

_subxt metadata --url ws://127.0.0.1:9944 > solochain_metadata.scale_

_ **Create the chain.rs and chain_readable.rs inside the /src folder**

_subxt codegen --url ws://127.0.0.1:9944 > src/chain.rs_

_cp src/chain.rs src/chain_readable.rs_

_rustfmt src/chain_readable.rs_

- **Build:**
cargo build --release

- **Run the client:**
cargo run --release

This will use the modified subxt library (from my GitHub repo) and submit extrisnsics signed using ser25519, ecdsa, Falcon 512 and Falcon 1024 DSA and submit them to the running solochain. 

**Step 4: Explore the blocks and transactions in a web browser**
Again, visit the web browser that you configured in step 2. You should see the number of blocks generated, and on the right side, you will see a list of all transactions. Now, explore the transactions, specifically transfer-related and note the account IDs which are associated with user accounts that used various DSAs, including Falcon. 


**Additional Notes:** 
### Build

🔨 Use the following command to build the node without launching it:

```sh
cargo build --release
```
Development chains:

- Maintain state in a `tmp` folder while the node is running.
- Use the **Alice** and **Bob** accounts as default validator authorities.
- Use the **Alice** account as the default `sudo` account.
- Are preconfigured with a genesis state (`/node/src/chain_spec.rs`) that
  includes several pre-funded development accounts.

To persist chain state between runs, specify a base path by running a command
similar to the following:

```sh
// Create a folder to use as the db base path
$ mkdir my-chain-state

// Use of that folder to store the chain state
$ ./target/release/solochain-template-node --dev --base-path ./my-chain-state/

// Check the folder structure created inside the base path after running the chain
$ ls ./my-chain-state
chains
$ ls ./my-chain-state/chains/
dev
$ ls ./my-chain-state/chains/dev
db keystore network
```

 instance in the
[`polkadot-js/apps`](https://github.com/polkadot-js/apps) repository.
