# Digital Forensics: Known File Signatures by Header Bytes
## Images
| File Type | Hex Signature | Meaning |
|---|---|---|
| JPEG | FF D8 FF | Standard JPEG |
| PNG | 89 50 4E 47 0D 0A 1A 0A | PNG format |
| GIF87a | 47 49 46 38 37 61 | GIF 87a |
| GIF89a | 47 49 46 38 39 61 | GIF 89a |
| BMP | 42 4D | Bitmap |
| TIFF (LE) | 49 49 2A 00 | Little Endian |
| TIFF (BE) | 4D 4D 00 2A | Big Endian |
| WebP | 52 49 46 46 | RIFF-based WebP |
| ICO | 00 00 01 00 | Windows Icon |

## Archive & Compression Formats
| File Type | Hex Signature | Meaning |
|---|---|---|
| ZIP | 50 4B 03 04 | PK ZIP |
| RAR (v1) | 52 61 72 21 | RAR! |
| RAR (v5) | 52 61 72 21 1A 07 01 00 | RAR 5.x |
| 7ZIP | 37 7A BC AF 27 1C | 7-zip |
| GZIP | 1F 8B 08 | GZIP |
| BZIP2 | 42 5A 68 | “BZh” |
| CAB | 4D 53 43 46 | Microsoft Cabinet |

## Document Formats
| File Type | Hex Signature | Meaning |
|---|---|---|
| PDF | 25 50 44 46 2D | %PDF- |
| DOC (old) | D0 CF 11 E0 A1 B1 1A E1 | Office 97–2003 |
| DOCX/XLSX/PPTX | 50 4B 03 04 | Actually ZIP container |
| RTF | 7B 5C 72 74 66 | {\rtf |
| PostScript | 25 21 50 53 | %!PS |

## Audio & Video Formats
| File Type | Hex Signature | Meaning |
|---|---|---|
| MP3 (ID3) | 49 44 33 | ID3 tag |
| MP3 (raw) | FF FB / FF F3 | MP3 frame |
| WAV | 52 49 46 46 | RIFF header |
| AVI | 52 49 46 46 | RIFF (AVI) |
| MP4 | 66 74 79 70 | “ftyp” box |
| FLAC | 66 4C 61 43 | fLaC |
| MIDI | 4D 54 68 64 | MThd |

## Executable Formats
| File Type | Hex Signature | Meaning |
|---|---|---|
| ELF | 7F 45 4C 46 | Linux executables |
| PE (EXE/DLL) | 4D 5A | MZ header |
| COM (DOS) | E9 | Legacy COM |
| Java Class | CA FE BA BE | Java class |
| Mach-O (MacOS) | FE ED FA CE / CE FA ED FE / CF FA ED FE | Mach-O binaries |

## Security & Certificates
| File Type | Hex Signature | Meaning |
|---|---|---|
| DER Certificate | 30 82 | ASN.1 DER |
| PEM | ASCII: -----BEGIN | Pem text format |
| PGP | 99 | Binary PGP key |

## Network & Capture
| File Type | Hex Signature | Meaning |
|---|---|---|
| PCAP | D4 C3 B2 A1 | Original pcap |
| PCAP-NG | 0A 0D 0D 0A | New format |

## Databases & Misc
| File Type | Hex Signature | Meaning |
|---|---|---|
| SQLite | 53 51 4C 69 74 65 20 | “SQLite ” |
| Python .pyc | 42 0D 0D 0A (varies) | Version dependent |



