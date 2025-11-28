# reader 3

![reader3](reader3.png)

A lightweight, self-hosted EPUB reader that lets you read through EPUB books one chapter at a time. This makes it very easy to copy paste the contents of a chapter to an LLM, to read along. Basically - get epub books (e.g. [Project Gutenberg](https://www.gutenberg.org/) has many), open them up in this reader, copy paste text around to your favorite LLM, and read together and along.

This project was 90% vibe coded just to illustrate how one can very easily [read books together with LLMs](https://x.com/karpathy/status/1990577951671509438). I'm not going to support it in any way, it's provided here as is for other people's inspiration and I don't intend to improve it. Code is ephemeral now and libraries are over, ask your LLM to change it in whatever way you like.

---

## 🚀 Modifications by Meeeeeeeeee

The following features were added on top of Andrej Karpathy's original project. These modifications were also **100% vibe coded**.

### AI-Powered Reading Features
- **Text Selection Menu** - Select any text to get a popup menu with options:
  - ✨ **Summarize** - Get AI-generated summary of selected text
  - 📖 **Define/Explain** - Explain words, concepts, or references
  - ❓ **Ask Question** - Ask any custom question about the selected text
  - 🔖 **Bookmark** - Save passages for later
  - 🖍️ **Highlight** - Highlight text in the chapter
  - 📚 **Save to Vocabulary** - Save words with AI-generated definitions

### Chapter Tools
- 📝 **Chapter Summary** - One-click AI summary of the entire chapter
- 🎯 **Key Points** - Extract bullet-pointed key points from the chapter
- 📋 **Quiz Me** - Generate interactive 10-question MCQ quiz with:
  - Click-to-check answers
  - Correct/incorrect feedback with explanations
  - Live score tracking

### Sidebar Panels
- 🔖 **Bookmarks** - View and jump to saved bookmarks
- 📚 **Vocabulary** - Review saved words with definitions
- 👤 **Characters & Terms** - Extract and track characters, places, and key terms

### UI Enhancements
- 🌙 **Dark Mode** - Toggle dark theme (preference saved)
- 🎯 **Focus Mode** - Hide sidebar for distraction-free reading

All data (bookmarks, vocabulary, highlights) is saved to localStorage and persists across sessions.

![reader3++](image.png)

---

## Usage

The project uses [uv](https://docs.astral.sh/uv/). So for example, download [Dracula EPUB3](https://www.gutenberg.org/ebooks/345) to this directory as `dracula.epub`, then:

```bash
uv run reader3.py dracula.epub
```

This creates the directory `dracula_data`, which registers the book to your local library. We can then run the server:

```bash
uv run server.py
```

And visit [localhost:8123](http://localhost:8123/) to see your current Library. You can easily add more books, or delete them from your library by deleting the folder. It's not supposed to be complicated or complex.

## Setup

1. Clone the repository
2. Create a `.env` file in the root directory with your Gemini API key:
   ```
   GEMINI_API_KEY=your_api_key_here
   ```
3. Get your API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

## License

MIT