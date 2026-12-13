# Voice, video and live streams

GoyGram 2.0 adds one-to-one calls, group calls, and RTMP publishing and stream segments to **MTProto user sessions**. The media APIs consume already encoded frames: GoyGram does not open your microphone, capture your screen, transcode files or play received media on speakers. Local tests establish the tested paths, not compatibility with every Telegram client or meeting configuration.

## One-to-one calls

```python
async def play_voice_clip(app, user, path):
    call = await app.start_call(user)
    try:
        await call.wait_ready(timeout=15.0)
        return await call.play_ogg_opus(path)
    finally:
        await call.discard()
```

Pass `video=True` to `start_call(user, video=True)` to request video. An outgoing call returns a `Call` before media is ready. Register `@app.on_call_request` for incoming requests; the event includes `call_id`, `peer_id` and `video`. Once approved, use `await app.accept_call(call_id, video=...)`, then `await call.wait_ready()`. `@app.on_call_update` reports state and signaling changes. End the call with `await call.discard(reason="hangup", duration=0)` or `await app.discard_call(call_id, ...)`; local `call.close()` stops local media, not remote signaling.

## Encoded media

| Operation | Input or output |
| --- | --- |
| `send_opus(frame, timestamp=None, marker=False)` | One encoded Opus frame; default clock step is 960 samples (20 ms at 48 kHz). |
| `send_h264(annex_b, timestamp=None)` | H.264 access unit in Annex B format. |
| `send_vp8(frame, timestamp=None)`, `send_vp9(frame, timestamp=None)` | One encoded VP8/VP9 frame. Default video clock step is 3,000 ticks (30 fps at 90 kHz). |
| `await play_ogg_opus(source, frame_ms=20, realtime=True)` | Ogg/Opus path or bytes; choose the frame duration matching the source. |
| `await play_ivf(source, fps=30.0, realtime=True)` | IVF VP8/VP9 path or bytes; set source FPS explicitly. |
| `iter_frames()`, `iter_audio()`, `iter_video()` | Async iterators. All frames and video yield `(codec, ssrc, timestamp, payload)`; audio omits the codec. Use one reader when you need both audio and video. |
| `request_keyframe(media_ssrc)`, `stats()` | Request a keyframe on a source; inspect the native session's counters. |

For a different packet/frame cadence, supply explicit RTP timestamps. Timestamps are not wall-clock milliseconds. Keep `realtime=True` for normal media playback and feed only codecs supported by the peer. `Call.send_signaling(payload)` and `Call.recv_signaling(timeout=None)` expose advanced signaling; the normal call walkthrough does not require either.

## Group calls and presentation

```python
async def play_in_group(app, chat_id, path):
    session = await app.join_group_call(chat_id, mute=False, video=False)
    try:
        await session.wait_ready()
        return await session.play_ogg_opus(path)
    finally:
        await session.leave()
```

- Use `await app.create_group_call(chat_id, title=None, rtmp_stream=False)` when no call is running and the account has permission. It returns the Telegram result, not a joined media session.
- `join_group_call(chat_id, mute=False, video=False, join_as=None, invite_hash=None)` lets you select the joining identity and optional invite hash. Wait for readiness before sending media.
- `await session.leave()` leaves only your account. `await session.discard()` ends the group call and requires the appropriate permissions. The equivalent client wrappers are `leave_group_call` and `discard_group_call`.
- Use `@app.on_group_call_update` and `@app.on_group_call_participant` for call and participant updates. A participant update can arrive for a call you have not joined; its `group_call` can be absent or `None`.
- `join_presentation(params=None)` and `leave_presentation()` handle presentation signaling. They do not capture or encode the screen.
- `enable_e2e(group_secret)` and `apply_chain_block(sub_chain_id, block_bytes)` expose advanced group media encryption. They require the correct group material and are not an automatic E2EE guarantee for every group or RTMP stream.

## RTMP and incoming stream segments

Create or select an RTMP-enabled call with the appropriate channel permissions. `await app.start_rtmp_stream(chat_id, width=1280, height=720, fps=30.0, audio_rate=48000)` retrieves the publishing endpoint and writes stream metadata. Treat the stream key like a password.

```python
async def publish_video(app, chat_id, sps, pps, frames):
    stream = await app.start_rtmp_stream(chat_id)
    try:
        await stream.send_h264_config(sps, pps)
        async for timestamp_ms, is_keyframe, annex_b in frames:
            await stream.send_h264_frame(timestamp_ms, is_keyframe, annex_b)
    finally:
        await stream.close()
```

For audio, send `send_aac_config(config)` (AudioSpecificConfig) before `send_aac_frame(timestamp_ms, data)`. RTMP timestamps use milliseconds, unlike RTP timestamps above. For receiving, `async for timestamp_ms, data in app.iter_live_stream(chat_id, channel=1, scale=0)` yields raw Telegram segment bytes, not decoded frames. `scale=0` lets the client use the reported scale; the iterator can end when the server returns no bytes. Permissions and stream availability are still enforced by Telegram.
