Here's a documentation for customizing the container after loading the `.tar` image (mxrtc-server.tar) and making the necessary changes to the Janus configuration:

---

## Customizing the Janus Container After Loading `.tar` Image (mxrtc-server.tar)

### Prerequisites:
- Docker is installed and running on your system.
- The `.tar` image file (`mxrtc-server.tar`) is available on your local machine.

### Steps:

#### 1. **Load the Docker Image:**

   Load the Docker image from the `.tar` file using the following command:
   ```bash
   docker load -i mxrtc-server.tar
   ```

#### 2. **Run the Docker Container:**

   After loading the image, run the container with the appropriate ports exposed. This will allow external access to Janus and WebRTC interfaces.
   ```bash
   docker run -d --name mxrtc-server -p 8088:8088 -p 8089:8089 -p 8188:8188 -p 8989:8989 -p 8189:8189 -p 10000-10200:10000-10200/udp mxrtc-server
   ```

   This will run the container in the background, and you should now have access to Janus WebRTC and other services.

#### 3. **Access the Container to Make Customizations:**

   To customize the container, you need to access the container's file system. Use the following command to open a terminal session inside the running container:
   ```bash
   docker exec -it mxrtc-server bash
   ```

   This will take you inside the container where you can make changes to the Janus configuration files.

#### 4. **Navigate to the Janus Streaming Plugin Configuration:**

   The Janus Streaming plugin configuration file is located in `/opt/janus/etc/janus/`. Use `nano` to edit the configuration file:
   ```bash
   cd /opt/janus/etc/janus
   nano janus.plugin.streaming.jcfg
   ```

   This will open the configuration file in the `nano` text editor. You need to modify the `url` in the configuration file to match the IP address of the IP camera.

   For example, update the `url` section to point to your camera's IP address:
   ```plaintext
   ip-camera: {
       type = "rtsp"
       id = 99
       description = "Ip camera Room"
       audio = false
       video = true
       url = "rtsp://<camera_ip>:554/Streaming/Channels/101"
       secret = "adminpwd"
       rtsp_user = "admin"
       rtsp_pwd = "webrtc24"
   }
   ```

   **Note:** Replace `<camera_ip>` with the actual IP address of your IP camera.

#### 5. **Save the Configuration File:**

   After making the necessary changes to the `janus.plugin.streaming.jcfg` file, save and exit `nano`:
   - Press `CTRL + O` to write the changes.
   - Press `ENTER` to confirm the filename.
   - Press `CTRL + X` to exit `nano`.

#### 6. **Restart the Docker Container:**

   To apply the changes, you will need to restart the container. Use the following command to restart the `mxrtc-server` container:
   ```bash
   docker restart mxrtc-server
   ```

   This will restart the container and apply the updated configuration.

#### 7. **Check the IP Address of the Janus Server:**

   You need to confirm the IP address of the Janus server inside the container. Run the following command to check the container's IP address:
   ```bash
   docker inspect mxrtc-server | grep "IPAddress"
   ```

   This will show you the IP address assigned to the Janus server inside the container.

#### 8. **Verify the Streaming Service:**

   After restarting the container, the Janus WebRTC server should be configured to use the IP camera's stream. You can verify that the video stream is working by checking the Janus interface on port 8088, or by connecting to the room via the WebRTC interface.

---

### Summary of Commands:

1. **Load the image:**
   ```bash
   docker load -i mxrtc-server.tar
   ```

2. **Run the container:**
   ```bash
   docker run -d --name mxrtc-server -p 8088:8088 -p 8089:8089 -p 8188:8188 -p 8989:8989 -p 8189:8189 -p 10000-10200:10000-10200/udp mxrtc-server
   ```

3. **Access the container:**
   ```bash
   docker exec -it mxrtc-server bash
   ```

4. **Edit the configuration file:**
   ```bash
   cd /opt/janus/etc/janus
   nano janus.plugin.streaming.jcfg
   ```

5. **Save and exit `nano`** (press `CTRL + O`, `ENTER`, then `CTRL + X`).

6. **Restart the container:**
   ```bash
   docker restart mxrtc-server
   ```

7. **Check Janus container's IP:**
   ```bash
   docker inspect mxrtc-server | grep "IPAddress"
   ```

---

By following these steps, you'll have successfully customized the `mxrtc-server` container to connect to your IP camera's stream. The changes will be applied and the container will be ready for use.