Default icon\n
pyinstaller --noconsole --onefile --add-binary "ffmpeg.exe;." --add-binary "ffplay.exe;." --add-binary "ffprobe.exe;." YoutubeDownloaderGUI.py --name YouTubeDownloader

Icon\n
pyinstaller --noconsole --onefile --add-binary "ffmpeg.exe;." --add-binary "ffplay.exe;." --add-binary "ffprobe.exe;." --icon=아이콘파일경로.ico YoutubeDownloaderGUI.py --name YouTubeDownloader