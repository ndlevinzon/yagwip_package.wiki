# YAGWIP Batch Processing Guide

## Overview

The YAGWIP batch processing feature allows you to execute the same YAGWIP command script on multiple PDB files from different directories. This is perfect for processing large datasets or running the same workflow on multiple protein structures.

## Features

- **Multiple Input Sources**: Load PDBs from file lists or directories
- **Isolated Processing**: Each PDB gets its own working directory in the same location as the source PDB
- **Comprehensive Logging**: Individual logs for each job (no redundant console output)
- **Resume Capability**: Continue from where you left off
- **Progress Tracking**: Real-time status updates
- **Error Handling**: Graceful failure handling with detailed error messages
- **Results Management**: Organized output and results storage
- **Ligand Builder Support**: Automatic ligand processing with `--ligand_builder` flag

## Command Line Usage

### Basic Batch Processing

```bash
# Process PDBs from a list file
yagwip -b batch_script.txt -p pdb_list.txt

# Process PDBs from a directory
yagwip -b batch_script.txt -d /path/to/pdb/directory

# Resume previous batch run
yagwip -b batch_script.txt -p pdb_list.txt -r

# Enable debug mode
yagwip -b batch_script.txt -p pdb_list.txt --debug

# Use ligand builder for all PDBs
yagwip -b batch_script.txt -p pdb_list.txt --ligand_builder

# Specify custom GROMACS path
yagwip -b batch_script.txt -p pdb_list.txt --gmx-path /usr/local/gromacs/bin/gmx
```

### Command Line Arguments

- `-b, --batch`: Path to YAGWIP command script
- `-p, --pdb-list`: File containing list of PDB paths
- `-d, --pdb-dir`: Directory containing PDB files
- `-r, --resume`: Resume previous batch run
- `--ligand_builder`: Use ligand builder for batch processing
- `--gmx-path`: Custom GROMACS executable path
- `--debug`: Enable debug mode

## Input File Formats

### PDB List File

Create a text file with one PDB path per line:

```txt
# Example pdb_list.txt
# Comment lines start with #
/home/user/proteins/protein1.pdb
/home/user/proteins/protein2.pdb
/home/user/ligands/ligand1.pdb
../data/protein4.pdb
./local_proteins/protein5.pdb
```

### YAGWIP Command Script

Create a text file with YAGWIP commands:

```txt
# Example batch_script.txt
# This script will be executed for each PDB file

# Load the PDB file (automatically uses the correct PDB filename)
loadpdb

# Run GROMACS workflow
pdb2gmx
solvate
genions

# Run simulations
em
nvt
npt
production

# Generate SLURM scripts
slurm md gpu
```

**Important**: The `loadpdb` command in your script will be automatically modified by the batch processor to use the specific PDB filename for each job. If you use `--ligand_builder`, the flag will be automatically added.

## Directory Structure

After batch processing, you'll have:

```
# For each PDB file, a working directory is created in the same location as the source PDB
/home/user/proteins/protein1_yagwip_20250101_120000/
├── protein1.pdb
├── protein1.gro
├── topol.top
└── ... (other output files)

/home/user/ligands/ligand1_yagwip_20250101_120001/
├── ligand1.pdb
├── ligand1.gro
└── ... (other output files)

# Global batch results and logs
batch_results/
└── batch_results_20250101_120000.json

batch_logs/
├── protein1.log
├── protein2.log
└── ... (individual job logs)
```

## Examples

### Example 1: Process Proteins from Different Directories

```bash
# Create PDB list file
cat > pdb_list.txt << EOF
/home/user/proteins/1abc.pdb
/home/user/proteins/2def.pdb
/home/user/ligands/ligand1.pdb
EOF

# Create batch script
cat > batch_script.txt << EOF
loadpdb
pdb2gmx
solvate
genions
em
EOF

# Run batch processing
yagwip -b batch_script.txt -p pdb_list.txt
```

### Example 2: Process All PDBs in a Directory with Ligand Builder

```bash
# Process all .pdb files in /path/to/proteins/ with ligand builder
yagwip -b batch_script.txt -d /path/to/proteins/ --ligand_builder

# The batch processor will automatically:
# 1. Use the correct PDB filename for each job
# 2. Add --ligand_builder flag to loadpdb commands
# 3. Create working directories in the same location as source PDBs
```

### Example 3: Resume Failed Batch Run

```bash
# Resume from where it left off
yagwip -b batch_script.txt -p pdb_list.txt -r
```

## Advanced Usage

### Working Directory Strategy

The batch processor creates working directories in the same location as the source PDB files:

- **Format**: `{source_pdb_directory}/{basename}_yagwip_{timestamp}/`
- **Benefits**: 
  - Results are organized near the source files
  - Easy to find and manage results
  - No interference between jobs
  - Clear separation of different batch runs

### Logging Improvements

Each job gets its own log file without redundant console output:

```bash
# View job logs
ls batch_logs/
cat batch_logs/protein1.log

# Monitor progress (no redundant console output)
tail -f batch_logs/protein1.log
```

### Ligand Builder Integration

When using `--ligand_builder`, the batch processor automatically:

1. Adds the `--ligand_builder` flag to `loadpdb` commands
2. Uses the correct PDB filename for each job
3. Handles ligand processing for each PDB independently

```bash
# Example with ligand builder
yagwip -b batch_script.txt -p pdb_list.txt --ligand_builder

# The batch processor will execute:
# loadpdb protein1.pdb --ligand_builder
# loadpdb protein2.pdb --ligand_builder
# etc.
```

### Error Handling

Failed jobs are logged with detailed error messages:

```bash
# Check failed jobs
grep "ERROR" batch_logs/*.log

# Resume only failed jobs
yagwip -b batch_script.txt -p pdb_list.txt -r
```

### Results Management

Batch results are saved in JSON format:

```bash
# View batch results
cat batch_results/batch_results_*.json

# Extract specific information
jq '.job_results[] | select(.status == "completed") | .basename' batch_results/batch_results_*.json
```

## Best Practices

### 1. Test Your Script First

```bash
# Test with a single PDB first
yagwip -f batch_script.txt
```

### 2. Use Absolute Paths

```txt
# In pdb_list.txt, use absolute paths
/home/user/proteins/protein1.pdb
/home/user/proteins/protein2.pdb
```

### 3. Keep Scripts Simple

```txt
# Good: Simple, focused script
loadpdb
pdb2gmx
solvate
genions

# Avoid: Complex conditional logic
# (Each job runs independently)
```

### 4. Monitor Resources

```bash
# Monitor disk space in source directories
df -h /home/user/proteins/
df -h /home/user/ligands/

# Monitor memory usage
ps aux | grep yagwip
```

### 5. Use Resume Feature

```bash
# Always use resume for large batches
yagwip -b batch_script.txt -p pdb_list.txt -r
```

### 6. Use Ligand Builder When Needed

```bash
# For PDBs with ligands that need parameterization
yagwip -b batch_script.txt -p pdb_list.txt --ligand_builder
```

## Troubleshooting

### Common Issues

1. **PDB File Not Found**
   ```
   [WARNING] PDB file not found: /path/to/protein.pdb
   ```
   - Check file paths in pdb_list.txt
   - Use absolute paths
   - Verify file permissions

2. **Command Script Errors**
   ```
   [ERROR] Invalid command: invalid_command
   ```
   - Check batch_script.txt syntax
   - Use only valid YAGWIP commands
   - Test script interactively first

3. **GROMACS Errors**
   ```
   [ERROR] GROMACS command failed
   ```
   - Check GROMACS installation
   - Verify --gmx-path argument
   - Check individual job logs

4. **Disk Space Issues**
   ```
   [ERROR] No space left on device
   ```
   - Monitor disk usage in source directories
   - Clean up old results
   - Use smaller batch sizes

5. **Ligand Builder Issues**
   ```
   [ERROR] Ligand builder failed
   ```
   - Check ORCA installation
   - Verify ligand PDB structure
   - Check individual job logs

### Debug Mode

Enable debug mode for detailed information:

```bash
yagwip -b batch_script.txt -p pdb_list.txt --debug
```

### Log Analysis

```bash
# Find failed jobs
grep -l "ERROR" batch_logs/*.log

# Check job durations
grep "duration" batch_results/batch_results_*.json

# Monitor progress
watch "ls batch_logs/ | wc -l"
```

## Performance Tips

### 1. Parallel Processing

For large batches, consider running multiple instances:

```bash
# Split PDB list into chunks
split -l 10 pdb_list.txt pdb_chunk_

# Run multiple batch processes
yagwip -b batch_script.txt -p pdb_chunk_aa &
yagwip -b batch_script.txt -p pdb_chunk_ab &
yagwip -b batch_script.txt -p pdb_chunk_ac &
```

### 2. Resource Management

```bash
# Monitor system resources
htop
iotop
df -h

# Clean up old results
find . -name "*_yagwip_*" -type d -mtime +7 -exec rm -rf {} \;
```

### 3. Efficient Scripts

```txt
# Minimize file I/O
loadpdb
pdb2gmx
solvate
genions
em

# Avoid redundant operations
# Don't repeat commands unnecessarily
```

## Integration with Existing Workflows

### SLURM Integration

```bash
#!/bin/bash
#SBATCH --job-name=yagwip_batch
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --time=24:00:00

yagwip -b batch_script.txt -p pdb_list.txt --ligand_builder --debug
```

### Python Integration

```python
from yagwip.batch_processor import BatchProcessor

# Initialize batch processor with ligand builder
processor = BatchProcessor(
    gmx_path="gmx", 
    debug=True, 
    ligand_builder=True
)

# Load PDBs
processor.load_pdb_list("pdb_list.txt")

# Execute batch
results = processor.execute_batch("batch_script.txt")

# Check results
print(f"Completed: {results['completed_jobs']}")
print(f"Failed: {results['failed_jobs']}")
```

## Key Improvements in This Version

### 1. PDB Filename Handling
- The batch processor now automatically uses the correct PDB filename for each job
- No need to specify PDB filenames in the command script
- Works seamlessly with different PDB names

### 2. Ligand Builder Support
- Added `--ligand_builder` flag for batch processing
- Automatically adds the flag to `loadpdb` commands
- Handles ligand processing for each PDB independently

### 3. Improved Logging
- Removed redundant console output
- Individual log files for each job
- Cleaner output during batch processing

### 4. Directory Structure
- Working directories created in the same location as source PDBs
- Results organized near the source files
- Clear separation between different batch runs

## Conclusion

The YAGWIP batch processing feature provides a powerful and flexible way to process multiple PDB files efficiently. With proper planning and monitoring, you can process large datasets reliably while maintaining full control over your workflow.

For questions or issues, please refer to the main YAGWIP documentation or create an issue in the repository. 