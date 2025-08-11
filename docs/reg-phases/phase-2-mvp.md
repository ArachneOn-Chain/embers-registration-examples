### Phase 2: Enhanced Validation

Version: 1.0 • Owner: Core Eng • Duration: ~1 week

Purpose: Harden registration validation. Introduce OP_RETURN-based binding of payments to a specific NFT, richer parser, and chain integrity checks.

----

### Scope
- Require registration fee payments to include OP_RETURN with NFT inscription ID and expiry
- Parser v1.0: hex parsing, outputs, OP_RETURN extraction, basic address decoding, optional buyer BIP-322 verification
- Deduplicate registrations by txid
- Server mirrors logic for status API
 - Artwork handling: DEFAULT remains embedded image in parent; ALT continue to support a single full-image child; atlas/tiling deferred to Phase 3
 - Introduce on-chain API library inscriptions ("Embers Core v1") to keep parent HTML minimal by offloading parsing/validation logic

----

- ### Deliverables
- Parser library v1.0 child with:
  - `verifyPayment(txid, creatorAddr, minFee, nftId, opts)` → amount or 0 if OP_RETURN/expiry mismatch
  - Transaction output parsing for P2PKH, P2WPKH, P2TR (simplified ok)
  - Optional `verifyBuyerSig(message, signature, pubkey)` (BIP-322) for early buyer-binding
- NFT template updated to require OP_RETURN validation
- Parent default: embedded image; ALT: continue to load a single full-image child when Active
- Updated docs guiding wallets/CLI to include OP_RETURN
- Status API validates with parser; returns integrity summary
 - On-chain API library (Embers Core v1):
   - Published as a parent inscription ID with versioned child scripts (upgrade path)
   - Public JS API surface documented (e.g., `EmbersCore.verifyPayment`, `EmbersCore.dedupe`)
   - Loader snippet that fetches the latest child for a stable parent ID
 - Size budget: parent inscription HTML ≤ 5 KB (minified), library code lives in shared inscription(s)

----

### Tasks

- Parser
  - [ ] Implement OP_RETURN extraction and inscription ID + expiry matching (reject stale)
  - [ ] Decode common output types and sum payments to creator
  - [ ] (Optional) BIP-322 message verify for buyer_pubkey
  - [ ] Add defensive parsing (bounds checks, timeouts)
  - [ ] Provide semantic version metadata and changelog

- NFT template
  - [ ] Switch to parser-verified flow (0 sats if missing OP_RETURN or mismatch/expired)
  - [ ] Deduplicate by `feeTxid`
  - [ ] Expose debug info flag for developers

- Backend status API
  - [ ] Fetch children, load their JSON, call parser, cache results for 30s
  - [ ] Return `{isRegistered, lastRegistration, integrity, debug}`

- Tooling & examples
  - [ ] Example `bitcoin-cli` commands adding OP_RETURN with inscription ID
  - [ ] Troubleshooting guide for wallets without OP_RETURN support

- On-chain API library (Embers Core v1)
  - [ ] Define JS API surface (functions, inputs/outputs, errors)
  - [ ] Build and minify library bundle (no external deps; self-contained)
  - [ ] Publish as a parent inscription (stable ID) plus v1 child script; document semver
  - [ ] Implement lightweight loader in parent HTML to load the latest child via `/r/children/{LIB_PARENT_ID}`
  - [ ] Add env/config to hold `EMBERS_CORE_PARENT_ID` per network
  - [ ] Document size budgets and how to keep the main parent minimal

----

- ### Acceptance Criteria
- Transactions without OP_RETURN, with mismatched data, or expired credit 0 sats
- Parser handles at least 3 output types and returns consistent results between client and server
### Notes toward Phase 3
- Prepare for sale/fee template by:
  - Documenting OP_RETURN canonicalization and expiry now
  - Adding optional `buyer_pubkey` field in receipts and exposing `verifyBuyerSig` (strictly enforced in Phase 3)
- Status API latency ≤ 700 ms median for 10 registrations
 - Parent HTML ≤ 5 KB and only includes a small loader plus calls to `Embers Core v1`
 - Upgrading the library does not require changing the parent—adding a new child version is sufficient

----

### Risks & Mitigations
- Some wallets can’t add OP_RETURN → provide raw tx builder docs and PSBT examples
- Parser size growth → minify, share utils, prune features

----

### References
- Parser plan: docs/phases-card/phase-2.2/phase-2.2.1c-parser.md
- PRD: docs/PRD-registration-system.md

