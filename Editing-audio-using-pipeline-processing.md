This example shows how to edit audio using a processing pipeline. Each function in the pipeline transforms the audio data before it is played. You can chain any number of transformations using simple `lambda` functions or custom processors.

---

## 🛠️ Step 1: Initialize the System

```python
driver, loop, scheduler, sound = build_system(44100)
```

---

## 🧪 Step 2: Define an Audio Pipeline

Create an `AudioPipeline` with two transformations:

```python
pipeline = AudioPipeline(driver,
    lambda data: data * -1,     # Invert waveform
    lambda data: data[::-1]     # Reverse time
)
```

Each lambda function takes a NumPy array and returns a modified version. You can chain any number of operations this way.

---

## 🎵 Step 3: Load and Process Audio

```python
sound.add("audio.wav", "main")
```

Then, schedule playback of the processed result:

```python
@loop.task
async def task():
    audio = await scheduler.play_soon(pipeline.execute("main"))
    scheduler.set_tps(20)
```

---

## 🛑 Step 4: Cancel and Stop

Cancel playback after 240 ticks, then stop the loop 240 ticks later:

```python
    @loop.execute_to_tick(240)
    async def func():
        audio.cancel()
        @loop.execute_to_tick(240)
        async def func():
            loop.stop()
```

The main loop runs as usual:

```python
    async for _ in loop:
        pass
```

---

## ▶️ Step 5: Execute

```python
loop.execute()
```

---

## ✅ Result

* Audio from `audio.wav` is processed by the pipeline.
* It is inverted and reversed, then played.
* Playback stops after 240 ticks (\~12 seconds).
* The loop exits after another 240 ticks.

This method allows real-time or batch processing of audio through flexible, composable functions.
