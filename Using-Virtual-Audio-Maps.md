## 🛠️ Step 1: Initialize the System

```python
driver, loop, scheduler, sound = build_system(44100)
```

Create an `AudioMap` with a buffer size of 500 samples:

```python
audio_map = AudioMap(driver, 500)
```

---

## 🎵 Step 2: Load and Write Audio

Load a sound file and write it into the virtual map:

```python
sound.add("sound1.wav", "main")
audio_map.write("main", 0)
```

* `"sound1.wav"` is your stereo audio file.
* `audio_map.write(...)` writes the audio starting at sample 0 in the virtual buffer.

---

## ⏱️ Step 3: Schedule Mixed Playback

Define a task that:

* Mixes all sounds written to the audio map
* Plays the result
* Stops after 240 ticks (12 seconds at 20 TPS)

```python
@loop.task
async def task():
    await scheduler.play_soon(audio_map.mix())
    scheduler.set_tps(20)

    @loop.execute_to_tick(240)
    async def func():
        loop.stop()

    async for _ in loop:
        pass

```

---

## ▶️ Step 4: Execute

Run the event loop:

```python
loop.execute()
```

---

## ✅ Result

The virtual audio map buffers the audio, mixes all written layers, and plays them back together. This is useful for layering multiple sounds or pre-processing complex audio arrangements before output.
