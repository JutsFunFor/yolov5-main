# YOLOv5 coffee detector for Raspberry Pi

When the coffee machine sends a matching action, the Pi takes a camera frame, crops around the active nozzle and looks for the cup and coffee surface. It saves the raw frame, annotated image and detection result, so you can trace a measurement back to the pixels.

![Example crop around the dispensing nozzle](https://user-images.githubusercontent.com/43553016/189649106-c214e07b-32f3-4a75-970a-33c5d4a1926e.png)

## Set up the Pi

The original installation used **32-bit ARMv7, Python 3.7 and PyTorch 1.7**. The [setup script](setup_libs.sh) lists the system packages and Python dependencies, including OpenCV and FFmpeg. Review it before running it on an existing Pi because it also upgrades system packages. The matching [ARMv7 PyTorch and torchvision wheels](https://github.com/Kashu7100/pytorch-armv7l) must match the Pi’s Python version and architecture.

## Calibrate the camera

Capture a frame at the same resolution the service receives. The camera viewer’s low- and high-resolution streams can produce different coordinates. Use [camera-ping.py](camera-ping.py) to check the capture, then measure a crop for each nozzle.

| Configuration setting | How I set it |
| --- | --- |
| `rstpAddress`, `modelPath` | Use the camera’s RTSP stream and the local weights file. The configuration key really is spelled `rstpAddress`. |
| `xCropMin`, `xCropMax`, `yCropMin`, `yCropMax` | Measure the cup region in the original frame. One nozzle used x = 320–813 and y = 653–1296. Recalibrate after moving the camera. |
| `pixelCoeff`, `clipLimit` | Measure millimeters per pixel for each position. Tune the latte contrast adjustment for the lighting. |
| `threshold`, `iouThreshold`, `latteMenuItemId` | Configure the detection and overlap thresholds and the menu item that triggers latte preprocessing. |
| `natsUrl`, `sendResultsTopic` | Set the broker address and outgoing result subject for the installation. |
| `rawImagesSavePath`, `predictionImagesSavePath`, `saveJsonResultsPath` | Choose writable destinations for camera frames, annotated images and results. |

## Start the service

With the camera and NATS broker available, run the listener from the repository root:

```sh
python3 yolov5_service.py
```

For boot-time operation, set `User` and `WorkingDirectory` in [yolov5.service](yolov5.service) to match the installation. Then install the unit and check its logs:

```sh
sudo install -m 644 yolov5.service /etc/systemd/system/yolov5.service
sudo systemctl daemon-reload
sudo systemctl enable --now yolov5.service
journalctl -u yolov5.service -b -e
```

## Inspect a result

The [sample callback](receive_callback_msg_example.txt) shows the fields the listener reads. A result includes detected coffee and cup boundaries, confidence scores, order and nozzle identifiers, timing and the calculated distance. See [inference.py](inference.py) for the measurement and [yolov5_client.py](yolov5_client.py) for the NATS callback. Optional PostgreSQL logging is disabled in the client by default.

## Docker deployment

The original deployment used the `alekseyml/yolov5` image. Configure the camera, model and result paths for the container, mount a host directory at `/app/imgs` to retain captures, and run `python3 yolov5_service.py` from the directory containing the local configuration.
