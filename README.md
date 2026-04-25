# TestRepositoryForFootball
FootballShortsDownloader_README

#首次环境配置
0.前提条件（已有）：
ffmpeg ✅
yt-dlp ✅

1.Python 3.9+（带tkinter）
# macOS
brew install python-tk@3.11

2.deno（yt-dlp解决YouTube JS challenge需要）
brew install deno

3.创建虚拟环境并安装依赖
cd FootballShortsDownloader
/opt/homebrew/opt/python@3.11/bin/python3.11 -m venv venv
source venv/bin/activate
pip install requests

4.运行
python3 app.py



#日常终端运行命令GUI
cd ~/FootballShortsDownloader
source venv/bin/activate
python3 app.py



API token(https://www.football-data.org/)	3af4fbd398b348c38a25a7168841ca49
