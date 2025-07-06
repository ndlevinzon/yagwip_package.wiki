# YAGWIP Batch Processing Guide

## Overview

The YAGWIP batch processing feature allows you to execute the same YAGWIP command script on multiple PDB files from different directories. This is perfect for processing large datasets or running the same workflow on multiple protein structures.

## Features

- **Multiple Input Sources**: Load PDBs from file lists or directories
- **Isolated Processing**: Each PDB gets its own working directory
- **Comprehensive Logging**: Individual logs for each job
- **Resume Capability**: Continue from where you left off
- **Progress Tracking**: Real-time status updates
- **Error Handling**: Graceful failure handling with detailed error messages
- **Results Management**: Organized output and results storage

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

# Specify custom GROMACS path
yagwip -b batch_script.txt -p pdb_list.txt --gmx-path /usr/local/gromacs/bin/gmx
```

### Command Line Arguments

- `-b, --batch`: Path to YAGWIP command script
- `-p, --pdb-list`: File containing list of PDB paths
- `-d, --pdb-dir`: Directory containing PDB files
- `-r, --resume`: Resume previous batch run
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

# Load the PDB file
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

## Directory Structure

After batch processing, you'll have:

```
batch_results/
├── protein1_20250101_120000/
│   ├── protein1.pdb
│   ├── protein1.gro
│   ├── topol.top
│   └── ... (other output files)
├── protein2_20250101_120001/
│   ├── protein2.pdb
│   └── ... (other output files)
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

### Example 2: Process All PDBs in a Directory

```bash
# Process all .pdb files in /path/to/proteins/
yagwip -b batch_script.txt -d /path/to/proteins/

# Process only specific pattern
yagwip -b batch_script.txt -d /path/to/proteins/ --pattern "*_apo.pdb"
```

### Example 3: Resume Failed Batch Run

```bash
# Resume from where it left off
yagwip -b batch_script.txt -p pdb_list.txt -r
```

## Advanced Usage

### Custom Working Directories

The batch processor automatically creates unique working directories for each job:

- Format: `batch_results/{basename}_{timestamp}/`
- Each job runs in isolation
- No interference between jobs
- Easy to identify and manage results

### Logging and Monitoring

Each job gets its own log file:

```bash
# View job logs
ls batch_logs/
cat batch_logs/protein1.log

# Monitor progress
tail -f batch_logs/protein1.log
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
# Monitor disk space
df -h batch_results/

# Monitor memory usage
ps aux | grep yagwip
```

### 5. Use Resume Feature

```bash
# Always use resume for large batches
yagwip -b batch_script.txt -p pdb_list.txt -r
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
   - Monitor disk usage
   - Clean up old results
   - Use smaller batch sizes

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
watch "ls batch_results/ | wc -l"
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
rm -rf batch_results/old_*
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

yagwip -b batch_script.txt -p pdb_list.txt --debug
```

### Python Integration

```python
from yagwip.batch_processor import BatchProcessor

# Initialize batch processor
processor = BatchProcessor(gmx_path="gmx", debug=True)

# Load PDBs
processor.load_pdb_list("pdb_list.txt")

# Execute batch
results = processor.execute_batch("batch_script.txt")

# Check results
print(f"Completed: {results['completed_jobs']}")
print(f"Failed: {results['failed_jobs']}")
```

## Conclusion

The YAGWIP batch processing feature provides a powerful and flexible way to process multiple PDB files efficiently. With proper planning and monitoring, you can process large datasets reliably while maintaining full control over your workflow.

For questions or issues, please refer to the main YAGWIP documentation or create an issue in the repository.