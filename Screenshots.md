# 🖼️ Installer Walkthrough

This page walks you through the **entire Jellyfin 2 Samsung installation process**, from launching the installer to configuring advanced settings.

If you prefer a visual guide, you’re in the right place.

---

## 🚀 Installation Flow

### 1️⃣ Launch the Tool

When you start the installer, it automatically scans your local network for compatible Samsung TVs.

<img width="582" alt="Launch Tool" src="https://github.com/user-attachments/assets/b54807ca-1bd2-4d0e-8510-fc7f3a0115de" />

---

### 2️⃣ Select Release

Choose the **release** you want to install.

<img width="582" alt="Select Release" src="https://github.com/user-attachments/assets/fe37812d-b44f-4fc6-883d-e7f1cfb47111" />

---

### 3️⃣ Pick a Version

Select the specific Jellyfin version you want to install on your TV.

<img width="582" alt="Pick Version" src="https://github.com/user-attachments/assets/e24a094d-9580-4bda-86ea-963064f84045" />

---

### 4️⃣ Select Your TV

Detected Samsung TVs will appear automatically.  
If your TV is not found, you can manually enter its IP address.

<img width="582" alt="Select TV" src="https://github.com/user-attachments/assets/ead8ca47-2f24-433d-bf81-5cd6780deca5" />

<img width="420" alt="Manual IP Entry" src="https://github.com/user-attachments/assets/88a975b9-e590-4c46-93ac-838f728bdb72" />

---

### 5️⃣ Installation in Progress

Once started, the installer takes care of everything:

- Certificate handling
- App signing
- Deployment to your TV

<img width="582" alt="Installation Progress" src="https://github.com/user-attachments/assets/750e4e31-af57-4149-8465-b9d847229d3d" />

---

## 🔐 Certificate Login (Only When Required)

A Samsung account is **only required** when a new certificate must be generated  
(for example, when installing modified packages or enabling plugins).

<img width="400" alt="Samsung Login Email" src="https://github.com/user-attachments/assets/b32a5873-a9d5-4f1e-9266-69f33961917f" />
<img width="400" alt="Samsung Login Password" src="https://github.com/user-attachments/assets/9ad45a0a-f091-4eb6-94e8-eb0f381816d2" />

---

## ⚙️ Application Settings

<img
  src="https://github.com/user-attachments/assets/e54819c7-be80-4733-99f9-d59fc04fd708"
  alt="Application Settings"
  width="520"
/>

These settings control how the installer behaves and how Jellyfin is installed on your TV.  
Most users can safely leave the defaults unchanged.

---

### 🌐 Interface

- **Language**  
  Select the installer interface language.

---

### 🔐 Certificates & Security

- **Certificate**  
  Choose the certificate used to sign and install packages.
- **Force new certificate**  
  Generates a new Samsung certificate if required.

---

### 📡 Network & TV Connection

- **Local IP**  
  Used when enabling Developer Mode on the TV.
- **Right-to-left reading**  
  Reverses the IP address for Arabic / Hebrew locales.

---

### 📦 Installation Behavior

- **Overwrite existing version**  
  Attempts to overwrite an already installed app.
- **Open after installation**  
  Automatically launches Jellyfin on the TV once installation finishes.
- **Preserve WGT file**  
  Keeps the downloaded or modified `.wgt` file (useful for debugging).

---

## 🖥️ Jellyfin Configuration Screens

These settings allow you to **preconfigure Jellyfin** before it is installed on the TV, so no setup is required afterward.

---

### 🗄️ Server Settings

Configure the Jellyfin server connection, users, and plugin handling.

<img width="702" alt="Server Settings" src="https://github.com/user-attachments/assets/a594d72e-e242-43dd-9ec1-e2f3dfb1fd8d" />

---

### ▶️ Playback Settings

Control playback behavior, subtitles, audio preferences, and user experience.

<img width="702" alt="Playback Settings" src="https://github.com/user-attachments/assets/ffde697b-8ee4-444b-9a8f-e4c030c5e8ec" />

---

### 🎨 CSS Style

Apply custom CSS styling to the Jellyfin interface on your TV.

<img width="702" alt="CSS Style" src="https://github.com/user-attachments/assets/7bda6621-5647-49fe-8ab6-59a5b2048461" />

---

## ✅ What Happens Next?

Once installation finishes:

- Jellyfin appears on your Samsung TV
- The app can launch automatically
- Configuration is already applied (if enabled)

You’re ready to start streaming 🎬
