# Reference
## Auth
<details><summary><code>client.auth.<a href="src/murf/auth/client.py#L26-L50">generate_token</a>() -> AuthTokenResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a short-lived auth token for authenticating Text to Speech requests from client-side code, without exposing your API key. Speech to Text does not accept auth tokens; authenticate it with your API key from a server.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.auth.generate_token()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TextToSpeech
<details><summary><code>client.text_to_speech.<a href="src/murf/text_to_speech/client.py#L31-L159">generate</a>(...) -> GenerateSpeechResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a url to the generated audio file along with other associated properties. Enterprise plans can set `encodedAsBase64` to `true` to receive the audio inline with no object storage or retention; see [Enterprise](/api/docs/enterprise).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.text_to_speech.generate(
    locale="en-US",
    text="Hi, How are you doing today?",
    voice_id="Natalie",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**text:** `str` — The text that is to be synthesised. e.g. 'Hello there [pause 1s] friend'
    
</dd>
</dl>

<dl>
<dd>

**voice_id:** `str` — Use the GET /v1/speech/voices API to find supported voiceIds. You can use either the voiceId (e.g. en-US-natalie) or just the voice actor's name (e.g. natalie).
    
</dd>
</dl>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**audio_duration:** `typing.Optional[float]` — This parameter allows specifying the duration (in seconds) for the generated audio. If the value is 0, this parameter will be ignored. Only available for Gen3 model.
    
</dd>
</dl>

<dl>
<dd>

**channel_type:** `typing.Optional[str]` — Valid values: STEREO, MONO
    
</dd>
</dl>

<dl>
<dd>

**encode_as_base_64:** `typing.Optional[bool]` — Set to true to receive audio in response as a Base64 encoded string instead of a url. This enables zero retention of audio data on Murf's servers.
    
</dd>
</dl>

<dl>
<dd>

**format:** `typing.Optional[str]` — Format of the generated audio file. Valid values: MP3, WAV, FLAC, ALAW, ULAW, PCM, OGG
    
</dd>
</dl>

<dl>
<dd>

**model_version:** `typing.Optional[str]` — Valid values: GEN3. Audio will be generated using the new and advanced GEN3 model. Outputs from GEN3 sound more natural and high-quality compared to earlier models.
    
</dd>
</dl>

<dl>
<dd>

**multi_native_locale:** `typing.Optional[str]` 

This field is superseded by `locale` field. Please migrate to `locale` field to ensure compatibility with future API versions.

Specifies the language for the generated audio, enabling a voice to speak in multiple languages natively. Only available in the Gen3 model.
Valid values: "en-US", "en-UK", "es-ES", etc. Use the GET /v1/speech/voices endpoint to retrieve the list of available voices and languages.
    
</dd>
</dl>

<dl>
<dd>

**locale:** `typing.Optional[str]` 

Specifies the language for the generated audio, enabling a voice to speak in multiple languages natively.
Valid values: "en-US", "en-UK", "es-ES", etc. Use the GET /v1/speech/voices endpoint to retrieve the list of available voices and languages.
    
</dd>
</dl>

<dl>
<dd>

**pitch:** `typing.Optional[int]` — Pitch of the voiceover
    
</dd>
</dl>

<dl>
<dd>

**pronunciation_dictionary:** `typing.Optional[typing.Dict[str, PronunciationDetail]]` 

Custom pronunciations for words in `text`. Each key is a word as it appears in the text. Each value has a `type` and a `pronunciation`: `IPA` with the IPA written without quotes or slashes ("laɪv"), or `SAY_AS` with the words to say instead ("two thousand and ten"). An entry applies every time its word appears in the request.

Example:
pronunciation_dictionary={
    "live": { "type": "IPA", "pronunciation": "laɪv" },
    "2010": { "type": "SAY_AS", "pronunciation": "two thousand and ten" }
}
    
</dd>
</dl>

<dl>
<dd>

**rate:** `typing.Optional[int]` — Speed of the voiceover
    
</dd>
</dl>

<dl>
<dd>

**sample_rate:** `typing.Optional[float]` — Valid values are 8000, 24000, 44100, 48000
    
</dd>
</dl>

<dl>
<dd>

**style:** `typing.Optional[str]` — The voice style to be used for voiceover generation.
    
</dd>
</dl>

<dl>
<dd>

**variation:** `typing.Optional[int]` — Higher values will add more variation in terms of Pause, Pitch, and Speed to the voice. Only available for Gen3 model.
    
</dd>
</dl>

<dl>
<dd>

**word_durations_as_original_text:** `typing.Optional[bool]` — If set to true, the word durations in response will return words as the original input text. (English only)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.text_to_speech.<a href="src/murf/text_to_speech/client.py#L161-L310">stream</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Synthesize speech with ultra-low latency over a streaming connection.
Choose the `Base URL` from the URL dropdown (Global URL or a pinned Region)

**Note**: Global URL auto-routes to the nearest region.
| Region         | URL                                       | Default Concurrency |
| ------------------------- | ---------------------------------------------- | -------------------- |
| Global (Routes to the nearest server) | `https://global.api.murf.ai/v1/speech/stream`     | Region specific concurrency |
| US-East                   | `https://us-east.api.murf.ai/v1/speech/stream`    | 5 |
| US-West                   | `https://us-west.api.murf.ai/v1/speech/stream`    | 2 |
| India                     | `https://in.api.murf.ai/v1/speech/stream`         | 2 |
| Canada                    | `https://ca.api.murf.ai/v1/speech/stream`         | 2 |
| South Korea               | `https://kr.api.murf.ai/v1/speech/stream`         | 2 |
| UAE                       | `https://me.api.murf.ai/v1/speech/stream`         | 2 |
| Japan                     | `https://jp.api.murf.ai/v1/speech/stream`         | 2 |
| Australia                 | `https://au.api.murf.ai/v1/speech/stream`         | 2 |
| EU (Central)              | `https://eu-central.api.murf.ai/v1/speech/stream` | 2 |
| UK                        | `https://uk.api.murf.ai/v1/speech/stream`         | 2 |
| South America (São Paulo) | `https://sa-east.api.murf.ai/v1/speech/stream`    | 2 |

Falcon 2.1 also runs in your own infrastructure; see [On-premise deployment](/api/docs/on-premise/overview). To pin processing to one region, see [Data residency](/api/docs/data-residency).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.text_to_speech.stream(
    locale="en-US",
    text="Hi, How are you doing today?",
    voice_id="Gordon",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**text:** `str` 

The text to speak, for example `Hello there, friend.`

To control how a word is pronounced, replace it with its IPA, wrapped in forward slashes and double quotes:

```text
Welcome to "/mɜːrf/".
```

In a raw JSON body, escape the quotes: `\"/mɜːrf/\"`. To apply the same pronunciation every time a word appears, use `pronunciationDictionary` instead. Learn more in [Pronunciations](/api/docs/text-to-speech/speech-customization#pronunciations).
    
</dd>
</dl>

<dl>
<dd>

**voice_id:** `str` — Use the GET /v1/speech/voices API to find supported voiceIds. You can use either the voiceId (e.g. en-US-natalie) or just the voice actor's name (e.g. natalie).
    
</dd>
</dl>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[typing.Literal]` — The model to use for audio output. Valid values: falcon-2.1. The earlier identifiers falcon-2, falcon2 and FALCON are still accepted and use Falcon 2.1.
    
</dd>
</dl>

<dl>
<dd>

**channel_type:** `typing.Optional[str]` — Valid values: STEREO, MONO
    
</dd>
</dl>

<dl>
<dd>

**format:** `typing.Optional[str]` — Format of the generated audio file.Valid values: MP3, FLAC, WAV, ALAW, ULAW, OGG, PCM
    
</dd>
</dl>

<dl>
<dd>

**multi_native_locale:** `typing.Optional[str]` 

This field is superseded by `locale` field. Please migrate to `locale` field to ensure compatibility with future API versions.

Specifies the language for the generated audio, enabling a voice to speak in multiple languages natively.
Valid values: "en-US", "en-UK", "es-ES", etc. Use the GET /v1/speech/voices endpoint to retrieve the list of available voices and languages.
    
</dd>
</dl>

<dl>
<dd>

**locale:** `typing.Optional[str]` 

Specifies the language for the generated audio, enabling a voice to speak in multiple languages natively.
Valid values: "en-US", "en-UK", "es-ES", etc. Use the GET /v1/speech/voices endpoint to retrieve the list of available voices and languages.
    
</dd>
</dl>

<dl>
<dd>

**pitch:** `typing.Optional[int]` — Pitch of the voiceover
    
</dd>
</dl>

<dl>
<dd>

**pronunciation_dictionary:** `typing.Optional[typing.Dict[str, PronunciationDetail]]` 

Custom pronunciations for words in `text`. Each key is a word as it appears in the text. Each value has a `type` and a `pronunciation`:

- `IPA`: the IPA written without quotes or slashes, for example `laɪv`.
- `SAY_AS`: the words to say instead, for example `two thousand and ten`.

An entry applies every time its word appears in the request.

Example:

```json
{
  "live": { "type": "IPA", "pronunciation": "laɪv" },
  "2010": { "type": "SAY_AS", "pronunciation": "two thousand and ten" }
}
```
    
</dd>
</dl>

<dl>
<dd>

**rate:** `typing.Optional[int]` — Speed of the voiceover
    
</dd>
</dl>

<dl>
<dd>

**sample_rate:** `typing.Optional[float]` — Valid values are 8000, 16000, 24000, 44100, 48000. Defaults to 24000.
    
</dd>
</dl>

<dl>
<dd>

**style:** `typing.Optional[str]` — The voice style to be used for voiceover generation. Falcon 2.1's style is Conversational.
    
</dd>
</dl>

<dl>
<dd>

**volume_offset:** `typing.Optional[int]` — Adjusts loudness relative to the model's default output, from -50 to 50. Positive values increase level; negative values decrease it; 0 leaves audio as generated. Values outside the range are clamped to the nearest limit.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.text_to_speech.<a href="src/murf/text_to_speech/client.py#L312-L345">get_voices</a>(...) -> typing.List[ApiVoice]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of available voices for respective models or endpoints. Pass `model=falcon-2.1` for Falcon 2.1 (streaming) voices, or `model=gen3` for Gen 3 (synthesis) voices.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.text_to_speech.get_voices(
    model="falcon-2.1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**model:** `str` — Use `falcon-2.1` for Falcon 2.1 (streaming) voices, or `gen3` for Gen 3 (synthesis) voices. Valid values: falcon-2.1, gen3
    
</dd>
</dl>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## VoiceCloning
<details><summary><code>client.voice_cloning.<a href="src/murf/voice_cloning/client.py#L32-L91">create</a>(...) -> CreateVoiceCloneResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a zero-shot cloned voice from a multipart audio upload (tag, audio, and consentAudio) or a JSON body with publicly reachable URLs (tag, audioUrl, and consentAudioUrl). The consent recording is the speaker reading: "This is my own voice, and I consent to Murf using this recording to create an AI clone of my voice." It is required unless consent verification has been waived for the workspace. Pass an optional displayName to name the cloned voice; when it is omitted or empty the tag value is used as the display name. Returns a requestId (along with responseCode / responseMessage). Poll GET /v1/speech/voice-clone-creation-status/{requestId} until status is COMPLETED or FAILED. A consent statement that does not match, a different speaker, a verification error, a voice sample outside 10 seconds to 2 minutes, or a sample rate below 24 kHz is reported as FAILED on that poll.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.voice_cloning.create(
    tag="my-voice",
    display_name="My Voice",
    audio_url="https://example.com/reference.wav",
    consent_audio_url="https://example.com/consent.wav",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**tag:** `str` — Unique identifier for the cloned voice. Mandatory. Use it to reference the voice and for any bookkeeping or grouping purposes of your own.
    
</dd>
</dl>

<dl>
<dd>

**audio_url:** `str` — Publicly reachable http(s) URL of the voice sample. Required for JSON create; omit when uploading multipart audio. Same constraints as multipart audio: WAV, MP3, or FLAC; 10 seconds to 2 minutes, checked while processing and reported on the status poll; max 40 MB; sample rate at least 24 kHz. The URL path must include a supported file extension (for example .wav).
    
</dd>
</dl>

<dl>
<dd>

**consent_audio_url:** `str` — Publicly reachable http(s) URL of the consent recording. The speaker reads: "This is my own voice, and I consent to Murf using this recording to create an AI clone of my voice." Required for JSON create unless consent verification has been waived for the workspace. Omit when uploading multipart consentAudio. WAV, MP3, or FLAC. Max 5 MB. The URL path must include a supported file extension (for example .wav).
    
</dd>
</dl>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `typing.Optional[str]` — Optional display name for the cloned voice. If omitted or empty, the tag value is used as the display name.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.voice_cloning.<a href="src/murf/voice_cloning/client.py#L93-L130">get_creation_status</a>(...) -> VoiceCloneCreationStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Poll after POST /v1/speech/voices/create until status is COMPLETED or FAILED. When COMPLETED, the response includes voiceId (prefix cln_). When FAILED, branch on errorCode. errorMessage is human-readable and may be reworded, so do not parse it. Status records are kept for 3 days.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.voice_cloning.get_creation_status(
    request_id="requestId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_id:** `str` — Id returned by POST /v1/speech/voices/create. Use it to poll until status is COMPLETED or FAILED.
    
</dd>
</dl>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.voice_cloning.<a href="src/murf/voice_cloning/client.py#L132-L160">list</a>(...) -> typing.List[ApiClonedVoice]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns synthesis-ready cloned voices for your workspace. Each item includes voiceId (prefix cln_), displayName, tag, and createdAt. These voices are supported on Falcon streaming only (model: falcon-2.1).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.voice_cloning.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.voice_cloning.<a href="src/murf/voice_cloning/client.py#L162-L199">delete</a>(...) -> CommonBaseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a cloned voice from your workspace.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.voice_cloning.delete(
    voice_id="voiceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**voice_id:** `str` — Cloned voice id returned when creation status is COMPLETED (prefix cln_).
    
</dd>
</dl>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Text
<details><summary><code>client.text.<a href="src/murf/text/client.py#L29-L71">translate</a>(...) -> MurfApiTranslationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.text.translate(
    target_language="es-ES",
    texts=[
        "Hello, world.",
        "How are you?"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**target_language:** `str` — The language code for the target translation
    
</dd>
</dl>

<dl>
<dd>

**texts:** `typing.List[str]` — List of texts to translate
    
</dd>
</dl>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## VoiceChanger
<details><summary><code>client.voice_changer.<a href="src/murf/voice_changer/client.py#L30-L153">convert</a>(...) -> SpeechToSpeechResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a url to the generated audio file along with other associated properties.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.voice_changer.convert(
    file="example_file",
    voice_id="voice_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**voice_id:** `str` — Use the GET /v1/speech/voices API to find supported voiceIds. You can use either the voiceId (e.g. en-US-natalie) or just the voice actor's name (e.g. natalie).
    
</dd>
</dl>

<dl>
<dd>

**token:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**audio_duration:** `typing.Optional[float]` — This parameter allows specifying the duration (in seconds) for the generated audio. If the value is 0, this parameter will be ignored. Only available for Gen3 model.
    
</dd>
</dl>

<dl>
<dd>

**channel_type:** `typing.Optional[str]` — Valid values: STEREO, MONO
    
</dd>
</dl>

<dl>
<dd>

**encode_output_as_base_64:** `typing.Optional[bool]` — Set to true to receive audio in response as a Base64 encoded string along with a url.
    
</dd>
</dl>

<dl>
<dd>

**file:** `typing.Optional[core.File]` — The file to upload
    
</dd>
</dl>

<dl>
<dd>

**file_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**format:** `typing.Optional[str]` — Format of the generated audio file. Valid values: MP3, WAV, FLAC, ALAW, ULAW
    
</dd>
</dl>

<dl>
<dd>

**multi_native_locale:** `typing.Optional[str]` 

Specifies the language for the generated audio, enabling a voice to speak in multiple languages natively. Only available in the Gen3 model.
Valid values: "en-US", "en-UK", "es-ES", etc.

Use the GET /v1/speech/voices endpoint to retrieve the list of available voices and languages.
    
</dd>
</dl>

<dl>
<dd>

**pitch:** `typing.Optional[int]` — Pitch of the voiceover
    
</dd>
</dl>

<dl>
<dd>

**rate:** `typing.Optional[int]` — Speed of the voiceover
    
</dd>
</dl>

<dl>
<dd>

**retain_accent:** `typing.Optional[bool]` — Set to true to retain the original accent of the speaker during voice generation.
    
</dd>
</dl>

<dl>
<dd>

**retain_prosody:** `typing.Optional[bool]` — Indicates whether to retain the original prosody (intonation, rhythm, and stress) of the input voice in the generated output.
    
</dd>
</dl>

<dl>
<dd>

**return_transcription:** `typing.Optional[bool]` — Set to true to include a textual transcription of the generated audio in the response.
    
</dd>
</dl>

<dl>
<dd>

**sample_rate:** `typing.Optional[float]` — Valid values are 8000, 24000, 44100, 48000
    
</dd>
</dl>

<dl>
<dd>

**style:** `typing.Optional[str]` — The voice style to be used for voiceover generation.
    
</dd>
</dl>

<dl>
<dd>

**transcription:** `typing.Optional[str]` — This parameter allows specifying a transcription of the audio clip, which will then be used as input for the voice changer
    
</dd>
</dl>

<dl>
<dd>

**variation:** `typing.Optional[int]` — Higher values will add more variation in terms of Pause, Pitch, and Speed to the voice. Only available for Gen3 model.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SpeechToText
<details><summary><code>client.speech_to_text.<a href="src/murf/speech_to_text/client.py#L35-L145">create_transcription</a>(...) -> SpeechToTextSyncResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Upload one audio file and transcribe it with Finch. Send finch_indic_1.0 to https://in.api.murf.ai and finch_global_1.0 to https://us-east.api.murf.ai. Returns 200 with the transcript, or 202 when webhook is true. Set diarize to true to label speakers; see [Speaker diarization](/api/docs/speech-to-text/file-transcription#speaker-diarization). See [File transcription](/api/docs/speech-to-text/file-transcription) for [webhooks](/api/docs/speech-to-text/file-transcription#webhook) and [polling](/api/docs/speech-to-text/file-transcription#polling). For live audio, see [Streaming](/api/docs/speech-to-text/streaming). Finch also runs in your own AWS account as a SageMaker endpoint; see [Finch on AWS Marketplace](/api/docs/on-premise/aws-marketplace-finch). With zero retention, the uploaded audio is kept only while the file is processed and is deleted within 24 hours; see [Zero data retention](/api/docs/speech-to-text/streaming#zero-data-retention).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.speech_to_text.create_transcription(
    file="example_file",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**file:** `core.File` — Audio file. WAV, FLAC, or OGG (Vorbis or Opus). M4A, AAC, MP4, and WebM cannot be decoded. Stereo is mixed down to mono and the audio is resampled to 16 kHz. Maximum upload 1 GB. Maximum audio length 3600 seconds.
    
</dd>
</dl>

<dl>
<dd>

**model:** `typing.Optional[CreateTranscriptionRequestModel]` — Required, unless model_id is sent. finch_indic_1.0 on in.api.murf.ai, or finch_global_1.0 on us-east.api.murf.ai.
    
</dd>
</dl>

<dl>
<dd>

**model_id:** `typing.Optional[CreateTranscriptionRequestModelId]` — Alias for model.
    
</dd>
</dl>

<dl>
<dd>

**language_code:** `typing.Optional[str]` — A language tag for the model, such as hi or en_IN, or a comma-separated list such as hi,ta to detect only among those languages. Omit it, or send auto, to detect the language.
    
</dd>
</dl>

<dl>
<dd>

**keyterms:** `typing.Optional[typing.List[str]]` — Phrases to boost. Repeat the form field once per phrase. There is no strength setting.
    
</dd>
</dl>

<dl>
<dd>

**timestamps_granularity:** `typing.Optional[CreateTranscriptionRequestTimestampsGranularity]` — word includes words. none omits words.
    
</dd>
</dl>

<dl>
<dd>

**mode:** `typing.Optional[CreateTranscriptionRequestMode]` — Script for Finch-Indic output. Omitted, Hindi is code-mixed and English words are written in Latin script; other Indic languages stay in their own script. native writes all Hindi in Devanagari, with English words transliterated. romanized writes every Indic-script word in Latin letters. Any other value returns 400 with mode must be native or romanized.
    
</dd>
</dl>

<dl>
<dd>

**bvc:** `typing.Optional[bool]` — True removes background voices before transcription. Adds about 3 to 4 minutes of processing per hour of audio. If the enhancement pool is busy, the file is transcribed without it. Included in the Speech to Text price. Cannot be combined with diarize (400, detail: diarize and bvc cannot be combined).
    
</dd>
</dl>

<dl>
<dd>

**diarize:** `typing.Optional[bool]` — True labels every word with its speaker and adds utterances. Word timestamps are always returned, even if timestamps_granularity is none. true, 1, yes and on turn it on. Any other value means false and is not an error. Cannot be combined with bvc (400).
    
</dd>
</dl>

<dl>
<dd>

**num_speakers:** `typing.Optional[int]` — With diarize: the number of speakers, from 1 to 32, when you know it. Extra voices are merged into the most similar speaker. 1 labels everything speaker_0. Cannot be combined with min_speakers or max_speakers (400). Ignored when diarize is false. A non-integer returns 400 with num_speakers must be an integer. A value outside 1 to 32 returns 400 with num_speakers must be between 1 and 32.
    
</dd>
</dl>

<dl>
<dd>

**min_speakers:** `typing.Optional[int]` — With diarize: at least this many speakers, from 1 to 32. Only has an effect above 8 speakers. Must not exceed max_speakers (400, detail: min_speakers cannot exceed max_speakers). Ignored when diarize is false. A non-integer returns 400 with min_speakers must be an integer. A value outside 1 to 32 returns 400 with min_speakers must be between 1 and 32.
    
</dd>
</dl>

<dl>
<dd>

**max_speakers:** `typing.Optional[int]` — With diarize: at most this many speakers, from 1 to 32. Must not be below min_speakers (400). Ignored when diarize is false. A non-integer returns 400 with max_speakers must be an integer. A value outside 1 to 32 returns 400 with max_speakers must be between 1 and 32.
    
</dd>
</dl>

<dl>
<dd>

**zero_retention:** `typing.Optional[bool]` — Workspace setting. A request cannot turn it off. When it is on, the uploaded audio is kept only while the file is processed and is deleted automatically, within 24 hours at most. It is never used for training. The transcript is kept for 24 hours so you can download it, then deleted.
    
</dd>
</dl>

<dl>
<dd>

**webhook:** `typing.Optional[bool]` — True returns 202 and delivers the result to webhook_url.
    
</dd>
</dl>

<dl>
<dd>

**webhook_url:** `typing.Optional[str]` — Required when webhook is true. Murf POSTs the result here. The request is not signed. Use a hard-to-guess URL.
    
</dd>
</dl>

<dl>
<dd>

**webhook_metadata:** `typing.Optional[str]` — A JSON string. Returned unchanged on the webhook.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.speech_to_text.<a href="src/murf/speech_to_text/client.py#L147-L178">get_transcription</a>(...) -> TranscriptionJob</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Poll a file transcription. Call the same host that accepted the upload. Only the API key that submitted the job can read it. Another key, including another key in the same account, returns 404. A missing key returns 401. The result is kept for 24 hours after the job finishes. Poll every few seconds at most, or every 10 to 30 seconds for a long file.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.speech_to_text.get_transcription(
    transcription_id="transcription_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transcription_id:** `str` — The transcription_id returned by the upload.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Dubbing Languages
<details><summary><code>client.dubbing.languages.<a href="src/murf/dubbing/languages/client.py#L27-L51">list_destination_languages</a>() -> typing.List[LocaleResponse]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.dubbing.languages.list_destination_languages()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dubbing.languages.<a href="src/murf/dubbing/languages/client.py#L53-L77">list_source_languages</a>() -> typing.List[SourceLocaleResponse]</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.dubbing.languages.list_source_languages()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Dubbing Jobs
<details><summary><code>client.dubbing.jobs.<a href="src/murf/dubbing/jobs/client.py#L33-L99">create</a>(...) -> ApiJobResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.dubbing.jobs.create(
    file="example_file",
    target_locales=[
        "target_locales"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**target_locales:** `typing.List[str]` — List of target locales
    
</dd>
</dl>

<dl>
<dd>

**file:** `typing.Optional[core.File]` — The file to upload
    
</dd>
</dl>

<dl>
<dd>

**file_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**source_locale:** `typing.Optional[str]` — Source locale
    
</dd>
</dl>

<dl>
<dd>

**webhook_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**file_name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**priority:** `typing.Optional[JobsCreateRequestPriority]` — Priority of the job. Allowed values: LOW, NORMAL, HIGH
    
</dd>
</dl>

<dl>
<dd>

**webhook_secret:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dubbing.jobs.<a href="src/murf/dubbing/jobs/client.py#L101-L162">create_with_project_id</a>(...) -> ApiJobResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.dubbing.jobs.create_with_project_id(
    file="example_file",
    project_id="project_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**project_id:** `str` — Your Project Id
    
</dd>
</dl>

<dl>
<dd>

**file:** `typing.Optional[core.File]` — The file to upload
    
</dd>
</dl>

<dl>
<dd>

**file_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**webhook_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**file_name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**priority:** `typing.Optional[JobsCreateWithProjectIdRequestPriority]` — Priority of the job. Allowed values: LOW, NORMAL, HIGH
    
</dd>
</dl>

<dl>
<dd>

**webhook_secret:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dubbing.jobs.<a href="src/murf/dubbing/jobs/client.py#L164-L192">get_status</a>(...) -> DubJobStatusResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.dubbing.jobs.get_status(
    job_id="job_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Dubbing Projects
<details><summary><code>client.dubbing.projects.<a href="src/murf/dubbing/projects/client.py#L31-L86">create</a>(...) -> ApiProjectResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.dubbing.projects.create(
    name="name",
    dubbing_type="AUTOMATED",
    target_locales=[
        "target_locales"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — Your Project Name
    
</dd>
</dl>

<dl>
<dd>

**dubbing_type:** `ApiCreateProjectRequestDubbingType` 
    
</dd>
</dl>

<dl>
<dd>

**target_locales:** `typing.List[str]` — List of target locales
    
</dd>
</dl>

<dl>
<dd>

**source_locale:** `typing.Optional[str]` — Source Locale
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dubbing.projects.<a href="src/murf/dubbing/projects/client.py#L88-L125">list</a>(...) -> GroupApiProjectResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.dubbing.projects.list(
    limit=1,
    next="next",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of Projects in response
    
</dd>
</dl>

<dl>
<dd>

**next:** `typing.Optional[str]` — Next Page Iterator
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.dubbing.projects.<a href="src/murf/dubbing/projects/client.py#L127-L163">update</a>(...) -> ApiProjectResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from murf import Murf
from murf.environment import MurfEnvironment

client = Murf(
    api_key="<api-key>",
    environment=MurfEnvironment.DEFAULT,
)

client.dubbing.projects.update(
    project_id="project_id",
    target_locales=[
        "target_locales"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**project_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**target_locales:** `typing.List[str]` — List of target locales
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

