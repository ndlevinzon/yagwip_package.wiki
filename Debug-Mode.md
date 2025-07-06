# Enhanced Debug Mode Guide

## Overview

The YAGWIP package now features an **enhanced debug mode** that provides detailed resource statistics, command information, and runtime monitoring while still executing all commands. This replaces the previous debug mode that only printed commands without executing them.

## Key Features

### 🔍 **Detailed Command Information**
- **Command details**: Shows exact commands being executed
- **System resources**: Real-time CPU, memory, and disk usage
- **Runtime metrics**: Detailed timing and resource consumption
- **Error tracking**: Comprehensive error reporting with context

### 📊 **Resource Monitoring**
- **CPU usage**: Before and after command execution
- **Memory consumption**: Detailed memory tracking
- **Disk I/O**: File operation monitoring
- **Process information**: PID and system details

### ⚡ **Execution Guarantee**
- **Commands still run**: Debug mode executes all commands
- **No simulation**: Real GROMACS operations performed
- **Full functionality**: All features work normally
- **Production ready**: Can be used in real workflows

## Usage

### Command Line Interface

```bash
# Enable debug mode
YAGWIP> debug on

# Execute commands with detailed output
YAGWIP> loadpdb protein.pdb
YAGWIP> pdb2gmx
YAGWIP> solvate

# Disable debug mode
YAGWIP> debug off
```

### Programmatic Usage

```python
from yagwip.yagwip import YagwipShell

# Create shell with debug mode
shell = YagwipShell("gmx")
shell.do_debug("on")

# Execute commands with enhanced logging
shell.do_loadpdb("protein.pdb")
shell.do_pdb2gmx("")
```

## Debug Output Examples

### Command Execution Debug Output

```
============================================================
DEBUG MODE: Execute pdb2gmx
============================================================
Command: gmx pdb2gmx -f protein.pdb -o protein.gro -water spce -ignh
Additional Args: {}
System Resources:
  CPU Usage: 15.2%
  Memory Usage: 45.8% (8.2 GB used)
  Disk Usage: 67.3%
  Available Memory: 9.7 GB
============================================================
EXECUTING COMMAND (Debug mode still runs commands)
============================================================
```

### Runtime Summary Debug Output

```
==================================================
DEBUG: Execute pdb2gmx Operation Summary
==================================================
Duration: 12.345 seconds
Status: ✓ SUCCESS
Function: _run_gromacs_command_internal
Module: yagwip.base
Line: 195
System Resource Changes:
  CPU: 15.2% → 18.7% (Δ: +3.5%)
  Memory: 45.8% → 47.2% (Δ: +1.4 MB)
  Available Memory: 9.7 GB → 9.6 GB
Additional Information:
  command: gmx pdb2gmx -f protein.pdb -o protein.gro -water spce -ignh
  output_files: ['protein.gro', 'topol.top', 'posre.itp']
==================================================
```

## Debug Mode Features

### 1. **System Resource Tracking**

Debug mode automatically tracks:
- **CPU usage** before and after each operation
- **Memory consumption** with detailed breakdown
- **Disk usage** and I/O operations
- **Process information** including PID and thread details

### 2. **Command Information**

For each command, debug mode shows:
- **Exact command string** being executed
- **Input parameters** and arguments
- **Pipe input** if any
- **Additional configuration** options

### 3. **Runtime Monitoring**

Enhanced runtime monitoring provides:
- **Execution time** for each operation
- **Resource deltas** (CPU, memory changes)
- **Success/failure status** with error details
- **Function metadata** (name, module, line number)

### 4. **Error Reporting**

Comprehensive error reporting includes:
- **Error messages** with full context
- **Stack traces** for debugging
- **Resource state** at time of error
- **Command details** that led to error

## Configuration Options

### Debug Mode Toggle

```bash
# Enable debug mode
debug on

# Disable debug mode
debug off

# Toggle current state
debug
```

### Runtime Statistics

```bash
# View runtime statistics
runtime

# Shows summary of all operations
# - Total operations
# - Success/failure rates
# - Average execution times
# - Resource usage patterns
```

## Best Practices

### 1. **Development and Testing**

```python
# Use debug mode during development
shell = YagwipShell("gmx")
shell.do_debug("on")

# Test commands with full visibility
shell.do_loadpdb("test.pdb")
shell.do_pdb2gmx("")
```

### 2. **Performance Analysis**

```python
# Monitor resource usage
with shell.monitor_operation("custom_analysis"):
    # Your custom code here
    pass

# Check runtime summary
summary = shell.get_runtime_summary()
print(f"Total operations: {summary['total_operations']}")
```

### 3. **Error Debugging**

```python
# Enable debug mode for troubleshooting
shell.do_debug("on")

# Execute problematic command
shell.do_pdb2gmx("")

# Check detailed error information
# Debug output will show exact failure point
```

### 4. **Production Monitoring**

```python
# Use debug mode selectively in production
if os.getenv("YAGWIP_DEBUG"):
    shell.do_debug("on")

# Execute production commands
shell.do_loadpdb("production.pdb")
```

## Integration with Other Features

### Parallel Batch Processing

```python
from yagwip.batch_processor import ParallelBatchProcessor

# Create processor with debug mode
processor = ParallelBatchProcessor(
    gmx_path="gmx",
    debug=True,  # Enable debug mode
    max_workers=4
)

# Debug mode works with parallel processing
jobs = processor.load_pdb_list("pdb_list.txt")
results = processor.execute_batch("commands.txt")
```

### Enhanced Logging

```python
# Debug mode integrates with enhanced logging
from yagwip.log import setup_logger

# Setup logger with debug mode
logger = setup_logger(debug_mode=True)

# All operations will show detailed information
shell = YagwipShell("gmx")
shell.logger = logger
shell.debug = True
```

## Troubleshooting

### Common Issues

#### 1. **High Resource Usage**
**Problem**: Debug mode shows high CPU/memory usage
**Solution**: 
- Monitor resource consumption
- Consider reducing parallel workers
- Check for memory leaks

#### 2. **Verbose Output**
**Problem**: Too much debug information
**Solution**:
- Use `debug off` for normal operation
- Filter log files for specific information
- Use runtime statistics for summaries

#### 3. **Performance Impact**
**Problem**: Debug mode slows down execution
**Solution**:
- Debug mode adds minimal overhead
- Use only when needed
- Consider selective debugging

### Debug Commands

```bash
# Check current debug status
YAGWIP> debug

# View runtime statistics
YAGWIP> runtime

# Show command information
YAGWIP> show
```

## Migration from Old Debug Mode

### Before (Old Debug Mode)
```python
# Old debug mode only printed commands
shell.debug = True
shell.do_pdb2gmx("")  # Only printed, didn't execute
```

### After (Enhanced Debug Mode)
```python
# New debug mode executes commands with detailed output
shell.do_debug("on")
shell.do_pdb2gmx("")  # Executes with detailed logging
```

## Advanced Usage

### Custom Debug Contexts

```python
# Use debug mode with custom monitoring
with shell.monitor_operation("custom_analysis"):
    shell.do_loadpdb("protein.pdb")
    shell.do_pdb2gmx("")
    # All operations within this block are monitored
```

### Resource Monitoring

```python
# Monitor specific resources
import psutil

# Check system resources
memory = psutil.virtual_memory()
cpu_percent = psutil.cpu_percent()

print(f"Memory: {memory.percent:.1f}%")
print(f"CPU: {cpu_percent:.1f}%")
```

### Debug Mode with Parallel Processing

```python
# Debug mode works with parallel batch processing
processor = ParallelBatchProcessor(
    debug=True,
    max_workers=2  # Reduced workers for debugging
)

# Each parallel job will have debug output
results = processor.execute_batch("commands.txt")
```

## Conclusion

The enhanced debug mode provides comprehensive visibility into YAGWIP operations while maintaining full functionality. Key benefits:

- **Detailed resource tracking** for performance analysis
- **Comprehensive error reporting** for troubleshooting
- **Real command execution** for production use
- **Runtime monitoring** for optimization
- **Easy toggle** between debug and normal modes

This makes YAGWIP more suitable for both development and production environments, with the ability to quickly diagnose issues and optimize performance.