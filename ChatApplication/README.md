# Fake Chat App – Bridge Lab

## Goal of This Lab

This lab is about thinking like a developer rather than simply building a fully functional application. You will build the visual foundation of a chat interface using HTML and CSS only.

The focus is on:

- **Layout and Structure:** How elements are organized on the page.
- **Spacing and Flow:** Solving UI problems before adding logic.
- **Foundation:** Establishing the first step toward a real application.

---

## What You Are Building

A chat interface that includes the following visual components:

- A fixed header (chat title)
- A scrollable chat window
- Left and right aligned chat bubbles
- A fixed input area at the bottom
- Realistic spacing and proportions

---

## Development Process

### Step 1: Draw It Out

Before writing any code, sketch the layout. Decide:

- Where scrolling should happen.
- Which sections stay fixed.
- How wide messages should be.
- **Note:** Drawing first prevents layout confusion later.

### Step 2: Identify Potential Problems

Think ahead before coding:

- How do I keep the header and input fixed?
- How do I make only the chat area scroll?
- How do I align messages left versus right?
- How do I prevent messages from stretching full width?

### Step 3: Plan the Structure (Pseudo Code)

Establish your HTML nesting before writing code.

- **App container**
  - **Header**
  - **Chat window**
    - Message (left)
    - Message (right)
  - **Input area**

### Step 4: Research

Search for specific problems rather than full tutorials. Recommended search terms:

- CSS flexbox column layout
- CSS sticky footer layout
- CSS overflow scroll div
- CSS chat bubble design
- align-self flexbox
- fixed header footer flexbox

---

## Implementation

Once the plan is ready, build one section at a time:

1. Container first
2. Header
3. Chat window
4. Individual messages
5. Input bar

Test the layout frequently in the browser as you go.

---

## Stretch Goals

### CSS-Focused Goals

- Add avatars to messages.
- Add timestamps.
- Animate message appearance.
- Add chat bubble tails.
- Implement a light/dark theme toggle.

### JavaScript-Focused Goals (Optional)

- Change chat text dynamically.
- Add messages when clicking "Send".
- Clear input after sending.
- Auto-scroll to newest message.
... (8 lines left)







