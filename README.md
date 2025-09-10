# Agents Chat Loop with OpenRouter Integration

This project implements an interactive chat loop using agents that communicate with Large Language Models through the OpenRouter API. The implementation provides a sophisticated multi-agent system that can handle both simple conversations and complex reasoning tasks.

## 🚀 Features

- **Multi-Agent Architecture**: Uses specialized agents for different types of tasks
- **OpenRouter Integration**: Connects to various LLMs through OpenRouter's unified API
- **Intelligent Task Routing**: Automatically routes complex queries to reasoning agents
- **Conversation Memory**: Maintains context across the chat session
- **Interactive Commands**: Built-in help, clear, and exit commands
- **Error Handling**: Robust error handling with user-friendly messages

## 🏗️ Architecture

The system consists of three main agents:

1. **Chat Assistant**: Handles general user interactions and provides helpful responses
2. **Reasoning Specialist**: Analyzes complex problems and provides structured solutions
3. **Context Manager**: Maintains conversation context and ensures coherent dialogue flow

## 📋 Prerequisites

- Python 3.8 or higher
- OpenRouter API key (get one at [openrouter.ai](https://openrouter.ai/keys))

## 🛠️ Installation

1. **Clone or download the project files**

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up your OpenRouter API key**:

   **Option A: Environment Variable**
   ```bash
   export OPENROUTER_API_KEY="your-api-key-here"
   ```

   **Option B: .env File**
   ```bash
   cp .env.example .env
   # Edit .env and add your API key
   ```

## 🚀 Usage

### Basic Usage

Run the chat loop:
```bash
python3 chat_loop.py
```

### Available Commands

Once the chat loop is running, you can use these commands:

- `help` - Show available commands and tips
- `clear` - Clear conversation history
- `quit`, `exit`, or `bye` - End the conversation

### Example Session

```
🤖 CrewAI Chat Loop with OpenRouter
==================================================
Type 'quit', 'exit', or 'bye' to end the conversation
Type 'help' for available commands
==================================================

👤 You: Hello, how are you?

🤖 Processing your message...

🤖 Assistant: Hello! I'm doing well, thank you for asking. I'm here and ready to help you with any questions or tasks you might have. How can I assist you today?

👤 You: Can you analyze the pros and cons of remote work?

🤖 Processing your message...

🤖 Assistant: I'll analyze the pros and cons of remote work for you.

**Pros of Remote Work:**
1. **Flexibility**: Better work-life balance and flexible scheduling
2. **Cost Savings**: Reduced commuting costs and work-related expenses
3. **Productivity**: Many people report higher productivity in their own environment
4. **Access to Talent**: Companies can hire from a global talent pool
5. **Environmental Impact**: Reduced carbon footprint from less commuting

**Cons of Remote Work:**
1. **Isolation**: Potential for loneliness and reduced social interaction
2. **Communication Challenges**: Harder to collaborate and communicate effectively
3. **Distractions**: Home environment may have more distractions
4. **Work-Life Boundaries**: Difficulty separating work and personal life
5. **Career Development**: Potentially fewer opportunities for mentorship and advancement

Would you like me to elaborate on any of these points?

👤 You: quit

🤖 Goodbye! Thanks for chatting!
```

## 🧪 Testing

Run the test suite to verify the implementation:

```bash
python3 test_chat_loop.py
```

The test suite includes:
- Environment setup validation
- Agent initialization testing
- Task creation verification
- Help functionality testing

## ⚙️ Configuration

### Model Selection

You can specify different models by modifying the `chat_loop.py` file or setting environment variables:

```python
# In chat_loop.py, modify the LLM initialization:
self.llm = LLM(
    model="anthropic/claude-3-haiku",  # or any OpenRouter supported model
    api_key=self.openrouter_api_key,
    base_url=self.openrouter_base_url,
    temperature=0.7
)
```

### Popular Model Options

- `openai/gpt-3.5-turbo` (default)
- `openai/gpt-4o-mini`
- `anthropic/claude-3-haiku`
- `meta-llama/llama-3.1-8b-instruct`
- `google/gemini-pro`

See [OpenRouter Models](https://openrouter.ai/models) for the full list.

### Advanced Configuration

You can customize various aspects of the chat loop:

- **Temperature**: Adjust creativity vs consistency (0.0 - 1.0)
- **Conversation History**: Modify the history limit (default: 10 exchanges)
- **Reasoning Keywords**: Add/modify keywords that trigger reasoning mode
- **Agent Roles**: Customize agent backstories and goals

## 🔧 Troubleshooting

### Common Issues

1. **"OPENROUTER_API_KEY environment variable is required"**
   - Make sure you've set your API key as described in the installation section

2. **"No module named 'crewai'"**
   - Install dependencies: `pip install -r requirements.txt`

3. **API Rate Limits**
   - OpenRouter has rate limits depending on your plan
   - Consider upgrading your OpenRouter plan for higher limits

4. **Connection Errors**
   - Check your internet connection
   - Verify your API key is valid
   - Check OpenRouter service status

### Debug Mode

For detailed logging, you can modify the agents' `verbose` parameter to `True` in `chat_loop.py`.

## 📁 Project Structure

```
TeamX/
├── chat_loop.py          # Main chat loop implementation
├── test_chat_loop.py     # Test suite
├── requirements.txt      # Python dependencies
├── .env.example         # Environment configuration template
├── README.md            # This file
└── docs/                # Architecture documentation
    ├── system-architecture.md
    ├── architecture-overview.md
    └── chat_loop.md
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run the tests: `python3 test_chat_loop.py`
5. Submit a pull request

## 📄 License

This project is part of the KAI-X AI coding assistant system. See the main project documentation for licensing information.

## 🔗 Related Documentation

- [System Architecture](docs/system-architecture.md) - Overall system design
- [Architecture Overview](docs/architecture-overview.md) - Detailed architecture documentation
- [Chat Loop Concepts](docs/chat_loop.md) - Core agent loop concepts

## 🆘 Support

For issues and questions:
1. Check the troubleshooting section above
2. Review the test output for specific error messages
3. Consult the OpenRouter documentation for API-related issues
4. Check the CrewAI documentation for agent-related questions

---

**Last Updated**: 2025-09-10
**Version**: 1.0.0
**CrewAI Version**: 0.28.8+
