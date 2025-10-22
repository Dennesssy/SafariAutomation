# Safari RPA Automation

A comprehensive framework for building Robotic Process Automation (RPA) tools that control Safari browser programmatically, inspired by AdsPower's schema-driven approach.

## 📁 Project Structure

### **1. web-driver/**
**Web automation (like RPA)**
- Use WebDriver (SafariDriver) via XCTest or swift-webdriver bindings
- Automated browsing, form filling, data extraction
- Cross-platform web automation compatibility

### **2. ui-automation/**
**UI automation (system-level clicks)**
- Use Accessibility API (AXUIElement)
- System-level UI interaction and control
- Visual element identification and manipulation

### **3. wk-webview/**
**Simple navigation / script injection**
- Use WKWebView in a Swift app
- Embedded web content control
- JavaScript injection and DOM manipulation

### **4. applescript-bridge/**
**App-level control (tabs, windows, URLs)**
- Use AppleScript / ScriptingBridge in Swift
- Safari application-level automation
- Tab management, navigation, window control

## 🎯 Safari RPA Framework Goal

Build a custom RPA system similar to AdsPower with:

### **Schema-Driven Architecture**
- **JSON Configuration** - Define automation workflows declaratively
- **Modular Actions** - Reusable automation components
- **Multi-Method Support** - Combine all 4 automation approaches
- **Cross-Platform** - macOS Safari automation capabilities

### **Target Capabilities**
- ✅ Multi-tab management and orchestration
- ✅ Form automation and data entry
- ✅ Content extraction and scraping
- ✅ Session and cookie management
- ✅ Proxy and user agent rotation
- ✅ Screenshot and visual automation
- ✅ JavaScript execution and DOM manipulation
- ✅ File downloads and uploads

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Safari RPA Framework                 │
├─────────────────────────────────────────────────────────┤
│                  JSON Schema Engine                     │
│  ┌─────────────┬─────────────┬─────────────┬───────────┐ │
│  │ WebDriver   │UI Automation│ WKWebView  │AppleScript│ │
│  │ Engine      │ Engine      │ Engine      │ Bridge     │ │
│  └─────────────┴─────────────┴─────────────┴───────────┘ │
├─────────────────────────────────────────────────────────┤
│                    Swift Executor                        │
│  ┌─────────────┬─────────────┬─────────────┬───────────┐ │
│  │ Session Mgr │ Action Queue│Error Handler│Logger     │ │
│  └─────────────┴─────────────┴─────────────┴───────────┘ │
├─────────────────────────────────────────────────────────┤
│                    Safari Browser                         │
│  ┌─────────────┬─────────────┬─────────────┬───────────┐ │
│  │ Tab Control │ Navigation  │ Content     │Windows    │ │
│  │             │             │ Extraction  │           │ │
│  └─────────────┴─────────────┴─────────────┴───────────┘ │
└─────────────────────────────────────────────────────────┘
```

## 📋 Implementation Plan

### Phase 1: Foundation
- [ ] Research Safari WebDriver capabilities
- [ ] Design JSON schema specification
- [ ] Create Swift project structure
- [ ] Implement basic session management

### Phase 2: Engine Development
- [ ] WebDriver engine implementation
- [ ] UI automation engine development
- [ ] WKWebView integration
- [ ] AppleScript bridge construction

### Phase 3: Integration
- [ ] Unified executor implementation
- [ ] Error handling and recovery
- [ ] Logging and monitoring
- [ ] Performance optimization

### Phase 4: Advanced Features
- [ ] Multi-session orchestration
- [ ] Proxy and fingerprinting
- [ ] Visual recognition capabilities
- [ ] Cloud management interface

## 🔧 Technical Requirements

### **Dependencies**
- Xcode 15+
- macOS 13+ (Ventura)
- Safari 16+
- Swift 5.9+

### **Frameworks**
- `WebKit` - WKWebView and WebDriver support
- `XCTest` - Testing and automation
- `ApplicationServices` - Accessibility API
- `ScriptingBridge` - AppleScript integration

### **External Libraries**
- `swift-webdriver` - WebDriver client implementation
- `SwiftyJSON` - JSON parsing and manipulation
- `Alamofire` - HTTP networking
- `SnapshotTesting` - Visual testing

## 📊 Schema Design (AdsPower-Inspired)

```json
{
  "profile": {
    "name": "Safari RPA Session",
    "browser": "safari",
    "version": "16.0+",
    "platform": "macos"
  },
  "automation": {
    "engine": "web-driver|ui-automation|wk-webview|applescript",
    "actions": [
      {
        "type": "navigate",
        "url": "https://example.com",
        "wait": "networkidle"
      },
      {
        "type": "extract",
        "selector": "div.content",
        "attribute": "text",
        "save_as": "extracted_data"
      }
    ]
  },
  "session": {
    "proxy": null,
    "user_agent": "Mozilla/5.0...",
    "cookies": [],
    "headers": {}
  }
}
```

## 🎯 Use Cases

### **Web Testing**
- Automated regression testing
- Cross-browser compatibility
- Performance monitoring
- Visual regression testing

### **Data Extraction**
- Web scraping automation
- Content aggregation
- Price monitoring
- Social media automation

### **Form Automation**
- Account creation
- Data submission
- Batch processing
- Survey completion

### **Business Process**
- Order processing
- Data entry automation
- Report generation
- Workflow orchestration

## 🚀 Getting Started

### **Prerequisites**
1. Install Xcode from Mac App Store
2. Enable Safari Developer Mode
3. Configure Safari WebDriver settings
4. Clone this repository

### **Quick Start**
```bash
cd /Users/denn/Development/SafariAutomation
# Open in Xcode
open SafariRPA.xcodeproj
# Run tests
xcodebuild test
```

## 📚 Documentation

- [WebDriver Implementation](web-driver/README.md)
- [UI Automation Guide](ui-automation/README.md)
- [WKWebView Integration](wk-webview/README.md)
- [AppleScript Bridge](applescript-bridge/README.md)
- [Schema Specification](docs/schema.md)
- [API Reference](docs/api.md)

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Implement your feature
4. Add tests and documentation
5. Submit pull request

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

---

**Note**: This framework is designed for legitimate automation and testing purposes. Please ensure compliance with website terms of service and applicable regulations when using these tools.