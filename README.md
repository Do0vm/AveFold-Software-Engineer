# Gregory Dearham — Profile Terminal

A single-file, monochrome profile card with an interactive PowerShell-style terminal and Gregory’s CV details.

## Features

- Profile card with name, role, bio, eight core skills, and GitHub, portfolio, and email actions.
- Light/dark card theme follows the system until you choose a theme, then remembers that choice.
- Responsive mobile-first layout, including 320px screens.
- Copy email button with clipboard fallback and an accessible confirmation toast.
- Terminal types a compact startup banner; card actions append matching typed feedback, while GitHub and portfolio open immediately.
- `cv`, `skills`, `projects`, `experience`, and contact commands expose the CV details.
- Keyboard-operable controls, visible focus, screen-reader labels, and reduced-motion support.

## How to open it

Double-click `index.html`, or right-click it and choose a browser. For a local server, run `python -m http.server` in this folder and open [http://localhost:8000](http://localhost:8000).

## How to personalise

Edit the clearly marked `PROFILE_DATA` block near the top of `index.html`. Update the name, initials, role, location, email, GitHub and portfolio URLs, profile bio, skills, projects, experience, certifications, education, languages, and automated checks there. The card and terminal read from the same data object.

## Architecture

- **HTML:** Semantic `main`, `article`, `section`, `ul`, and `nav` structure, with an accessible terminal and profile actions.
- **CSS:** Inline custom properties define all colors for the black-and-ice-white themes. The `data-theme` attribute on `<html>` selects the card palette. Mobile-first rules and reduced-motion support are included.
- **JavaScript:** The top `PROFILE_DATA` block is the single source for personal details. A separate theme script in `<head>` applies the saved/system theme before paint. The main inline script renders the profile, handles the toggle and localStorage, runs safe terminal commands, and manages copy-email feedback.

Theme changes follow this flow:

`click → data-theme updated → CSS variables switch → choice saved`

## Terminal commands

Type `help` in the terminal for the command list. Available commands include `whoami`, `cv`, `skills`, `projects`, `experience`, `contact`, `education`, `certs`, `banner`, `theme`, `clear`, `copy-email`, `github`, and `portfolio`. Arrow Up/Down recall command history, Tab completes a command, and Ctrl+L clears the output. This is a local command emulator; it does not execute PowerShell or other operating-system commands.

## Accessibility

Black and white text provide high contrast in both themes. Buttons and links are keyboard accessible with visible focus rings. The theme button exposes its state and label; clipboard feedback is announced through a polite live region. The terminal has a labelled output log and input, and its intro can be skipped. Reduced-motion preference disables the typing animation.

## Browser support and limitations

Modern desktop and mobile browsers are recommended. The page uses no libraries, font downloads, or startup network requests. GitHub and portfolio open externally only when selected. Clipboard permission can be unavailable on `file://`; a hidden-textarea fallback is used, and the page displays the email if copying still fails.

Built with OpenAI Codex.
