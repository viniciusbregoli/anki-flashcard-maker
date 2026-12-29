# German flashcards for Anki

Paste German words, expressions or sentences into the web app, one per line. Review the English translations and example sentences, then download a **German Vocabulary** deck for Anki. Single words also get a reverse card so you can practice recalling the German from English.

![Three sample cards showing the articles and plurals of Bahnhof, Brücke and Fahrrad](docs/cards.png)

The screenshot shows the React app with sample responses. A live batch uses OpenAI for text. For single words the app tries Forvo for pronunciation, then falls back to OpenAI speech. Longer entries go straight to OpenAI for speech.

## Run the web app

Use Python 3.13.7 or later, [uv](https://docs.astral.sh/uv/) and Node.js with npm. From the repository root, run the following commands.

```sh
uv sync --frozen
npm ci --prefix web
npm run build --prefix web
```

Create a local `.env` file using the names in [env_template.txt](env_template.txt). Set `OPENAI_API_KEY` for generation. Set `API_KEY` if you want to use Forvo. Generation sends the text to these services and can incur charges.

```sh
uv run uvicorn server:app --host 127.0.0.1 --port 8081
```

Open <http://127.0.0.1:8081/> and choose **Generate Cards**. Select **Download Package (.apkg)** and open the file in Anki. The package includes the available audio.

Download each batch before starting another. The server reuses the same output files and clears old MP3s from `audio/`. Regenerating a single card updates the preview only. The download still contains the original batch.

## Use a text file instead

Put one item per line in `input.txt`. Create the audio directory before the first run so speech generation can save MP3s even when Forvo is disabled.

```sh
mkdir -p audio
uv run python main.py
```

Import `output.txt` in Anki with a semicolon as the field separator. The CLI tries to copy audio to a fixed Linux profile in [src/main.py](src/main.py). If you use a different profile, copy the MP3s from `audio/` into its `collection.media` directory yourself.

For the newer workflow with Wiktionary checks and a self-hosted Anki collection, see [anki-card-generator](https://github.com/viniciusbregoli/anki-card-generator).
