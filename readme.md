# Free Fire Guest Account Emote Equip API

A Python-based API designed to automate or handle the process of equipping emotes for Garena Free Fire guest accounts. This repository is structured to be deployed seamlessly as a serverless function on Vercel.

## Features

* Free Fire integration to programmatically equip emotes on guest profiles.
* Python backend built with efficient request routing.
* Native support for Vercel deployment via configuration mappings.
* Lightweight footprint utilizing minimal external dependencies.

## Repository Structure

* `app.py`: The main entry point containing the API application logic and endpoint definitions.
* `requirements.txt`: List of Python packages and modules required to run the application.
* `vercel.json`: Configuration routing layout for hosting the project on the Vercel platform.

## Prerequisites

* Python 3.10 or higher installed locally.
* A Vercel account if you plan to host the API online.

## Local Installation

1. Clone this repository to your local system:
   ```bash
   git clone https://github.com
   cd Freefire-Guest-Account-Emote-Equip-Api
   ```

2. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running the API Locally

Execute the main file to start the development server:
```bash
python app.py
```

The API endpoints will become accessible at your designated local host address, typically `http://127.0.0`.

## Deployment to Vercel

This repository is pre-configured for Vercel deployment. Follow these steps to deploy:

1. Install the Vercel CLI tool via npm:
   ```bash
   npm install -g vercel
   ```

2. Log in to your Vercel account through the terminal:
   ```bash
   vercel login
   ```

3. Trigger the deployment sequence from the root directory:
   ```bash
   vercel
   ```

4. Follow the command-line prompts to link your repository and launch your production project link.

## License

This project is intended for educational and development purposes. Please check the repository settings for specific licensing designations.
