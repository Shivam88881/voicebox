# Graph Report - voicebox  (2026-05-02)

## Corpus Check
- 378 files · ~1,870,078 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 2628 nodes · 4595 edges · 62 communities detected
- Extraction: 67% EXTRACTED · 33% INFERRED · 0% AMBIGUOUS · INFERRED: 1516 edges (avg confidence: 0.59)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 1|Community 1]]
- [[_COMMUNITY_Community 2|Community 2]]
- [[_COMMUNITY_Community 3|Community 3]]
- [[_COMMUNITY_Community 4|Community 4]]
- [[_COMMUNITY_Community 5|Community 5]]
- [[_COMMUNITY_Community 6|Community 6]]
- [[_COMMUNITY_Community 7|Community 7]]
- [[_COMMUNITY_Community 8|Community 8]]
- [[_COMMUNITY_Community 9|Community 9]]
- [[_COMMUNITY_Community 10|Community 10]]
- [[_COMMUNITY_Community 11|Community 11]]
- [[_COMMUNITY_Community 12|Community 12]]
- [[_COMMUNITY_Community 13|Community 13]]
- [[_COMMUNITY_Community 14|Community 14]]
- [[_COMMUNITY_Community 15|Community 15]]
- [[_COMMUNITY_Community 16|Community 16]]
- [[_COMMUNITY_Community 17|Community 17]]
- [[_COMMUNITY_Community 18|Community 18]]
- [[_COMMUNITY_Community 19|Community 19]]
- [[_COMMUNITY_Community 20|Community 20]]
- [[_COMMUNITY_Community 21|Community 21]]
- [[_COMMUNITY_Community 22|Community 22]]
- [[_COMMUNITY_Community 23|Community 23]]
- [[_COMMUNITY_Community 25|Community 25]]
- [[_COMMUNITY_Community 26|Community 26]]
- [[_COMMUNITY_Community 27|Community 27]]
- [[_COMMUNITY_Community 29|Community 29]]
- [[_COMMUNITY_Community 30|Community 30]]
- [[_COMMUNITY_Community 31|Community 31]]
- [[_COMMUNITY_Community 32|Community 32]]
- [[_COMMUNITY_Community 33|Community 33]]
- [[_COMMUNITY_Community 34|Community 34]]
- [[_COMMUNITY_Community 35|Community 35]]
- [[_COMMUNITY_Community 36|Community 36]]
- [[_COMMUNITY_Community 37|Community 37]]
- [[_COMMUNITY_Community 38|Community 38]]
- [[_COMMUNITY_Community 39|Community 39]]
- [[_COMMUNITY_Community 40|Community 40]]
- [[_COMMUNITY_Community 41|Community 41]]
- [[_COMMUNITY_Community 43|Community 43]]
- [[_COMMUNITY_Community 45|Community 45]]
- [[_COMMUNITY_Community 46|Community 46]]
- [[_COMMUNITY_Community 47|Community 47]]
- [[_COMMUNITY_Community 48|Community 48]]
- [[_COMMUNITY_Community 49|Community 49]]
- [[_COMMUNITY_Community 50|Community 50]]
- [[_COMMUNITY_Community 51|Community 51]]
- [[_COMMUNITY_Community 52|Community 52]]
- [[_COMMUNITY_Community 54|Community 54]]
- [[_COMMUNITY_Community 62|Community 62]]
- [[_COMMUNITY_Community 64|Community 64]]
- [[_COMMUNITY_Community 66|Community 66]]
- [[_COMMUNITY_Community 73|Community 73]]
- [[_COMMUNITY_Community 74|Community 74]]
- [[_COMMUNITY_Community 75|Community 75]]
- [[_COMMUNITY_Community 111|Community 111]]
- [[_COMMUNITY_Community 112|Community 112]]
- [[_COMMUNITY_Community 113|Community 113]]
- [[_COMMUNITY_Community 114|Community 114]]
- [[_COMMUNITY_Community 219|Community 219]]
- [[_COMMUNITY_Community 249|Community 249]]

## God Nodes (most connected - your core abstractions)
1. `ApiClient` - 100 edges
2. `KokoroTTSBackend` - 58 edges
3. `ChatterboxTTSBackend` - 57 edges
4. `ChatterboxTurboTTSBackend` - 57 edges
5. `HumeTadaBackend` - 57 edges
6. `LuxTTSBackend` - 57 edges
7. `PyTorchTTSBackend` - 57 edges
8. `QwenCustomVoiceBackend` - 57 edges
9. `MLXTTSBackend` - 56 edges
10. `PyTorchQwenLLMBackend` - 56 edges

## Surprising Connections (you probably didn't know these)
- `FastAPI application factory, middleware, and lifecycle events.` --uses--> `ClientIdMiddleware`  [INFERRED]
  backend\app.py → backend\mcp_server\context.py
- `Build a Content-Disposition header safe for non-ASCII filenames.      Uses RFC` --uses--> `ClientIdMiddleware`  [INFERRED]
  backend\app.py → backend\mcp_server\context.py
- `Return a human-readable string describing GPU availability.` --uses--> `ClientIdMiddleware`  [INFERRED]
  backend\app.py → backend\mcp_server\context.py
- `Database init, warnings, model-cache prep. Runs on lifespan entry.` --uses--> `ClientIdMiddleware`  [INFERRED]
  backend\app.py → backend\mcp_server\context.py
- `Shared utilities for TTS/STT backend implementations.  Eliminates duplication` --uses--> `HFProgressTracker`  [INFERRED]
  backend\backends\base.py → backend\utils\hf_progress.py

## Communities

### Community 0 - "Community 0"
Cohesion: 0.03
Nodes (133): empty_device_cache(), Free cached memory on the given device (CUDA or XPU).      Backends should cal, ChatterboxTTSBackend, Unload model to free memory., Create voice prompt from reference audio.          Chatterbox processes refere, Chatterbox Multilingual TTS backend for voice cloning., Load the Chatterbox multilingual model., ChatterboxTurboTTSBackend (+125 more)

### Community 1 - "Community 1"
Cohesion: 0.02
Nodes (175): _get_gpu_status(), FastAPI application factory, middleware, and lifecycle events., Return a human-readable string describing GPU availability., Database init, warnings, model-cache prep. Runs on lifespan entry., Build a Content-Disposition header safe for non-ASCII filenames.      Uses RFC, _run_startup(), safe_content_disposition(), Entry point for the voicebox backend.  Imports the configured FastAPI app and (+167 more)

### Community 2 - "Community 2"
Cohesion: 0.03
Nodes (171): ActiveDownloadTask, ActiveGenerationTask, ActiveTasksResponse, ApplyEffectsRequest, AudioChannelCreate, AudioChannelResponse, AudioChannelUpdate, AvailableEffect (+163 more)

### Community 3 - "Community 3"
Cohesion: 0.03
Nodes (142): EffectConfig, GenerationRequest, GenerationResponse, GenerationVersionResponse, HistoryListResponse, HistoryQuery, HistoryResponse, ProfileSampleResponse (+134 more)

### Community 4 - "Community 4"
Cohesion: 0.02
Nodes (57): buildCaptureMarkdown(), exportToastError(), exportToastSuccess(), formatDuration(), handleCopy(), handleExportAudio(), handleExportMarkdown(), handleExportTranscript() (+49 more)

### Community 5 - "Community 5"
Cohesion: 0.02
Nodes (72): get_torch_device(), is_model_cached(), manual_seed(), model_load_progress(), patch_chatterbox_f32(), Set the random seed on both CPU and the active accelerator.      Covers CUDA a, Context manager for model loading with HF download progress tracking.      Han, Patch float64 -> float32 dtype mismatches in upstream chatterbox.      librosa (+64 more)

### Community 6 - "Community 6"
Cohesion: 0.03
Nodes (95): ColoredFormatter, _configure_cors(), create_app(), _mount_frontend(), Set up CORS middleware with local-first defaults., Custom formatter to add colors matching uvicorn's style., Serve the built web frontend when present (Docker / web deployment).      The, Unload models on lifespan exit. (+87 more)

### Community 7 - "Community 7"
Cohesion: 0.04
Nodes (2): ApiClient, formatErrorDetail()

### Community 8 - "Community 8"
Cohesion: 0.04
Nodes (58): find_monitor_source_via_pactl(), is_supported(), samples_to_wav(), start_capture(), stop_capture(), extract_audio_samples(), is_supported(), macos_version_at_least() (+50 more)

### Community 9 - "Community 9"
Cohesion: 0.04
Nodes (88): get_cache_dir(), get_captures_dir(), get_data_dir(), get_db_path(), get_generations_dir(), get_models_dir(), get_profiles_dir(), _path_relative_to_any_data_dir() (+80 more)

### Community 10 - "Community 10"
Cohesion: 0.06
Nodes (60): is_nvidia_file(), main(), package(), Package the PyInstaller --onedir CUDA build into two archives.  Takes the PyIn, Check if a relative path belongs to the NVIDIA CUDA libs.      Identifies larg, Compute SHA-256 hex digest of a file., sha256_file(), allocate_global() (+52 more)

### Community 11 - "Community 11"
Cohesion: 0.05
Nodes (60): create_capture_endpoint(), get_capture_audio_endpoint(), Capture (voice input) endpoints., Upload audio, run STT, persist the capture., Stream the original capture audio file., refine_capture_endpoint(), _build_system_prompt(), compose_as_profile() (+52 more)

### Community 12 - "Community 12"
Cohesion: 0.05
Nodes (54): EffectPresetCreate, EffectPresetResponse, EffectPresetUpdate, Request model for creating an effect preset., Request model for updating an effect preset., Response model for effect preset., apply_effects_to_generation(), create_effect_preset() (+46 more)

### Community 13 - "Community 13"
Cohesion: 0.05
Nodes (28): _diag(), _DynamoLoader, _DynamoMetaPathFinder, _install_dynamo_stub(), _MaskingUtilsFinder, _NoopDecorator, _NoopDynamoModule, _NoopStubLoader (+20 more)

### Community 14 - "Community 14"
Cohesion: 0.05
Nodes (39): add_profile_sample(), compose_in_character(), create_profile(), delete_profile(), delete_profile_avatar(), delete_profile_sample(), export_profile(), get_profile() (+31 more)

### Community 15 - "Community 15"
Cohesion: 0.06
Nodes (13): initWaveSurfer(), formatDuration(), initWaveSurfer(), cn(), handleDelete(), getClipStyle(), getCSSVar(), getEffectiveDuration() (+5 more)

### Community 16 - "Community 16"
Cohesion: 0.09
Nodes (33): create_capture(), get_capture(), list_captures(), refine_capture(), retranscribe_capture(), _to_response(), get_whisper_model(), STT (Speech-to-Text) module - delegates to backend abstraction layer. (+25 more)

### Community 17 - "Community 17"
Cohesion: 0.11
Nodes (23): handleStop(), build_binary(), create_cloned_profile(), create_preset_profile(), fetch_audio_info(), filter_matrix(), find_binary(), get_model_cached() (+15 more)

### Community 18 - "Community 18"
Cohesion: 0.07
Nodes (17): DownloadTask, GenerationTask, Represents an active download task., Represents an active generation task., Manages active downloads and generations., Mark a download as started., Mark a download as complete., Mark a download as failed. (+9 more)

### Community 19 - "Community 19"
Cohesion: 0.12
Nodes (17): _build_app(), client(), client_with_custom_origins(), _get_with_origin(), _preflight(), Tests for CORS origin restrictions.  Validates that the CORS middleware only a, VOICEBOX_CORS_ORIGINS env var should extend the allowlist., Edge cases for VOICEBOX_CORS_ORIGINS parsing. (+9 more)

### Community 20 - "Community 20"
Cohesion: 0.08
Nodes (20): add_story_item(), duplicate_story_item(), get_story(), move_story_item(), Update story item timecodes., Reorder story items and recalculate timecodes., Move a story item (update position and/or track)., Set a story item's per-clip volume (linear gain, 0.0–2.0). (+12 more)

### Community 21 - "Community 21"
Cohesion: 0.08
Nodes (1): DefaultService

### Community 22 - "Community 22"
Cohesion: 0.1
Nodes (12): useAccessibilityPermission(), useAudioPlayer(), useChordSync(), useDictationReadiness(), useGeneration(), useGenerationForm(), useGenerationProgress(), useCaptureSettings() (+4 more)

### Community 23 - "Community 23"
Cohesion: 0.19
Nodes (11): base64(), getHeaders(), getQueryString(), getRequestBody(), getResponseHeader(), getUrl(), isBlob(), isFormData() (+3 more)

### Community 25 - "Community 25"
Cohesion: 0.21
Nodes (16): check_server(), get_first_profile(), main(), monitor_sse_stream(), Test TTS generation with SSE progress monitoring. This test captures the exact, Get the first available voice profile., Check if the server is running., Get current timestamp for logging. (+8 more)

### Community 26 - "Community 26"
Cohesion: 0.18
Nodes (11): delete_cache(), download_chatterbox(), download_luxtts(), download_qwen(), main(), patch(), ProgressSpy, Mirrors how pytorch_backend.py downloads Qwen. (+3 more)

### Community 27 - "Community 27"
Cohesion: 0.12
Nodes (15): create_channel(), delete_channel(), get_channel(), get_channel_voices(), list_channels(), Audio channel endpoints., List all audio channels., Create a new audio channel. (+7 more)

### Community 29 - "Community 29"
Cohesion: 0.2
Nodes (13): concatenate_audio_chunks(), _find_last_clause_boundary(), _find_last_sentence_end(), _inside_bracket_tag(), Chunked TTS generation utilities.  Splits long text into sentence-boundary chu, Return the index of the last sentence-ending punctuation in *text*.      Skips, Return the index of the last clause-boundary punctuation., Return True if *pos* falls inside a ``[...]`` tag. (+5 more)

### Community 30 - "Community 30"
Cohesion: 0.26
Nodes (12): _base_url(), _err(), _handle_request(), main(), voicebox-mcp — stdio ↔ Streamable-HTTP MCP proxy.  Some MCP clients only speak, Async-read a single line from stdin. Returns None on EOF., Write a JSON object to stdout as one line, flushed., Forward one JSON-RPC payload to the server and relay the response. (+4 more)

### Community 31 - "Community 31"
Cohesion: 0.26
Nodes (12): create_throwaway_profile(), delete_profile(), detect_backend_port(), first_match(), format_report(), hit_compose(), main(), Personality (+4 more)

### Community 32 - "Community 32"
Cohesion: 0.19
Nodes (12): check_model_status(), check_server(), delete_model(), main(), monitor_sse_stream(), Test Qwen TTS model download with SSE progress monitoring.  This specifically, Delete a model from cache., Check the status of a model. (+4 more)

### Community 33 - "Community 33"
Cohesion: 0.17
Nodes (2): CancelablePromise, CancelError

### Community 34 - "Community 34"
Cohesion: 0.18
Nodes (2): WebLifecycle, getDefaultServerUrl()

### Community 35 - "Community 35"
Cohesion: 0.2
Nodes (10): disable_watchdog(), _is_writable(), _on_startup(), Entry point for PyInstaller-bundled voicebox server.  This module provides an, Monitor parent process and exit if it dies.      This is the clean shutdown me, Check if a stream is usable for writing., Disable the parent watchdog so the server keeps running after parent exits., _start_parent_watchdog() (+2 more)

### Community 36 - "Community 36"
Cohesion: 0.25
Nodes (9): _apply_patch(), Unit tests for ``patch_transformers_mistral_regex``.  Verifies that our wrappe, Snapshot the current ``_patch_mistral_regex`` and restore after each test., When model_info returns non-Mistral tags the original falls through and returns, restore_mistral_regex(), test_idempotent(), test_passthrough_on_success(), test_suppresses_connection_errors() (+1 more)

### Community 37 - "Community 37"
Cohesion: 0.2
Nodes (2): handleSubmit(), onSubmit()

### Community 38 - "Community 38"
Cohesion: 0.22
Nodes (3): handleRestartNow(), handleUpdateNow(), WebUpdater

### Community 39 - "Community 39"
Cohesion: 0.24
Nodes (9): _audio_media_type(), get_audio(), get_sample_audio(), get_version_audio(), Audio file serving endpoints., Derive the Content-Type from the file extension.      Imported audio retains i, Serve audio for a specific version., Serve generated audio file (serves the default version). (+1 more)

### Community 40 - "Community 40"
Cohesion: 0.25
Nodes (8): check_server(), main(), monitor_sse_stream(), Test real model download with SSE progress monitoring., Monitor SSE stream for a model download., Trigger a model download via the API., Check if the server is running., trigger_download()

### Community 41 - "Community 41"
Cohesion: 0.33
Nodes (2): isWindows(), TauriUpdater

### Community 43 - "Community 43"
Cohesion: 0.25
Nodes (3): DictateWindow(), useAudioRecording(), useCaptureRecordingSession()

### Community 45 - "Community 45"
Cohesion: 0.29
Nodes (7): build_server(), build_shim(), is_apple_silicon(), PyInstaller build script for creating standalone Python server binary.  Usage:, Check if running on Apple Silicon., Build Python server as standalone binary.      Args:         cuda: If True, b, Build the voicebox-mcp stdio shim as a tiny standalone binary.      This is th

### Community 46 - "Community 46"
Cohesion: 0.25
Nodes (7): audio_to_wav_bytes(), get_tts_model(), TTS inference module - delegates to backend abstraction layer., Get TTS backend instance (MLX or PyTorch based on platform).          Returns:, Unload TTS model to free memory., Convert audio array to WAV bytes., unload_tts_model()

### Community 47 - "Community 47"
Cohesion: 0.29
Nodes (5): getLatestRelease(), getStarCount(), getTotalDownloads(), GET(), GET()

### Community 48 - "Community 48"
Cohesion: 0.25
Nodes (1): TauriLifecycle

### Community 49 - "Community 49"
Cohesion: 0.33
Nodes (2): addEffect(), makeId()

### Community 50 - "Community 50"
Cohesion: 0.33
Nodes (2): handleKeyDown(), handleSelect()

### Community 51 - "Community 51"
Cohesion: 0.29
Nodes (5): publish(), In-memory pub/sub for speaking-pill SSE broadcasts.  MCP ``voicebox.speak`` ca, Register a new subscriber; caller must call unsubscribe() when done., Fan out to all current subscribers. Non-blocking; drops on full queue.      Ea, subscribe()

### Community 52 - "Community 52"
Cohesion: 0.33
Nodes (3): getLLMText(), generateStaticParams(), GET()

### Community 54 - "Community 54"
Cohesion: 0.33
Nodes (2): getLanguageOptionsForEngine(), applyEngineSelection()

### Community 62 - "Community 62"
Cohesion: 0.5
Nodes (3): Server-Sent-Event streams the frontend subscribes to.  ``GET /events/speak`` —, SSE stream of speak-start / speak-end events., speak_events()

### Community 64 - "Community 64"
Cohesion: 0.5
Nodes (2): baseOptions(), Layout()

### Community 66 - "Community 66"
Cohesion: 0.83
Nodes (3): createPlaceholderBinary(), getTargetTriple(), main()

### Community 73 - "Community 73"
Cohesion: 0.67
Nodes (1): ApiError

### Community 74 - "Community 74"
Cohesion: 1.0
Nodes (2): applyTheme(), resolveTheme()

### Community 75 - "Community 75"
Cohesion: 0.67
Nodes (1): PyInstaller runtime hook: numpy 2.x / torch ABI mismatch fix.  Problem ------

### Community 111 - "Community 111"
Cohesion: 1.0
Nodes (1): Stdio → Streamable HTTP bridge for the Voicebox MCP server.  Some MCP clients

### Community 112 - "Community 112"
Cohesion: 1.0
Nodes (1): Force scipy.stats._distn_infrastructure to be bundled with its .py source file

### Community 113 - "Community 113"
Cohesion: 1.0
Nodes (1): Force transformers.masking_utils to be bundled with its .py source alongside th

### Community 114 - "Community 114"
Cohesion: 1.0
Nodes (1): Test suite for Voicebox backend.  This directory contains manual test scripts

### Community 219 - "Community 219"
Cohesion: 1.0
Nodes (1): Context manager to patch tqdm for progress tracking.

### Community 249 - "Community 249"
Cohesion: 1.0
Nodes (1): Context manager that patches tqdm globally — same as HFProgressTracker.

## Knowledge Gaps
- **525 isolated node(s):** `PyInstaller build script for creating standalone Python server binary.  Usage:`, `Check if running on Apple Silicon.`, `Build Python server as standalone binary.      Args:         cuda: If True, b`, `Build the voicebox-mcp stdio shim as a tiny standalone binary.      This is th`, `Configuration module for voicebox backend.  Handles data directory configurati` (+520 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **Thin community `Community 7`** (102 nodes): `ApiClient`, `.addProfileSample()`, `.addStoryItem()`, `.applyEffectsToGeneration()`, `.cancelDownload()`, `.cancelGeneration()`, `.clearAllTasks()`, `.clearFailedGenerations()`, `.composeWithPersonality()`, `.createCapture()`, `.createChannel()`, `.createEffectPreset()`, `.createProfile()`, `.createStory()`, `.deleteAvatar()`, `.deleteCapture()`, `.deleteChannel()`, `.deleteCudaBackend()`, `.deleteEffectPreset()`, `.deleteGeneration()`, `.deleteGenerationVersion()`, `.deleteMCPBinding()`, `.deleteModel()`, `.deleteProfile()`, `.deleteProfileSample()`, `.deleteStory()`, `.downloadCudaBackend()`, `.duplicateStoryItem()`, `.exportGeneration()`, `.exportGenerationAudio()`, `.exportProfile()`, `.exportStoryAudio()`, `.generateSpeech()`, `.getActiveTasks()`, `.getAudioUrl()`, `.getAvailableEffects()`, `.getBaseUrl()`, `.getCapture()`, `.getCaptureAudioUrl()`, `.getCaptureReadiness()`, `.getCaptureSettings()`, `.getChannelVoices()`, `.getCudaStatus()`, `.getGeneration()`, `.getGenerationSettings()`, `.getGenerationStatusUrl()`, `.getHealth()`, `.getMigrationProgressUrl()`, `.getModelsCacheDir()`, `.getModelStatus()`, `.getProfile()`, `.getProfileChannels()`, `.getSampleUrl()`, `.getStory()`, `.getVersionAudioUrl()`, `.importAudio()`, `.importGeneration()`, `.importProfile()`, `.listCaptures()`, `.listChannels()`, `.listEffectPresets()`, `.listGenerationVersions()`, `.listHistory()`, `.listMCPBindings()`, `.listPresetVoices()`, `.listProfiles()`, `.listProfileSamples()`, `.listStories()`, `.migrateModels()`, `.moveStoryItem()`, `.previewEffects()`, `.refineCapture()`, `.regenerateGeneration()`, `.removeStoryItem()`, `.reorderStoryItems()`, `.request()`, `.retranscribeCapture()`, `.retryGeneration()`, `.setChannelVoices()`, `.setDefaultVersion()`, `.setProfileChannels()`, `.setStoryItemVersion()`, `.splitStoryItem()`, `.toggleFavorite()`, `.transcribeAudio()`, `.triggerModelDownload()`, `.trimStoryItem()`, `.unloadModel()`, `.updateCaptureSettings()`, `.updateChannel()`, `.updateEffectPreset()`, `.updateGenerationSettings()`, `.updateProfile()`, `.updateProfileEffects()`, `.updateProfileSample()`, `.updateStory()`, `.updateStoryItemTimes()`, `.updateStoryItemVolume()`, `.uploadAvatar()`, `.upsertMCPBinding()`, `formatErrorDetail()`, `client.ts`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 21`** (24 nodes): `DefaultService.ts`, `DefaultService`, `.addProfileSampleProfilesProfileIdSamplesPost()`, `.createProfileProfilesPost()`, `.deleteGenerationHistoryGenerationIdDelete()`, `.deleteProfileProfilesProfileIdDelete()`, `.deleteProfileSampleProfilesSamplesSampleIdDelete()`, `.generateSpeechGeneratePost()`, `.getAudioAudioGenerationIdGet()`, `.getGenerationHistoryGenerationIdGet()`, `.getModelProgressModelsProgressModelNameGet()`, `.getModelStatusModelsStatusGet()`, `.getProfileProfilesProfileIdGet()`, `.getProfileSamplesProfilesProfileIdSamplesGet()`, `.getStatsHistoryStatsGet()`, `.healthHealthGet()`, `.listHistoryHistoryGet()`, `.listProfilesProfilesGet()`, `.loadModelModelsLoadPost()`, `.rootGet()`, `.transcribeAudioTranscribePost()`, `.triggerModelDownloadModelsDownloadPost()`, `.unloadModelModelsUnloadPost()`, `.updateProfileProfilesProfileIdPut()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 33`** (12 nodes): `CancelablePromise.ts`, `CancelablePromise`, `.cancel()`, `.catch()`, `.constructor()`, `.finally()`, `.isCancelled()`, `.[Symbol.toStringTag]()`, `.then()`, `CancelError`, `.constructor()`, `.isCancelled()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 34`** (12 nodes): `serverStore.ts`, `WebLifecycle`, `.restartServer()`, `.setKeepServerRunning()`, `.setupWindowCloseHandler()`, `.startServer()`, `.stopServer()`, `.subscribeToServerLogs()`, `getDefaultServerUrl()`, `invalidateAllServerData()`, `isLoopbackVoiceboxServerUrl()`, `lifecycle.ts`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 37`** (10 nodes): `AudioTab.tsx`, `FloatingGenerateBox.tsx`, `cn()`, `handleDeviceClick()`, `handleSubmit()`, `active()`, `adjustHeight()`, `handleClickOutside()`, `isInstructExpanded()`, `onSubmit()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 41`** (9 nodes): `isWindows()`, `TauriUpdater`, `.checkForUpdates()`, `.downloadAndInstall()`, `.getStatus()`, `.notifySubscribers()`, `.restartAndInstall()`, `.subscribe()`, `updater.ts`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 48`** (8 nodes): `TauriLifecycle`, `.restartServer()`, `.setKeepServerRunning()`, `.setupWindowCloseHandler()`, `.startServer()`, `.stopServer()`, `.subscribeToServerLogs()`, `lifecycle.ts`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 49`** (7 nodes): `EffectsChainEditor.tsx`, `addEffect()`, `clearAll()`, `cn()`, `handleDragEnd()`, `loadPreset()`, `makeId()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 50`** (7 nodes): `ProfileCard.tsx`, `handleDeleteClick()`, `handleDeleteConfirm()`, `handleEdit()`, `handleExport()`, `handleKeyDown()`, `handleSelect()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 54`** (6 nodes): `EngineModelSelector.tsx`, `languages.ts`, `getLanguageOptionsForEngine()`, `applyEngineSelection()`, `getAvailableOptions()`, `getSelectValue()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 64`** (4 nodes): `layout.tsx`, `layout.shared.tsx`, `baseOptions()`, `Layout()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 73`** (3 nodes): `ApiError.ts`, `ApiError`, `.constructor()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 74`** (3 nodes): `uiStore.ts`, `applyTheme()`, `resolveTheme()`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 75`** (3 nodes): `_patch_torch_from_numpy()`, `pyi_rth_numpy_compat.py`, `PyInstaller runtime hook: numpy 2.x / torch ABI mismatch fix.  Problem ------`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 111`** (2 nodes): `__init__.py`, `Stdio → Streamable HTTP bridge for the Voicebox MCP server.  Some MCP clients`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 112`** (2 nodes): `hook-scipy.stats._distn_infrastructure.py`, `Force scipy.stats._distn_infrastructure to be bundled with its .py source file`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 113`** (2 nodes): `hook-transformers.masking_utils.py`, `Force transformers.masking_utils to be bundled with its .py source alongside th`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 114`** (2 nodes): `__init__.py`, `Test suite for Voicebox backend.  This directory contains manual test scripts`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 219`** (1 nodes): `Context manager to patch tqdm for progress tracking.`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.
- **Thin community `Community 249`** (1 nodes): `Context manager that patches tqdm globally — same as HFProgressTracker.`
  Too small to be a meaningful cluster - may be noise or needs more connections extracted.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `cn()` connect `Community 15` to `Community 4`?**
  _High betweenness centrality (0.177) - this node is a cross-community bridge._
- **Are the 44 inferred relationships involving `KokoroTTSBackend` (e.g. with `ModelConfig` and `TTSBackend`) actually correct?**
  _`KokoroTTSBackend` has 44 INFERRED edges - model-reasoned connections that need verification._
- **Are the 44 inferred relationships involving `ChatterboxTTSBackend` (e.g. with `ModelConfig` and `TTSBackend`) actually correct?**
  _`ChatterboxTTSBackend` has 44 INFERRED edges - model-reasoned connections that need verification._
- **Are the 44 inferred relationships involving `ChatterboxTurboTTSBackend` (e.g. with `ModelConfig` and `TTSBackend`) actually correct?**
  _`ChatterboxTurboTTSBackend` has 44 INFERRED edges - model-reasoned connections that need verification._
- **What connects `PyInstaller build script for creating standalone Python server binary.  Usage:`, `Check if running on Apple Silicon.`, `Build Python server as standalone binary.      Args:         cuda: If True, b` to the rest of the system?**
  _525 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.03 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.02 - nodes in this community are weakly interconnected._