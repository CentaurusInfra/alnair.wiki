# Prerequisites
* CX-5 and driver
* GPU and driver
* linux kernel version


# Procedure and Commands
### 1. Install driver

### 2. Device check up
* ```ibstats```

### 3. Config IP on CX-5 device

### 4. Smoke test
* ```ib_send_bw -a -b -R -d mlx5_2```

### 5. NCCL and Pytorch software stack, build with XXX version

### 6. Pytorch distributed training test
* change docker default runtime to nvidia, and reload daemon and restart docker, if not done yet

### 7. RDMA packages and speed verification under pytorch application
* Mellanox tcpudump special container

### 8. Training time comparison with and without RDMA