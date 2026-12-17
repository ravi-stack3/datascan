# Contributing to DataScan

Thank you for your interest in contributing! Here's how to get started.

## How to Contribute

### Reporting Bugs
1. Go to the **Issues** tab on GitHub
2. Click **New Issue**
3. Describe the bug clearly:
   - What file type were you using?
   - What did you expect to happen?
   - What actually happened?
   - Screenshot if possible

### Suggesting Features
1. Go to **Issues** → **New Issue**
2. Start the title with `[Feature Request]`
3. Describe what you'd like and why it would be useful

### Making Code Changes

1. **Fork** the repository (click Fork on GitHub)

2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/datascan.git
   cd datascan
   ```

3. **Create a branch** for your change:
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make your changes** to `index.html`

5. **Test** by opening `index.html` in a browser and uploading the sample CSV

6. **Commit** your changes:
   ```bash
   git add .
   git commit -m "Add: description of your change"
   ```

7. **Push** to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

8. **Open a Pull Request** on GitHub from your fork to the main repo

## Commit Message Format

Use clear, descriptive commit messages:

```
Add: new feature description
Fix: what bug was fixed
Update: what was changed and why
Remove: what was removed
```

## Code Style

Since this is a single HTML file:
- Keep CSS variables in the `:root` block at the top
- Keep JavaScript functions clearly named and commented
- Test with both `.xlsx` and `.csv` files before submitting

## Questions?

Open an issue and tag it `[Question]` — happy to help!
