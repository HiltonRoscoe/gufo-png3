# PNG Third Edition clause map

Edition: Portable Network Graphics (PNG) Specification (Third Edition), W3C Recommendation 24 June 2025, <https://www.w3.org/TR/2025/REC-png-3-20250624/>. The pinned copy is `references/REC-png-3-20250624.html`. No corrigendum is in force. The Second Edition of 10 November 2003 is history. `markup:amends` is not used.

Namespace `https://hiltonroscoe.com/ns/gufo/png#`, prefix `png`. gUFO and markup are the spine imports and are not rows in the table below.

Phases: P1 datastream, images, and codes (`ontology/foundational.ttl`). P2 chunk types (`ontology/chunks.ttl`). P3 text (`ontology/text.ttl`). P4 animation (`ontology/animation.ttl`). P5 conformance (`ontology/conformance.ttl`). Alignment is `ontology/alignment.ttl`. Citations are `ontology/references.ttl` and are not loaded by the gate.

## Reference rows

| Cited edition | Decision | Ontology | What this ontology does |
| --- | --- | --- | --- |
| RFC 2119, March 1997, and RFC 8174, May 2017 | T5, same construct | `https://hiltonroscoe.com/ns/gufo/markup#requirement-levels` | Import. Use `markup:RequirementLevel` and `markup:hasRequirementLevel`. No second level class. `markup:mustLevel` only on the capitalized SHALL and MUST rules. |
| RFC 3629, November 2003 | T5, narrowing | `https://hiltonroscoe.com/ns/gufo/utf8#well-formedness` | Import. `png:NullFreeUtf8Text` subclasses `utf8:WellFormedUtf8Sequence`. No second encoding form. The zero-octet ban is `png:NoZeroByteConstraint`, not a datatype facet. |
| RFC 5646, September 2009 | T2 | `https://hiltonroscoe.com/ns/gufo/bcp47#` models RFC 5646 (September 2009) and RFC 4647 (September 2006) | Citation. `png:LanguageTag` aligns with `bcp47:LanguageTag`. Not an import. Not a subclass. An empty tag is the absence of `png:hasLanguageTag`. |
| Exif Version 2.32, 2019-05-17 | T4 | none on main | Citation `png:cipaDc008`. No profile class. |
| CIE 015:2018 | T4 | none | Citation `png:cie015`. |
| Display P3, 2022-02 | T4 | none | Citation `png:displayP3`. |
| WHATWG Encoding, Living Standard | T4 | none | Undated. Citation `png:whatwgEncoding`. |
| ICC.1:2022, May 2022 | T4 | none | Citation `png:icc1`. No profile class. |
| ICC.2:2019 | T4 | none | Citation `png:icc2`. |
| ISO 15076-1:2010 | T4 | none | Citation `png:iso15076`. |
| ISO/IEC 8859-1:1998 | T4 | none | Citation `png:iso8859`. `png:TextKeyword` is a keyword occurrence, not a class of the character set. |
| ISO/IEC 9899:2018 | T4 | none | Citation `png:iso9899`. |
| ISO/IEC 3309:1993 | T4 | none | Citation `png:iso3309`. The checksum value is `png:ChunkChecksum`. |
| ISO/IEC 646, December 1991 | T4 | none | Citation `png:iso646`. |
| ITU-R BT.2100, 2018-07 | T4 | none | Citation `png:bt2100`. |
| ITU-R BT.709, 2015-06 | T4 | none | Citation `png:bt709`. |
| ITU-T H.273, 2024-07-14 | T4 | none | Citation `png:h273`. Code points are not classes. |
| ITU-T Series H Supplement 19, 2021-04 | T4 | none | Citation `png:hSupp19`. |
| ITU-T V.42, 2002-03-29 | T4 | none | Citation `png:v42`. |
| JPEG File Interchange Format, September 1992 | T4 | none | Citation `png:jfif`. |
| Graphics Gems II, Paeth, 1991 | T4 | none | Citation `png:paeth1991`. The filter individual is `png:filterPaeth`. |
| PNG extensions, Version 1.6.0, 2021 | T4 | none | Citation `png:pngExtensions`. Extension type codes are not classes. |
| RFC 1123, October 1989 | T4 | none | Citation `png:rfc1123`. |
| RFC 1950, May 1996 | T4 | none | Citation `png:rfc1950`. |
| RFC 1951, May 1996 | T4 | none | Citation `png:rfc1951`. The method individual is `png:deflateCompression`. |
| RFC 1952, May 1996 | T4 | none | Citation `png:rfc1952`. |
| RFC 3339, July 2002 | T4 | none | Citation `png:rfc3339`. |
| SMPTE ST 170M, 2004-11-30 | T4 | none | Citation `png:smpte170m`. |
| SMPTE ST 2086, 27 April 2018 | T4 | none | Citation `png:smpte2086`. |
| IEC sRGB, Part 2-1, no date in the bibliography | T4 | none | Citation `png:iecSrgb`. |
| XMP Part 1, April 2019 | T4 | none | Citation `png:xmp`. |
| Ziv and Lempel, 1977-05 | T4 | none | Citation `png:zivLempel`. |
| W3C Recommendation 10 November 2003 | T4 | none | Previous edition, `png:pngSecondEdition`. Not `markup:amends`. |
| PNG Second Edition errata | T4 | none | Citation `png:pngSecondEditionErrata`. Not `markup:Erratum`. |
| Informative references in clause G.2 | T4 | none | One citation individual each. No classes. |

Grove, XDM, the XPath function library, and serialization are not dependencies. No wave-10 sibling is imported. ISO/IEC 15948 is not a row: the recommendation does not list it as a normative reference.

## Leaves

| Clause | Leaf | Phase | Status | Term or rationale |
| --- | --- | --- | --- | --- |
| `title` | no | P1 | parent | |
| `abstract` | yes | P1 | recorded | This leaf is the abstract of the 24 June 2025 recommendation. The publication individual is png:thirdEdition. The abstract defines no datastream construct. |
| `sotd` | yes | P1 | recorded | This leaf is the status of the 24 June 2025 recommendation. The publication individual is png:thirdEdition. The status defines no datastream construct. |
| `table-of-contents` | yes | P1 | recorded | This leaf is the table of contents. It defines no datastream construct. The publication individual is png:thirdEdition. |
| `Introduction` | yes | P1 | encoded | `png:PngLanguage` |
| `1Scope` | yes | P1 | encoded | `png:Datastream` |
| `3Defsandabbrevs` | yes | P1 | encoded | `png:Datastream` |
| `4Concepts` | no | P1 | parent | |
| `x4-1-static-and-animated-images` | yes | P1 | encoded | `png:StaticDatastream` |
| `4Concepts.Sourceimage` | yes | P1 | encoded | `png:ReferenceImage` |
| `x4-3-color-spaces` | yes | P1 | encoded | `png:ColorType` |
| `x4-4-reference-image-to-png-image-transformation` | yes | P1 | encoded | `png:PngImage` |
| `introduction-1` | no | P1 | parent | |
| `x4-4-1-alpha-separation` | yes | P1 | encoded | `png:AlphaSeparation` |
| `x4-4-2-indexing` | yes | P1 | encoded | `png:IndexedImage` |
| `x4-4-3-rgb-merging` | yes | P1 | encoded | `png:RgbMerging` |
| `x4-4-4-alpha-compaction` | yes | P1 | encoded | `png:AlphaCompaction` |
| `x4-4-5-sample-depth-scaling` | yes | P1 | encoded | `png:SampleDepth` |
| `x4-5-png-image` | yes | P1 | encoded | `png:PngImage` |
| `x4-6-encoding-the-png-image` | yes | P1 | encoded | `png:Encoding` |
| `introduction-2` | no | P1 | parent | |
| `x4-6-1-pass-extraction` | yes | P1 | recorded | Interlace methods are png:noInterlace and png:adam7. Pass coordinates are arithmetic. OWL 2 DL does not state those coordinates as a class axiom. |
| `x4-6-2-scanline-serialization` | yes | P1 | encoded | `png:Scanline` |
| `x4-6-3-filtering` | yes | P1 | encoded | `png:FilterType` |
| `x4-6-4-compression` | yes | P1 | encoded | `png:CompressionMethod` |
| `x4-6-5-chunking` | yes | P1 | encoded | `png:Chunk` |
| `x4-7-additional-information` | yes | P1 | encoded | `png:AncillaryChunk` |
| `x4-8-png-datastream` | no | P1 | parent | |
| `x4-8-1-chunks` | yes | P1 | encoded | `png:Chunk` |
| `x4-8-2-chunk-types` | yes | P1 | encoded | `png:ChunkType` |
| `x4-9-apng-frame-based-animation` | yes | P4 | encoded | `png:AnimationSequence` |
| `introduction-3` | no | P1 | parent | |
| `x4-9-1-structure` | yes | P4 | encoded | `png:AnimationSequence` |
| `x4-9-2-sequence-numbers` | yes | P4 | encoded | `png:SequenceNumber` |
| `x4-9-3-output-buffer` | yes | P4 | encoded | `png:OutputBuffer` |
| `x4-9-4-canvas` | yes | P4 | encoded | `png:Canvas` |
| `x4-10-error-handling` | yes | P1 | encoded | `png:MalformedDatastream` |
| `x4-11-extensions` | yes | P1 | recorded | Extension chunk types stay in the cited document png:pngExtensions. This leaf does not define those type codes, so this ontology does not declare them. |
| `x5-datastream-structure` | no | P1 | parent | |
| `x5-1-png-datastream` | yes | P1 | encoded | `png:Datastream` |
| `3PNGsignature` | yes | P1 | encoded | `png:Signature` |
| `x5-3-chunk-layout` | yes | P1 | encoded | `png:Chunk` |
| `x5-4-chunk-naming-conventions` | yes | P1 | encoded | `png:ChunkNamingConstraint` |
| `x5-5-crc-algorithm` | yes | P1 | recorded | The checksum value is png:ChunkChecksum. The register update is the polynomial in the cited documents png:iso3309 and png:v42. OWL 2 DL does not state that byte update as a class axiom. |
| `x5-6-chunk-ordering` | yes | P1 | encoded | `png:ChunkOrderingConstraint` |
| `x5-7-defining-chunks` | no | P1 | parent | |
| `x5-7-1-general` | yes | P1 | recorded | This leaf points at the extensions list png:pngExtensions. A registry lookup is not a class axiom. Public and private chunks are png:PublicChunk and png:PrivateChunk. |
| `x5-7-2-defining-public-chunks` | yes | P1 | encoded | `png:PublicChunkPublicationConstraint` |
| `x5-7-3-defining-private-chunks` | yes | P1 | encoded | `png:PrivateChunk` |
| `x5-8-private-field-values` | yes | P1 | recorded | Private field values are an open set of codes. OWL 2 DL is not given a closed enumeration for an open set. The chunk that carries a field is png:Chunk. |
| `x6-reference-image-to-png-image-transformation` | no | P1 | parent | |
| `x6-1-color-types-and-values` | yes | P1 | encoded | `png:ColorType` |
| `x6-2-alpha-representation` | yes | P1 | encoded | `png:AlphaSample` |
| `x7-encoding-the-png-image-as-a-png-datastream` | no | P1 | parent | |
| `x7-1-integers-and-byte-order` | yes | P1 | encoded | `png:ByteOrder` |
| `x7-2-scanlines` | yes | P1 | encoded | `png:Scanline` |
| `x7-3-filtering` | yes | P1 | encoded | `png:FilterType` |
| `x8-interlacing-and-pass-extraction` | no | P1 | parent | |
| `introduction-4` | yes | P1 | recorded | This heading introduces interlacing. The methods are png:noInterlace and png:adam7. The heading adds no separate construct. |
| `x8-1-interlace-methods` | yes | P1 | encoded | `png:InterlaceMethod` |
| `x9-filtering` | no | P1 | parent | |
| `x9-1-filter-methods-and-filter-types` | yes | P1 | encoded | `png:FilterMethod` |
| `x9-2-filter-types-for-filter-method-0` | yes | P1 | encoded | `png:FilterType` |
| `x9-3-filter-type-3-average` | yes | P1 | recorded | The filter is png:filterAverage. The predictor formula is arithmetic. OWL 2 DL does not state that formula as a class axiom. |
| `x9-4-filter-type-4-paeth` | yes | P1 | recorded | The filter is png:filterPaeth. The predictor is the cited note png:paeth1991. OWL 2 DL does not state that arithmetic as a class axiom. |
| `x10-compression` | no | P1 | parent | |
| `x10-1-compression-method-0` | yes | P1 | encoded | `png:CompressionMethod` |
| `x10-2-compression-of-the-sequence-of-filtered-scanlines` | yes | P1 | recorded | The method is png:deflateCompression. The bitstream is the cited document png:rfc1951 and the wrapper is png:rfc1950. OWL 2 DL does not restate that bitstream. |
| `x10-3-other-uses-of-compression` | yes | P1 | recorded | Other zlib uses name png:deflateCompression and the cited document png:rfc1950. OWL 2 DL does not restate those byte layouts. |
| `x11-chunk-specifications` | no | P2 | parent | |
| `x11-1-general` | yes | P2 | encoded | `png:Chunk` |
| `x11-2-critical-chunks` | yes | P2 | encoded | `png:CriticalChunk` |
| `introduction-5` | no | P1 | parent | |
| `x11-2-1-ihdr-image-header` | yes | P2 | encoded | `png:IhdrChunk` |
| `x11-2-2-plte-palette` | yes | P2 | encoded | `png:PlteChunk` |
| `x11-2-3-idat-image-data` | yes | P2 | encoded | `png:IdatChunk` |
| `x11-2-4-iend-image-trailer` | yes | P2 | encoded | `png:IendChunk` |
| `x11-3-ancillary-chunks` | yes | P2 | encoded | `png:AncillaryChunk` |
| `introduction-6` | no | P1 | parent | |
| `x11-3-1-transparency-information` | no | P2 | parent | |
| `x11-3-1-1-trns-transparency` | yes | P2 | encoded | `png:TrnsChunk` |
| `x11-3-2-color-space-information` | no | P2 | parent | |
| `x11-3-2-1-chrm-primary-chromaticities-and-white-point` | yes | P2 | encoded | `png:ChrmChunk` |
| `x11-3-2-2-gama-image-gamma` | yes | P2 | encoded | `png:GamaChunk` |
| `x11-3-2-3-iccp-embedded-icc-profile` | yes | P2 | encoded | `png:IccpChunk` |
| `x11-3-2-4-sbit-significant-bits` | yes | P2 | encoded | `png:SbitChunk` |
| `srgb-standard-colour-space` | yes | P1 | encoded | `png:SrgbChunk` |
| `x11-3-2-6-cicp-coding-independent-code-points-for-video-signal-type-identification` | yes | P2 | encoded | `png:CicpChunk` |
| `x11-3-2-7-mdcv-mastering-display-color-volume` | yes | P2 | encoded | `png:MdcvChunk` |
| `x11-3-2-8-clli-content-light-level-information` | yes | P2 | encoded | `png:ClliChunk` |
| `x11-3-3-textual-information` | yes | P3 | recorded | This leaf (11.3.3 Textual information) states a byte procedure or editorial guidance. The datastream class is png:Datastream. OWL 2 DL does not order those steps as a class axiom. |
| `introduction-7` | no | P1 | parent | |
| `x11-3-3-1-keywords-and-text-strings` | yes | P3 | encoded | `png:TextKeyword` |
| `x11-3-3-2-text-textual-data` | yes | P3 | encoded | `png:TextChunk` |
| `x11-3-3-3-ztxt-compressed-textual-data` | yes | P3 | encoded | `png:ZtxtChunk` |
| `x11-3-3-4-itxt-international-textual-data` | yes | P3 | encoded | `png:ItxtChunk` |
| `x11-3-4-miscellaneous-information` | no | P2 | parent | |
| `x11-3-4-1-bkgd-background-color` | yes | P2 | encoded | `png:BkgdChunk` |
| `x11-3-4-2-hist-image-histogram` | yes | P2 | encoded | `png:HistChunk` |
| `x11-3-4-3-phys-physical-pixel-dimensions` | yes | P2 | encoded | `png:PhysChunk` |
| `x11-3-4-4-splt-suggested-palette` | yes | P2 | encoded | `png:SpltChunk` |
| `x11-3-4-5-exif-exchangeable-image-file-exif-profile` | no | P2 | parent | |
| `x11-3-4-5-1-exif-general-recommendations` | yes | P2 | encoded | `png:ExifChunk` |
| `x11-3-4-5-2-exif-recommendations-for-decoders` | yes | P2 | recorded | The chunk is png:ExifChunk. This leaf is decoder advice about the cited profile png:cipaDc008. OWL 2 DL does not state that advice as a class axiom. |
| `x11-3-4-5-3-exif-recommendations-for-encoders` | yes | P2 | recorded | The chunk is png:ExifChunk. This leaf is encoder advice about the cited profile png:cipaDc008. OWL 2 DL does not state that advice as a class axiom. |
| `x11-3-5-time-stamp-information` | no | P2 | parent | |
| `x11-3-5-1-time-image-last-modification-time` | yes | P2 | encoded | `png:TimeChunk` |
| `x11-3-6-animation-information` | no | P4 | parent | |
| `x11-3-6-1-actl-animation-control-chunk` | yes | P4 | encoded | `png:ActlChunk` |
| `x11-3-6-2-fctl-frame-control-chunk` | yes | P4 | encoded | `png:FctlChunk` |
| `x11-3-6-3-fdat-frame-data-chunk` | yes | P4 | encoded | `png:FdatChunk` |
| `x12-png-encoders` | no | P1 | parent | |
| `introduction-8` | yes | P1 | recorded | This heading introduces encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. The heading adds no separate construct. |
| `x12-1-encoder-gamma-handling` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-2-encoder-color-handling` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-3-alpha-channel-creation` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-4-sample-depth-scaling` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-5-suggested-palettes` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-6-interlacing` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-7-filter-selection` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-8-compression` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-9-text-chunk-processing` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-10-chunking` | no | P1 | parent | |
| `x12-10-1-use-of-private-chunks` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-10-2-use-of-non-reserved-field-values` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x12-10-3-ancillary-chunks` | yes | P1 | recorded | This leaf is encoder guidance. The encoder is png:Encoder and the writing is png:Encoding. OWL 2 DL does not order those steps as a class axiom. |
| `x13-png-decoders-and-viewers` | yes | P1 | encoded | `png:Decoder` |
| `introduction-9` | no | P1 | parent | |
| `13Decoders.Errors` | yes | P1 | encoded | `png:MalformedDatastream` |
| `x13-2-error-checking` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-3-security-considerations` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-4-privacy-considerations` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-5-chunking` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-6-pixel-dimensions` | yes | P1 | encoded | `png:PixelDimension` |
| `x13-7-text-chunk-processing` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-8-decompression` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-9-filtering` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-10-interlacing-and-progressive-display` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-11-truecolor-image-handling` | yes | P1 | encoded | `png:PngImage` |
| `x13-12-sample-depth-rescaling` | yes | P1 | encoded | `png:SampleDepth` |
| `x13-13-decoder-gamma-handling` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-14-decoder-color-handling` | yes | P1 | recorded | This leaf is decoder guidance. The decoder is png:Decoder and a failure situation is png:MalformedDatastream. OWL 2 DL does not order those steps as a class axiom. |
| `x13-15-background-color` | yes | P1 | encoded | `png:BkgdChunk` |
| `x13-16-alpha-channel-processing` | yes | P1 | encoded | `png:AlphaSample` |
| `x13-17-histogram-and-suggested-palette-usage` | yes | P1 | encoded | `png:HistChunk` |
| `x14-editors` | no | P5 | parent | |
| `x14-1-additional-chunk-types` | yes | P5 | recorded | Additional chunk types stay in png:pngExtensions. This leaf does not define a type code, so no further chunk class is declared. |
| `x14-2-behavior-of-png-editors` | yes | P5 | encoded | `png:Editor` |
| `x14-3-ordering-of-chunks` | no | P5 | parent | |
| `x14-3-1-ordering-of-critical-chunks` | yes | P5 | encoded | `png:ChunkOrderingConstraint` |
| `x14-3-2-ordering-of-ancillary-chunks` | yes | P5 | encoded | `png:ChunkOrderingConstraint` |
| `x15-conformance` | no | P5 | parent | |
| `x15-1-conformance` | yes | P5 | encoded | `png:ConformantDatastream` |
| `x15-2-introduction` | no | P5 | parent | |
| `x15-2-1-objectives` | yes | P5 | recorded | This leaf states objectives. The conformance conditions are png:ConformantDatastream, png:ConformantEncoder, png:ConformantDecoder, and png:ConformantEditor. The objectives add no further condition. |
| `x15-2-2-scope` | yes | P5 | recorded | This leaf bounds the conformance clause. The conditions are the four conformant roles. The scope sentence adds no further class. |
| `x15-3-conformance-conditions` | no | P5 | parent | |
| `x15-3-1-conformance-of-png-datastreams` | yes | P5 | encoded | `png:ConformantDatastream` |
| `x15-3-2-conformance-of-png-encoders` | yes | P5 | encoded | `png:ConformantEncoder` |
| `x15-3-3-conformance-of-png-decoders` | yes | P5 | encoded | `png:ConformantDecoder` |
| `x15-3-4-conformance-of-png-editors` | yes | P5 | encoded | `png:ConformantEditor` |
| `IANA-registrations` | no | P1 | parent | |
| `A-Media-type` | yes | P5 | encoded | `png:imagePng` |
| `a-2-image-apng` | yes | P5 | encoded | `png:imageApng` |
| `newchunks` | yes | P1 | recorded | This annex is guidance for private type codes. png:PrivateChunk is the case bit. The annex does not assign a type code, so no further chunk class is declared. |
| `gammachromaticity` | yes | P1 | recorded | Chromaticity and gamma values are png:ChrmChunk and png:GamaChunk. The annex walks numeric examples. OWL 2 DL does not state those examples as a class axiom. |
| `samplecrc` | yes | P1 | recorded | The checksum value is png:ChunkChecksum. This annex is a sample byte procedure. OWL 2 DL does not state that procedure as a class axiom. |
| `onlineresources` | no | P1 | parent | |
| `introduction-10` | yes | P1 | recorded | This heading introduces online pointers. It defines no datastream construct. |
| `e-1-icc-profile-specifications` | yes | P1 | recorded | This leaf points at an external site or document. It defines no datastream construct. The publication is png:thirdEdition. |
| `e-2-png-web-site` | yes | P1 | recorded | This leaf points at an external site or document. It defines no datastream construct. The publication is png:thirdEdition. |
| `e-3-sample-implementation-and-test-images` | yes | P1 | recorded | This leaf points at an external site or document. It defines no datastream construct. The publication is png:thirdEdition. |
| `f-changes` | no | P1 | parent | |
| `changes-20250515` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `changes-20250313` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `changes-20250121/` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `changes-20240718` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `changes-20230921` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `changes-20230720` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `changes-20221025` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `changes-20031110` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `f-8-changes-between-first-and-second-editions` | yes | P1 | recorded | This leaf is publication history. The edition in force is the 24 June 2025 recommendation, individual png:thirdEdition. The history does not add a class. |
| `g-references` | no | P1 | parent | |
| `g-1-normative-references` | yes | P1 | encoded | `png:PngSpecification` |
| `g-2-informative-references` | yes | P1 | recorded | This leaf lists informative documents. Each one is a citation individual in ontology/references.ttl. None of them is a class. |
