This example demonstrates how to cancel audio playback after it has already started. Using the `AudioWriteHandler` returned by `play_soon`, you can stop the audio mid-way through the scheduled loop.

---

## 🛠️ Step 1: Initialize the System

```python
driver, loop, scheduler, sound = build_system(44100)
```

---

## 🎵 Step 2: Load the Audio

```python
sound.add("audio.wav", "main")
```

* `"audio.wav"` should be a stereo WAV file.
* `"main"` is the identifier used to reference this audio.

---

## ⏱️ Step 3: Schedule Playback and Cancel It

```python
@loop.task
async def task():
    # Start playback and capture the handler
    audio = await scheduler.play_soon("main")
    scheduler.set_tps(20)

    # Cancel playback after 240 ticks
    @loop.execute_to_tick(240)
    async def func():
        audio.cancel()

        # Then stop the loop another 240 ticks later
        @loop.execute_to_tick(240)
        async def func():
            loop.stop()

    async for _ in loop:
        pass
```

* The audio starts immediately (1 tick after loop start).
* Playback is cancelled after 240 ticks (\~12 seconds).
* The loop stops after another 240 ticks (\~24 seconds total).

---

## ▶️ Step 4: Execute the Loop

```python
loop.execute()
```

---

## ✅ Result

The audio starts playing as normal, but stops halfway through due to the `cancel()` call. This technique is useful when you want to dynamically interrupt or replace audio during playback.
