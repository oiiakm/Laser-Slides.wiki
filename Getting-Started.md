

### Forking the Repository

1. **Fork the Laser Slides repository:**
   - Click on the "Fork" button at the top-right corner of the Laser Slides repository page on GitHub.
   - This will create a copy of the repository under your GitHub account.

### Cloning and Setup

2. **Clone the forked repository from your GitHub account:**
    ```bash
    git clone https://github.com/your-username/Laser-Slides.git
    ```

3. **Navigate to the project's root directory:**
    ```bash
    cd Laser-Slides
    ```

4. **Install dependencies:**
    ```bash
    flutter pub get
    ```

5. **Check for Flutter setup and connected devices:**
    ```bash
    flutter doctor
    ```

    Ensure that Flutter is set up correctly and that your devices/emulators are connected and recognized.

6. **Run the app:**
    ```bash
    flutter run
    ```

    This command will build and run the Laser Slides app on your connected device or emulator.

### Installation

To install Laser Slides on your Android device:

1. Download the Laser Slides app from the [here](https://drive.google.com/file/d/1JER1ZfTCpOIdG-kcpCkhzgSKXNhKHMfv/view?usp=sharing).
2. Install the app on your device.

### Configuration

#### Setting up BEYOND

1. **Install BEYOND Software:**
   - Download the BEYOND demo software from [here](https://download.pangolin.com/_Files/Setup_BEYOND_Ev.exe).
   - Install the software on your computer.

2. **Launch BEYOND:**
   - Open the BEYOND software on your computer.

3. **Connect Laser Projector:**
   - Ensure your laser projector is connected to your computer as per the manufacturer's instructions.

4. **Configure Laser Projector Settings:**
   - Within BEYOND, navigate to the settings related to laser projector control.
   - Adjust the settings according to your laser projector's specifications.

5. **Network Configuration:**
   - Find the IP address shown in BEYOND's OSC settings.
   - Open Laser Slides and go to the Network screen.
   - Enter the IP address from BEYOND into the Laser Slides app.
   - Save the configuration settings.

6. **Enable OSC in BEYOND:**
   - Locate the OSC settings within BEYOND.
   - Enable OSC communication and set the OSC port to match Laser Slides' configuration.

7. **Save and Apply Changes:**
   - Save your configurations in BEYOND and apply any changes made.

8. **Test the Connection:**
   - Ensure successful communication between Laser Slides and BEYOND.

Refer to the official Pangolin documentation for more specific details regarding BEYOND configuration.

---
