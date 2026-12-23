# Set up Muse

**[Download the setup page](https://github.com/AGS-cyber/Set-up-Muse/releases/latest/download/Set-up-Muse.html)** · [Download the ZIP](https://github.com/AGS-cyber/Set-up-Muse/releases/latest/download/Set-up-Muse.zip)

Connect your **Waveshare ESP32-S3-Touch-LCD-3.49 V2** to your personal Muse account, then teach it a wake phrase in your own voice. After setup, the board needs power and Wi-Fi. You can turn off the computer.

> This setup page requires **Personal Wake 1.2** firmware on the board. It does not install firmware. If the screen already says **Set up Muse**, start below.

## 1. Open the file on your computer

1. Download the HTML file above. If you chose the ZIP, extract it first. On Windows, right-click the ZIP and select **Extract All**.
2. Plug in the board with a **USB data cable**. Right-click the downloaded HTML file and choose **Open with → Microsoft Edge** or **Google Chrome** on your computer.
3. Click **Connect board**, select the ESP32 or **USB JTAG/serial** device, then click **Connect**. The port number varies by computer.
4. Get your own [Gadget SDK token](https://gadgets.muse.ai/settings/sdk-tokens) and review the [SDK terms](https://gadgets.muse.ai/sdk-terms). Paste the token into the masked field and click **Send to board**. Wait for the board to restart.

## 2. Pair your phone

Turn on Bluetooth. In the Muse app, open **Settings → Devices → Developer mode** and enable **Allow community devices**. Return to **Devices**, tap **+**, select **MuseGadget-…** and follow the prompts on your phone and board. Choose a **2.4 GHz Wi-Fi** network.

## 3. Make your first hands-free call

1. On the board, open **Settings → Sound → Teach phrase**. Scroll down if needed. Say a short phrase such as **Hey Muse, wake up** once at each of the four prompts.
2. Tap **Test only** and say the phrase again. After **Matched!**, turn on **Wake word** and go back to the home screen. Test mode leaves live wake off.
3. When you see **Ready to listen**, say just the phrase. Pause until the greeting ends, then ask a question. Wait for each reply to finish before speaking again. Tap **End call** to hang up.

| If you see this | What to do |
| --- | --- |
| No USB device | Try another data cable. Close other setup tabs and serial tools, then reconnect. |
| A token is already saved | If it is yours, continue on your phone. If it belongs to someone else, ask the previous owner to clear the board first. |
| The setup page lost the connection | Wait for the restart. Click **Check setup** or connect again to see what was saved. |
| The screen is upside down | Tap **Flip 180°** on the board. The touch controls rotate too. |

## Privacy

Use a trusted computer and board. The setup page sends your token over USB and clears the field. The board stores credentials unencrypted. Wake matching runs locally. A match can start a live call that sends microphone audio to Muse over Wi-Fi. Similar voices may trigger it. Turn off **Settings → Sound → Wake word** to stop wake detection.

[Release notes](https://github.com/AGS-cyber/Set-up-Muse/releases/latest) · [Muse Gadget SDK](https://github.com/meta/muse-gadget-sdk)
