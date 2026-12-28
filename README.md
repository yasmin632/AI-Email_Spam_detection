# AI Email Spam and Phishing Analysis

A command-line AI assistant that analyzes email text and classifies it as SPAM, PHISHING, or LEGITIMATE.

## Features
- Accepts email text from the command line.
- Sends the text to a generative AI model for analysis.
- Requests a risk level, reasons, and a recommended action.
- Continues accepting messages until the user types `exit`.

## Tech Stack
- Node.js
- JavaScript (ES Modules)
- Google GenAI SDK
- dotenv

## Run Locally

**Prerequisites:** Node.js, npm, and a Gemini API key.

```bash
git clone https://github.com/yasmin632/AI-Email_Spam_detection.git
cd AI-Email_Spam_detection
npm install
```

Create a local `.env` file:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Run the application:

```bash
node index.js
```

Enter an email when prompted. Type `exit` to close the program.

## Important
This is an AI-assisted analysis tool, not a guaranteed spam filter. Review results before taking action and do not submit private or sensitive emails to an external AI service without authorization.

## Author
[Yasmin Sanadi](https://github.com/yasmin632)
