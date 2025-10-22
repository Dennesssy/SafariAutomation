# Safari RPA Schema Specification

A comprehensive JSON schema definition for Safari automation workflows, inspired by AdsPower's configuration approach.

## 🏗️ Schema Overview

```json
{
  "$schema": "https://safari-rpa.dev/schema/v1.json",
  "profile": "Profile Definition",
  "automation": "Workflow Definition",
  "session": "Session Configuration",
  "variables": "Global Variables",
  "environment": "Environment Settings"
}
```

## 📋 Root Schema Structure

```json
{
  "schema_version": "1.0.0",
  "profile": {
    "name": "My Safari RPA Session",
    "description": "Automated web data extraction",
    "version": "1.0.0",
    "author": "RPA Developer",
    "tags": ["scraping", "automation", "safari"]
  },
  "automation": {
    "engine": "web-driver",
    "max_retries": 3,
    "timeout": 30000,
    "actions": [...]
  },
  "session": {
    "headless": false,
    "proxy": {...},
    "user_agent": "...",
    "viewport": {...},
    "cookies": [...],
    "local_storage": {...}
  },
  "variables": {
    "BASE_URL": "https://example.com",
    "USERNAME": "user123",
    "API_KEY": "${env.API_KEY}"
  },
  "environment": {
    "development": true,
    "debug": true,
    "log_level": "info"
  }
}
```

## 🎯 Automation Actions

### **Navigation Actions**

#### Navigate to URL
```json
{
  "type": "navigate",
  "url": "${BASE_URL}/login",
  "wait": "networkidle",
  "timeout": 10000,
  "screenshot": true,
  "on_error": {
    "retry": true,
    "fallback": "use_ui_automation"
  }
}
```

#### Refresh Page
```json
{
  "type": "refresh",
  "wait": "page_load",
  "clear_cache": false
}
```

### **Element Interaction Actions**

#### Click Element
```json
{
  "type": "click",
  "selector": "#submit-button",
  "method": "css_selector",
  "wait": "element_clickable",
  "scroll_into_view": true,
  "double_click": false,
  "right_click": false,
  "coordinates": {
    "x": 0,
    "y": 0
  }
}
```

#### Type Text
```json
{
  "type": "type",
  "selector": "input[name='username']",
  "value": "${USERNAME}",
  "clear": true,
  "append": false,
  "delay": 100,
  "human_typing": true
}
```

#### Select Dropdown
```json
{
  "type": "select",
  "selector": "select[name='country']",
  "value": "US",
  "by": "value",
  "multiple": false
}
```

### **Content Extraction Actions**

#### Extract Element Content
```json
{
  "type": "extract",
  "selector": "div.content",
  "attribute": "text",
  "save_as": "extracted_content",
  "format": "text",
  "cleanup": {
    "trim": true,
    "remove_html": true,
    "normalize_whitespace": true
  }
}
```

#### Extract Multiple Elements
```json
{
  "type": "extract_multiple",
  "selector": "ul.items li",
  "attribute": "text",
  "save_as": "items_list",
  "limit": 10,
  "format": "array"
}
```

#### Extract Table Data
```json
{
  "type": "extract_table",
  "selector": "table.data-table",
  "save_as": "table_data",
  "headers": true,
  "format": "json"
}
```

### **JavaScript Actions**

#### Execute JavaScript
```json
{
  "type": "execute_script",
  "script": "return document.title;",
  "save_as": "page_title",
  "args": []
}
```

#### Scroll Page
```json
{
  "type": "scroll",
  "direction": "down",
  "amount": "page",
  "smooth": true,
  "wait": "scroll_end"
}
```

### **Wait Actions**

#### Wait for Element
```json
{
  "type": "wait",
  "condition": "element_visible",
  "selector": ".loading-complete",
  "timeout": 30000,
  "poll_interval": 500
}
```

#### Wait for Time
```json
{
  "type": "wait",
  "duration": 2000,
  "description": "Wait for animation to complete"
}
```

### **Screenshot Actions**

#### Full Page Screenshot
```json
{
  "type": "screenshot",
  "full_page": true,
  "save_as": "page_screenshot",
  "format": "png",
  "quality": 90
}
```

#### Element Screenshot
```json
{
  "type": "screenshot",
  "selector": "#target-element",
  "save_as": "element_screenshot",
  "format": "png"
}
```

### **Tab Management Actions**

#### Open New Tab
```json
{
  "type": "open_tab",
  "url": "${BASE_URL}/dashboard",
  "switch_to": true,
  "save_handle_as": "dashboard_tab"
}
```

#### Switch Tab
```json
{
  "type": "switch_tab",
  "handle": "${dashboard_tab}",
  "wait": "page_load"
}
```

### **Cookie Actions**

#### Set Cookie
```json
{
  "type": "set_cookie",
  "name": "session_id",
  "value": "abc123",
  "domain": ".example.com",
  "path": "/",
  "secure": true,
  "http_only": true
}
```

#### Get Cookies
```json
{
  "type": "get_cookies",
  "filter": {
    "domain": ".example.com",
    "name": "session_*"
  },
  "save_as": "session_cookies"
}
```

### **File Actions**

#### Download File
```json
{
  "type": "download",
  "selector": "a[download]",
  "save_to": "/downloads/",
  "filename": "report.pdf",
  "wait_for_download": true,
  "timeout": 60000
}
```

#### Upload File
```json
{
  "type": "upload",
  "selector": "input[type='file']",
  "file_path": "/uploads/document.pdf",
  "wait_for_upload": true
}
```

### **Conditional Actions**

#### If Condition
```json
{
  "type": "if",
  "condition": {
    "variable": "login_success",
    "operator": "equals",
    "value": true
  },
  "then": [
    {
      "type": "navigate",
      "url": "${BASE_URL}/dashboard"
    }
  ],
  "else": [
    {
      "type": "click",
      "selector": "#retry-login"
    }
  ]
}
```

#### Loop Action
```json
{
  "type": "loop",
  "iteration": {
    "type": "for_each",
    "items": "${extracted_items}",
    "item_name": "current_item"
  },
  "actions": [
    {
      "type": "type",
      "selector": "input.search",
      "value": "${current_item}"
    },
    {
      "type": "click",
      "selector": "button.search"
    }
  ]
}
```

### **Error Handling Actions**

#### Try-Catch Block
```json
{
  "type": "try",
  "actions": [
    {
      "type": "click",
      "selector": "#dynamic-button"
    }
  ],
  "catch": {
    "on_error": "element_not_found",
    "actions": [
      {
        "type": "execute_script",
        "script": "document.querySelector('#fallback-button').click();"
      }
    ]
  },
  "finally": [
    {
      "type": "screenshot",
      "save_as": "final_state"
    }
  ]
}
```

## 🔧 Session Configuration

### **Browser Settings**
```json
{
  "session": {
    "browser": {
      "headless": false,
      "incognito": false,
      "dev_tools": true,
      "extensions": ["/path/to/extension.crx"]
    },
    "viewport": {
      "width": 1920,
      "height": 1080,
      "mobile": false,
      "orientation": "landscape"
    },
    "permissions": ["camera", "microphone", "geolocation"]
  }
}
```

### **Proxy Configuration**
```json
{
  "proxy": {
    "enabled": true,
    "type": "http",
    "host": "proxy.example.com",
    "port": 8080,
    "username": "user123",
    "password": "pass456",
    "bypass": ["localhost", "127.0.0.1"]
  }
}
```

### **User Agent Configuration**
```json
{
  "user_agent": {
    "string": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36",
    "randomize": false,
    "platform": "macos",
    "vendor": "Google Inc."
  }
}
```

## 🌍 Environment Variables

### **Variable Types**
```json
{
  "variables": {
    "String variables": {
      "BASE_URL": "https://example.com",
      "USERNAME": "${env.USERNAME}",
      "PASSWORD": "${env.PASSWORD}"
    },
    "Number variables": {
      "TIMEOUT": 30000,
      "RETRY_COUNT": 3
    },
    "Boolean variables": {
      "DEBUG_MODE": true,
      "HEADLESS": false
    },
    "Array variables": {
      "COUNTRY_CODES": ["US", "UK", "CA", "AU"]
    },
    "Object variables": {
      "FORM_DATA": {
        "first_name": "John",
        "last_name": "Doe",
        "email": "${USERNAME}@example.com"
      }
    }
  }
}
```

### **Variable Sources**
- **Static values**: Direct assignment
- **Environment variables**: `${env.VAR_NAME}`
- **Command output**: `${command:date +%Y%m%d}`
- **File content**: `${file:/path/to/file.txt}`
- **Previous results**: `${previous_step.result}`

## 📊 Output Format

### **Action Result Structure**
```json
{
  "action_id": "action_123",
  "type": "extract",
  "status": "success",
  "result": "Extracted content here",
  "metadata": {
    "execution_time_ms": 1250,
    "screenshot": "action_123_screenshot.png",
    "dom_changes": 5
  },
  "timestamp": "2024-10-22T20:30:00Z"
}
```

### **Workflow Result Structure**
```json
{
  "workflow_id": "workflow_456",
  "status": "completed",
  "actions_executed": 15,
  "actions_failed": 1,
  "total_time_ms": 45000,
  "variables": {
    "extracted_data": [...],
    "page_title": "Example Page"
  },
  "artifacts": {
    "screenshots": [...],
    "downloads": [...],
    "logs": "workflow_456.log"
  },
  "errors": [
    {
      "action_id": "action_789",
      "error_type": "timeout",
      "message": "Element not found within timeout"
    }
  ]
}
```

## 🔍 Validation Rules

### **Required Fields**
```json
{
  "required": ["type"],
  "conditional": {
    "type": "click",
    "required": ["selector"]
  },
  "type": "extract",
  "required": ["selector", "save_as"]
}
```

### **Data Validation**
```json
{
  "validation": {
    "url_format": "^(https?|ftp)://[^\\s/$.?#].[^\\s]*$",
    "selector_syntax": "^[\\w\\-\\s\\.#\\[\\]\\(\\)=]+$",
    "timeout_range": {
      "min": 1000,
      "max": 300000
    }
  }
}
```

## 📝 Schema Evolution

### **Version Control**
- **Version**: Schema version number
- **Compatibility**: Backward compatibility rules
- **Migration**: Automatic migration paths

### **Extensibility**
- **Custom actions**: User-defined action types
- **Plugin architecture**: External action providers
- **Template system**: Reusable workflow templates

---

This schema provides a comprehensive foundation for building Safari RPA workflows with flexibility, error handling, and extensive automation capabilities.