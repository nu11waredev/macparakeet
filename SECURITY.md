# Security review notes

See the [upstream security information](https://github.com/moona3k/macparakeet/security) for moona3k/macparakeet.

- For provider changes, verify that local processing keeps recordings, transcripts, and selected text on device and that any remote provider request uses the user's selected configuration. Check that diagnostics omit provider credentials. See the [provider design](spec/adr/011-llm-cloud-and-local-providers.md) and [Keychain storage](Sources/MacParakeetCore/Licensing/KeychainKeyValueStore.swift).
- For transcript sharing changes, follow transcript content through the remote client and check which content is sent, which fields are logged, and how failures surface. See the [remote client](Sources/MacParakeetCore/Services/Sharing/ShareRemoteClient.swift) and [client tests](Tests/MacParakeetTests/Services/Sharing/ShareRemoteClientTests.swift).
