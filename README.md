System and AI Essentials — Learning Log

Date: December 14, 2026
Topics Covered: System Logs (log show, grep, Python Counter), ffmpeg, and qrencode

1. The Five-Step Method for Learning Any New Tool

1. What is this for: Read the docs (man or --help) and summarize the tool's purpose in one plain sentence.
2. Find the shape: Identify the command pattern—specifically where the input flags and output filenames go.
3. Run the smallest thing that works: Test the simplest working command on a small file first.
4. Change one thing: Predict what will happen, tweak one flag at a time, run it, and compare the result.
5. Break it on purpose: Trigger errors intentionally while calm to learn where the tool prints file names, line numbers, and error descriptions.

2. Tools & Commands That Worked


Lecture 12: System Logs & Log Analysis (macOS)

• What it is for: macOS's unified logging system (log show) records timestamped system activity, app events, and wake/sleep cycles, which can be sliced, searched with grep, and ranked with Python.
• Commands that worked:
	• Capture a 5-minute log slice: log show --last 5m > slice1.txt
	• Count total lines in a file: wc -l slice1.txt
	• Search for specific events (case-insensitive): grep -i "wake" slice1.txt
	• Count matching lines: grep -i -c "error" slice1.txt
	• Run Python frequency counter on a specific field index: python3 summary.py slice1.txt 7
	• Check executable path and search directories: which python3 and echo $PATH
• Key Privacy Takeaway: Raw system logs contain personally identifiable information (usernames, file paths, Wi-Fi SSIDs) and must never be committed to GitHub.

Lecture 13: Media Processing & QR Codes

• What they are for:
	• ffmpeg: Converts, trims, resizes, and edits video and audio files directly from the terminal.
	• qrencode: Turns plain text or website URLs into scannable QR code PNG images.
• Commands that worked:
	• Extract a single still frame: ffmpeg -i clip.mp4 -vframes 1 frame.jpg
	• Convert full clip to GIF: ffmpeg -i clip.mp4 gif1.gif
	• Trim GIF duration to 2 seconds: ffmpeg -i clip.mp4 -t 2 gif2.gif
	• Optimize GIF (10 fps, 480px width with auto-height): ffmpeg -i clip.mp4 -t 2 -vf "fps=10,scale=480:-1" gif3.gif
	• Generate a basic QR code: qrencode -o test.png "hello"
	• Generate a QR code for a GitHub URL: qrencode -o repo.png "https://github.com/khushijain10203040/log-lab"
	* Remove audio from a video (`-an` = disable audio): `ffmpeg -i clip.mp4 -t 5 -an silent_clip.mp4`

3. What Broke & What Fixed It

1. Missing file in Python (FileNotFoundError):
	• What broke: Running python3 summary.py nosuchfile.txt crashed because the filename didn't exist in the directory.
	• Fix: Verify the exact filename with ls -la before passing it as an argument.
2. Locked file permissions (PermissionError):
	• What broke: Running chmod 000 slice1.txt stripped all read permissions, causing Python to be denied access.
	• Fix: Restore owner read/write and public read permissions with chmod 644 slice1.txt.
3. Unrecognized output format in ffmpeg:
	• What broke: Running ffmpeg -i clip.mp4 bad.xyz failed at the bottom of the output with Unable to choose an output format for 'bad.xyz'.
	• Fix: Use a standard file extension like .jpg or .gif since ffmpeg infers format from the extension.
4. Misspelled video filter in ffmpeg:
	• What broke: Running ffmpeg -i clip.mp4 -t 2 -vf "fps=10,scle=480:-1" broken.gif failed with No such filter: 'scle'.
	• Fix: Spell the filter name accurately (scale=480:-1) inside the -vf string.
5. Missing arguments in qrencode:
	• What broke: Running qrencode with no flags or text printed the usage/help guide instead of creating a QR image.
	• Fix: Specify both the output file flag (-o repo.png) and the input string wrapped in quotes.

4. What I Want to Try Next

• Use ffmpeg to create a boomerang GIF that plays forward and backward (reverse filter) and extract audio tracks as .mp3 files.
