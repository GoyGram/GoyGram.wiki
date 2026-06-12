# GoyGram Wiki

## Getting Started
- [Home](Home)
- [Quick Start: Bot API](Quick-Start-Bot-API)
- [Quick Start: MTProto Userbot](Quick-Start-MTProto-Userbot)
- [Installation](Installation)
- [Migration Guide](Migration-Guide)

## Core Architecture
- [Architecture Overview](Architecture-Overview)
- [Split-Brain Design](Split-Brain-Design)
- [Rust Extension Core](Rust-Extension-Core)
- [Event Bus System](Event-Bus-System)
- [Dispatcher & Handler Pipeline](Dispatcher-and-Handler-Pipeline)
- [Dynamic Method Resolution](Dynamic-Method-Resolution)
- [Transport Selection Logic](Transport-Selection-Logic)
- [Type System](Type-System)
- [FSM State Machine](FSM-State-Machine)
- [StopPropagation](StopPropagation)

## Networking
- [Bot API Transport](Bot-API-Transport)
- [MTProto Transport](MTProto-Transport)
- [MTProto Encryption (AES-IGE)](MTProto-Encryption-AES-IGE)
- [DH Key Exchange](DH-Key-Exchange)
- [MTProto Message Format](MTProto-Message-Format)
- [DC Routing System](DC-Routing-System)
- [Proxy Support](Proxy-Support)
- [Connection Lifecycle](Connection-Lifecycle)

## Authentication & Security
- [Session Vault (AES-256-GCM)](Session-Vault-AES-256-GCM)
- [Interactive Auth Flow](Interactive-Auth-Flow)
- [Phone Number Login](Phone-Number-Login)
- [QR Code Login](QR-Code-Login)
- [2FA / SRP Password](2FA-SRP-Password)
- [Session Migration (.session → .vault)](Session-Migration)
- [Memory Zeroize Strategy](Memory-Zeroize-Strategy)
- [Vault Key Derivation](Vault-Key-Derivation)

## Client API Reference
- [GoyGram Client – Full Reference](Client-Full-Reference)
- [Message Handling](Message-Handling)
- [Callback Query Handling](Callback-Query-Handling)
- [Poll Handling](Poll-Handling)
- [Member/Admin Events](Member-Admin-Events)
- [Command System](Command-System)
- [Filter System](Filter-System)
- [Keyboard System](Keyboard-System)
- [HTML Parsing to MTProto Entities](HTML-to-MTProto-Entities)

## Bot API Layer
- [Bot API Methods](Bot-API-Methods)
- [Bot API Types](Bot-API-Types)
- [Bot API Dynamic Dispatch](Bot-API-Dynamic-Dispatch)
- [Webhook Management](Webhook-Management)

## MTProto Layer
- [MTProto Actions Reference](MTProto-Actions-Reference)
- [MTProto Raw Calls](MTProto-Raw-Calls)
- [Peer Resolution](Peer-Resolution)
- [Channel Management](Channel-Management)
- [Forum/Topic Management](Forum-Topic-Management)

## Advanced
- [Multi-Session Architecture](Multi-Session-Architecture)
- [Error Handling](Error-Handling)
- [Logging System](Logging-System)
- [Developer Tooling](Developer-Tooling)
- [Code Generation Tools](Code-Generation-Tools)
- [CI/CD Pipeline](CI-CD-Pipeline)

## Configuration Models
- [AppCfg / BotCfg / MtCfg](AppCfg-BotCfg-MtCfg)
- [Transport Interfaces](Transport-Interfaces)

## Event Objects
- [MsgObj Reference](MsgObj-Reference)
- [CbObj Reference](CbObj-Reference)
- [MemberObj Reference](MemberObj-Reference)
- [PollObj Reference](PollObj-Reference)

## Internals
- [MTCodec – TL Codec](MTCodec-TL-Codec)
- [RSA Public Key Registry](RSA-Public-Key-Registry)
- [Intermediate Transport Format](Intermediate-Transport-Format)
- [TL Schema Generator](TL-Schema-Generator)
- [Bot API Code Generator](Bot-API-Code-Generator)
- [Vault Wire Format](Vault-Wire-Format)
- [Proxy URL Parsing](Proxy-URL-Parsing)
