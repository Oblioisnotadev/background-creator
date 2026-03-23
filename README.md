# background-creator
Windows Forms C# application for creating and managing SA:MP roleplay backgrounds with input validation, structured storage, and background viewer system.

# Background Creator (SA:MP)

Background Creator is a Windows Forms application written in C# designed to simplify the creation and management of roleplay backgrounds (BG) for SA:MP environments.

The application allows users to create structured character backgrounds, validate user input, and store all generated backgrounds locally in a persistent file.

## Features

- Create new character backgrounds with:
  - Name
  - Surname
  - Age
  - Story

- Automatic input validation:
  - Name and surname accept letters only
  - Maximum length: 15 characters
  - Automatic capitalization (e.g. "mArio" → "Mario")
  - Age accepts numeric values only
  - Age range validation (0–99)
  - Empty fields are not allowed

- Secure background storage:
  - Backgrounds are saved locally in:
    ```
    C:\Users\<User>\Documents\Backgrounds\Backgrounds.js
    ```
  - The application automatically creates the folder if it does not exist
  - New backgrounds are appended without overwriting existing data

- Background viewer:
  - Displays all saved backgrounds
  - Loads stored data dynamically
  - Detects invalid or manually modified entries
  - Invalid backgrounds are ignored and reported

- Update system:
  - Reloads background list from file
  - Ensures latest data is always displayed

## Input Validation System

The application implements both:

- UI-level validation (TextBox restrictions)
- Save-level validation (final verification before writing to file)

This prevents invalid data insertion and reduces the risk of corrupted entries.

## File Structure

Backgrounds are stored in JavaScript-like structured blocks:

```javascript
const background = {
    nome: "Mario",
    cognome: "Rossi",
    eta: 25,
    storia: "Character background story..."
};
