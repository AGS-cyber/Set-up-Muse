# Set up Muse

**[Download the setup page](https://github.com/AGS-cyber/Set-up-Muse/releases/latest/download/Set-up-Muse.html)** · [Download the ZIP](https://github.com/AGS-cyber/Set-up-Muse/releases/latest/download/Set-up-Muse.zip) · [廣東話教學](#廣東話教學)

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

1. On the board, open **Settings → Sound → Teach phrase**. Scroll down if needed. Say a short phrase such as **喂 Muse，醒啦** once at each of the four prompts.
2. Tap **Test only** and say the phrase again. After **Matched!**, turn on **Wake word** and go back to the home screen. Test mode leaves live wake off.
3. When you see **Ready to listen**, say just the phrase. Pause until the greeting ends, then ask a question. Wait for each reply to finish before speaking again. Tap **End call** to hang up.

| If you see this | What to do |
| --- | --- |
| No USB device | Try another data cable. Close other setup tabs and serial tools, then reconnect. |
| A token is already saved | If it is yours, continue on your phone. If it belongs to someone else, ask the previous owner to clear the board first. |
| The setup page lost the connection | Wait for the restart. Click **Check setup** or connect again to see what was saved. |
| The screen is upside down | Tap **Flip 180°** on the board. The touch controls rotate too. |

## 廣東話教學

呢個設定檔適用於已裝好 **Personal Wake 1.2** 韌體嘅 Waveshare 3.49 V2。設定好之後，裝置有電同 Wi-Fi 就用得，電腦可以關機。

1. 用電腦[下載設定檔](https://github.com/AGS-cyber/Set-up-Muse/releases/latest/download/Set-up-Muse.html)。如果下載咗 ZIP，先解壓縮。用 USB 數據線接駁裝置，再用電腦版 Chrome 或 Edge 開啟 HTML 檔，撳 **廣東話**。
2. 撳 **連接裝置**，揀 **USB JTAG/serial**。登入自己嘅 Muse 帳戶，取得 [Gadget SDK 權杖](https://gadgets.muse.ai/settings/sdk-tokens)，貼去設定頁，再撳 **傳送到裝置**。等裝置重新啟動。
3. 開啟手機藍牙。喺 Muse 入面去 **Settings → Devices → Developer mode**，開啟 **Allow community devices**。返去 **Devices** 撳 **+**，揀 **MuseGadget-…**，跟指示配對同連接 2.4 GHz Wi-Fi。
4. 喺裝置揀 **Settings → Sound → Teach phrase**，跟提示講四次「**喂 Muse，醒啦**」。撳 **Test only** 再講一次。見到 **Matched!** 之後，記得開啟 **Wake word**。
5. 返到主畫面，見到 **Ready to listen** 就講喚醒詞。等 Muse 打完招呼，先問「**請用廣東話答我，而家幾點呀？**」傾完撳 **End call** 收線。

## Privacy · 私隱

Use a trusted computer and board. The setup page sends your token over USB and clears the field. The board stores credentials unencrypted. Wake matching runs locally. A match can start a live call that sends microphone audio to Muse over Wi-Fi. Similar voices may trigger it. Turn off **Settings → Sound → Wake word** to stop wake detection.

請用可信嘅電腦同裝置。權杖會經 USB 傳送，並以未加密方式儲存喺裝置。請勿公開權杖、配對碼或 Wi-Fi 密碼。裝置會喺本機辨認喚醒詞，開始通話後就會經 Wi-Fi 將咪高峰收錄嘅聲音傳送畀 Muse。

[Release notes](https://github.com/AGS-cyber/Set-up-Muse/releases/latest) · [Muse Gadget SDK](https://github.com/meta/muse-gadget-sdk)
