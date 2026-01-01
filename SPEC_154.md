# QSP Stage154 Specification
MIT License © 2025 Motohiro Suzuki

## Title
Stage154 – Rekey Formalization  
(Automatic Rekeying with Epoch Continuity)

## Status
Research / Pre-v1.0 (Validated by benchmark & fuzz)

## Purpose
Stage154 formalizes **rekey as a first-class protocol state**, enabling:

- Long-lived secure sessions
- Automatic key rotation
- Detection and termination on epoch mismatch
- Cryptographic boundary preservation during rekey

This stage defines the **operational core** of QSP v1.0.

---

## Threat Model

### Adversary Capabilities
- Full network attacker (MITM)
- Packet injection, replay, truncation
- Malformed frame injection
- Attempted key/epoch desynchronization

### Assumptions
- AEAD is cryptographically secure
- Handshake authentication is provided by upper stages (Stage155+)

---

## Security Goals

1. **Key Rotation Safety**
   - Session continues while keys rotate
2. **Epoch Consistency**
   - Any epoch mismatch is detected
3. **Nonce Uniqueness**
   - Nonce = f(epoch, seq) is never reused
4. **Boundary Preservation**
   - Rekey control frames are AEAD-protected
5. **Fail-Closed**
   - On inconsistency, session is closed

---

## Protocol Concepts

### Epoch
- Integer representing key generation
- Starts at 1
- Increments on successful rekey

### Sequence Number (seq)
- Monotonic per epoch
- Used for nonce derivation

### Nonce
nonce = encode(epoch || seq)

yaml
コードをコピーする

---

## Rekey State Machine (Server-led)

ESTABLISHED(epoch=N)
|
| (rekey_after threshold reached)
v
REKEY_INIT(epoch=N+1) --AEAD-->
|
| (client ACK)
v
COMMIT(epoch=N+1)

yaml
コードをコピーする

- Server initiates rekey
- Client follows (follower model)

---

## Rekey Messages

### FT_REKEY_INIT
- Encrypted with current epoch key
- Contains target_epoch

### FT_REKEY_ACK
- Client acknowledgment
- Confirms readiness to switch epoch

---

## Error Handling

### Epoch Mismatch
- Detected during AEAD decrypt
- Immediate session close with reason

### Rekey Failure
- Any invalid transition → close

---

## Validation

### Benchmark
- AEAD throughput ≈ 400 MB/s
- Frame encode ≈ 700 MB/s

### Fuzz
- Malformed frames safely rejected
- No unexpected decrypt success
- No crashes or hangs

---

## Outcome
Stage154 completes the **operational security layer** of QSP.
Handshake algorithms may be replaced without modifying this stage.