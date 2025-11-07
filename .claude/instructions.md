# Claude Code Instructions for Aseprite Textbook Project

## Project Overview
This is a Python-based project that generates 1996 Klutz Press-style workbooks for teaching Aseprite pixel art. The project uses Poetry for dependency management and focuses on creating educational materials with authentic 1990s aesthetic.

## Development Guidelines

### Code Quality Standards
- Follow PEP 8 for Python code style
- Use Black for code formatting (line-length: 100)
- Use MyPy for type checking (configured but not strict)
- Write comprehensive tests with pytest
- Maintain good test coverage

### Project Structure
- Root-level Python modules (no src/ directory)
- `config/` - Configuration files including master_config.yaml
- `scripts/` - Utility and build scripts
- `tests/` - Test suite with comprehensive coverage
- `assets/` - Image assets and resources
- `prompts/` - AI prompt templates

### Key Dependencies
- **Poetry** - Dependency management
- **PyYAML** - Configuration parsing
- **Pillow/OpenCV** - Image processing
- **Google Generative AI** - AI integration
- **NumPy/SciPy** - Numerical operations
- **Plotly** - Data visualization

### Testing Commands
- `pytest` - Run all tests
- `pytest --cov=.` - Run with coverage
- `pytest -v` - Verbose output
- `pytest tests/test_specific.py` - Run specific test

### Code Quality Commands
- `black .` - Format code
- `mypy .` - Type checking
- `pylint *.py` - Linting
- `isort .` - Sort imports
- `bandit -r .` - Security checks
- `pre-commit run --all-files` - Run all pre-commit hooks

### Git Workflow
- Use conventional commit messages
- Create feature branches from main
- Ensure all tests pass before committing
- Run pre-commit hooks automatically

### Configuration Notes
- Main configuration in `config/master_config.yaml`
- Project settings in `pyproject.toml`
- Test configuration in `pytest.ini`
- Pre-commit hooks in `.pre-commit-config.yaml`

### AI Integration
- Google Generative AI for content generation
- Gemini integration for advanced features
- Nano Banana API for specialized processing

### Performance Considerations
- Monitor memory usage with image processing
- Use appropriate caching strategies
- Profile performance bottlenecks regularly
- Optimize for large workbook generation