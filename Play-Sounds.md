## Usage

```python
from main import build_system  # adjust import as needed

# Build audio system with default 44.1kHz, 16-bit format
driver, loop, scheduler, sounds_manager = build_system(44100)

# Load sounds
sounds_manager.add("path/to/sound1.wav", "sound1")
sounds_manager.add("path/to/sound2.wav", "sound2")

# Play sound immediately (async)
import asyncio

async def main():
    async for _ in loop:
        await scheduler.play_soon(sounds_manager["sound1"])
        @loop.execute_to_loop(120)
        async def _():
            await scheduler.play_later(0.5, sounds_manager["sound2"])  # play after 0.5s delay
        @loop.execute_to_loop(240)
        async def _():
            loop.stop() # break loop and stream stop

loop.execute(main)

```

---

### Notes

* Use `sounds_manager.add(filename, name)` to load and register a sound.
* Play sounds asynchronously using `scheduler.play_soon(data)` or `scheduler.play_later(delay_seconds, data)`.
* `play_soon` plays sound after 1 tick, `play_later` schedules playback after specified seconds.
* The system uses asyncio event loop; you can define async functions and run them with `loop.execute`.
* Sound data can be accessed via `sounds_manager["name"]`.

---

If you want to combine sounds or apply effects, use the `AudioEffecter` extension similarly (not shown here).
