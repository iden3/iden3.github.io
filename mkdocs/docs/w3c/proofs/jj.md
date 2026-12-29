This specification describes the Jubjub 2026 Signature Suite, created in 2026 for the Verifiable Credentials Data Integrity Proof specification. The Signature Suite is designed to be zk-friendly, allowing the implementation of an additional security layer that can offer enhanced privacy through zero-knowledge signature proofs. It is the BLS12-381 counterpart of the [BabyJubjub 2021 Signature Suite](bjj.md).

This document is a draft specification developed by 0kims association and is provided for public review and feedback. The current version of the document is a work in progress and may be subject to changes or updates based on community input, technical advancements, or further research. The specification has not yet been submitted to, reviewed or approved by any formal standards organization such as the W3C. However, it is intended to align closely with the existing W3C recommendations, specifications, and best practices related to decentralized identifiers, verifiable credentials, and digital signatures.

## Introduction

This specification presents the Jubjub 2026 Signature Suite. The suite employs EdDSA on the Jubjub curve — the twisted Edwards curve embedded in the scalar field of BLS12-381 — as the signature algorithm, providing an efficient structure for signing and verifying credentials while being zk-friendly. Although the signature suite itself does not actively involve zero-knowledge proofs, its design is conducive to privacy-preserving computations and can be easily integrated with zkSNARKs and other zero-knowledge proof systems. This document details the components, structure, and implementation guidance for the Jubjub 2026 Signature Suite, catering to developers, implementers, and users.

The suite is structurally identical to BJJSignature2021. It differs only in the elliptic curve and, consequently, in the prime field over which the message digest algorithm operates.

## Why a distinct proof type

A verifier must be able to determine, from the credential alone, which curve a signature was produced on. The proof `type` is that signal, and it is the only reliable one.

Signatures on both curves serialize to the same length: a compressed BabyJubJub signature and a compressed Jubjub signature are each 64 bytes. The byte string therefore carries no indication of its curve. Nor can the curve be inferred from the surrounding values: the Jubjub scalar field is larger than the BabyJubJub one, so a substantial fraction of Jubjub coordinates and state hashes fall within the BabyJubJub range and pass a range check intended to exclude them.

Attempting to parse a Jubjub signature as a BabyJubJub one is therefore not reliably detectable at parse time. It may raise an error, but it may equally decompress to a valid — and entirely different — BabyJubJub point, yielding a credential that appears intact while carrying a signature that is not the issuer's. The failure then surfaces far from its cause, if at all.

Implementations MUST NOT attempt to recover the curve by trial parsing, and MUST reject a proof whose `type` they do not recognise rather than falling back to a default curve.

## Terminology

The following terms are used to describe concepts involved in the generation and verification of the Linked Data Proof signature suite.

??? terms

    **signature suite**

    A specified set of cryptographic primitives typically consisting of a canonicalization algorithm, a message digest algorithm, and a signature algorithm that are bundled together by cryptographers for developers for the purposes of safety and convenience.

    **canonicalization algorithm**

    An algorithm that takes an input document that has more than one possible representation and always transforms it into a canonical form. This process is sometimes also called normalization.

    **message digest algorithm**

    An algorithm that takes a message, preferably in some canonical form and produces a cryptographic output called a digest that is often many orders of magnitude smaller than the input message. These algorithms are often 1) very fast, 2) non-reversible, 3) cause the output to change significantly when even one bit of the input message changes, and 4) make it infeasible to find two different inputs for the same output.

    **canonical form**

    The output of applying a canonicalization algorithm to an input document.

    **signature algorithm**

    An algorithm that takes an input message and produces an output value where the receiver of the message can mathematically verify that the message has not been modified in transit and came from someone possessing a particular secret.

    **linked data document**

    A document comprised of linked data.

    **linked data proof**

    A [proof](https://www.w3.org/TR/vc-data-integrity/#proofs) which is a set of attributes that represent a linked data digital proof and the parameters required to verify it as defined by RDF-N-Quads.

    **linked data proof document**

    A linked data document featuring one or more linked data proofs.

    **JJSignature2026**

    The `type` of the linked data proof for the signature suite Jubjub 2026.

    **Jubjub**

    The twisted Edwards curve whose base field is the scalar field of BLS12-381. Not to be confused with BabyJubJub, the corresponding curve over the scalar field of BN254.

    **Iden3StateInfo2023**

    The `type` representing state information, a method for maintaining the issuer's state information and validating proofs against this data to ensure secure and efficient identity management within decentralized systems.

## Suite Definition

The Jubjub 2026 signature suite MUST be used in conjunction with the signing and verification algorithms in the Linked Data Signatures [specification](https://w3c.github.io/vc-data-integrity/). The suite consists of the following algorithms:

| Parameter      | Value                              | Specification                                                                                                                                                              |
| ----------- |------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| canonicalizationAlgorithm      |  https://w3id.org/security#URDNA2015 | [RDF Dataset Normalization 1.0](https://www.w3.org/TR/rdf-canon/)                                                                                                          |
| digestAlgorithm     | Poseidon (BLS12-381 scalar field) | [POSEIDON: A New Hash Function for Zero-Knowledge Proof Systems](https://eprint.iacr.org/2019/458.pdf)                                                                     |
| signatureAlgorithm|  EdDSA-Jubjub | [EdDSA For Baby Jubjub Elliptic Curve with MiMC-7 Hash](https://iden3-docs.readthedocs.io/en/latest/_downloads/a04267077fb3fdbf2b608e014706e004/Ed-DSA.pdf), applied to the Jubjub curve                |

### Modification to Algorithms

The hash function in the signature algorithm has been replaced with the [Poseidon](https://eprint.iacr.org/2019/458.pdf) hash function, instantiated over the BLS12-381 scalar field.

The EdDSA construction is the one specified for Baby Jubjub, applied unchanged to the Jubjub curve. Every field element — claim slot, tree node, state hash and signature component — belongs to the BLS12-381 scalar field rather than the BN254 one.

### Document Merklization Algorithm

The signature suite incorporates a Document Merklization algorithm to provide enhanced zero-knowledge compatibility support. This feature enables efficient querying of individual entries within JSON-LD documents in the context of zk-SNARK proofs. By constructing a Sparse Merkle Tree from the document, the algorithm supports selective disclosure of Verifiable Credential (VC) entries, efficiently prove membership, non-membership, and other predicate satisfactions related to the JSON-LD document, while maintaining the privacy and integrity of the data.

Prior to applying the Merklization algorithm, the document must be in its expanded and canonicalized form.

The Merklization algorithm works as follow:

1.  Obtain a list of RDF Quads from the canonicalized document.
2.  For each Quad, construct a key-value pair where the key represents the complete type path, and the value corresponds to the entry's value.
3.  Insert each key-value pair into the Merkle Tree, with the key serving as the path in the tree and the leaf's value being the hash of the pair's value, computed using the designated message digest algorithm.
4.  For each key-value pair, first hash the key using the designated message digest algorithm, and use the hashed key as the path in the Merkle Tree. Then, hash the value using the same message digest algorithm, and set the resulting hash as the value of the corresponding leaf node in the tree.

The algorithm is identical to the one used by BJJSignature2021. Only the prime differs, and with it every hash the procedure produces. A document merklized under one suite does not yield the root of the other.

Supported ld data types for merklization:

??? datatypes


    1. xsd:integer ( from prime / 2 to prime / 2)
    2. xsd:positiveInteger ( from 1 to prime)
    3. xsd:string ( sponge hash of string bytes)
    4. xsd:double ( Canonical representation IEEE is hashed as string )
    5. xsd:nonNegativeInteger ( from 0 to prime)
    6. xsd:negativeInteger  (from -prime to -1)
    7. xsd:datetime (nanoseconds of unix timestamp, date after 1970-01-01 is supported )
    8. xsd:boolean (Poseidon hash of 1 or 0)

    prime number is specific to each hash algorithm. For Poseidon over the BLS12-381 scalar field it is `52435875175126190479447740508185965837690552500527637822603658699938581184513`, as against `21888242871839275222246405745257275088548364400416034343698204186575808495617` for BJJSignature2021.

More about jsonld merklization can be found [here](https://docs.iden3.io/w3c/merklization/#conclusion).


#### Field proof example

To better comprehend how the signature suite enables field proof, let us examine the underlying mechanism.
In this process, a credential undergoes Merklization, during which each entry of the document is stored in a leaf.
Subsequently, the merkle root of jsonld document as a part of core claim representation is signed by the issuer.
To facilitate the proof check, the prover can share the following information with the verifier:

1.  The core claim representation of the verifiable credential.
2.  The issuer's signature on the of core claim representation.
3.  The relevant authentication paths for the proving the validity of the issuer key.

By providing this information, the prover demonstrates the possession of a valid credential containing specific entries without revealing the entire credential content. Consequently, this enables the prover to confirm the issuance of a credential of a particular type that contains specific values while preserving the confidentiality of other credential details. This approach aligns with W3C's official specifications and ensures data privacy during the verification process.

### JJSignature2026

All verifiable credentials issued with the Jubjub 2026 signature suite must include a proof object with "JJSignature2026" as the proof type. The JJSignature2026 proof contains the issuer's data, the core claim, and a signature created using the issuer's private key. Its shape is the same as that of a BJJSignature2021 proof; the `type` is what tells a verifier which curve to use.

The following example demonstrates a JJSignature2026 proof for an issuer on BLS12-381:

        {
            "issuerData": {
                "id": "did:iden3:polygon:amoy:x8BMbEQyUviheMoYxgjFeoLJpWbXW27XHou4dVr3t",
                "state": {
                    "rootOfRoots": "0000000000000000000000000000000000000000000000000000000000000000",
                    "revocationTreeRoot": "0000000000000000000000000000000000000000000000000000000000000000",
                    "claimsTreeRoot": "4f1710a8ae7f5e3458ce5ae632b11886bf15b7795f33e7c571d205f89b507129",
                    "value": "d527d3f4991b116c94d7e4be13854d74660751046f7bfb9b49a5621d4d2ae90b"
                },
                "mtp": {
                    "existence": true,
                    "siblings": []
                },
                "authCoreClaim": "cca3371a6cb1b715004407e325bd993c0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000001e9008fe3a8b359cbcb876bc6f83a6d1880d17312f72e4c8caebc07375939f6a979295757e329cd1e72773a248ea4cf8509d4327dc7d79bdd7835f9eec278d530000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
                "credentialStatus": {
                    "id": "http://rhs.example/node?state=d527d3f4991b116c94d7e4be13854d74660751046f7bfb9b49a5621d4d2ae90b",
                    "type": "Iden3ReverseSparseMerkleTreeProof",
                    "revocationNonce": 0
                }
            },
            "type": "JJSignature2026",
            "coreClaim": "cb373906ed88fff9332f71521b712c950a000000000000000000000000000000011377d3d51ec28c4342b49cb369f8d473612f324c2fe733032f36d44cae0c0068923001000000000000000000000000000000000000000000000000000000006300000000000000000000000000000000000000000000000000000000000000000000000000000080d481a60000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000",
            "signature": "ccf3a7154cb6ddc0390737a4d3536c0a16b6d9097a43b7f841e7b1d2a899d33dde486b59926b662b4a1796312943f1bfaa9a3f9229065f46eb953bbb51181d0a"
        }

Where:

   *  `coreClaim` is a signed hex of core claim representation of W3C credential.
   * `signature` is a hex value of the compressed Jubjub signature produced by the issuer public key.
   *  The issuer stores their public key in the state tree. In proof it is represented as an `authCoreClaim` hex in the `issuerData` property. `mtp` property contains merkle tree proof of inclusion to the issuer claims tree.
   *  `issuerData` contains information about how to check the credential status of the issuer key. More details regarding `credentialStatus` can be found [here](../status/overview.md).
   * `state` object represents the roots of issuer's trees  at the time of auth key has been issued.

The proof contains the signature of the coreClaim which is a serialization of the whole VC document except for the proof. The signature is created using the issuer's private key.

#### Proof Generation

The JJSignature2026 proof generation process follows a specific algorithm to ensure the integrity and authenticity of JSON-LD documents. The steps of the algorithm are as follows:

1.  Expand the JSON-LD document using the [JSON-LD 1.1 Processing Algorithms.](https://www.w3.org/TR/json-ld11-api/#expansion)
2.  Canonicalize the document using the URDNA2015 algorithm.
3.  Apply the [Document Merklization Algorithm](https://docs.iden3.io/w3c/merklization/#conclusion) to create a Merkle tree from the canonicalized document, using Poseidon over the BLS12-381 scalar field.
4.  Create a core claim representation from W3C credential according to the core protocol. Document Root is written into one of the data slots. Every slot value MUST be reduced modulo the BLS12-381 scalar field prime, not the BN254 one.
5.  Sign the hex of core claim using the associated private key.

To see an example of Iden3StateInfo2023 object in a DID document, please refer to the [example](#did-document) provided in the Examples section of this document.

#### Proof Verification

During the verification of the verifiable credential, the verifier must check not only the signature of credential but also that the public key used to sign the document.

To verify the authenticity and integrity of signature, the following steps should be performed:

1.  Confirm that the proof `type` is `JJSignature2026`, and use the Jubjub curve throughout. A verifier that does not support this suite MUST reject the credential rather than attempt verification on another curve.
2.  Retrieve the issuer's DID document and locate the Iden3StateInfo2023 object [issuer did document example](#did-document) containing the state root and other relevant information. Check that state value in proof is published onchain or is genesis one.
3.  Verify that the issuer's public key, which signed the document, has been included in requested state with merkletree proof generation
4.  Obtain the core claim of the Merkleized credential, the issuer's signature on it from proof object.
5.  Validate the issuer's signature on the VC root using the issuer's public key.
6.  Validate that issuer's public key is not revoked.
7.  Obtain the root of the Merklized credential from the `coreClaim`. See [documentation](https://docs.iden3.io/w3c/merklization/)
8.  Reconstruct the Merkle tree root of credential using the json ld merklization procedure and compare with an extracted root  the `coreClaim`.

######  resolved did document of issuer
??? example

        {
            "@context": [
            "https://www.w3.org/ns/did/v1",
            "https://schema.iden3.io/core/jsonld/auth.jsonld"
            ],
            "id": "did:polygonid:polygon:amoy:2qFGtDk2SyTLJgUx576mn2peqeFtWmhsSvWLoAnom4",
            "verificationMethod": [
                {
                    "id": "did:polygonid:polygon:amoy:2qFGtDk2SyTLJgUx576mn2peqeFtWmhsSvWLoAnom4#stateInfo",
                    "type": "Iden3StateInfo2023",
                    "controller": "did:polygonid:polygon:amoy:2qFGtDk2SyTLJgUx576mn2peqeFtWmhsSvWLoAnom4",
                    "stateContractAddress": "80002:0x1a4cC30f2aA0377b0c3bc9848766D90cb4404124",
                    "published": true,
                    "info": {
                        "id": "did:polygonid:polygon:amoy:2qFGtDk2SyTLJgUx576mn2peqeFtWmhsSvWLoAnom4",
                        "state": "78d9e333fbede1722f53a6a059cba0b36c0ee62f60871f0d1761eda0aeb5b928",
                        "replacedByState": "0000000000000000000000000000000000000000000000000000000000000000",
                        "createdAtTimestamp": "1707399475",
                        "replacedAtTimestamp": "0",
                        "createdAtBlock": "45691433",
                        "replacedAtBlock": "0"
                    },
                    "global": {
                        "root": "61c52f21698f424e473113723729e28c9c895360b78c930a97875da04ef4242f",
                        "replacedByRoot": "0000000000000000000000000000000000000000000000000000000000000000",
                        "createdAtTimestamp": "1707418701",
                        "replacedAtTimestamp": "0",
                        "createdAtBlock": "45700072",
                        "replacedAtBlock": "0"
                    }
                }
            ]
        }
