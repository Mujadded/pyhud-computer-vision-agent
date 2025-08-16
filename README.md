# 🚀 AI Vision Agent Workshop

## Building an AI Agent that "Sees" and Responds

**Workshop by PyData Huddersfield**  
**Duration: 90 minutes**  
**Prerequisites: Basic Python knowledge**

---

## 🎯 What You'll Build

By the end of this workshop, you'll have created an AI agent that:
- Captures images from webcam or screenshots
- Detects objects and reads text
- Provides intelligent responses using LLMs
- Can be customized for your own use cases

## 🛠️ What You'll Learn

- Computer vision with OpenCV
- **Image loading and processing** (screenshots, uploads, sample images)
- **Object detection with YOLOv8** (including visual bounding boxes!)
- OCR with Pytesseract
- **LLM integration with DeepSeek API** (real AI responses!)
- Building intelligent agents

## 📚 Workshop Structure

1. **Part 1: Setup & Dependencies** (10 min) - Environment setup
2. **Part 2: Image Capture** (15 min) - Webcam & screenshot capture
3. **Part 3: Signal Extraction** (25 min) - Object detection & OCR
4. **Part 4: LLM Integration** (25 min) - Building intelligent responses
5. **Part 5: Advanced Use Cases** (15 min) - Real-world applications
6. **Part 6: Customization & Next Steps** (10 min) - Resources & next steps

## �� Getting Started

### Option 1: Google Colab (Recommended for Workshop)

1. Open [Google Colab](https://colab.research.google.com/)
2. Create a new notebook
3. Copy each part's code into separate cells
4. Run cells sequentially

### Option 2: Local Development

1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open Jupyter notebook: `jupyter notebook`
4. Copy code from each part file

## 📁 Workshop Files

- `01_setup.py` - Package installation and imports
- `02_image_capture.py` - Webcam capture and image handling
- `03_signal_extraction.py` - Object detection and OCR
- `04_llm_integration.py` - AI agent creation and LLM integration
- `05_advanced_use_cases.py` - Railway safety and document analysis
- `06_customization_next_steps.py` - Customization and workshop wrap-up

## 🔧 Dependencies

- OpenCV (cv2)
- Ultralytics YOLOv8
- Pytesseract (OCR)
- Pillow (PIL)
- LangChain
- PyTorch
- Matplotlib
- NumPy
- Requests (for DeepSeek API)

## 🚀 DeepSeek API Integration

**Enhanced AI Responses**: This workshop now supports DeepSeek API for real, intelligent AI analysis!
- **With API Key**: Get sophisticated, context-aware responses
- **Without API Key**: Use built-in fallback responses (workshop still functions)
- **Cost**: Minimal (~$0.01-0.10 per workshop session)
- **Setup**: Simple API key configuration in Part 4

**Get your DeepSeek API key at**: [https://platform.deepseek.com/](https://platform.deepseek.com/)

## 🎯 Workshop Challenges

1. **Challenge 1**: Load and process your first image (sample or upload)
2. **Challenge 2**: Extract objects and text from images with **visual bounding boxes**
3. **Challenge 3**: Get your first AI response
4. **Challenge 4**: Test specialized safety detection
5. **Final Challenge**: Customize your own AI agent

## �� Real-World Applications

- **Railway Safety**: Hazard detection and monitoring
- **Document Analysis**: Whiteboard transcription and summarization
- **Logistics**: Image-tag workflows and quality control
- **Manufacturing**: Quality assurance and defect detection
- **Retail**: Customer analytics and inventory management

## 🚀 Next Steps

### Immediate Projects
- Live video hazard monitoring
- Document digitization and analysis
- Quality control automation
- Retail analytics systems

### Advanced Features
- Real-time video processing
- Database and API integration
- Custom model training
- Multi-camera systems
- Alert and notification systems

### 🎯 Create Custom Datasets
Want to detect objects specific to your domain? Use **VisionHowl.com**!
- Upload and label your own images
- Create custom object detection datasets
- Train models for your specific use cases
- Export in YOLO, COCO, and other formats
- Perfect for industry-specific applications

**Start creating your dataset at: [https://visionhowl.com](https://visionhowl.com)**

## 📚 Resources

- [OpenCV Documentation](https://docs.opencv.org/)
- [Ultralytics YOLOv8](https://docs.ultralytics.com/)
- [LangChain Documentation](https://python.langchain.com/)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [PyData Huddersfield](https://www.meetup.com/pydata-huddersfield/)

## 🤝 Community

- Share your results on GitHub
- Tag PyData Huddersfield on LinkedIn
- Use hashtags: #PyData #AI #ComputerVision
- Join our community for more workshops

## 📝 Workshop Notes

### Tips for Success
- Run cells sequentially
- Don't worry about errors - they're learning opportunities
- Experiment with different images
- Customize the code for your interests
- Ask questions and collaborate

### Common Issues
- **Webcam not working**: Use sample images instead
- **Model loading slow**: First run takes time, subsequent runs are faster
- **Memory issues**: Restart runtime if needed
- **Package conflicts**: Use the exact versions specified

---

**Happy coding! 🚀👨‍💻👩‍💻**

*Built with ❤️ by PyData Huddersfield*
