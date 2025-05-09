# Lora Trainer Sezup Guides for Nvidia and AMD:


## Nvidia Install Guides:
- [OneTrainer](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-onetrainer)
- [Kohya_ss](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#nvidia-kohya_ss)
- [FluxGym]

## AMD Install Guides:
## AMD Adrenalin Driver Version 25.5.1 is currently not compatible with ZLUDA! Driver 25.4.1 and 25.3.1 work.
- [OneTrainer with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-onetrainer-with-zluda)
- [FluxGym with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Lora-Trainer-Setup-Guides#amd-fluxgym-with-zluda)

***

## [NVIDIA] OneTrainer<br>
**Install OneTrainer on AMD Windows for NVIDIA GPUs:**<br>
**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.10.11 64bit setup.exe from here: https://www.python.org/downloads/release/python-31011/ <br>
In the first Python install screen check "Add Python to Path"<br>

**Installing OneTrainer:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai. <br>
2. You go into the folder you created in this case C:\Ai\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/Nerogar/OneTrainer.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.bat**, and wait until its done. Then close the cmd.<br>
6. Launch the **update.bat**, and wait until its done. Then close the cmd.<br>
7. Launch the **start-ui.bat** and its ready to use.<br>

(Source: https://github.com/Nerogar/OneTrainer)

***

## [NVIDIA] Kohya_ss<br>
**Install Kohya_ss on AMD Windows for NVIDIA GPUs:**<br>
**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.10.11 64bit setup.exe from here: https://www.python.org/downloads/release/python-31011/ <br>
In the first Python install screen check "Add Python to Path"<br>

**Installing OneTrainer:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it Ai. <br>
2. You go into the folder you created in this case C:\Ai\, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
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
***

## [AMD] OneTrainer with ZLUDA<br>
**Install OneTrainer on AMD Windows with Zluda:**<br>
[Supported GPUs](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
Requires AMD Adrenalin 24.1.1 Driver or **newer**.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.10.11 64bit setup.exe from here: https://www.python.org/downloads/release/python-31011/ <br>
In the first Python install screen check "Add Python to Path"<br>

**Getting the OneTrainer AMD Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/lshqqytiger/OneTrainer.git && cd OneTrainer && py scripts/install_zluda.py`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Launch the **install.bat**, and wait until its done. Then close the cmd.<br>
6. Launch the **update.bat**, and wait until its done. Then close the cmd.<br>

**Getting Zluda to run:**<br>
**Important:** If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **higher/newer than a RX6800**, then:<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip as Folder and move it onto the C: Drive and rename the Folder to ZLUDA<br>
- Then restart your PC and skip to Step 4 below and proceed there with the Guide.<br>

If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **below/older than a RX 6800**, you need to do the following steps:<br>
- Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.1](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
- If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
- Install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip as Folder and move it onto the C: Drive and rename the Folder to ZLUDA<br>
- Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
- Open the .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
- If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding at Step 4 (skip 1-3) of the Guide below.<br>

If your GPU is not supported by ROCm 6.2.4 then proceed with the Guide at Step 1 below:<br>
**IMPORTANT:** If your GPU is **higher/newer than a RX6800**, then **skip Step 3**<br>

1. Download and install AMD HIP SDK 6.1.2 from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Dont check the Pro Driver.<br>
2. Download the latest ZLUDA build for ROCm 6.1.2 as zip file from [here](https://github.com/lshqqytiger/ZLUDA/releases/tag/rel.c0804ca624963aab420cb418412b1c7fbae3454b)<br>
Unzip as Folder and move it onto the C: Drive and rename the Folder to ZLUDA<br>

3. If your GPU is below a RX 6800, you need to do the following steps:<br>
Check your GPUs GFX Version here: [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
3.1 Download the corresponding .zip File for your GPUs GFX Version from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.1.2)<br>
For gfx900/906 - VEGA 56, 64 and Vii its [this](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/download/v0.6.1.2/rocBLAS-HIP6.1.2.7z)<br>
3.2 Go into `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
3.3 Open the .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding.<br>

4. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

5. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the **cublas.dll** and the **cusparse.dll** and **nvrtc.dll** inside the folder.
Rename the copies to **cublas64_11.dll** and **cusparse64_11.dll** and **nvrtc64_112_0.dll**<br>
Copy **all** files to *OneTrainer/.zluda* and overwrite if asked.<br>

6. Launch the **start-ui.bat**. It will open up in your default Browser.<br>
**Noteworthy: The first Training can take longer as it will first initialize ZLUDA in the background. This can take up from 15 to 40 minutes. First time only.<br>**

**Attention:** In the Training tab set the Attention to Default or SDP instead of xformers as xformers won't work on AMD and you'll get an Error.

For training Loras with OneTrainer checkout this Guide on Civitai.com:<br>
https://civitai.com/articles/4789/lazy-lora-making-with-onetrainer-and-ai-generation

(Source: https://github.com/lshqqytiger/OneTrainer)

***

## [AMD] FluxGym with ZLUDA<br>
**Install FluxGym on AMD Windows with Zluda:**<br>
[Supported GPUs](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
Requires AMD Adrenalin 24.1.1 Driver or **newer**.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.10.11 64bit setup.exe from here: https://www.python.org/downloads/release/python-31011/ <br>
In the first Python install screen check "Add Python to Path"<br>

**Getting FluxGym:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/cocktailpeanut/fluxgym && cd fluxgym && git clone -b sd3 https://github.com/kohya-ss/sd-scripts`<br>
4. Press enter and after its done you can close the cmd.<br>

**Installing/Launching FluxGym:**<br>
Now we need to create a Launch File to easily install and start FluxGym:<br>
1. To create the File first open the link below in a new tab:<br>
https://raw.githubusercontent.com/CS1o/Stable-Diffusion-Info/main/Resources/Start-FluxGym.bat<br>
2. Then on the Site make a right click and select "Save Site as/under"<br>
3. Before Saving make sure to set the Filetype to All Files (.) then press Save.<br>
4. If it's still a .txt file, then you need to Enable the File Extensions in the File Explorer by clicking:<br>
in Win10 View > File Name Extensions<br>
in Win11 View > Show > File Name Extensions<br>
Then rename the File and change the .txt to .bat<br>
5. Move the Start-FluxGym.bat into the fluxgym Folder.<br>
6. Launch the Start-FluxGym.bat. It will now install everything needed and when it's done the Webui opens in your default Browser.<br>
7. Using FluxGym wont work as Zluda is needed, so close everything and proceed with the next steps.<br>

**Getting Zluda to run:**<br>
**Important:** If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **higher/newer than a RX6800**, then:<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip as Folder and move it onto the C: Drive and rename the Folder to ZLUDA<br>
- Then restart your PC and skip to Step 4 below and proceed there with the Guide.<br>

If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **below/older than a RX 6800**, you need to do the following steps:<br>
- Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.1](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
- If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
- Install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip as Folder and move it onto the C: Drive and rename the Folder to ZLUDA<br>
- Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
- Open the .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
- If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding at Step 4 (skip 1-3) of the Guide below.<br>

If your GPU is not supported by ROCm 6.2.4 then proceed with the Guide at Step 1 below:<br>
**IMPORTANT:** If your GPU is **higher/newer than a RX6800**, then **skip Step 3**<br>

1. Download and install AMD HIP SDK 6.1.2 from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Dont check the Pro Driver.<br>
2. Download the latest ZLUDA build for ROCm 6.1.2 as zip file from [here](https://github.com/lshqqytiger/ZLUDA/releases/tag/rel.c0804ca624963aab420cb418412b1c7fbae3454b)<br>
Unzip as Folder and move it onto the C: Drive and rename the Folder to ZLUDA<br>

3. If your GPU is below a RX 6800, you need to do the following steps:<br>
Check your GPUs GFX Version here: [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
3.1 Download the corresponding .zip File for your GPUs GFX Version from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.1.2)<br>
For gfx900/906 - VEGA 56, 64 and Vii its [this](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/download/v0.6.1.2/rocBLAS-HIP6.1.2.7z)<br>
3.2 Go into `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
3.3 Open the .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding.<br>

4. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

5. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the **cublas.dll** and the **cusparse.dll** and **nvrtc.dll** inside the folder.
Rename the copies to **cublas64_11.dll** and **cusparse64_11.dll** and **nvrtc64_112_0.dll**<br>
Copy **the three renamed** files to *fluxgym\venv\Lib\site-packages\torch\lib* and overwrite if asked.<br>

6. Now go into the fluxgym\sd-scripts Folder.<br>
There right click the flux_train_network.py and edit it with Notepad or Notepad++.<br>

7. In the Script at line 7 it looks like this:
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

6. Launch the **Start-FluxGym.bat**. It will open up in your default Browser.<br>
**Noteworthy: The first Training can take longer as it will first initialize ZLUDA in the background. This can take up from 15 to 40 minutes. First time only.<br>**

(Source: https://github.com/cocktailpeanut/fluxgym)