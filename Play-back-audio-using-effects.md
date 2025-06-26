# 🔊 Using `AudioEffecter` to Invert and Play Audio

This guide demonstrates how to use the `AudioEffecter` extension in your audio engine to apply an **inversion effect** (waveform inversion) to an audio file and play it using the event-based scheduler.

---

## 🛠️ Step 1: Build the System

Set up the audio driver, event loop, scheduler, and sound manager:

```python
driver, loop, scheduler, sound = build_system(44100)
```

---

## 🎵 Step 2: Load an Audio File

Load a stereo WAV file into the sound manager:

```python
sound.add("sound1.wav", "main")
```

* `"sound1.wav"` is the path to your audio file.
* `"main"` is the internal name used to reference this audio.

---

## 🎚️ Step 3: Apply Inversion Effect

Use `AudioEffecter` to invert the waveform and register the result as a new sound:

```python
effecter = AudioEffecter(driver)
effecter.inversion("main", "main2")
```

* `"main"` is the original sound name.
* `"main2"` is the new name for the inverted sound.

---

## ⏱️ Step 4: Schedule Playback

Define a playback task that:

* Plays the inverted audio
* Starts the tick loop at 20 TPS
* Stops automatically after 240 ticks (\~12 seconds)

```python
@loop.task
async def task():
    await scheduler.play_soon("main2")
    scheduler.set_tps(20)

    @loop.execute_to_tick(240)
    async def func():
        loop.stop()

    async for _ in loop:
        pass
```

---

## ▶️ Step 5: Execute the Loop

Start the loop and play the sound:

```python
loop.execute()
```

---

## ✅ Result

The audio file `sound1.wav` is:

* Inverted (waveform flipped vertically)
* Played immediately
* Automatically stopped after 240 ticks

---

## 🧪 Notes

* To test other effects, replace `effecter.inversion(...)` with:

  * `effecter.reverse(...)` — for time reversal
  * `effecter.sum(...)` — for mixing
  * `effecter.gain(...)` — for volume adjustment
* Make sure your file is stereo. Mono files will be duplicated to stereo automatically.
