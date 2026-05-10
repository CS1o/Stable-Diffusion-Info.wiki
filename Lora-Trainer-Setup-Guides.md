# Lora Trainer Setup Guides for Nvidia and AMD on Windows:


## Nvidia Install Guides:
- [OneTrainer](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-onetrainer)
- [AI-Toolkit](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-ai-toolkit)
- [SD-Scripts](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-sd-scripts)
- [Kohya_ss](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-kohya_ss)
- [FluxGym](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-fluxgym)
- [LoRA_Easy_Training_Scripts](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-lora_easy_training_scripts)
- [SD-Trainer](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-sd-trainer)

## AMD Install Guides:
**Using ZLUDA:**
- [OneTrainer with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-onetrainer-with-zluda)
- [FluxGym with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-fluxgym-with-zluda)
- [Khoya_ss with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-kohya_ss-with-zluda)
- [LoRA_Easy_Training_Scripts with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-lora_easy_training_scripts-with-zluda)

**Using ROCm/TheRock:**
- [OneTrainer with ROCm/TheRock](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-onetrainer-with-rocmtherock)
- [Khoya_ss with ROCm/TheRock](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-khoya_ss-with-rocmtherock)
- [LoRA_Easy_Training_Scripts with ROCm/TheRock](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-lora_easy_training_scripts-with-rocmtherock)
- [SD-Scripts with ROCm/TheRock](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-sd-scripts-with-rocmtherock)

***

## [NVIDIA] OneTrainer<br>
**Install OneTrainer on Windows for NVIDIA GPUs:**<br>
**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.11.9 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing OneTrainer:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it AI. <br>
2. You go into the folder you created in this case C:\AI\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/Nerogar/OneTrainer.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.bat**, and wait until its done. Then close the cmd.<br>
6. Launch the **update.bat**, and wait until its done. Then close the cmd.<br>
7. Launch the **start-ui.bat** and its ready to use.<br>

(Source: https://github.com/Nerogar/OneTrainer)

***

## [NVIDIA] AI-Toolkit<br>
**Install AI-Toolkit on Windows for NVIDIA GPUs:**<br>
**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it AI.<br>
2. In that AI folder create a new folder and name it AI-Toolkit.<br>
3. Download the Latest Release of the [All-In-One Installscript
](https://github.com/Tavris1/AI-Toolkit-Easy-Install)<br>
4. Unzip the folder and put the AI-Toolkit-Easy-Install.bat into the AI-Toolkit folder and run it. (Don't run as Administrator!)<br>
5. Wait a bit until its done and After that the Ai-Toolkit is ready to use.<br>

(Source: https://github.com/ostris/ai-toolkit
https://github.com/Tavris1/AI-Toolkit-Easy-Install)

***

## [NVIDIA] SD-Scripts<br>
**Install SD-Scripts on Windows for NVIDIA GPUs:**<br>
**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.11.9 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing SD-Scripts:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it AI.<br>
2. You go into the folder you created in this case C:\AI\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste and run these commands one by one:<br>
`git clone https://github.com/kohya-ss/sd-scripts.git`<br>
`cd sd-scripts`<br>
`python -m venv venv`<br>
`.\venv\Scripts\activate`<br>
`pip install torch torchvision--index-url https://download.pytorch.org/whl/cu128`<br>
`pip install xformers --index-url https://download.pytorch.org/whl/cu128`<br>
`pip install --upgrade -r requirements.txt`<br>
`accelerate config`<br>
Then in the cmd select:<br>
_This machine_<br>
_No distributed training_<br>
_NO_<br>
_NO_<br>
_NO_<br>
_0_<br>
_fp16_<br>

4. Now your done. Read the Docs on how to use this cli-only tool:<br>
Source: https://github.com/kohya-ss/sd-scripts?tab=readme-ov-file#documentation<br>

(Source: https://github.com/kohya-ss/sd-scripts)

***

## [NVIDIA] Kohya_ss<br>
**Install Kohya_ss on Windows for NVIDIA GPUs:**<br>
**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.10.11 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-31011/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing Koya_ss:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai. <br>
2. You go into the folder you created in this case C:\AI\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone --recursive https://github.com/bmaltais/kohya_ss.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. If only Python 3.10.11 64bit is installed, launch the **setup.bat**, and wait until its done. Then close the cmd.<br>
6. If multiple Python Versions are installed, launch the **setup-3.10.bat**, and wait until its done. Then close the cmd.<br>
7. Launch the **gui.bat** and its ready to use.<br>

**Optional: CUDNN 8.9.6.50**<br>
The following steps are optional but will improve the learning speed for owners of **NVIDIA 30X0/40X0** GPUs. These steps enable larger training batch sizes and faster training speeds.<br>
Run the **setup.bat** and select _2. (Optional) Install cudnn files_ (if you want to use the latest supported cudnn version).<br>

(Source: https://github.com/bmaltais/kohya_ss)

***

## [NVIDIA] FluxGym<br>
**Getting FluxGym:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it AI.<br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case C:\AI\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/cocktailpeanut/fluxgym && cd fluxgym && git clone -b sd3 https://github.com/kohya-ss/sd-scripts`<br>
4. Press enter and after its done you can close the cmd.<br>

**Installing/Launching FluxGym:**<br>
Now we need to create a Launch File to easily install and start FluxGym:<br>
1. To create the File first open the link below in a new tab:<br>
https://raw.githubusercontent.com/CS1o/Stable-Diffusion-Info/main/Resources/Start-FluxGym-Nvidia.bat<br>
2. Then on the Site make a right click and select "Save Site as/under"<br>
3. Before Saving make sure to set the Filetype to All Files (.) then press Save.<br>
4. If it's still a .txt file, then you need to Enable the File Extensions in the File Explorer by clicking:<br>
in Win10 View > File Name Extensions<br>
in Win11 View > Show > File Name Extensions<br>
Then rename the File and change the .txt to .bat<br>
5. Move the Start-FluxGym-Nvidia.bat into the fluxgym Folder.<br>
6. Launch the Start-FluxGym-Nvidia.bat. It will now install everything needed and when it's done the Webui opens in your default Browser.<br>

7. RTX 50XX series GPUs have to do some additional steps to make it work:<br>
Right click and edit the Start-FluyGym-Nvidia.bat<br>
Change this line:<br>
`pip install torch==2.3.1 torchvision==0.14.1 torchaudio==2.3.1 --index-url https://download.pytorch.org/whl/cu121`<br>
to this:<br>
`pip install torch==2.7.0 torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu128 && pip install -U bitsandbytes`<br>
Then save and close. Delete the venv folder before relaunching the Start-FluyGym-Nvidia.bat<br>

(Source: https://github.com/cocktailpeanut/fluxgym)

***

## [NVIDIA] LoRA_Easy_Training_Scripts<br>
**Install LoRA_Easy_Training_Scripts on Windows for NVIDIA GPUs:**<br>
**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.11.9 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing LoRA_Easy_Training_Scripts:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it AI. <br>
2. You go into the folder you created in this case C:\AI\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/derrian-distro/LoRA_Easy_Training_Scripts`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.bat**, it will start installing and asks a few questions along the way.<br>
6. You need to answer them like this:<br>
In the cmd select:<br>
_This machine_<br>
_No distributed training_<br>
_NO_<br>
_NO_<br>
_NO_<br>
_0_<br>
_fp16_<br>

(Source: https://github.com/derrian-distro/LoRA_Easy_Training_Scripts)

***

## [NVIDIA] SD-Trainer<br>
**Install SD-Trainer (lora-scripts) on Windows for NVIDIA GPUs:**<br>
**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.10.11 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-31011/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing SD-Trainer:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it AI. <br>
2. You go into the folder you created in this case C:\AI\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone --recurse-submodules https://github.com/Akegarasu/lora-scripts`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.ps1**, and wait until its done and close.<br>
6. To train, launch the run **run_gui.ps1**, the program will open http://127.0.0.1:28000/ automantically.

(Source: https://github.com/Akegarasu/lora-scripts)

***
***

## [AMD] OneTrainer with ZLUDA<br>
**Install OneTrainer on AMD Windows with Zluda:**<br>
[Supported GPUs](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated. Requires AMD Adrenalin 24.1.1 Driver or **newer**.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.11.9 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Getting the OneTrainer AMD Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda.<br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/lshqqytiger/OneTrainer.git && cd OneTrainer && py scripts/install_zluda.py`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.bat**, and wait until its done. Then close the cmd.<br>
6. Launch the **update.bat**, and wait until its done. Then close the cmd.<br>

**Setting up Zluda**<br>
**Important: If you already had setup Zluda before from my other Guides, you can skip the Zluda setup.**<br>
If you have an an RX 580 move here: [Guide for ROCm 5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup)<br>

**Important:** To use ROCm HIP SDK 6.4.2 and your GPU is **higher/newer than a RX6800 or is a 9070/60**, do:<br>
1. Download and install AMD HIP SDK 6.4.2 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
2. Download the latest Zluda files (ZLUDA-windows-rocm6-amd64.zip) for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
3. Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
4. Then restart your PC and skip to Step 6. below and proceed there with the Guide.<br>

5. For GPUs that are **below/older than a RX 6800**, you need to do the following steps:<br>
> - Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
> - If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
> - If they are not available then you need to use an older HIP SDK Version ([5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup) or [6.1](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-61-with-zluda-setup))<br>
> - Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
> - Download the latest Zluda files (ZLUDA-windows-rocm6-amd64.zip) for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
> - Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
> - Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
> There copy and rename the `library` folder to `old_library`<br>
> - Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
> - If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding with the steps below.<br>

6. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

7. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the **cublas.dll** and the **cusparse.dll** and **nvrtc.dll** inside the folder.
Rename the copies to **cublas64_11.dll** and **cusparse64_11.dll** and **nvrtc64_112_0.dll**<br>
Copy **all** files to *OneTrainer/.zluda* and overwrite if asked.<br>

8. Launch the **start-ui.bat**. It will open up in your default Browser.<br>
**Noteworthy: The first Training can take longer as it will first initialize ZLUDA in the background. This can take up from 15 to 40 minutes. First time only. "It will show Compilation is in progress. Please Wait..." a lot.<br>**

**Attention:** In the Training tab set the Attention to Default or SDP instead of xformers as xformers won't work on AMD and you'll get an Error.

For training Loras with OneTrainer checkout this Guide on Civitai.com:<br>
https://civitai.com/articles/4789/lazy-lora-making-with-onetrainer-and-ai-generation

(Source: https://github.com/lshqqytiger/OneTrainer)

***

## [AMD] FluxGym with ZLUDA<br>
**Currently broken with HIP SDK 6.4**<br>
**Install FluxGym on AMD Windows with Zluda:**<br>
[Supported GPUs](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated. Requires AMD Adrenalin 24.1.1 Driver or **newer**<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.10.11 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-31011/<br>
In the first Python install screen check "Add Python to Path"<br>

**Getting FluxGym:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda.<br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/cocktailpeanut/fluxgym && cd fluxgym && git clone -b sd3 https://github.com/kohya-ss/sd-scripts`<br>
4. Press enter and after its done you can close the cmd.<br>

**Installing/Launching FluxGym:**<br>
Now we need to create a Launch File to easily install and start FluxGym:<br>
1. To create the File first open the link below in a new tab:<br>
https://raw.githubusercontent.com/CS1o/Stable-Diffusion-Info/main/Resources/Start-FluxGym-Zluda.bat<br>
2. Then on the Site make a right click and select "Save Site as/under"<br>
3. Before Saving make sure to set the Filetype to All Files (.) then press Save.<br>
4. If it's still a .txt file, then you need to Enable the File Extensions in the File Explorer by clicking:<br>
in Win10 View > File Name Extensions<br>
in Win11 View > Show > File Name Extensions<br>
Then rename the File and change the .txt to .bat<br>
5. Move the Start-FluxGym-Zluda.bat into the fluxgym Folder.<br>
6. Launch the Start-FluxGym-Zluda.bat. It will now install everything needed and when it's done the Webui opens in your default Browser.<br>
7. Using FluxGym wont work as Zluda is needed, so close everything and proceed with the next steps.<br>

**Setting up Zluda**<br>
**Important: If you already had setup Zluda before from my other Guides, you can skip the Zluda setup.**<br>
If you have an an RX 580 move here: [Guide for ROCm 5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup)<br>

**Important:** To use ROCm HIP SDK 6.4.2 and your GPU is **higher/newer than a RX6800 or is a 9070/60**, do:<br>
1. Download and install AMD HIP SDK 6.4.2 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
2. Download the latest Zluda files (ZLUDA-windows-rocm6-amd64.zip) for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
3. Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
4. Then restart your PC and skip to Step 6. below and proceed there with the Guide.<br>

5. For GPUs that are **below/older than a RX 6800**, you need to do the following steps:<br>
> - Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
> - If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
> - If they are not available then you need to use an older HIP SDK Version ([5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup) or [6.1](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-61-with-zluda-setup))<br>
> - Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
> - Download the latest Zluda files (ZLUDA-windows-rocm6-amd64.zip) for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
> - Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
> - Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
> There copy and rename the `library` folder to `old_library`<br>
> - Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
> - If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding with the steps below.<br>

6. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

7. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the **cublas.dll** and the **cusparse.dll** and **nvrtc.dll** inside the folder.
Rename the copies to **cublas64_11.dll** and **cusparse64_11.dll** and **nvrtc64_112_0.dll**<br>
Copy **the three renamed** files to *fluxgym\venv\Lib\site-packages\torch\lib* and overwrite if asked.<br>

8. Now go into the fluxgym\sd-scripts Folder.<br>
There right click the flux_train_network.py and edit it with Notepad or Notepad++.<br>

9. In the Script at line 7 it looks like this:
```
import torch
from accelerate import Accelerator
```
change it to:
```
import torch
from accelerate import Accelerator
import torch
torch.backends.cudnn.enabled = False
torch.backends.cuda.enable_flash_sdp(False)
torch.backends.cuda.enable_math_sdp(True)
torch.backends.cuda.enable_mem_efficient_sdp(False)
if hasattr(torch.backends.cuda, "enable_cudnn_sdp"):
    torch.backends.cuda.enable_cudnn_sdp(False)
```
Save and close the File.

10. Launch the **Start-FluxGym.bat**. It will open up in your default Browser.<br>
**Noteworthy: The first Training can take longer as it will first initialize ZLUDA in the background. This can take up from 15 to 40 minutes. First time only.<br>**

(Source: https://github.com/cocktailpeanut/fluxgym)

***

## [AMD] Kohya_ss with Zluda<br>
**Install Kohya_ss on AMD Windows with Zluda**<br>
[Supported GPUs](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
_**WIP: Kohya_ss is very complex and has many settings. I dont have the time to test as it always complains about my test Folder structures. So if you know how to use Kohya_ss and want to test it with Zluda feel free to try and please let me know if it works or not.**_<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.10.11 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-31011/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing Kohya_ss:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai. <br>
2. You go into the folder you created in this case C:\Ai\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone --recursive https://github.com/bmaltais/kohya_ss.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. If only Python 3.10.11 64bit is installed, launch the **setup.bat**, and wait until its done. Then close the cmd.<br>
6. If multiple Python Versions are installed, launch the **setup-3.10.bat**, and wait until its done. Then close the cmd.<br>
7. Launch the **gui.bat** and select 1 for installing kohya_ss. After its done close everything.<br>
8. In the Kohya_ss folder, click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these three commands on by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision -y`<br>
`pip install torch==2.3.1 torchvision --extra-index-url https://download.pytorch.org/whl/cu118`<br>
9. Now right click and edit the **gui.bat** file.<br>
At the last line where it shows: `python.exe kohya_gui.py %*`<br>
change it to: `python.exe kohya_gui.py --noverify --inbrowser %*`<br>
Save and close the File.
10. Launch the **gui.bat** again. Let it install and close when its done. Proceed with the Zluda setup.<br>
 
**Setting up Zluda**<br>
**Important: If you already had setup Zluda before from my other Guides, you can skip the Zluda setup.**<br>
If you have an an RX 580 move here: [Guide for ROCm 5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup)<br>

**Important:** To use ROCm HIP SDK 6.4.2 and your GPU is **higher/newer than a RX6800 or is a 9070/60**, do:<br>
1. Download and install AMD HIP SDK 6.4.2 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
2. Download the latest Zluda files (ZLUDA-windows-rocm6-amd64.zip) for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
3. Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
4. Then restart your PC and skip to Step 6. below and proceed there with the Guide.<br>

5. For GPUs that are **below/older than a RX 6800**, you need to do the following steps:<br>
> - Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
> - If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
> - If they are not available then you need to use an older HIP SDK Version ([5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup) or [6.1](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-61-with-zluda-setup))<br>
> - Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
> - Download the latest Zluda files (ZLUDA-windows-rocm6-amd64.zip) for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
> - Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
> - Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
> There copy and rename the `library` folder to `old_library`<br>
> - Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
> - If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding with the steps below.<br>

6. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

7. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the **cublas.dll** and the **cusparse.dll** and **nvrtc.dll** inside the folder.
Rename the copies to **cublas64_11.dll** and **cusparse64_11.dll** and **nvrtc64_112_0.dll**<br>
Copy **the three renamed** files to *kohya_ss\venv\Lib\site-packages\torch\lib* and overwrite if asked.<br>

8. Launch the **gui.bat**, wait a bit and then open the local Kohya webui: http://127.0.0.1:7860<br>
**Important:** Make sure under **Parameters > Advanced > CrossAttention** to **disable xFormers**, set it to **None**.

**Maybe additional needed steps: (let me know)**<br>

9. Go into the _kohya_ss\sd-scripts_ Folder.<br>
There right click the **sdxl_train_network.py** and edit it with Notepad or Notepad++.<br>

10. In the Script at line 5 it looks like this:<br>
```
import torch
from accelerate import Accelerator
```
overwrite it to:
```
import torch
from accelerate import Accelerator
import torch
torch.backends.cudnn.enabled = False
torch.backends.cuda.enable_flash_sdp(False)
torch.backends.cuda.enable_math_sdp(True)
torch.backends.cuda.enable_mem_efficient_sdp(False)
if hasattr(torch.backends.cuda, "enable_cudnn_sdp"):
    torch.backends.cuda.enable_cudnn_sdp(False)
```
Save and close the File.<br>
Relaunch the **gui.bat**, wait a bit and then open the local Kohya webui: http://127.0.0.1:7860<br>

***

## [AMD] LoRA_Easy_Training_Scripts with Zluda<br>
**Install LoRA_Easy_Training_Scripts on AMD Windows with Zluda**<br>
[Supported GPUs](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
_**Untested: I dont train loras myself as I dont have the time to. So if you want to test it with Zluda feel free to try and please let me know if it works or not.**_<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.11.9 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing LoRA_Easy_Training_Scripts:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai. <br>
2. You go into the folder you created in this case C:\Ai\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/derrian-distro/LoRA_Easy_Training_Scripts`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.bat** and let it install everything. After its done close the cmd.<br>
6. Now go into the **LoRA_Easy_Training_Scripts\backend** folder.
8. In the _backend_ folder, click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these three commands on by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision xformers -y`<br>
`pip install torch==2.3.1 torchvision --extra-index-url https://download.pytorch.org/whl/cu118`<br>
9. After thats done close the cmd and proceed with the next steps.
 
**Setting up Zluda**<br>
**Important: If you already had setup Zluda before from my other Guides, you can skip the Zluda setup.**<br>
If you have an an RX 580 move here: [Guide for ROCm 5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup)<br>

**Important:** To use ROCm HIP SDK 6.4.2 and your GPU is **higher/newer than a RX6800 or is a 9070/60**, do:<br>
1. Download and install AMD HIP SDK 6.4.2 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
2. Download the latest Zluda files (ZLUDA-windows-rocm6-amd64.zip) for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
3. Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
4. Then restart your PC and skip to Step 6. below and proceed there with the Guide.<br>

5. For GPUs that are **below/older than a RX 6800**, you need to do the following steps:<br>
> - Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
> - If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
> - If they are not available then you need to use an older HIP SDK Version ([5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup) or [6.1](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-61-with-zluda-setup))<br>
> - Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
> - Download the latest Zluda files (ZLUDA-windows-rocm6-amd64.zip) for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
> - Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
> - Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
> There copy and rename the `library` folder to `old_library`<br>
> - Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
> - If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding with the steps below.<br>

6. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

7. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the **cublas.dll** and the **cusparse.dll** and **nvrtc.dll** inside the folder.
Rename the copies to **cublas64_11.dll** and **cusparse64_11.dll** and **nvrtc64_112_0.dll**<br>
Copy **the three renamed** files to *LoRA_Easy_Training_Scripts\backend\venv\Lib\site-packages\torch\lib* and overwrite if asked.<br>

8. Go into the _kohya_ss\sd-scripts_ Folder.<br>
There right click the **sdxl_train_network.py** and edit it with Notepad or Notepad++.<br>

9. In the Script at line 5 it looks like this:<br>
```
import torch
from accelerate import Accelerator
```
overwrite it to:
```
import torch
from accelerate import Accelerator
import torch
torch.backends.cudnn.enabled = False
torch.backends.cuda.enable_flash_sdp(False)
torch.backends.cuda.enable_math_sdp(True)
torch.backends.cuda.enable_mem_efficient_sdp(False)
if hasattr(torch.backends.cuda, "enable_cudnn_sdp"):
    torch.backends.cuda.enable_cudnn_sdp(False)
```
Save and close the File.<br>

10. Launch the **run.bat**, wait a bit until it opens.<br>
**Important:** Dont enable xformers as it's not compatible with AMD at the moment.

***

## [AMD] OneTrainer with ROCm/TheRock<br>
**Install OneTrainer on AMD Windows with TheRock:**<br>
[Supported GPUs] GFX11xx and GFX12xx <br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python [3.12.10](https://www.python.org/downloads/release/python-31210/) 64bit Windows installer .exe<br>
In the first Python install screen check "Add Python to Path"<br>

Setup OneTrainer:<br>
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai.<br>
2. You go into the folder you created in this case C:\Ai, then click in the File Explorer bar (not searchbar) and type cmd then press enter.<br>
3. Then you copy and paste und run these commands one by one:<br>
`git clone https://github.com/Nerogar/OneTrainer.git`<br>
`cd OneTrainer`<br>
`py -3.12 -m venv venv`<br>
4. After its done you can close the cmd.<br>
6. Launch the **install.bat**. It can take very long. After its done close the cmd.<br>

**Setup TheRock:**<br>
While inside the OneTrainer folder click in the File Explorer bar (not searchbar) and type cmd then press enter.<br>
7. Now run these commands one by one:<br>
`venv\Scripts\activate.bat`<br>
`pip uninstall torch torchvision torchaudio rocm rocm-sdk-core rocm-sdk-devel rocm-sdk-libraries-custom -y`<br>
Now copy and paste only the one command that is for your GPU type:<br>

RX 9070/9060, XT, (GFX120x):<br>
`pip install torch torchvision torchaudio --index-url https://rocm.nightlies.amd.com/v2/gfx120X-all/`<br>
RX 7XXX XT (GFX110x):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx110X-all/ torch torchaudio torchvision`<br>
RX 7900 XT/X (GFX1100 only) (more speed but older torch, better use the above one):<br>
`pip install torch torchvision torchaudio --index-url https://rocm.nightlies.amd.com/v2/gfx110X-dgpu/`<br>
Strix Halo iGPU (GFX1151):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx1151/ torch torchaudio torchvision`<br>
RX 6800/6900 XT (GFX1030) needs boath rocm+torch:<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ "rocm[libraries,devel]"`<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ torch torchaudio torchvision`<br>

8. Then close the cmd.<br>

9. Now right click and edit the start-ui.bat file.<br>
In the second line **add** these:<br>
`set TORCH_ROCM_AOTRITON_ENABLE_EXPERIMENTAL=1`<br>
`set FLASH_ATTENTION_TRITON_AMD_ENABLE=TRUE`<br>
Save and close the File.<br>
10. Launch the start-ui.bat to launch OneTrainer.<br>
11. To update OneTrainer launch the update.bat sometimes.<br>

(Optional) Installing BitsandBytes:<br>
Download the .whl file from here:<br>
https://github.com/0xDELUXA/bitsandbytes_win_rocm/releases/tag/v0.49.2.dev0-py312-rocm7.12-all<br>
Move the File into the OneTrainer folder.<br>
Go into the OneTrainer folder and there open a cmd like you did with the initial install.<br>
Then run these 4 commands one by one:<br>
`venv\scripts\activate`<br>
`pip uninstall triton-windows -y`<br>
`pip install triton-windows`<br>
`pip install bitsandbytes-0.49.2.dev0-cp312-cp312-win_amd64.whl`<br>
Now you can use AdamW8bit in OneTrainer.<br>

***

## [AMD] Khoya_ss with ROCm/TheRock<br>
**Install Khoya_ss on AMD Windows with TheRock:**<br>
[Supported GPUs] GFX11xx and GFX12xx <br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python [3.11.9](https://www.python.org/downloads/release/python-31011/) or [3.12.10](https://www.python.org/downloads/release/python-31210/) 64bit Windows installer .exe<br>
In the first Python install screen check "Add Python to Path"<br>

Setup Kohya_ss:<br>
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai.<br>
2. You go into the folder you created in this case C:\Ai, then click in the File Explorer bar (not searchbar) and type cmd then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone --recursive https://github.com/bmaltais/kohya_ss.git`
4. Press enter and after its done you can close the cmd.<br>
6. Launch the **setup.bat** and select 1 for installing kohya_ss. It can take very long. After its done the Menu reappears, then close the cmd.<br>

**Setup TheRock:**<br>
7. Download the three .whl files which include cp311 (or cp312 if your on python 3.12.10) in their name from here: https://github.com/scottt/rocm-TheRock/releases/tag/v6.5.0rc-pytorch-gfx110x<br>
8. Copy these three files (torch, torchaudio, torchvision) to the root folder of Kohya_ss where the setup.bat or the venv is located.<br>
9. While inside the Kohya_ss folder, click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
10. Now run these commands one by one:<br>
`venv\Scripts\activate.bat`<br>
`pip uninstall torch torchvision torchaudio numpy xformers -y`<br>
`pip install numpy==1.26.4`<br>
Attention these commands below are for Python 3.11.9. For 3.12.10 just type torch... and press Tab to get the whole file name.<br>
`pip install torchaudio-2.7.0a0+52638ef-cp311-cp311-win_amd64.whl`<br>
`pip install torchvision-0.22.0+9eb57cd-cp311-cp311-win_amd64.whl`<br>
`pip install torch-2.7.0a0+rocm_git3f903c3-cp311-cp311-win_amd64.whl`<br>
Close the cmd after that.<br>
11. Now right click and edit the **gui.bat** file.<br>
**Change** the Python Version in second line at `set PYTHON_VER=` to either 3.11.9 or 3.12.10<br>
Below **add** this line: `set TORCH_ROCM_AOTRITON_ENABLE_EXPERIMENTAL=1`<br>
At the bottom part there are **two** lines where it shows: `python.exe kohya_gui.py %*`<br>
change boath to: `python.exe kohya_gui.py --noverify --inbrowser %*`<br>
Save and close the File.<br>
12. Launch the **gui.bat** and Khoya_ss should open in the Browser.<br>
Important: Make sure under Parameters > Advanced > CrossAttention to disable xFormers, set it to None.<br>

***

## [AMD] LoRA_Easy_Training_Scripts with ROCm/TheRock<br>
**Install LoRA_Easy_Training_Scripts on AMD Windows with TheRock:**<br>
[Supported GPUs] GFX11xx and GFX12xx <br>
_**Untested: I dont train loras myself as I dont have the time to. So if you want to test it with Zluda feel free to try and please let me know if it works or not.**_<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.11.9 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing LoRA_Easy_Training_Scripts:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai. <br>
2. You go into the folder you created in this case C:\Ai\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/derrian-distro/LoRA_Easy_Training_Scripts`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.bat** and let it install everything. After its done close the cmd and proceed with the next steps.<br>

**Setup TheRock:**<br>
7. Download the three .whl files which include cp311 (or cp312 if your on python 3.12.10) in their name from here: https://github.com/scottt/rocm-TheRock/releases/tag/v6.5.0rc-pytorch-gfx110x<br>
8. Copy these three files (torch, torchaudio, torchvision) into the **LoRA_Easy_Training_Scripts\backend\sd_scripts** folder..<br>
9. While Inside the **sd_scripts** folder, click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
10. Now run these commands one by one:<br>
`venv\Scripts\activate.bat`<br>
`pip uninstall torch torchvision torchaudio numpy xformers -y`<br>
`pip install numpy==1.26.4`<br>
Attention these commands below are for Python 3.11.9. For 3.12.10 just type torch... and press Tab to get the whole file name.<br>
`pip install torchaudio-2.7.0a0+52638ef-cp311-cp311-win_amd64.whl`<br>
`pip install torchvision-0.22.0+9eb57cd-cp311-cp311-win_amd64.whl`<br>
`pip install torch-2.7.0a0+rocm_git3f903c3-cp311-cp311-win_amd64.whl`<br>
Close the cmd after that.<br>
11. Now go back in the **LoRA_Easy_Training_Scripts** folder and launch the **run.bat**, your done.
**Important:** Dont enable xformers as it's not compatible with AMD at the moment and we uninstalled it.

***

## [AMD] LoRA_Easy_Training_Scripts (67372a Fork) with ROCm/TheRock<br> (WIP)
**Install LoRA_Easy_Training_Scripts (67372a Fork) on AMD Windows with TheRock:**<br>
[Supported GPUs] GFX11xx and GFX12xx <br>
_**Untested: I dont train loras myself as I dont have the time to. So if you want to test it with Zluda feel free to try and please let me know if it works or not.**_<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.11.9 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing LoRA_Easy_Training_Scripts:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai. <br>
2. You go into the folder you created in this case C:\Ai\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste these commands one by one:<br>
`git clone --recurse-submodules https://github.com/67372a/LoRA_Easy_Training_Scripts -b refresh`<br>
`cd LoRA_Easy_Training_Scripts`<br>
`git submodule update --init --recursive`<br>
`py -3.11 -m venv venv`<br>
`venv\scripts\activate`<br>
`pip install -r requirements.txt`<br>
`pip uninstall torch torchvision torchaudio xformers`<br>
Now copy and paste only the one command that is for your GPU type:<br>
RX 9070/9060, XT, (GFX120x):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx120X-all/ torch torchaudio torchvision`<br>
RX 7XXX (GFX110x):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx110X-all/ torch torchaudio torchvision`<br>
AMD Strix Halo iGPU (GFX1151):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx1151/ torch torchaudio torchvision`<br>
RX 6800/6900 XT (GFX1030) needs boath rocm+torch:<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ "rocm[libraries,devel]"`<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ torch torchaudio torchvision`<br>
Then proceed with these commands:<br>
`cd backend/sd_scripts`<br>
`py -3.11 -m venv venv`<br>
`venv\scripts\activate`<br>
Now copy and paste only the one command that is for your GPU type:<br>
RX 9070/9060, XT, (GFX120x):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx120X-all/ torch torchaudio torchvision`<br>
RX 7XXX (GFX110x):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx110X-all/ torch torchaudio torchvision`<br>
AMD Strix Halo iGPU (GFX1151):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx1151/ torch torchaudio torchvision`<br>
RX 6800/6900 XT (GFX1030) needs boath rocm+torch:<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ "rocm[libraries,devel]"`<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ torch torchaudio torchvision`<br>
Then proceed with these commands:<br>
`pip install -U typing-extensions~=4.15.0`<br>
`pip install -U --no-deps --force-reinstall git+https://github.com/67372a/RamTorch`<br>
`pip install -U -r requirements.txt`<br>
`pip install -U ../custom_scheduler/.`<br>
`pip install -U -r ../requirements.txt`<br>
`pip install -U --force-reinstall --no-deps git+https://github.com/67372a/LyCORIS@dev`<br>
`accelerate config`<br>

Then in the cmd select:<br>
_This machine_<br>
_No distributed training_<br>
_NO_<br>
_NO_<br>
_NO_<br>
_0_<br>
_fp16_<br>

4. After its done you can close the cmd.<br>
5. Launch the **run.bat** and let it install everything. Press **y** if asked. After its done close the cmd and proceed with the next steps.<br>

**Setup TheRock:**<br>
6. Go inside the **LoRA_Easy_Training_Scripts\backend\sd_scripts** folder, click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
7. Now run these commands one by one:<br>
`venv\Scripts\activate.bat`<br>
`pip uninstall torch torchvision torchaudio numpy xformers -y`<br>
`pip install numpy==1.26.4`<br>
8. Now copy and paste only the one command that is for your GPU type:
RX 9070/9060, XT, (GFX120x):
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx120X-all/ torch torchaudio torchvision`
RX 7XXX (GFX110x):
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx110X-all/ torch torchaudio torchvision`
AMD Strix Halo iGPU (GFX1151):
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx1151/ torch torchaudio torchvision`
RX 6800/6900 XT (GFX1030) needs boath rocm+torch:
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ "rocm[libraries,devel]"`
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ torch torchaudio torchvision`
11. Now go back in the **LoRA_Easy_Training_Scripts** folder and launch the **run.bat**, your done.
**Important:** Dont enable xformers as it's not compatible with AMD at the moment and we uninstalled it.

***

## [AMD] SD-Scripts with ROCm/TheRock<br>
**Install SD-Scripts on AMD Windows with ROCm/TheRock:**<br>
[Supported GPUs] GFX11xx, GFX12xx, GFX103x, <br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.12.10 "Windows installer (64-bit)" from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Installing SD-Scripts:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai. <br>
2. You go into the folder you created in this case C:\Ai\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/kohya-ss/sd-scripts.git`<br>
4. Press enter and keep the cmd open, now run these commands one by one:<br>
`cd sd-scripts`<br>
`py -3.12 -m venv venv`<br>
`.\venv\Scripts\activate`<br>
5. Then depending on your GPU:<br>
RX 9070/9060, XT, (GFX120x):<br>
`pip install torch torchvision torchaudio --index-url https://rocm.nightlies.amd.com/v2/gfx120X-all/`<br>
RX 7XXX (GFX110x):<br>
`pip install torch torchvision torchaudio --index-url https://rocm.nightlies.amd.com/v2/gfx110X-dgpu/`<br>
Strix Halo iGPU (GFX1151):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2/gfx1151/ torch torchaudio torchvision`<br>
RX 6800/6900 XT (GFX1030):<br>
`pip install --index-url https://rocm.nightlies.amd.com/v2-staging/gfx103X-dgpu/ torch torchaudio torchvision`<br>

last two commands:<br>
`pip install --upgrade -r requirements.txt`<br>

`accelerate config`<br>
Then in the cmd select:<br>
_This machine_<br>
_No distributed training_<br>
_NO_<br>
_NO_<br>
_NO_<br>
_0_<br>
_fp16_<br>

6. Installing Bitsandbytes:<br>
Download the .whl file from here:<br>
https://github.com/0xDELUXA/bitsandbytes_win_rocm/releases/tag/v0.49.2.dev0-py312-rocm7.12-all<br>
Go into the sd-scripts folder and there open a cmd like you did with the initial install.<br>
Then run these 2 commands one by one:<br>
`venv\scripts\activate`<br>
`pip install bitsandbytes-0.49.2.dev0-cp312-cp312-win_amd64.whl`<br>

7. Now your done. Read the Docs on how to use this cli-only tool:<br>
Source: https://github.com/kohya-ss/sd-scripts?tab=readme-ov-file#documentation<br>

***

