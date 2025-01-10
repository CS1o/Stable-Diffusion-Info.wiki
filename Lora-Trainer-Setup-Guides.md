# Lora Trainer Sezup Guides for Nvidia and AMD:


## Nvidia Install Guides:
- Kohya_ss
- OneTrainer

## AMD Install Guides:
- [OneTrainer with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-onetrainer-with-zluda)



## [AMD] OneTrainer with ZLUDA<br>
**Install OneTrainer on AMD Windows with Zluda:**<br>
GPUs Supported: AMD VEGA, Vii, APUs, RX5500XT, RX5600XT, 5700XT, RX 6600, 7700S and all above.<br>
Requires AMD Adrenalin 24.1.1 Driver or newer.<br>

**Preparation:
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.10.11 64bit setup.exe from here: https://www.python.org/downloads/release/python-31011/ <br>
In the first screen check "Add Python to Path"

**Getting the OneTrainer AMD Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/LeagueRaINi/OneTrainer.git && cd OneTrainer && git checkout patch-1 && py scripts/install_zluda.py`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.bat**, and wait until its done. Then close the cmd.<br>
6. Launch the **update.bat**, and wait until its done. Then close the cmd.<br>

**Getting Zluda to run:**<br>
**IMPORTANT:** If your GPU is **higher/newer than a RX6800**, then **skip Step 3**<br>
IF your GPU is **below a RX 6800**, you need to **skip to Step 3**.<br>
1. Install AMD HIP SDK 6.1.2 from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Dont check the Pro Driver.<br>
2. Download the latest ZLUDA build as zip file from [here](https://github.com/lshqqytiger/ZLUDA/releases/tag/rel.c0804ca624963aab420cb418412b1c7fbae3454b)<br>
Unzip as Folder and move it onto the C: Drive and rename the Folder to ZLUDA.<br>

3. If your GPU is below a RX 6800, you need to do the following steps:<br>
3.1 Install **AMD HIP SDK 5.7.1** from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Leave every setting as it is when installing.<br>
3.2 Download the compatible ZLUDA build as zip file from here: https://github.com/lshqqytiger/ZLUDA/releases/download/rel.11cc5844514f93161e0e74387f04e2c537705a82/ZLUDA-windows-amd64.zip<br>
Unzip as Folder and move it onto the C: Drive and rename the Folder to ZLUDA<br>
For RX 6700 or 6700XT download [Optimised_ROCmLibs_gfx1031.7z](https://github.com/brknsoul/ROCmLibs/blob/main/Optimised_ROCmLibs_gfx1031.7z?download=)<br>
For RX 6600 or 6600XT download [Optimised_ROCmLibs_gfx1032.7z](https://github.com/brknsoul/ROCmLibs/raw/main/Optimised_ROCmLibs_gfx1032.7z?download=)<br>
For RX 580, 5600/XT, 5700/XT, VEGA 56, VEGA 64 and Radeon VII or RX7700S you need to download the [ROCmLibs.7z](https://github.com/brknsoul/ROCmLibs/raw/main/ROCmLibs.7z)<br>
For AMD 780M-APU you need to follow the steps here: https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU- <br>
3.3 Go into `C:\Program Files\AMD\ROCm\5.7\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
Open the .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
**Important** Restart your PC after this Step before proceeding.<br>

4. Go into the `C:\ZLUDA\` Folder.<br>
There copy the cublas.dll and the cusparse.dll and repaste them inside the folder again.<br>
Rename the copys to cublas64_11.dll and cusparse64_11.dll<br>
Copy these two files to *OneTrainer\venv\Lib\site-packages\torch\lib* and overwrite if asked.<br>

5. Launch the **start-ui.bat**. It will open up in your default Browser.<br>
**Noteworthy: The first Training can take longer as it will first initialize ZLUDA in the background. This can take up from 15 to 40 minutes. First time only.<br>**

6. To get Auto Image Captioning working, do the following:<br>
You go into the OneTrainer Folder, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
Then you copy and paste these three commands one by one:<br>
`venv\Scripts\activate.bat`<br>
`pip uninstall onnxruntime-gpu`<br>
`pip install onnxruntime`<br>
Then relaunch the **start-ui.bat**.<br>

Additional Step ONLY for RX580 Users:<br>
Go into the stable-diffusion-webui-amdgpu folder and click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these three commands on by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision torchaudio -y`<br>
`pip install torch==2.2.1 torchvision==0.17.1 torchaudio==2.2.1 --index-url https://download.pytorch.org/whl/cu118`<br>

For training Loras with OneTrainer checkout this Guide on Civitai.com:<br>
https://civitai.com/articles/4789/lazy-lora-making-with-onetrainer-and-ai-generation