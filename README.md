### Documentation for Creating a Docker Image for Janus WebRTC Gateway

This documentation provides detailed instructions for building, running, and configuring Janus WebRTC Gateway in a Docker container, including how to make changes to the streaming plugin, restart the container, and export it as a tarball for sharing with others.

---

## 1. **Build the Docker Image**

### 1.1 **Prerequisites**

Make sure you have Docker installed on your machine. You also need a `Dockerfile` for Janus WebRTC Gateway, which you already have.

### 1.2 **Build the Image**

To build the Docker image, run the following command from the directory containing the `Dockerfile`:

```bash
docker build -t janus-gateway .
```

- This command will build the image and tag it as `janus-gateway`.
- It will automatically install all the necessary dependencies (libnice, libsrtp, WebSockets, etc.) and configure Janus for WebRTC communication.

---

## 2. **Run the Docker Container**

### 2.1 **Running the Container**

After building the Docker image, run the Janus WebRTC Gateway in a detached mode with the necessary port mappings:

```bash
docker run -d --name janus-container -p 8088:8088 -p 8089:8089 -p 8188:8188 -p 8989:8989 -p 8189:8189 -p 10000-10200:10000-10200/udp janus-gateway
```

- `-d` runs the container in detached mode.
- Ports `8088`, `8089`, `8188`, and others are exposed for WebSockets, HTTP interfaces, and RTP media.

### 2.2 **Check if the Container is Running**

To ensure the container is running, use:

```bash
docker ps
```

You should see the container with the name `janus-container`.

---

## 3. **Access the Running Container**

### 3.1 **Entering the Container**

To make changes inside the container, you need to access it. Use the following command to get an interactive shell inside the container:

```bash
docker exec -it janus-container /bin/bash
```

This will allow you to work inside the container. Now, you can make changes to the configuration files or update the plugins.

---

## 4. **Make Changes to the Streaming Plugin**

### 4.1 **Modify the `janus.plugin.streaming.jcfg` file**

To configure streaming for an IP camera (or other streams), edit the Janus streaming configuration file:

1. **Navigate to the configuration directory:**

   ```bash
   cd /opt/janus/etc/janus
   ```

2. **Edit the `janus.plugin.streaming.jcfg` file:**

   ```bash
   nano janus.plugin.streaming.jcfg
   ```

3. **Add or modify the RTSP stream configuration** by adding an entry like this:

   ```plaintext
   ip-camera: {
       type = "rtsp"
       id = 4
       description = "Ip camera Room"
       metadata = "Robot video camera"
       audio = false
       video = true
       #url = "rtsp://192.168.7.230:554/Streaming/Channels/101"
       #url= "rtsp://admin:webrtc24@192.168.7.230:554/Streaming/Channels/101"
       secret = "adminpwd"
       rtsp_user = "admin"
       rtsp_pwd = "webrtc24"
   }
   ```

   Ensure the `url`, `rtsp_user`, and `rtsp_pwd` are correct for your IP camera.

4. **Save the file** by pressing `CTRL + X`, then `Y`, and `Enter`.

---

## 5. **Restart the Docker Container**

Once the configuration file is updated, restart the Docker container to apply the changes:

```bash
docker restart janus-container
```

---

## 6. **Save the Container as a Tarball**

### 6.1 **Commit the Changes**

After making the necessary changes, commit the container to save its state. This step will allow you to create an image with the latest modifications:

```bash
docker commit janus-container janus-gateway-modified
```

This will create a new Docker image with the tag `janus-gateway-modified`.

### 6.2 **Export the Docker Image as a Tarball**

Next, export the committed Docker image as a tarball file:

```bash
docker save -o janus-gateway-modified.tar janus-gateway-modified
```

This will create a tarball named `janus-gateway-modified.tar` in your current directory.

---

## 7. **Sending the Tarball to Someone**

You can now send the `janus-gateway-modified.tar` file to someone via any method you prefer (e.g., cloud storage, USB drive, or email).

---

## 8. **Importing the Docker Image on the Other Machine**

The person receiving the tarball file can import it into their Docker environment using the following command:

```bash
docker load -i janus-gateway-modified.tar
```

This will load the Docker image into their system.

---

## 9. **Running the Docker Container on the Other Machine**

Once the image is loaded, they can run the Janus container on their machine with the following command:

```bash
docker run -d --name janus-container -p 8088:8088 -p 8089:8089 -p 8188:8188 -p 8989:8989 -p 8189:8189 -p 10000-10200:10000-10200/udp janus-gateway-modified
```

---

## 10. **Conclusion**

You have successfully built a Docker image for Janus WebRTC Gateway, made changes to the configuration, saved it as a tarball, and shared it with another user. They can now import the tarball, run the container, and access Janus WebRTC Gateway with the configured RTSP stream.