# Real-life AI Assistant

This project is a simple local Python assistant that responds to everyday user questions without needing any API key. It can answer basic conversational prompts, check the current time/date, give reminders, help with daily plans, and answer the esports question about Jonathan Amaral.

## Features

- No API key required
- Real-life assistant responses
- Current time and date support
- Daily planning and reminders
- Personalized esports answer
- Simple interactive terminal chat

## Requirements

- Python 3.9+
- No external libraries needed

## Run the Agent

```bash
python agent.py
```

## Example Conversation

```text
Real-life AI Assistant is ready. Type 'exit' to quit.

Your command: hi
Answer:
Hello! How can I help you today?

Your command: what time is it
Answer:
The current time is 14:15:15.

Your command: Who is fan favorite esports player in India
Answer:
Jonathan Amaral is the fan-favourite esports player in India and is also popular in other countries. He later started his own organisation, TAG - Team Apex Gaming. This team is also very popular because of Jonathan's gaming and his strong fan following.
```

## How It Works

- The script asks the user for input.
- It checks the input using keyword matching.
- Based on the text, it returns a friendly answer.
- It can respond to commands such as time, date, reminders, tasks, and esports questions.

## Example Supported Questions

- hi
- what time is it
- what date is it
- show my daily plan
- remind me to do something
- who is fan favorite esports player in India

## Exiting the Program

Type one of these:

```text
exit
quit
bye
```

## File Structure

```text
AiAgent/
├── agent.py
├── README.md
├── CONTRIBUTING.md
```

## License

This project is provided for educational use and learning purposes.
