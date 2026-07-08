# Note CLI

A simple and elegant command-line note-taking application built with Node.js. Create, search, and manage your notes directly from the terminal, or view them in a beautiful web interface.

## Features

- **Create Notes** - Add new notes with optional tags for organization
- **List Notes** - View all your saved notes
- **Search Notes** - Find notes by content
- **Remove Notes** - Delete individual notes or clear everything
- **Web Interface** - Launch a local server to view notes in your browser

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/intro-to-node-v3.git
cd intro-to-node-v3

# Install dependencies
npm install

# Link the CLI globally (optional)
npm link
```

## Usage

After linking globally, you can use the `note` command directly. Otherwise, use `node main.js` instead.

### Create a Note

```bash
note new "Your note content here"

# With tags
note new "Remember to buy groceries" --tags "shopping,personal"
# or
note new "Meeting at 3pm" -t "work,urgent"
```

### List All Notes

```bash
note all
```

Output:

```
id:  1720000000000
tags:  work, urgent
note:  Meeting at 3pm
```

### Search Notes

```bash
note find "meeting"
```

### Remove a Note

```bash
note remove 1720000000000
```

### Remove All Notes

```bash
note clean
```

### View Notes in Browser

```bash
note web

# Specify a custom port
note web 3000
```

This launches a local HTTP server and opens your default browser to display all notes.

## Project Structure

```
intro-to-node-v3/
├── main.js           # CLI entry point
├── src/
│   ├── commands.js   # CLI command definitions (yargs)
│   ├── notes.js      # Note CRUD operations
│   ├── db.js         # JSON database operations
│   ├── server.js     # HTTP server for web view
│   └── template.html # HTML template for web interface
├── tests/
│   └── notes.test.js # Unit tests
├── db.json           # JSON database file
└── package.json
```

## Tech Stack

- **Node.js** - Runtime environment (ES Modules)
- **[yargs](https://yargs.js.org/)** - CLI argument parsing
- **[open](https://github.com/sindresorhus/open)** - Cross-platform browser opening
- **[Jest](https://jestjs.io/)** - Testing framework

## Running Tests

```bash
npm test
```

## How It Works

Notes are stored in a local `db.json` file with the following structure:

```json
{
  "notes": [
    {
      "id": 1720000000000,
      "content": "Your note content",
      "tags": ["tag1", "tag2"]
    }
  ]
}
```

Each note is assigned a unique ID based on the timestamp when it was created.
