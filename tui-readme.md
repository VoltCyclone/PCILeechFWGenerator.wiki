## TUI Interface Guide

The TUI (Terminal User Interface) transforms the PCILeech firmware generation workflow from a complex command-line process into an intuitive, guided experience. Built with [Textual](https://textual.textualize.io/), it provides real-time device discovery, configuration validation, and build monitoring.

### Key Benefits
- **Visual Device Browser**: Interactive PCIe device selection with suitability indicators
- **Guided Configuration**: Step-by-step setup with real-time validation
- **Live Build Monitoring**: Progress tracking with resource usage metrics
- **Error Intelligence**: Automated error analysis with suggested fixes
- **Profile Management**: Save and reuse configuration templates

### When to Use TUI
| Scenario | TUI Advantage | CLI Alternative |
|----------|---------------|-----------------|
| **First-time users** | Guided workflow with validation | Manual parameter research |
| **Device exploration** | Visual device browser | [`lspci`](https://linux.die.net/man/8/lspci) parsing |
| **Build monitoring** | Real-time progress tracking | Log file monitoring |
| **Error diagnosis** | Intelligent error analysis | Manual log analysis |
| **Profile management** | Visual profile editor | JSON file editing |

---

## Installation

### Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| **Python** | ≥ 3.9 | TUI runtime |
| **Root Access** | `sudo` | Device binding operations |
| **Podman** | Latest | Container orchestration |
| **Terminal** | ANSI-compatible | Rich text rendering |

### Install TUI Dependencies

```bash
# Install TUI-specific packages
pip install -r requirements-tui.txt

# Or install individual dependencies
pip install textual rich psutil watchdog pydantic
```

### Launch Methods

```bash
# Method 1: Dedicated TUI script (recommended)
python3 tui_generate.py

# Method 2: CLI flag integration
sudo python3 generate.py --tui

# Method 3: Module execution
sudo python3 -m src.tui.main

# Method 4: Sudo wrapper (preserves Python environment)
./install-sudo-wrapper.sh  # One-time setup
pcileech-tui-sudo
```

> **⚠️ Root Privileges**: Many TUI operations require root access for device binding. The sudo wrapper script prevents module import errors when running with elevated privileges.

---

## Interface Layout

The TUI organizes functionality into five specialized panels:

```
┌─────────────────────────────────────────────────────────────────┐
│                     PCILeech TUI v0.5.0                        │
├─────────────────────┬───────────────────────────────────────────┤
│   Device Selection  │         Configuration Panel               │
│                     │                                           │
│ • Device List       │ • Board Type: 75t                        │
│ • Status Indicators │ • Device Type: network                    │
│ • Refresh Controls  │ • Feature Toggles                         │
│                     │ • Profile Management                      │
├─────────────────────┴───────────────────────────────────────────┤
│                    Build Progress Panel                         │
│                                                                 │
│ Stage: SystemVerilog Generation [████████░░] 80%               │
│ CPU: 45% | Memory: 2.1GB | Disk: 15GB                         │
├─────────────────────┬───────────────────────────────────────────┤
│   System Status     │         Quick Actions                     │
│                     │                                           │
│ • Podman: ✓ Ready   │ • Scan Devices                           │
│ • Vivado: ✓ 2022.2  │ • View Output                            │
│ • USB: 2 devices    │ • Build Reports                          │
│ • Root: ✓ Active    │ • Documentation                          │
└─────────────────────┴───────────────────────────────────────────┘
```

### Panel Functions

#### Device Selection Panel
- **Auto-discovery**: Scans PCIe bus for compatible devices
- **Device Details**: Vendor, driver status, IOMMU group information
- **Suitability Rating**: Color-coded compatibility indicators
- **Refresh Controls**: Manual and automatic device scanning

#### Configuration Panel
- **Board Selection**: Target FPGA board type (35t, 75t, 100t)
- **Device Type**: Optimization profiles (network, storage, generic)
- **Feature Toggles**: Advanced SystemVerilog, variance, profiling
- **Profile Operations**: Load, save, and manage configuration templates

#### Build Progress Panel
- **Stage Tracking**: Visual progress through 6 build phases
- **Resource Monitoring**: Real-time CPU, memory, and disk usage
- **Build Controls**: Start, pause, stop, and log viewing
- **Error Display**: Inline error messages with suggested fixes

#### System Status Panel
- **Environment Validation**: Podman, Vivado, and dependency checks
- **Hardware Detection**: USB device enumeration for flashing
- **Permission Status**: Root access and VFIO availability
- **Resource Availability**: Disk space and system health

#### Quick Actions Panel
- **Device Operations**: Scan, bind, and analyze devices
- **Output Management**: Access build artifacts and reports
- **Documentation**: Integrated help and reference links
- **Advanced Settings**: Expert configuration options

---

## Core Features

### Device Management

#### Enhanced Device Discovery
```python
# Device information structure
{
    "bdf": "0000:03:00.0",
    "vendor_name": "Intel Corporation",
    "device_name": "82574L Gigabit Network Connection",
    "driver": "e1000e",
    "iommu_group": "15",
    "suitability": "excellent",  # excellent, good, fair, poor
    "status": "available"        # available, bound, in_use
}
```

#### Suitability Assessment
| Rating | Criteria | Indicator |
|--------|----------|-----------|
| **Excellent** | Network/storage device, IOMMU enabled, driver unbound | 🟢 Green |
| **Good** | Compatible device type, minor driver conflicts | 🟡 Yellow |
| **Fair** | Generic device, requires manual configuration | 🟠 Orange |
| **Poor** | Critical system device, binding risks | 🔴 Red |

### Configuration Management

#### Default Profiles

**Network Device Standard**
```json
{
  "name": "Network Device Standard",
  "board_type": "75t",
  "device_type": "network",
  "advanced_sv": true,
  "enable_variance": true,
  "behavior_profiling": true,
  "profile_duration": 30.0,
  "donor_dump": true
}
```

**Quick Development**
```json
{
  "name": "Quick Development", 
  "board_type": "35t",
  "device_type": "generic",
  "advanced_sv": false,
  "enable_variance": false,
  "flash_after_build": true,
  "donor_dump": true
}
```

**Local Build**
```json
{
  "name": "Local Build",
  "board_type": "75t", 
  "device_type": "generic",
  "advanced_sv": true,
  "enable_variance": true,
  "donor_dump": false,
  "local_build": true,
  "donor_info_file": "~/.pcileech/donor_info.json"
}
```

### Build Process Integration

#### Six-Stage Build Pipeline
1. **Environment Validation**: Dependency and permission checks
2. **Device Analysis**: PCIe configuration space extraction
3. **Register Extraction**: Donor device information capture
4. **SystemVerilog Generation**: HDL code synthesis
5. **Vivado Synthesis**: FPGA bitstream compilation
6. **Bitstream Generation**: Final firmware artifact creation

#### Resource Monitoring
```python
# Real-time metrics displayed
{
    "cpu_usage": 45.2,           # Percentage
    "memory_usage": 2.1,         # GB
    "disk_usage": 15.3,          # GB
    "build_stage": "synthesis",   # Current stage
    "progress": 0.8,             # 0.0 to 1.0
    "eta_minutes": 12            # Estimated completion
}
```

---

## Configuration Profiles

### Profile Storage
Profiles are stored as JSON files in `~/.pcileech/profiles/` with automatic backup and versioning.

### Creating Custom Profiles
1. Configure settings in the TUI Configuration Panel
2. Click **"Save Profile"** button
3. Enter descriptive profile name
4. Profile automatically saved with metadata

### Profile Validation
```python
# Profile validation schema
{
    "name": str,                    # Required: Profile identifier
    "board_type": ["35t", "75t", "100t"],  # Required: Target board
    "device_type": ["network", "storage", "generic"],  # Required
    "advanced_sv": bool,            # Optional: Advanced SystemVerilog
    "enable_variance": bool,        # Optional: Deterministic variance
    "behavior_profiling": bool,     # Optional: Device behavior capture
    "profile_duration": float,      # Optional: Profiling duration (seconds)
    "donor_dump": bool,            # Optional: Use kernel module
    "local_build": bool,           # Optional: Use donor info file
    "donor_info_file": str,        # Optional: Path to donor JSON
    "flash_after_build": bool      # Optional: Auto-flash firmware
}
```

---

## Advanced Features

### Donor Device Configuration

The TUI provides flexible donor device information capture:

#### Default Mode (Recommended)
- **Real Device Extraction**: Uses [`donor_dump.ko`](../PCILeechFWGenerator/src/donor_dump/) kernel module
- **Live Configuration**: Captures actual device state and behavior
- **Maximum Accuracy**: Ensures perfect firmware compatibility

#### Local Build Mode
- **File-based Input**: Uses pre-captured donor information
- **No Kernel Module**: Suitable for restricted environments
- **Reproducible Builds**: Consistent results across multiple builds

**Configuration Options:**
| Setting | Purpose | Default |
|---------|---------|---------|
| **Donor Dump** | Enable kernel module extraction | `true` |
| **Local Build** | Use donor info file instead | `false` |
| **Donor Info File** | Path to JSON donor data | `~/.pcileech/donor_info.json` |

### Behavior Profiling

Advanced device behavior capture for enhanced firmware realism:

#### Profiling Process
1. **Device Binding**: Temporarily bind device to profiling driver
2. **Traffic Generation**: Simulate realistic device workloads
3. **Timing Capture**: Record register access patterns and latencies
4. **Behavior Analysis**: Extract device-specific quirks and optimizations

#### Configuration
```python
# Profiling settings
{
    "behavior_profiling": true,      # Enable profiling
    "profile_duration": 30.0,        # Capture duration (seconds)
    "device_type": "network",        # Optimization target
    "traffic_patterns": [            # Workload simulation
        "ping_flood",
        "bandwidth_test", 
        "interrupt_storm"
    ]
}
```

### System Integration

#### Container Orchestration
- **Automatic Management**: Podman container lifecycle handling
- **Image Building**: On-demand container image creation
- **Resource Isolation**: Containerized build environment
- **Cleanup**: Automatic container and volume cleanup

#### Error Intelligence
```python
# Error analysis and suggestions
{
    "error_type": "vfio_binding_failed",
    "description": "Cannot bind device to vfio-pci driver",
    "suggestions": [
        "Enable IOMMU in BIOS settings",
        "Load vfio-pci module: modprobe vfio-pci", 
        "Unbind current driver first",
        "Check device is not in use by critical services"
    ],
    "commands": [
        "sudo modprobe vfio-pci",
        "echo 0000:03:00.0 > /sys/bus/pci/drivers/e1000e/unbind"
    ]
}
```

---

## Keyboard Shortcuts

| Key | Action | Context |
|-----|--------|---------|
| `Ctrl+C` | Exit application | Global |
| `Tab` | Navigate between panels | Global |
| `Shift+Tab` | Navigate backwards | Global |
| `Enter` | Activate button/selection | Focused element |
| `Space` | Toggle checkbox/option | Checkboxes |
| `↑/↓` | Navigate lists | Device/profile lists |
| `F1` | Show help | Global |
| `F5` | Refresh device list | Device panel |
| `Ctrl+S` | Save current profile | Configuration panel |
| `Ctrl+L` | View build logs | Build panel |

---

## Troubleshooting

### Common Issues

#### TUI Launch Failures
| Symptom | Cause | Solution |
|---------|-------|----------|
| **ModuleNotFoundError** | Missing dependencies | `pip install -r requirements-tui.txt` |
| **Permission denied** | Insufficient privileges | Run with `sudo` or use wrapper script |
| **Terminal compatibility** | ANSI support missing | Use modern terminal emulator |

#### Device Detection Problems
| Issue | Diagnostic | Fix |
|-------|------------|-----|
| **No devices found** | IOMMU disabled | Enable in BIOS, check [`dmesg`](https://linux.die.net/man/1/dmesg) |
| **Device binding fails** | Driver conflicts | Unbind current driver first |
| **Permission errors** | Non-root execution | Use `sudo` or install wrapper |

#### Build Failures
```bash
# Diagnostic commands
echo "=== Build Environment Check ==="

# Verify container image
podman images | grep pcileechfwgenerator

# Check device binding
ls -la /dev/vfio/

# Validate configuration
./validate_config.py config.json

# Monitor build logs
tail -f generate.log
```

### Recovery Procedures

#### Emergency Stop
```bash
# Stop all build processes
pkill -f "vivado"
pkill -f "podman"

# Clean up containers
podman container prune -f

# Reset device bindings
echo 1 > /sys/bus/pci/rescan
```

#### Module Import Errors with Sudo
```bash
# Install sudo wrapper (one-time setup)
./install-sudo-wrapper.sh

# Use wrapper instead of direct sudo
pcileech-tui-sudo

# Alternative: Fix Python path
sudo PYTHONPATH=$PWD python3 tui_generate.py
```

---

## Development

### Architecture Overview

```
src/tui/
├── main.py              # Application entry point
├── models/              # Data models and schemas
│   ├── device.py        # PCIe device representation
│   ├── config.py        # Build configuration
│   └── profile.py       # Profile management
├── core/                # Business logic services
│   ├── device_manager.py    # Device discovery and binding
│   ├── config_manager.py    # Configuration validation
│   ├── build_orchestrator.py # Build process management
│   └── status_monitor.py    # System status tracking
├── widgets/             # Custom UI components
│   ├── device_table.py      # Device selection widget
│   ├── config_form.py       # Configuration panel
│   ├── progress_bar.py      # Build progress display
│   └── status_panel.py      # System status widget
├── screens/             # Screen compositions
│   ├── main_screen.py       # Primary interface
│   ├── help_screen.py       # Documentation viewer
│   └── settings_screen.py   # Advanced configuration
└── styles/              # CSS styling
    ├── main.css             # Primary theme
    └── dark.css             # Dark mode theme
```

### Key Components

#### DeviceManager
```python
class DeviceManager:
    """PCIe device discovery and management"""
    
    async def scan_devices(self) -> List[Device]:
        """Scan PCIe bus for compatible devices"""
        
    async def bind_device(self, device: Device) -> bool:
        """Bind device to vfio-pci driver"""
        
    def assess_suitability(self, device: Device) -> SuitabilityRating:
        """Rate device compatibility for firmware generation"""
```

#### BuildOrchestrator
```python
class BuildOrchestrator:
    """Build process coordination and monitoring"""
    
    async def start_build(self, config: BuildConfig) -> BuildResult:
        """Initiate firmware generation process"""
        
    def monitor_progress(self) -> BuildProgress:
        """Track build progress and resource usage"""
        
    async def handle_errors(self, error: BuildError) -> List[Suggestion]:
        """Analyze errors and provide recovery suggestions"""
```

### Extending the TUI

#### Adding New Widgets
```python
# Example: Custom device filter widget
from textual.widgets import Input
from textual.reactive import reactive

class DeviceFilter(Input):
    """Filter devices by vendor, type, or status"""
    
    filter_text = reactive("")
    
    def watch_filter_text(self, value: str) -> None:
        """React to filter changes"""
        self.post_message(self.FilterChanged(value))
    
    class FilterChanged(Message):
        def __init__(self, filter_text: str) -> None:
            self.filter_text = filter_text
            super().__init__()
```

#### Custom Validation Rules
```python
# Example: Board-specific validation
class BoardValidator:
    """Validate configuration for specific board types"""
    
    def validate_35t(self, config: BuildConfig) -> List[ValidationError]:
        """Validate configuration for Artix-7 35T"""
        errors = []
        
        if config.advanced_sv and config.enable_variance:
            errors.append(ValidationError(
                "35T boards may not support both advanced SV and variance"
            ))
            
        return errors
```

---

## Best Practices

### Development Workflow
1. **Environment Setup**: Use virtual environment for TUI dependencies
2. **Device Testing**: Test with multiple device types and vendors
3. **Error Handling**: Implement comprehensive error recovery
4. **User Experience**: Provide clear feedback and progress indicators
5. **Documentation**: Maintain inline help and tooltips

### Security Considerations
- **Privilege Escalation**: Minimize sudo usage, validate all inputs
- **Device Access**: Verify device ownership before binding operations
- **Container Security**: Use rootless Podman when possible
- **Log Sanitization**: Remove sensitive information from logs

### Performance Optimization
- **Async Operations**: Use async/await for I/O operations
- **Caching**: Cache device information and system status
- **Resource Monitoring**: Track memory usage and cleanup resources
- **Responsive UI**: Maintain UI responsiveness during long operations

---

## Conclusion

The TUI interface transforms PCILeech firmware generation from a complex command-line workflow into an accessible, guided experience. By providing visual device management, real-time build monitoring, and intelligent error handling, it enables both novice and expert users to efficiently generate high-quality firmware.

**Key Benefits:**
- **Accessibility**: No command-line expertise required
- **Reliability**: Built-in validation and error recovery
- **Efficiency**: Streamlined workflow with profile management
- **Transparency**: Real-time visibility into build process
