# Getting Started

The project is split into two main components that need to be set up independently:
1.  **`www/`**: The Flask web server that handles the website, user authentication, song submissions, voting, and the API for the player.
2.  **`player/`**: The client application that runs on a dedicated computer connected to the school's sound system. It fetches the winning song from the web server's API, processes the audio, and plays it at scheduled times.

---

### **Part 1: Setting up the Web Server (`www/` directory)**

This component runs the user-facing website and the backend logic.

#### **Prerequisites:**
*   Python 3.x installed on your server or local machine.
*   A database system: The project is configured for either **SQLite** (simpler, file-based) or **MySQL** (more robust). For development, SQLite is easiest.
*   Google OAuth credentials for user login.

#### **Step-by-step Instructions:**

1.  **Navigate to the Directory:**
    Open your terminal or command prompt and go into the `www` folder:
    ```bash
    cd path/to/your/project/www
    ```

2.  **Create a Python Virtual Environment (Recommended):**
    This isolates the project's dependencies from your system's Python.
    ```bash
    python -m venv venv
    ```
    Activate it:
    *   **Windows:** `venv\Scripts\activate`
    *   **macOS/Linux:** `source venv/bin/activate`

3.  **Install Dependencies:**
    Install all the required Python libraries listed in `requirements.txt`.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure the Application (`config.json`):**
    You need to edit the `www/config.json` file. The provided one has placeholder values.
    *   **`flask_secret_key`**: Keep the generated one or create a new long, random string. This is critical for session security.
    *   **`database`**: Choose your database.
        *   **For SQLite (easiest start):** Ensure the `"path"` in the `"sqlite"` section is correct (e.g., `"./database/database.db"`). You may need to create a `database` folder.
        *   **For MySQL:** Fill in your MySQL server's `"host"`, `"port"`, `"name"`, `"username"`, and `"password"`.
    *   **`google` -> `oauth`**: You must obtain these from the [Google Cloud Console](https://console.cloud.google.com/).
        *   Create a new project.
        *   Go to "APIs & Services" -> "Credentials".
        *   Create an "OAuth 2.0 Client ID" for a "Web application".
        *   Fill in `client_id` and `client_secret` with the values Google provides.
        *   For `redirect_uri`, you need to add `http://your-domain.com/google/callback` to the "Authorized redirect URIs" in the Google Console. For local testing, this would be `http://127.0.0.1:25580/google/callback`.

5.  **Create the Database:**
    The `sqlcreate.txt` file contains the SQL commands to create the necessary tables (`users`, `songs`).
    *   **For SQLite:** You can use a command-line tool like `sqlite3` or a GUI tool like DB Browser for SQLite.
      ```bash
      # Create the database file and enter the sqlite shell
      sqlite3 ./database/database.db
      # Then, paste the contents of sqlcreate.txt and exit
      .read sqlcreate.txt
      .quit
      ```
    *   **For MySQL:** Connect to your MySQL server and run the commands from `sqlcreate.txt` in your `eduring` database.

6.  **Run the Web Server:**
    Once configured, you can start the Flask application. Assuming the main file is named `app.py` or `main.py` (not provided, but standard for Flask):
    ```bash
    flask run
    # Or if the entry point is main.py
    python main.py
    ```
    The server should now be running on `http://0.0.0.0:25580`.

---

### **Part 2: Setting up the Player Client (`player/` directory)**

This component runs on a dedicated machine (likely Windows, based on the `.bat` files) connected to speakers.

#### **Prerequisites:**
*   A Windows machine.
*   An internet connection to reach the web server's API.
*   Speakers connected to the machine.

#### **Step-by-step Instructions:**

The `setup.bat` script automates most of this, but here are the manual steps it performs:

1.  **Navigate to the Directory:**
    Open Command Prompt and go into the `player` folder:
    ```bash
    cd path/to/your/project/player
    ```

2.  **Install Python:**
    The setup script downloads and installs Python 3.11.9. If you don't have Python, you should install it. Make sure to check "Add Python to PATH" during installation.

3.  **Install FFmpeg:**
    FFmpeg is a critical dependency for `yt_dlp` to download and process audio/video files.
    *   The script downloads a zip file from `gyan.dev`.
    *   It extracts it and adds the `bin` folder within it to the system's PATH. This is necessary so `yt_dlp` can find `ffmpeg.exe`. You must do this manually if not using the script.

4.  **Install Python Dependencies:**
    Install all the required Python libraries using pip.
    ```bash
    pip install -r requirements.txt
    ```

5.  **Configure the Player (`config.json`):**
    Edit the `player/config.json` file.
    *   **`api` -> `eduring_web` -> `endpoint`**: This is the most important setting. **Change it to the address of your web server**. For example: `http://your-domain.com/api/v1/` or if running on the same network, `http://<server-local-ip>:25580/api/v1/`.
    *   **`ring_times`**: Adjust the times in the `normal_times` array to match your school's bell schedule. The format is `HH:MM`.
    *   **`default_track_file_name`**: This is the fallback sound (`default.mp3`) if no song is available. You can replace this file with a different default bell sound if you wish.

6.  **Run the Player:**
    You can run the player by executing the `run.bat` script, or by directly running the main Python file from the command prompt.
    ```bash
    python main.py
    ```
    The application will start, schedule the jobs, and wait for the specified ring times. It should be left running continuously on the dedicated machine. The `setup.bat` script also creates a startup task to ensure it runs automatically when the computer boots.
