# YAGWIP Design Patterns and Consistency Improvements

## Overview

This document outlines the comprehensive refactoring performed to improve consistency, maintainability, and design patterns in the YAGWIP codebase. The improvements focus on standardizing logging, error handling, configuration management, and class inheritance patterns.

## Key Improvements Made

### 1. **Standardized Base Class Architecture**

#### Before:
- Inconsistent inheritance patterns across classes
- Some classes inherited from `LoggingMixin`, others used composition
- Duplicated initialization code
- Inconsistent error handling

#### After:
- All major classes now inherit from `YagwipBase`
- Standardized initialization with `gmx_path`, `debug`, and `logger` parameters
- Consistent logging methods: `_log_debug()`, `_log_info()`, `_log_warning()`, `_log_error()`, `_log_success()`
- Centralized configuration management

### 2. **Enhanced Logging System**

#### New LogLevel Enum:
```python
class LogLevel(Enum):
    DEBUG = "DEBUG"
    INFO = "INFO"
    WARNING = "WARNING"
    ERROR = "ERROR"
    SUCCESS = "SUCCESS"
```

#### Standardized Logging Methods:
- `_log_message(level, message, **kwargs)` - Core logging method
- `_log_debug(message, **kwargs)` - Debug messages (only in debug mode)
- `_log_info(message, **kwargs)` - Information messages
- `_log_warning(message, **kwargs)` - Warning messages
- `_log_error(message, **kwargs)` - Error messages
- `_log_success(message, **kwargs)` - Success messages

### 3. **Improved Error Handling**

#### Before:
```python
self._log(f"[ERROR] {description} not found: {filepath}")
print(f"[ERROR] GROMACS Validation Error: {e}")
self._log(f"[!] Unknown command: {line}")
```

#### After:
```python
self._log_error(f"{description} not found: {filepath}")
self._log_error(f"GROMACS Validation Error: {e}")
self._log_error(f"Unknown command: {line}")
```

### 4. **Standardized Command Execution**

#### New `_execute_command()` Method:
```python
def _execute_command(self, 
                    command: str, 
                    description: str = "Command",
                    pipe_input: Optional[str] = None,
                    **kwargs) -> bool:
    """Execute a command with standardized error handling and logging."""
```

#### Benefits:
- Consistent command execution across all classes
- Standardized logging for command start/success/failure
- Automatic debug mode handling
- Centralized error handling

### 5. **Configuration Management**

#### Enhanced Configuration Methods:
```python
def get_config(self, key: str, default: Any = None) -> Any:
    """Get configuration value."""
    
def set_config(self, key: str, value: Any):
    """Set configuration value."""
    
def update_config(self, **kwargs):
    """Update multiple configuration values."""
```

### 6. **Utility Mixins**

#### FileProcessorMixin:
- `read_file_lines(filepath)` - Read file lines
- `write_file_lines(filepath, lines)` - Write lines to file
- `append_to_file(filepath, content)` - Append content
- `backup_file(filepath, suffix)` - Create backup

#### CommandExecutorMixin:
- `execute_command(command, description, pipe_input, **kwargs)` - Execute commands with logging

### 7. **Refactored Classes**

#### Updated Classes:
1. **YagwipBase** - Enhanced base class with improved logging and configuration
2. **Builder** - Now inherits from YagwipBase, uses standardized command execution
3. **Modeller** - Inherits from YagwipBase, improved error handling
4. **LigandPipeline** - Inherits from YagwipBase, consistent logging
5. **Sim** - Inherits from YagwipBase, standardized command execution
6. **SlurmWriter** - Inherits from YagwipBase, improved error handling
7. **YagwipShell** - Inherits from YagwipBase, consistent logging throughout
8. **YagtrajShell** - Inherits from YagwipBase, standardized command execution

## Design Patterns Implemented

### 1. **Template Method Pattern**
- `YagwipBase._setup()` - Subclasses can override for custom initialization
- `YagwipBase._execute_command()` - Standardized command execution template

### 2. **Strategy Pattern**
- `LogLevel` enum provides different logging strategies
- Configuration management allows different strategies for different components

### 3. **Mixin Pattern**
- `FileProcessorMixin` - Provides file processing capabilities
- `CommandExecutorMixin` - Provides command execution capabilities
- `ConfigurableMixin` - Provides configuration management

### 4. **Factory Pattern**
- `setup_logger()` - Creates logger instances with consistent configuration
- `YagwipBase` constructor - Creates components with standardized initialization

## Benefits of Improvements

### 1. **Consistency**
- All classes now use the same logging methods
- Standardized error handling across the codebase
- Consistent initialization patterns
- Uniform command execution

### 2. **Maintainability**
- Centralized logging configuration
- Reduced code duplication
- Clear separation of concerns
- Easier to add new features

### 3. **Debugging**
- Consistent debug mode handling
- Standardized log levels
- Better error messages with context
- Centralized command execution logging

### 4. **Extensibility**
- Easy to add new logging levels
- Simple to extend configuration management
- Clear patterns for adding new components
- Reusable mixins for common functionality

## Migration Guide

### For New Classes:
1. Inherit from `YagwipBase`
2. Use `super().__init__(gmx_path=gmx_path, debug=debug, logger=logger)`
3. Use standardized logging methods
4. Use `_execute_command()` for command execution
5. Use configuration methods for settings

### For Existing Code:
1. Replace `self._log("[ERROR] ...")` with `self._log_error("...")`
2. Replace `self._log("[INFO] ...")` with `self._log_info("...")`
3. Replace `self._log("[DEBUG] ...")` with `self._log_debug("...")`
4. Replace `self._log("[SUCCESS] ...")` with `self._log_success("...")`
5. Replace `self._log("[WARNING] ...")` with `self._log_warning("...")`

### For Command Execution:
```python
# Before
run_gromacs_command(command, debug=self.debug, logger=self.logger)

# After
self._execute_command(command, "description of command")
```

## Future Enhancements

### 1. **Additional Mixins**
- `ValidationMixin` - For input validation
- `FileSystemMixin` - For file system operations
- `NetworkMixin` - For network operations

### 2. **Enhanced Configuration**
- Configuration validation
- Default value management
- Environment variable support
- Configuration file support

### 3. **Improved Error Handling**
- Custom exception classes
- Error recovery strategies
- Detailed error context
- Error reporting mechanisms

### 4. **Performance Monitoring**
- Execution time logging
- Resource usage tracking
- Performance metrics collection

## Multiple Inheritance Fix

### Issue Encountered:
The original implementation had a multiple inheritance issue where `YagwipShell` and `YagtrajShell` inherited from both `cmd.Cmd` and `YagwipBase`. The problem occurred because `cmd.Cmd.__init__()` doesn't accept the `gmx_path` parameter, but we were trying to pass it through `super().__init__()`.

### Solution:
Properly handle multiple inheritance by calling each parent's `__init__` method separately:

```python
def __init__(self, gmx_path):
    # Initialize cmd.Cmd first (no parameters)
    cmd.Cmd.__init__(self)
    # Initialize YagwipBase with our parameters
    YagwipBase.__init__(self, gmx_path=gmx_path, debug=False)
```

### Benefits:
- Resolves the `TypeError: Cmd.__init__() got an unexpected keyword argument 'gmx_path'` error
- Maintains all the benefits of the improved design patterns
- Properly initializes both the command-line interface and the YAGWIP functionality
- Ensures backward compatibility

## Conclusion

These improvements significantly enhance the codebase's consistency, maintainability, and extensibility. The standardized patterns make it easier to add new features, debug issues, and maintain the code over time. The design patterns implemented provide a solid foundation for future development while maintaining backward compatibility.

The multiple inheritance fix ensures that the shell classes work correctly while still benefiting from all the improvements made to the base classes and logging system. 