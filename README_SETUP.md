# Setup Instructions for Jarvis AI Assistant

## Prerequisites
- Python 3.8 or higher
- Git

## Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Shubhamprajap/jarvis-ai-assistant.git
   cd jarvis-ai-assistant
   ```

2. **Set up virtual environment:**
   ```bash
   python -m venv venv
   ```

3. **Activate virtual environment:**
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies:**
   ```bash
   pip install -r Requirements.txt
   ```

5. **Configure environment variables:**
   - Copy `.env.example` to `.env` (if available) or create `.env` file
   - Add your API keys and configuration:
     ```
     Username=YourUsername
     Assistantname=Jarvis
     # Add other required API keys (e.g., Groq, ElevenLabs, etc.)
     ```

6. **Run the application:**
   ```bash
   python Main.py
   ```

## Notes
- Ensure PyQt5 is installed, as it's required for the GUI.
- If you encounter issues with PyQt5, try installing it separately: `pip install PyQt5`
- The application uses various APIs; make sure to obtain and configure the necessary API keys in the `.env` file.
