# AI-Powered Local Development Assistant

A sophisticated local-only AI application that provides intelligent code analysis, file management, and automated workspace improvements. Built with FastAPI, Ollama, and Tauri for cross-platform desktop deployment.

## 🚀 Core Features

### 🤖 **AI-Powered Chat Interface**
- **Real-time streaming responses** with separate "Thinking" and "Answer" panels
- **Chat memory and context** - AI remembers previous conversations
- **Model selection** - Choose from available Ollama models
- **Intelligent ZIP detection** - Automatically analyzes uploaded ZIP files
- **File content awareness** - AI can read and analyze files in your workspace

### 📁 **Advanced File Management**
- **File upload system** - Upload individual files or ZIP archives
- **ZIP extraction and analysis** - Extract ZIP files to workspace for full access
- **File content caching** - AI remembers files from uploaded ZIPs
- **Workspace management** - Set custom workspace directories
- **File operations** - Read, write, delete files in workspace

### 🔧 **AI-Powered Code Analysis & Fixing**
- **Automated error detection** - AI analyzes code for bugs and issues
- **Intelligent code fixing** - Automatic fixes for common programming errors
- **Multi-language support** - Python, JavaScript, TypeScript, HTML, CSS, and more
- **Fix report generation** - Detailed reports of what was fixed
- **Fixed file packaging** - Creates new ZIP with corrected files

### 🧠 **Two-Stage AI Workspace Analysis**
- **Stage 1: Suggestion Generation**
  - Uses specialized models: `deepseek-r1:32b`, `gpt-oss:20b`, `gemma3:27b`
  - Generates innovative feature suggestions and improvements
  - Focuses on new features, optimizations, security, UX, and integrations

- **Stage 2: Implementation Enhancement**
  - Uses `qwen3-coder:30b` for detailed implementation
  - Provides complete code with integration instructions
  - Includes testing recommendations and risk assessment

### 🖥️ **Desktop Application**
- **Tauri-based desktop app** - Cross-platform (Windows, macOS, Linux)
- **Auto-start/stop backend** - Seamless backend management
- **Health monitoring** - Real-time backend status indicator
- **System tray integration** - Background operation support

## 🏗️ Architecture

### **Backend (FastAPI)**
- **Port**: 8765
- **AI Integration**: Ollama local LLM server
- **File Processing**: ZIP handling, workspace management
- **Streaming**: Server-Sent Events (SSE) for real-time responses
- **Error Handling**: Robust error handling with fallback mechanisms

### **Frontend (HTML/CSS/JavaScript)**
- **Modern UI** with responsive design
- **Real-time updates** via SSE streaming
- **File upload interface** with drag-and-drop support
- **Workspace management** panel
- **Chat history** with persistent storage
- **Model selection** dropdown
- **Processing indicators** and status updates

### **AI Models Integration**
- **Primary Model**: `qwen3-coder:30b` (default for chat and implementation)
- **Suggestion Models**: `deepseek-r1:32b`, `gpt-oss:20b`, `gemma3:27b`
- **Fallback System**: Basic suggestions if AI models fail
- **Timeout Management**: 240s for suggestions, 120s for implementation

## 📋 Current Capabilities

### **File Operations**
- ✅ Upload individual files
- ✅ Upload and extract ZIP archives
- ✅ Read file contents
- ✅ Write new files
- ✅ Delete files
- ✅ List workspace files
- ✅ Set custom workspace directories

### **AI Analysis**
- ✅ Chat with context awareness
- ✅ ZIP file content analysis
- ✅ Code error detection and fixing
- ✅ Workspace improvement suggestions
- ✅ Multi-model AI analysis
- ✅ Implementation code generation

### **User Interface**
- ✅ Real-time streaming responses
- ✅ Separate thinking/answer panels
- ✅ File upload interface
- ✅ Workspace management
- ✅ Model selection
- ✅ Chat history
- ✅ Processing indicators

### **Desktop Features**
- ✅ Cross-platform desktop app
- ✅ Auto-backend management
- ✅ Health monitoring
- ✅ System tray support

## 🔧 Technical Specifications

### **Dependencies**
- **Python**: 3.8+
- **FastAPI**: Web framework
- **Uvicorn**: ASGI server
- **Requests**: HTTP client
- **Ollama**: Local LLM server
- **Tauri**: Desktop framework
- **Rust**: Tauri backend

### **Configuration**
- **Environment Variables**: `.env` file for service URLs
- **Model Configuration**: `router/config.yaml`
- **Timeout Settings**: 240s for suggestions, 120s for implementation
- **File Limits**: 20 files max, 800 chars per file for analysis

### **Security Features**
- **Local-only operation** - No external API calls
- **File validation** - Binary file detection and skipping
- **Error handling** - Graceful degradation on failures
- **Input sanitization** - Safe file processing

## 🚀 Getting Started

### **Prerequisites**
1. Python 3.8+ installed
2. Ollama installed and running
3. Required models pulled:
   - `qwen3-coder:30b`
   - `deepseek-r1:32b`
   - `gpt-oss:20b`
   - `gemma3:27b`

### **Installation**
1. Clone the repository
2. Create virtual environment: `python -m venv .venv`
3. Activate environment: `.\.venv\Scripts\Activate.ps1`
4. Install dependencies: `pip install -r requirements.txt`
5. Configure `.env` file with service URLs
6. Start backend: `python backend\real_main.py`
7. Open browser: `http://localhost:8765`

### **Desktop App**
1. Navigate to `desktop/` directory
2. Install Rust dependencies: `cargo build`
3. Build desktop app: `cargo tauri build`
4. Run desktop app: `cargo tauri dev`

## 📈 Future Enhancement Opportunities

### **Potential Improvements**
- **Plugin System**: Extensible architecture for custom features
- **Database Integration**: Persistent storage for larger datasets
- **Multi-workspace Support**: Manage multiple project workspaces
- **Version Control Integration**: Git operations and diff analysis
- **Advanced Code Analysis**: Static analysis, dependency tracking
- **Collaborative Features**: Multi-user workspace sharing
- **API Documentation**: Auto-generated API docs
- **Testing Framework**: Automated test generation
- **Performance Monitoring**: Real-time performance metrics
- **Security Scanning**: Vulnerability detection and reporting

### **Integration Opportunities**
- **IDE Extensions**: VS Code, IntelliJ integration
- **CI/CD Pipeline**: Automated code review and deployment
- **Cloud Services**: Optional cloud backup and sync
- **External APIs**: GitHub, GitLab, Jira integration
- **Container Support**: Docker and Kubernetes analysis

---

## 🤖 **AI Enhancement Instructions**

**For AI Models**: When analyzing this application for improvements, please:

1. **Read this entire README** to understand current capabilities
2. **Analyze the codebase structure** and identify implementation opportunities
3. **Suggest exactly 5 specific, actionable improvements** that would make this application better
4. **Focus on features that can be implemented** with the current architecture
5. **Prioritize user experience improvements** and practical functionality
6. **Consider integration opportunities** with existing features
7. **Provide implementation guidance** for where changes should be made

**Suggested Focus Areas:**
- User interface enhancements
- Performance optimizations
- New feature integrations
- Code quality improvements
- Developer experience enhancements
- Security and reliability improvements

## 🤝 Contributing

This application is designed for local development and personal use. The modular architecture allows for easy extension and customization.

## 📄 License

This project is designed for local development use. Please ensure compliance with Ollama model licenses and usage terms.

---

**Current Version**: 1.0.0  
**Last Updated**: December 2024  
**AI Models**: Ollama-based local inference  
**Architecture**: FastAPI + Tauri + Ollama
