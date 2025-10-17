# Contributing to Prompts Collection

Thank you for your interest in contributing! This guide will help you add new prompts or improve existing ones.

## 🎯 Ways to Contribute

1. **Add New Prompts** - Share your favorite prompts
2. **Improve Existing Prompts** - Enhance clarity or effectiveness
3. **Fix Typos/Errors** - Help us maintain quality
4. **Add Examples** - Show how to use prompts effectively
5. **Suggest Categories** - Propose new prompt categories

## 📝 Adding a New Prompt

### Step 1: Choose the Right Category

Place your prompt in the appropriate category:
- `coding/` - Programming, development, debugging
- `writing/` - Content creation, editing, communication
- `analysis/` - Data analysis, research, comparison
- `productivity/` - Planning, organization, time management
- `creative/` - Brainstorming, storytelling, content ideas
- `general/` - General-purpose prompts

If none fit, suggest a new category in an issue.

### Step 2: Use the Template

Copy the [TEMPLATE.md](TEMPLATE.md) file and fill it out:

```bash
cp TEMPLATE.md prompts/<category>/<your-prompt-name>.md
```

### Step 3: Fill Out the Template

Make sure to include:
- **Title**: Clear, descriptive name
- **Category**: Which category it belongs to
- **Description**: What the prompt does and when to use it
- **Prompt**: The actual prompt text with placeholders
- **Tags**: Relevant tags for discoverability
- **Example Usage** (optional): Show it in action
- **Expected Output** (optional): What to expect
- **Notes** (optional): Tips or variations

### Step 4: Follow Best Practices

#### Good Prompt Characteristics:
✅ Clear and specific instructions
✅ Includes placeholders for user input
✅ Provides structure for responses
✅ Well-formatted and easy to read
✅ Includes context sections when needed

#### Avoid:
❌ Vague or ambiguous instructions
❌ Overly complex or convoluted prompts
❌ Prompts that are too specific to one use case
❌ Missing placeholders or unclear sections

### Step 5: Test Your Prompt

Before submitting:
1. Test the prompt with an AI assistant
2. Verify it produces quality outputs
3. Check for typos and formatting
4. Ensure placeholders are clear

### Step 6: Submit a Pull Request

1. Fork this repository
2. Create a new branch: `git checkout -b add-prompt-name`
3. Add your prompt file
4. Update README.md if adding a new category
5. Commit: `git commit -m "Add [prompt name] prompt"`
6. Push: `git push origin add-prompt-name`
7. Open a Pull Request with a clear description

## 🔄 Improving Existing Prompts

To improve an existing prompt:

1. Open an issue describing the improvement
2. Fork and create a branch: `git checkout -b improve-prompt-name`
3. Make your changes
4. Test the improved prompt
5. Submit a Pull Request

## 📋 Pull Request Guidelines

Your PR should:
- Have a clear title describing the change
- Include a description of what was added/changed
- Reference any related issues
- Follow the existing format and style
- Include testing notes if applicable

Example PR title:
- `Add: SQL query optimization prompt`
- `Improve: Code review prompt clarity`
- `Fix: Typo in debugging prompt`

## 🎨 Style Guidelines

### Formatting
- Use proper markdown formatting
- Keep line lengths reasonable (80-100 chars when possible)
- Use consistent header levels
- Include blank lines between sections

### Writing Style
- Be clear and concise
- Use active voice
- Avoid jargon unless necessary
- Provide context where needed
- Use inclusive language

### Prompt Structure
```markdown
# Descriptive Title

## Category
[Category name]

## Description
[1-2 sentences about what this does]

## Prompt
```
[Your prompt with clear [placeholders]]
```

## Tags
#tag1 #tag2 #tag3
```

## 🐛 Reporting Issues

Found a problem? Please open an issue with:
- Clear description of the problem
- Which prompt is affected
- Suggested improvement (if any)
- Example of the issue (if applicable)

## 💬 Questions?

If you have questions:
1. Check existing issues
2. Read the README.md
3. Open a new issue with the `question` label

## 🌟 Recognition

Contributors will be recognized in:
- Repository contributors list
- Release notes (for significant contributions)

## 📜 Code of Conduct

- Be respectful and constructive
- Welcome newcomers
- Focus on what's best for the community
- Show empathy towards others

## ✅ Checklist

Before submitting, ensure:
- [ ] Prompt is properly formatted
- [ ] Template sections are complete
- [ ] Prompt has been tested
- [ ] No typos or grammatical errors
- [ ] Files are in the correct directory
- [ ] README.md is updated (if adding new category)
- [ ] Commit messages are clear

---

Thank you for contributing to make this collection better! 🎉
