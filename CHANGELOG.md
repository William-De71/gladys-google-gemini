# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/). This file is generated at
each release from the Conventional Commits: do not edit it by hand.

## [0.1.2] - 2026-12-01

### Fixed

- send tool schemas again lighter when Gemini finds them too complex ([4eb1a0f](https://github.com/William-De71/gladys-google-gemini/commit/4eb1a0f60270b8cbb1088eaa1ebe4909ddbe7c48))

## [0.1.1] - 2026-11-30

### Fixed

- accept scene creation with conditions on Gemini ([85c8662](https://github.com/William-De71/gladys-google-gemini/commit/85c8662f25c997b78fcee45e6291f9cc0951bafb))

## [0.1.0] - 2026-11-02

### Added

- **ai:** the Gladys AI provider on Google Gemini (Gemini API, key from Google AI Studio): the chat and its tool calls, the intent router, the scene "ask the AI" action and the weekly digest
- **models:** Gemini 3.8 Flash, Gemini 4 Argon, Gemini 3.6 Flash, Gemini 3.5 Flash-Lite and Gemini 3.1 Flash-Lite, or any other Gemini model id; a chat model and a fast router model; thinking level for the chat model
- **thought signatures:** kept between the turns of a conversation, so Gemini keeps its reasoning across tool calls
- **scenes:** triggers when the assistant fails (key refused, billing or free tier, rate limit, model unavailable, API unreachable) and when it answers again
- **widgets:** requests and tokens of the day and of the month, tokens per day over 30 days, last answer and last error
- **configuration:** "Test the connection" button; connection status checked without spending tokens; requests sent with logging off (`store: false`)
- **i18n:** English, French, German and Spanish for the manifest, the runtime texts, the documentation and the README

[0.1.2]: https://github.com/William-De71/gladys-google-gemini/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/William-De71/gladys-google-gemini/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/William-De71/gladys-google-gemini/releases/tag/v0.1.0
