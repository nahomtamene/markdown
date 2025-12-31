# Markdown to Google Doc Converter

A Python script that converts markdown meeting notes into a well-formatted Google Doc using the Google Docs API. Designed to run in Google Colab.

## Description

This tool parses markdown-formatted meeting notes and creates a professionally formatted Google Doc with proper headings, bullet points, checkboxes, and styled elements. It's particularly useful for converting meeting notes from markdown format (common in many note-taking tools) into a shareable Google Doc format.

## Features

- Converts markdown to Google Docs format
- Preserves document structure with proper heading levels
- Converts markdown checkboxes to Google Docs checkboxes
- Highlights assignees (@mentions) with distinct styling
- Maintains nested bullet point hierarchy
- Formats footer information distinctly

## Setup Instructions

### Prerequisites

1. A Google account
2. Google Colab access

### Step 1: Enable Google Docs API

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Enable the Google Docs API:
   - Navigate to "APIs & Services" > "Library"
   - Search for "Google Docs API"
   - Click "Enable"

### Step 2: Create OAuth Credentials

1. In Google Cloud Console, go to "APIs & Services" > "Credentials"
2. Click "Create Credentials" > "OAuth client ID"
3. Choose "Desktop app" as the application type
4. Name it (e.g., "Colab Docs Converter")
5. Download the JSON credentials file
6. Rename it to `credentials.json`

### Step 3: Upload Credentials to Colab

1. Open the Colab notebook
2. Upload `credentials.json` to the Colab session (use the file upload button in the left sidebar)

## Required Dependencies

The notebook includes all necessary dependency installation. Required packages:

- `google-api-python-client`
- `google-auth-httplib2`
- `google-auth-oauthlib`

## How to Run in Colab

1. Open the `markdown_to_google_doc.ipynb` notebook in Google Colab
2. Run all cells in order:
   - First cell: Installs required dependencies
   - Second cell: Handles authentication (you'll be prompted to authorize)
   - Third cell: Contains the markdown content (you can modify this)
   - Fourth cell: Converts and creates the Google Doc
3. The script will:
   - Authenticate with Google (opens browser window for first-time authorization)
   - Parse the markdown content
   - Create a new Google Doc with proper formatting
   - Display the link to the created document

## Usage

Simply modify the markdown content in the notebook cell, then run the conversion cell. The script handles:
- Heading levels (H1, H2, H3)
- Bullet points with proper indentation
- Checkboxes (markdown `- [ ]` format)
- Assignee mentions (@name) with bold styling
- Footer information formatting

## Output

The script creates a new Google Doc in your Google Drive with the title "Product Team Sync - [Date]" and returns a direct link to the document.

## Notes

- First-time authentication requires browser authorization
- The created Google Doc will appear in your Google Drive
- You need write permissions to create documents in your Google account

