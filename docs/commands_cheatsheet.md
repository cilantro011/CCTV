ffmpeg -f v4l2 -video_size 640x480 -i /dev/video0 -frames:v 1 -q:v 2 test.jpg //Capture one frame(on the pi)
scp sxt2490@192.168.1.100:/home/sxt2490/Projects/CCTV/test.jpg . //copy file from pi to windows (run in windows powershell)

**build & run MJPEG streamer**
sudo apt update && sudo apt install -y git build-essential cmake libjpeg-dev libv4l-dev
cd ~ && git clone https://github.com/jacksonliam/mjpg-streamer.git
cd mjpg-streamer/mjpg-streamer-experimental && make && sudo make install

mjpg_streamer -i "input_uvc.so -d /dev/video0 -r 640x480 -f 15 -n" \
              -o "output_http.so -p 8080 -w /usr/local/www"


open in a browser on your LAN:
eg : http://192.168.1.100:8080/?action=stream

