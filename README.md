# StudyMate AI — Smart Research and Task Agent

**Domain:** Study & Education  
**Framework:** LangGraph + LangChain  
**LLM provider:** Groq  
**Notebook:** `StudyMate_AI_Smart_Research_Agent.ipynb`

## Run in Google Colab

1. Download `StudyMate_AI_Smart_Research_Agent.ipynb`.
2. Open [Google Colab](https://colab.research.google.com/).
3. Choose **File → Upload notebook** and upload the `.ipynb` file.
4. Run the notebook cells from top to bottom.
5. When prompted, enter your Groq and Tavily API keys. The input is hidden.
6. Run the **Run the complete challenge scenario** cell.
7. Review the final response and verify the saved note in `/content/notes.json`.
8. To start an interactive conversation, run `chat()` in a new code cell.

## API keys

Create keys from:
- Groq: https://console.groq.com/keys
- Tavily: https://app.tavily.com/

Never commit API keys or a populated `.env` file to GitHub. This notebook prompts for keys using hidden input and does not contain real credentials.

## Six required tool categories

1. **Tavily Search** — recent web research and source URLs.
2. **Wikipedia** — background knowledge and concept explanations.
3. **Calculator** — restricted arithmetic using Python AST; no unrestricted `eval()`.
4. **Date and Time** — current date, time, weekday, and month-end details for an IANA timezone.
5. **Notes Manager** — save, list, search, and delete notes.
6. **Custom Study Planner** — creates a study schedule from a subject, topics, days, and hours per day.

## Challenge scenario

The agent is asked to search for recent AI in Education news, explain a main concept using Wikipedia, calculate the days remaining until the end of the current month using the Asia/Karachi timezone, and save a summary to the notes file.

## Files

- `StudyMate_AI_Smart_Research_Agent.ipynb` — complete Google Colab project.
- `requirements.txt` — dependencies used by the notebook.
- `.env.example` — example environment variable names only.
- `.gitignore` — common files to exclude from Git.

## Notes and limitations

Notes are saved to `/content/notes.json` in the active Colab runtime. Colab runtimes are temporary, so download the notes file if you need to keep it after the session. The notebook needs internet access and working API keys. Groq model availability can change; if the default model is unavailable, change `GROQ_MODEL` in the notebook to a currently available Groq tool-calling model.

## Author

Shanza Tariq
