# Contributing Guidelines

Thank you for considering contributing to this project! To make the process smooth for both maintainers and contributors, please follow these guidelines.

## Getting Started

1. **Fork the repository** and clone it to your local machine.
2. **Create a new branch** for your changes:
   ```bash
   git checkout -b my-feature-branch
   ```
3. Ensure you have Python 3.8+ installed. The project uses a simple `hello.py` script, but feel free to explore and add more functionality.

## Code Style

- Follow PEP 8 style guidelines.
- Use meaningful variable and function names.
- Include docstrings for all public functions and classes.

## Testing

- If you add new functionality, include unit tests in a `tests/` directory.
- Run existing tests (if any) to ensure nothing breaks:
  ```bash
  python -m unittest discover
  ```

## Commits

- Write clear, concise commit messages.
- Use the present tense (e.g., "Add feature X").
- Reference any related issue numbers in the commit message.

## Pull Request Process

1. **Push your branch** to your fork:
   ```bash
   git push origin my-feature-branch
   ```
2. Open a Pull Request (PR) against the `main` branch of the original repository.
3. Provide a descriptive title and a detailed description of what the PR does.
4. If the PR addresses an existing issue, include `closes #<issue_number>` in the description.
5. Ensure all checks pass before requesting a review.

## Code of Conduct

Please adhere to the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

## Questions?

If you have any questions, feel free to open an issue or reach out to the maintainers.
