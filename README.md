# AI Smart Cultural Storyteller 🏛️🎭📚

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Gemini API](https://img.shields.io/badge/Gemini-API-orange.svg)](https://ai.google.dev/)
[![Gradio](https://img.shields.io/badge/Gradio-Interface-red.svg)](https://gradio.app/)
[![gTTS](https://img.shields.io/badge/gTTS-Audio-blue.svg)](https://gtts.readthedocs.io/)
[![MoviePy](https://img.shields.io/badge/MoviePy-Video-purple.svg)](https://zulko.github.io/moviepy/)

**AI Smart Cultural Storyteller** is an innovative platform that preserves and brings to life the rich heritage, folk tales, and history of Northern Indian regions (**Haryana, Punjab, and Rajasthan**) through AI-powered storytelling. The platform combines cultural authenticity with modern AI capabilities to create immersive multimedia experiences with **multilingual audio, AI-generated images, and interactive videos**.

---

## 🌟 Key Features

- **🎭 Authentic Cultural Heritage**: Carefully curated folk tales, historical narratives, and cultural stories from Haryana, Punjab & Rajasthan
- **🗣️ Multilingual Support**: Full language support for Hindi, Punjabi, English, Gujarati, Marathi, and Bengali
- **🎵 High-Quality Audio**: Professional text-to-speech narration using Google TTS with regional language support
- **🖼️ AI-Generated Visuals**: Dynamic image generation using Pollinations AI with HuggingFace fallback for visual storytelling
- **🎬 Video Creation**: Automated video generation combining images, audio narration, and synchronized captions
- **🌐 Interactive Web Interface**: Modern Gradio-based UI with tabbed navigation and real-time generation
- **📚 Rich Heritage Database**: Embedded cultural database with folk tales, historical sites, and cultural elements
- **⚡ Parallel Processing**: Concurrent image generation for optimal performance
- **🔄 Robust Fallback Systems**: Multiple layers of fallback for reliable operation

---

## 🏗️ Architecture Overview

### Single-File Architecture
The entire application is built as a monolithic system in `storyteller.py` with:

- **CulturalStoryteller Class**: Main orchestrator handling story generation, image creation, audio synthesis, and video production
- **Embedded Heritage Database**: Complete cultural information for three states built into the application
- **Gradio Web Interface**: Multi-tabbed interface for user interaction
- **AI Integration Layer**: Seamless integration with multiple AI services

### Core Components
1. **Story Generation Engine**: Uses Google Gemini 1.5-flash for culturally authentic narratives
2. **Multimodal Content Pipeline**: Generates text → images → audio → video in sequence
3. **Cultural Data Repository**: Embedded heritage information including folk tales, historical sites, and cultural elements
4. **Parallel Processing Engine**: ThreadPoolExecutor for concurrent image generation (5 images simultaneously)
5. **Comprehensive Fallback Systems**: Multiple API layers with graceful degradation

---

## 📂 Project Structure
```
Smart-Cultural-Storyteller/
│
├── storyteller.py     # Complete monolithic application (1,145+ lines)
├── requirements.txt   # Python dependencies
├── LICENSE           # MIT License
└── README.md         # This comprehensive documentation
```

**Note**: The entire application logic, UI, cultural database, and AI integrations are contained in the single `storyteller.py` file for maximum portability and ease of deployment.

---

## 🚀 Installation & Setup

### Prerequisites
- Python 3.10 or higher
- Internet connection for AI services
- Modern web browser

### 1. Clone the Repository
```bash
git clone https://github.com/nakuull/Smart-Cultural-Storyteller.git
cd Smart-Cultural-Storyteller
```

### 2. Install Dependencies
```bash
# Install core dependencies
pip install -r requirements.txt

# Optional: Install video generation support
pip install moviepy opencv-python

# Verify installation
pip check
```

### 3. Configure API Keys
```bash
# Required: Gemini API key (Free tier available)
export GEMINI_API_KEY="your_gemini_api_key_here"

# Optional: HuggingFace token for enhanced image generation
export HF_TOKEN="your_huggingface_token_here"
```

**Get API Keys:**
- **Gemini API**: Visit [Google AI Studio](https://ai.google.dev/) for free API access
- **HuggingFace Token**: Visit [HuggingFace Settings](https://huggingface.co/settings/tokens) (optional)

### 4. Launch Application
```bash
python3 storyteller.py
```

**Access Interface**: Open `http://127.0.0.1:7860` in your web browser

---

## 🔧 Technology Stack

### AI & Machine Learning
- **Google Gemini 1.5-flash**: Primary AI for story generation and image prompt creation
- **Pollinations AI**: Free image generation service (primary)
- **HuggingFace Inference API**: Image generation fallback with Stable Diffusion

### Audio & Video Processing
- **Google Text-to-Speech (gTTS)**: High-quality multilingual audio synthesis
- **MoviePy**: Video creation, editing, and caption integration
- **PIL/Pillow**: Image processing and manipulation

### Web Interface & Backend
- **Gradio**: Modern web interface with real-time interactions
- **Python asyncio**: Asynchronous processing
- **ThreadPoolExecutor**: Parallel image generation (3 worker threads)
- **Requests**: HTTP client with retry logic and session management

### Data Management
- **Embedded JSON structures**: Cultural heritage database
- **Temporary file management**: Efficient resource cleanup
- **Logging system**: Comprehensive error tracking and debugging

---

## 🎭 Cultural Content Database

### Haryana 🌾
**Historical Significance**: Home to Rakhigarhi, the largest Indus Valley Civilization site in India

- **Historical Sites**: 
  - Rakhigarhi - Indus Valley Civilization's largest site
  - Kurukshetra - Land of the Bhagavad Gita
  - Panipat - Historic battlefield
  - Thanesar - Ancient religious center

- **Folk Tales**: 
  - The Legend of Prithviraj Chauhan and Princess Sanyogita
  - The Tale of Raja Rasalu of Sialkot
  - The Story of Birbal and the Farmer's Wisdom
  - The Legend of Kurukshetra and the Mahabharata
  - The Tale of the Brave Jat Warriors

- **Cultural Elements**: 
  - Traditional wrestling (Kushti)
  - Folk dances like Ghoomar
  - Agricultural festivals and cattle rearing traditions

### Punjab 🌟
**Historical Significance**: Land of five rivers and spiritual center of Sikhism

- **Historical Sites**: 
  - Golden Temple - Spiritual center of Sikhism
  - Anandpur Sahib - Birthplace of Khalsa
  - Takht Sri Patna Sahib
  - Jallianwala Bagh - Memorial of sacrifice

- **Folk Tales**: 
  - The Legend of Heer Ranjha
  - The Tale of Sassi Punnu
  - The Story of Sohni Mahiwal
  - The Legend of Mirza Sahiban
  - The Tale of Guru Nanak's Travels

- **Cultural Elements**: 
  - Bhangra and Giddha dances
  - Punjabi literature and poetry
  - Agricultural prosperity and Sikh traditions

### Rajasthan 🏰
**Historical Significance**: Desert kingdom with rich royal heritage and architectural marvels

- **Historical Sites**: 
  - Chittorgarh Fort - Symbol of Rajput valor
  - Amber Fort - Architectural marvel
  - Jaisalmer - The Golden City
  - Mehrangarh Fort - Jodhpur's crown

- **Folk Tales**: 
  - The Legend of Meera Bai
  - The Tale of Padmavati and Alauddin Khilji
  - The Story of Maharana Pratap
  - The Legend of Dhola Maru
  - The Tale of the Desert Rose

- **Cultural Elements**: 
  - Rajasthani folk music and dance
  - Desert culture and lifestyle
  - Rajput traditions and colorful festivals

---

## 🛠️ Development Guide

### Running Tests & Debugging
```bash
# Syntax validation
python3 -m py_compile storyteller.py

# Test imports
python3 -c "from storyteller import CulturalStoryteller; print('✅ Imports successful')"

# Check dependencies
pip check

# Test core functionality
python3 -c "
from storyteller import CulturalStoryteller
st = CulturalStoryteller()
print('📍 States available:', list(st.heritage_data.keys()))
print('🗣️ Languages supported:', list(st.languages.keys()))
print('✅ Core functionality working')
"
```

### Performance Optimization Settings
- **Story Length**: Limited to 300-500 words for faster generation
- **Concurrent Processing**: 3 worker threads for image generation
- **API Timeouts**: 15s for Pollinations AI, 30s for HuggingFace
- **Memory Management**: Automatic cleanup of temporary files and multimedia clips

### Cultural Data Management
```bash
# Extract heritage database
python3 -c "
from storyteller import CulturalStoryteller
import json
st = CulturalStoryteller()
print(json.dumps(st.heritage_data, indent=2))
" > heritage_data_export.json
```

### Adding New Cultural Regions
1. **Extend Heritage Database**: Add new state entry in `heritage_data` dictionary
2. **Update UI Components**: Add state to dropdown choices in Gradio interface
3. **Add Visual Elements**: Include state-specific imagery keywords and color schemes
4. **Test Cultural Authenticity**: Verify story generation maintains cultural accuracy

---

## 🎯 Usage Examples

### Basic Story Generation
1. **Select State**: Choose from Haryana, Punjab, or Rajasthan
2. **Choose Story Type**: Folk tale, historical narrative, or random story
3. **Set Language**: Pick from 6 supported languages
4. **Optional Custom Prompt**: Add specific story requirements
5. **Generate**: Creates complete multimedia story package

### Output Components
- **📖 Text Story**: 300-500 word culturally authentic narrative
- **🎵 Audio Narration**: MP3 file with high-quality TTS
- **🖼️ Visual Scenes**: 5 AI-generated images depicting story scenes
- **🎬 Video/Slideshow**: Combined multimedia presentation with captions

---

## 🔄 Fallback Architecture

### Image Generation Pipeline
1. **Primary**: Pollinations AI (free, reliable)
2. **Secondary**: HuggingFace Inference API
3. **Tertiary**: Stylized placeholder images with state-specific theming

### Video Creation Options
1. **Primary**: MoviePy video with synchronized captions
2. **Fallback**: Interactive HTML slideshow with audio controls

### Error Handling Strategy
- **Comprehensive Logging**: Different severity levels for debugging
- **Graceful Degradation**: System continues operating with reduced functionality
- **Timeout Management**: Prevents hanging on API failures
- **Resource Cleanup**: Automatic cleanup of temporary files and resources

---

## 📈 Current Status & Roadmap

### ✅ Implemented Features
- ✅ Complete multimodal story generation pipeline
- ✅ Multilingual support with 6 languages
- ✅ AI-powered image generation with fallbacks
- ✅ Professional audio narration
- ✅ Video creation with caption integration
- ✅ Interactive web interface
- ✅ Rich cultural heritage database
- ✅ Parallel processing for performance
- ✅ Comprehensive error handling
- ✅ State-specific visual styling

### 🔮 Future Enhancements
- 📱 **Mobile Application**: Native iOS/Android apps with offline capabilities
- 🎭 **Emotion-Driven Narration**: Voice modulation based on story mood
- 🌍 **Extended Regional Coverage**: Additional Indian states and cultural regions
- 👥 **Community Contributions**: User-submitted regional stories and folklore
- 🎨 **Advanced Visuals**: Animated videos and enhanced visual effects
- 🔊 **Voice Cloning**: Regional accent authenticity
- 📊 **Analytics Dashboard**: Usage metrics and popular content tracking
- 🎮 **Interactive Elements**: Choose-your-own-adventure style stories

---

## 🤝 Contributing

### Ways to Contribute
- **Cultural Content**: Submit authentic folk tales and historical stories
- **Language Support**: Add new regional languages and dialects
- **Code Improvements**: Enhance performance, add features, fix bugs
- **Documentation**: Improve guides and add usage examples
- **Testing**: Report issues and help with quality assurance

### Development Principles
1. **Cultural Sensitivity**: All content must be culturally accurate and respectful
2. **Multimodal Consistency**: Ensure generated images align with story narratives
3. **Fallback Implementation**: Always provide graceful degradation for API failures
4. **Resource Management**: Clean up temporary files and close multimedia clips
5. **Language Authenticity**: Maintain regional language accuracy
6. **Performance Optimization**: Keep generation times reasonable

---

## ⚠️ Important Notes

### API Requirements
- **Gemini API Key**: Required for story generation (free tier available)
- **HuggingFace Token**: Optional but recommended for better image generation
- **Internet Connection**: Required for AI services

### System Requirements
- **Python**: 3.10+ recommended
- **RAM**: 2GB minimum, 4GB recommended
- **Storage**: 500MB for dependencies, additional space for generated content
- **Network**: Stable internet connection for AI API calls

### Cultural Authenticity
All stories are generated using AI with cultural prompts and heritage database context. While efforts are made to ensure authenticity, users should verify historical and cultural accuracy for academic or educational use.

---

## 🆘 Troubleshooting

### Common Issues

**API Key Errors**
```bash
# Check if API key is set
echo $GEMINI_API_KEY

# If empty, set the key
export GEMINI_API_KEY="your_actual_key_here"
```

**Import Errors**
```bash
# Reinstall dependencies
pip install -r requirements.txt --force-reinstall

# For video issues
pip install moviepy opencv-python
```

**Performance Issues**
- Reduce concurrent threads in code (default: 3)
- Use faster internet connection
- Try different times for API availability

### Getting Help
- **Issues**: Report bugs on GitHub Issues
- **Questions**: Check existing documentation first
- **Feature Requests**: Submit via GitHub Issues with detailed description

---

## 📊 Technical Specifications

### Performance Metrics
- **Story Generation**: 10-30 seconds
- **Image Generation**: 5-15 seconds per image (parallel)
- **Audio Synthesis**: 5-10 seconds
- **Video Creation**: 30-60 seconds
- **Total Pipeline**: 1-3 minutes for complete story

### Resource Usage
- **Memory**: ~500MB during generation
- **CPU**: Moderate usage during video processing
- **Network**: ~10-50MB per story generation
- **Storage**: Temporary files cleaned automatically

---

## 📄 License

MIT License - Copyright (c) 2025 Nakul

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

**THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.**

---

## 🙏 Acknowledgments

- **Google AI**: For Gemini API and gTTS services
- **Pollinations AI**: For free image generation service
- **HuggingFace**: For AI model hosting and inference
- **Gradio Team**: For the excellent web interface framework
- **Cultural Heritage**: Inspired by the rich traditions of Northern India
- **Open Source Community**: For the amazing tools and libraries

---

**Made with ❤️ for preserving and sharing cultural heritage through technology**
