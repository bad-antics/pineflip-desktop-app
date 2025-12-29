# Contributing to Pineflip Desktop App

We welcome contributions to the Pineflip Desktop App project!

## Development Setup

```bash
# Clone the repository
git clone https://github.com/bad-antics/pineflip-desktop-app.git
cd pineflip-desktop-app

# Install dependencies
pip install -r requirements.txt

# Run the application
python desktop_app.py
```

## Requirements
- Python 3.8+
- Required packages in requirements.txt
- PyQt5 or PySimpleGUI for GUI

## Code Guidelines
- Follow PEP 8 conventions
- Write type hints where applicable
- Include docstrings for functions
- Add unit tests for new functionality
- Keep modules focused and maintainable

## Pull Request Process

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Make your changes
4. Test thoroughly
5. Commit with clear messages
6. Push to your fork
7. Open a Pull Request

## Testing

```bash
# Run tests
python -m pytest tests/

# Check code style
flake8 src/
```

## Issue Reporting

When reporting issues, please include:
- Python version
- Operating system
- Steps to reproduce
- Error messages or logs
- Expected vs actual behavior

Thank you for contributing!
