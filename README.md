# IoT26_HW06

Additional images are available in images/orig.


박시후

[![hw06_1](images/hw06_1.png)](images/hw06_1.png) [![hw06_2](images/hw06_2.png)](images/hw06_2.png) [![hw06_3](images/hw06_3.png)](images/hw06_3.png) [![hw06_4](images/hw06_4.png)](images/hw06_4.png) [![hw06_5](images/hw06_5.png)](images/hw06_5.png)

수행 과정에서 달라진 점
1. **CameraPi 노드 대신 exec 노드 사용** — Raspberry Pi 5 + 최신 Raspberry Pi OS(Bookworm) 호환성 문제
   - `ui_button → exec` (명령어: `rpicam-still -o /home/pi/Pictures/test.jpg`)
2. **CameraPi 노드 UI 구조 변경** — 최신 버전에서 일부 옵션이 자동 처리 방식으로 변경됨


```bash
sudo apt update
sudo apt full-upgrade -y

sudo apt install -y python3-pip python3-venv python3-opencv python3-picamera2

python3 -m venv --system-site-packages yolo
source yolo/bin/activate

pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu --no-cache-dir
pip install ultralytics --no-deps --no-cache-dir
