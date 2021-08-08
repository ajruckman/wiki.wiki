Switch to `native` kernel: `sudo swupd bundle-add kernel-native`

Install DKMS:
```bash
sudo clr-boot-manager list-kernels
sudo clr-boot-manager set-kernel org.clearlinux.native.[...]

sudo swupd bundle-add kernel-native-dkms
sudo clr-boot-manager update
sudo reboot
```

Install NVIDIA driver: https://docs.01.org/clearlinux/latest/tutorials/nvidia.html#nvidia
Install CUDA toolkit: https://docs.01.org/clearlinux/latest/tutorials/nvidia-cuda.html#prerequisites

Install Docker:
```bash
sudo swupd bundle-add containers-basic
sudo systemctl start docker
sudo systemctl enable docker
```

Copy Dockerfile and supporting files to server

Build container and run it:
```bash
sudo docker build -t vqganserve:0.0.1 .
sudo docker run -d -p 80:80 --restart unless-stopped \
    --device /dev/nvidia0:/dev/nvidia0 \
    --device /dev/nvidia-caps:/dev/nvidia-caps \
    --device /dev/nvidiactl:/dev/nvidiactl \
    --device /dev/nvidia-uvm:/dev/nvidia-uvm \
    --name vqganserve vqganserve:0.0.1
```