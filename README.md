# MidiGen

Free, open-source hobby project. No affiliation. Made with ❤️ for the love of music.

**AI-powered MIDI generator** - Create music through natural language conversation.

No musical knowledge required! Just describe what you want, and MidiGen creates MIDI files you can use in any DAW.

## Features

- **Natural Language Input** - Describe music in plain English
- **Dynamic Track Generation** - 1-8 tracks based on complexity
- **Multi-Turn Conversations** - Build compositions iteratively
- **Genre-Aware** - Pop, rock, electronic, lo-fi, jazz, classical, ambient, cinematic
- **AI-Powered** - Uses Groq LLM for intelligent intent parsing

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Set your Groq API key (optional - has fallback)
export GROQ_API_KEY="your-key-here"

# Run the app
python app.py
```

Open **http://localhost:7860** in your browser.

## Example Prompts

| Prompt | Result |
|--------|--------|
| "Solo piano ballad" | 1-2 tracks |
| "Upbeat pop song" | 4-5 tracks |
| "Epic cinematic orchestra" | 6-8 tracks |
| "Add some strings" | Extends current composition |
| "Make it faster" | Modifies tempo |
| "New song" | Resets session |

## Track Types

- **Lead** - Main melody
- **Counter Melody** - Secondary melodic line
- **Harmony** - Chord progression
- **Bass** - Low-end foundation
- **Drums** - Rhythm section
- **Arpeggio** - Rhythmic melodic texture
- **Pad** - Sustained atmosphere
- **FX** - Sound effects/texture

## Tech Stack

- **UI**: Gradio
- **MIDI**: mido
- **LLM**: Groq (llama-3.3-70b-versatile)
- **Methodology**: Spec-Driven Development (spec-kit)

## License

MIT
