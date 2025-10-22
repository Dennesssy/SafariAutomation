# WebDriver Automation Engine

Web automation using Safari WebDriver via XCTest and swift-webdriver bindings for RPA operations.

## 🎯 Capabilities

### **WebDriver Commands**
- **Navigation**: URL loading, page refresh, forward/back
- **Element Interaction**: Click, type, clear, submit
- **Element Location**: CSS selectors, XPath, ID, class name
- **Wait Strategies**: Implicit/explicit waits, page load conditions
- **JavaScript Execution**: Script injection, DOM manipulation
- **Screenshot**: Full page and element screenshots
- **Cookies**: Get, set, delete cookies
- **Windows/Tabs**: Create, close, switch between tabs

### **Safari-Specific Features**
- **SafariDriver**: Native WebDriver support
- **Mobile Simulation**: Responsive testing capabilities
- **Performance Metrics**: Page load times, resource timing
- **Console Logs**: JavaScript console access
- **Network Monitoring**: Request/response interception

## 🔧 Implementation

### **Dependencies**
```swift
// Swift Package Manager
dependencies: [
    .package(url: "https://github.com/alisoftware/swift-webdriver.git", from: "2.0.0")
]
```

### **Basic Usage**
```swift
import WebDriver

class SafariWebDriverEngine {
    private var driver: WebDriver

    init() async throws {
        // Start Safari WebDriver session
        driver = try await WebDriver()
        let capabilities = [
            "browserName": "safari",
            "platformName": "mac"
        ]
        try await driver.createSession(capabilities)
    }

    func navigate(to url: String) async throws {
        try await driver.get(url)
    }

    func findElement(by selector: String) async throws -> WebElement {
        return try await driver.findElement(.cssSelector, selector)
    }

    func click(element: WebElement) async throws {
        try await element.click()
    }
}
```

## 📋 Supported Commands

### **Navigation**
```json
{
  "type": "navigate",
  "url": "https://example.com",
  "wait": "networkidle"
}
```

### **Element Interaction**
```json
{
  "type": "click",
  "selector": "#submit-button",
  "wait": "element_visible"
}
```

### **Form Input**
```json
{
  "type": "type",
  "selector": "input[name='username']",
  "value": "test_user",
  "clear": true
}
```

### **Content Extraction**
```json
{
  "type": "extract",
  "selector": "div.content",
  "attribute": "text",
  "save_as": "extracted_data"
}
```

### **JavaScript Execution**
```json
{
  "type": "execute_script",
  "script": "return document.title;",
  "save_as": "page_title"
}
```

## 🔍 Element Location Strategies

### **Supported Selectors**
- **CSS Selector**: `div.container > p.highlight`
- **XPath**: `//div[@class='container']//p[@class='highlight']`
- **ID**: `#main-content`
- **Class Name**: `.content-section`
- **Tag Name**: `h1`
- **Name Attribute**: `[name='username']`
- **Link Text**: `Click here`
- **Partial Link Text**: `Click`

### **Wait Conditions**
- **element_present**: Element exists in DOM
- **element_visible**: Element is visible
- **element_clickable**: Element can be clicked
- **element_absent**: Element no longer exists
- **network_idle**: No active network requests
- **page_load**: Page fully loaded
- **title_contains**: Page title contains text
- **url_contains**: URL contains text

## 🚀 Advanced Features

### **Multi-Tab Management**
```swift
func openNewTab() async throws -> String {
    let handle = try await driver.switchTo().newWindow(WindowType.tab)
    return handle
}

func switchToTab(handle: String) async throws {
    try await driver.switchTo().window(handle)
}
```

### **Cookie Management**
```swift
func setCookie(name: String, value: String, domain: String) async throws {
    let cookie = Cookie(name: name, value: value, domain: domain)
    try await driver.manage().addCookie(cookie)
}

func getAllCookies() async throws -> [Cookie] {
    return try await driver.manage().cookies
}
```

### **Screenshot Capabilities**
```swift
func takeScreenshot() async throws -> Data {
    return try await driver.getScreenshot()
}

func takeElementScreenshot(element: WebElement) async throws -> Data {
    return try await element.getScreenshot()
}
```

### **JavaScript Execution**
```swift
func executeScript(_ script: String, args: [Any] = []) async throws -> Any {
    return try await driver.executeScript(script, arguments: args)
}
```

## ⚡ Performance Optimization

### **Session Management**
- Connection pooling for multiple WebDriver sessions
- Session reuse for sequential operations
- Automatic session cleanup and recovery

### **Wait Strategies**
- Smart wait conditions based on element state
- Adaptive timeout adjustment
- Parallel wait condition evaluation

### **Resource Management**
- Memory-efficient element handling
- Garbage collection optimization
- Network request throttling

## 🛠️ Configuration

### **Safari WebDriver Setup**
1. Enable Safari Developer Mode:
   ```
   Safari → Settings → Advanced → "Show Develop menu"
   ```

2. Enable Remote Automation:
   ```
   Safari → Settings → Advanced → "Allow Remote Automation"
   ```

3. Start WebDriver service:
   ```bash
   safaridriver --port 7089
   ```

### **Runtime Configuration**
```swift
struct WebDriverConfig {
    let port: Int = 7089
    let host: String = "localhost"
    let capabilities: [String: Any] = [
        "browserName": "safari",
        "platformName": "mac",
        "safari:automaticInspection": true,
        "safari:useTechnologyPreview": false
    ]
}
```

## 🧪 Testing

### **Unit Tests**
```swift
import XCTest
@testable import SafariRPA

class WebDriverEngineTests: XCTestCase {
    var engine: SafariWebDriverEngine!

    override func setUp() async throws {
        engine = try await SafariWebDriverEngine()
    }

    func testNavigation() async throws {
        try await engine.navigate(to: "https://example.com")
        let title = try await engine.getTitle()
        XCTAssertEqual(title, "Example Domain")
    }
}
```

### **Integration Tests**
- Multi-page navigation workflows
- Form submission and validation
- Content extraction accuracy
- Error handling and recovery

## 📊 Error Handling

### **Common Errors**
- **NoSuchElement**: Element not found
- **StaleElementReference**: Element no longer attached
- **Timeout**: Operation timed out
- **WebDriverError**: General WebDriver failure

### **Recovery Strategies**
- Automatic retry with exponential backoff
- Alternative selector fallbacks
- Session recreation on fatal errors
- Graceful degradation for non-critical failures

## 📝 Logging

### **Log Levels**
- **ERROR**: Fatal errors stopping execution
- **WARN**: Non-fatal issues and deprecations
- **INFO**: General operation information
- **DEBUG**: Detailed execution traces
- **TRACE**: Step-by-step execution flow

### **Log Format**
```json
{
  "timestamp": "2024-10-22T20:30:00Z",
  "level": "INFO",
  "component": "WebDriver",
  "action": "navigate",
  "url": "https://example.com",
  "duration_ms": 1250,
  "session_id": "session_123456"
}
```