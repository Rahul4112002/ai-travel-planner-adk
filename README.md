# 🌍 AI Travel Planner with Google ADK

An intelligent travel planning assistant powered by Google's Agent Development Kit (ADK) and Gemini AI. This multi-agent system helps users discover dream destinations, plan vacations, find nearby attractions, and stay updated with travel news and events.

## ✨ Features

- **🤖 Multi-Agent Architecture**: Leverages Google ADK's agent orchestration for intelligent travel planning
- **🔍 Smart Destination Discovery**: AI-powered recommendations based on user preferences
- **📰 Real-time Travel News**: Stay updated with current events and travel information via Google Search integration
- **📍 Location-based Search**: Find nearby hotels, restaurants, attractions, and more using OpenStreetMap
- **💬 Conversational Interface**: Natural language interaction with specialized travel agents
- **🎯 Personalized Suggestions**: Tailored recommendations for destinations and activities

## 🏗️ Architecture

The system uses a hierarchical multi-agent architecture:

```
Root Agent (Travel Planner Main)
    └── Travel Inspiration Agent
            ├── News Agent (Google Search Grounding)
            └── Places Agent (OpenStreetMap Integration)
```

### Agent Roles

- **Root Agent**: Main travel concierge coordinating the entire planning experience
- **Travel Inspiration Agent**: Helps users discover destinations and activities
- **News Agent**: Provides real-time travel events and news using Google Search
- **Places Agent**: Finds nearby locations and attractions using OpenStreetMap API

## 🚀 Getting Started

### Prerequisites

- Python 3.12 or higher
- Google Cloud account with ADK access
- API credentials for Google ADK

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/ai-travel-planner-adk.git
   cd ai-travel-planner-adk
   ```

2. **Install dependencies using uv (recommended)**
   ```bash
   uv pip install -e .
   ```

   Or using pip:
   ```bash
   pip install -e .
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   GOOGLE_API_KEY=your_google_api_key_here
   # Add other required environment variables
   ```

### Running the Application

```bash
python main.py
```

## 📦 Dependencies

- **google-adk** (>=1.21.0): Google's Agent Development Kit for building AI agents
- **geopy** (>=2.4.1): Geocoding and location services
- **python-dotenv** (>=1.2.1): Environment variable management

## 🛠️ Project Structure

```
travel-planner-with-adk/
├── main.py                          # Application entry point
├── pyproject.toml                   # Project configuration and dependencies
├── README.md                        # This file
├── .gitignore                       # Git ignore rules
├── .env                             # Environment variables (not in repo)
└── travel_planner/
    ├── agent.py                     # Root agent configuration
    ├── supporting_agents.py         # News and Places agents
    └── tools.py                     # Custom tools and integrations
```

## 💡 Usage Examples

### Finding a Destination
```
User: "I want to visit a beach destination in Southeast Asia"
Agent: Provides recommendations with news, events, and nearby attractions
```

### Discovering Local Attractions
```
User: "Find hotels near Eiffel Tower"
Agent: Lists nearby hotels with addresses using OpenStreetMap
```

### Getting Travel News
```
User: "What are the latest travel events in Japan?"
Agent: Provides current news and events using Google Search
```

## 🔧 Configuration

The application uses Gemini 2.5 Flash model by default. You can modify the model in the agent configuration files:

```python
LLM = "gemini-2.5-flash"  # Change to your preferred model
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Built with [Google Agent Development Kit (ADK)](https://github.com/google/adk)
- Powered by Gemini AI
- Location data from OpenStreetMap
- Geocoding by GeoPy/Nominatim

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Happy Traveling! ✈️🌴**