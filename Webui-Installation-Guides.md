# Stable Diffusion Installation Guides for NVIDIA and AMD GPUs:



## Nvidia Install Guides:

- [Automatic1111 (Stable-diffusion-webui)](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#nvidia-automatic1111-webui-stable-diffusion-webui)
- [ComfyUI](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#nvidia-comfyui)
- [SwarmUI](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#nvidia-swarmui-comfyui-with-better-ui)
- [Forge](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#nvidia-forge-webui)
- [Fooocus](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#nvidia-fooocus)

## AMD Install Guides:

- [Automatic1111 with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-automatic1111-with-zluda)
- [Automatic1111 with DirectML](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-automatic1111-with-directml)
- [ComfyUI with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-comfyui-with-zluda)
- [ComfyUI with DirectML](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-comfyui-with-directml)
- [SwarmUI with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-swarmui-with-zluda)
- [SwarmUI with DirectML](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-swarmui-with-directml)
- [Forge with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-forge-webui-with-zluda)
- [Forge with DirectML](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-forge-webui-with-directml)
- [ReForge with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-reforge-with-zluda)
- [Fooocus with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-fooocus-with-zluda)
- [Fooocus with DirectML](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-fooocus-with-directml)
- [SDnext with Zluda](https://github.com/vladmandic/sdnext/wiki/ZLUDA)

Experimental AMD Webuis:
- [Any Webui with TheRock by AMD](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#any-webui-with-therock-by-amd) (new!)
- [Amuse](https://www.amuse-ai.com/) (uses ONNX)
- [Shark-Studio](https://github.com/nod-ai/SHARK-Studio) (currently broken)

***
[Troubleshooting Tips](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#troubleshooting-tips) before opening an Issue.
***

## [AMD] Difference of DirectML vs ZLUDA:
**DirectML:** Its Microsofts backend for Machine Learning (ML) on Windows. DirectML provides GPU acceleration for common machine learning tasks across a broad range of supported hardware and drivers, including all DirectX 12-capable GPUs.<br>
Its slow and uses a lot of VRAM Resources but it works on any AMD GPU and even IGPUs.<br>
It can be tuned in performance by using Tools such as **MS Olive** and **ONNX**. But this requires Model conversion and a limited feature set.<br>
**GPUs Supported by DirectML: Nearly every AMD GPU and IGPU.**<br>

**ZLUDA:** ZLUDA lets you run unmodified CUDA applications with near-native performance on AMD GPUs.<br>
Its like an emulation layer to get Cuda tasks working on AMD GPUs on Windows or Linux.<br>
Its faster and uses alot less VRAM compared to DirectML.<br>

**ZLUDA is the recommended Version for anyone with a supported card.**

**GPUs Supported by ZLUDA in this Guide:**<br>
(gfx1035)  - AMD 680M-APU<br>
(gfx1103)  - AMD 780M-APU<br>
(gfx1150)  - AMD 880M-APU<br>
(gfx1151)  - AMD Ryzen AI Max(+) Pro<br>
([gfx803](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup))   - RX 570, 580, 590 8GB,<br>
([gfx900](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup))   - RX VEGA 56, Vega 64, (gfx906) Radeon Vii,<br>
(gfx1012)  - RX 5500, XT,<br>
(gfx1010)  - RX 5600, XT,<br>
(gfx1010)  - RX 5700, XT,<br>
(gfx1032)  - RX 6600, 6650, XT, S, M, 6800S, 6700S,<br>
(gfx1031)  - RX 6700, 6750, XT, S, M, 6800M,<br>
(gfx1030)  - RX 6800, XT,<br>
(gfx1030)  - RX 6900, 6950, XT, S, M,<br>
(gfx1102)  - RX 7600, XT, S, M, 7650 GRE,<br>
(gfx1101)  - RX 7700, XT, S, M,<br>
(gfx1101)  - RX 7800, XT, M,<br>
(gfx1100)  - RX 7900, XTX, XT, GRE, M,<br>
(gfx1201)  - RX 9070, XT,<br>
(gfx1200)  - RX 9060, XT,<br>

***
***

## [NVIDIA] Automatic1111 Webui (Stable-Diffusion-Webui)
**Install Automatic1111 Webui for Nvidia GPUs on Windows**

**Preparation:**
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win<br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

1. Make a new Folder on an internal Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it AI for example:
C:\AI\
2. You go into the folder you created in this case AI, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click, edit), At the line COMMANDLINE_ARGS= You add: `--xformers --no-half-vae`<br>
Add the following command there too depending on your **GPU Vram**. (*Check Task Manager ->Performance ->GPU ->Dedicated GPU-Memory*)
- **+11GB**: Nothing to add besides the already added.
- **8-11GB**: `--medvram-sdxl`<br>
- **3-6GB**: `--medvram`<br>
- **2GB**: `--lowvram`<br>
- **GTX 16XX** cards additional need: `--no-half` instead of `--no-half-vae `<br>

6. After editing, save and launch the webui-user.bat inside the stable-diffusion-webui folder.<br>
After the Installation which can take a while, is done, the Webui will autolaunch in your Default Browser.<br>

7. RTX 50XX series GPUs have to do some additional steps to make it work:<br>
- Go into the stable-diffusion-webui folder, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
- Copy and paste these four commands one by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision torchaudio -y`<br>
`pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu128`<br>
`pip install xformers==0.0.30`<br>
Then relaunch the webui-user.bat<br>

***

## [NVIDIA] ComfyUI
Download the latest ComfyUI build from here:<br>
https://github.com/comfyanonymous/ComfyUI/releases/latest/download/ComfyUI_windows_portable_nvidia.7z<br>

Unzip the File into a Folder and launch the **run_nvidia_gpu.bat** to start the installation and to start ComfyUI in general.<br>

**Getting ComfyUI-Manager:**<br>
1. After the installation is done go into **ComfyUI/custom_nodes folder**<br>
2. Click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/ltdrdata/ComfyUI-Manager.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Relaunch the **run_nvidia_gpu.bat**

**Linking Models, Loras, etc. from other Webui's or Folders to ComfyUI:**<br>
If you want to link all models from an other Webui you can do that by renaming the `extra_model_paths.example.yaml` to `extra_model_paths.yaml`<br>
Then right click the file and edit it with Notepad or Notepad++.<br>
If you have Automatic1111 installed you only need to change the `base_path` line like in my Example that links to the Auto1111 Webui:<br>
`base_path: C:\AI\stable-diffusion-webui`<br>
Then relaunch the run_nvidia_gpu.bat<br>

***

## [NVIDIA] SwarmUI (ComfyUI with better UI)
**Install SwarmUI for Nvidia GPUs on Windows**

Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>
Note: if you're on Windows 10, you may need to manually install [DotNET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) first. (on Windows 11 this is automated).<br>

1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it AI for example:
C:\AI\
2. You go into the folder you created in this case AI, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/mcmonkeyprojects/SwarmUI.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Go into the StableSwarmUI folder and run the **launch-windows.bat**<br>
6. It can take a while for the installation. The Ui should open in your Browser when its ready.<br>

**Linking Models, Loras, etc. from other Webui's or Folders to SwarmUI:**<br>
If you want to link all models from an other Webui you can do that by:<br>
going into the _SwarmUI\dlbackend\comfy\ComfyUI_ folder.<br>
there rename the `extra_model_paths.example.yaml` to `extra_model_paths.yaml`<br>
Then right click the file and edit it with Notepad or Notepad++.<br>
If you have Automatic1111 installed you only need to change the base_path line <br>
like in my Example that links to my Auto1111 Webui:`base_path: C:\AI\stable-diffusion-webui`<br>
Then relaunch the launch-windows.bat<br>

***

## [NVIDIA] Forge-Webui
Download the latest Forge-Webui build from here:<br>
https://github.com/lllyasviel/stable-diffusion-webui-forge/releases/download/latest/webui_forge_cu121_torch231.7z<br>
Unzip the File into a Folder and first launch the **update.bat**<br>
Then right click and edit the environment.bat, set SKIP_VENV to 0 and save.<br>
Then run the **run.bat** to start the installation and to start Forge-Webui.<br>
To update, launch the **update.bat**.<br>

For a better Performance edit the webui-user.bat (right click), in the webui folder. At the line **COMMANDLINE_ARGS=** You add: `--xformers --cuda-malloc --cuda-stream`<br>

RTX 50XX series GPUs have to do some additional steps to make it work:<br>
- Go into the _webui_forge_cu121_torch231/webui_ folder, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
- Copy and paste these four commands one by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision torchaudio -y`<br>
`pip install --pre torch torchvision torchaudio --index-url https://download.pytorch.org/whl/nightly/cu128`<br>
`pip install xformers==0.0.30`<br>
Then relaunch the webui-user.bat<br>

**Alternative:** ReForge (Forge Webui Fork):
Its a Combination of Automatic1111 and Forge.<br>
https://github.com/Panchovix/stable-diffusion-webui-reForge<br>

**Old Forge Version:**<br>
For people who want the old Forge but with less features and no updates. Better switch to ReForge.<br>
https://github.com/lllyasviel/stable-diffusion-webui-forge/releases/download/previous/webui_forge_cu121_torch21_f0017.7z<br>

**Linking Models, Loras, etc. from other Webui's or Folders to Forge:**<br>
If you want to link all models from an other Webui you can do that by editing the webui-user.bat like this where you set the A1111_HOME to the Path where your Automatic1111 is installed or where you store your models. Here is an example:
```
@echo off

set PYTHON=
set GIT=
set VENV_DIR=
set COMMANDLINE_ARGS=

@REM Uncomment following code to reference an existing A1111 checkout.
set A1111_HOME=C:/AI/stable-diffusion-webui
@REM
@REM set VENV_DIR=%A1111_HOME%/venv
set COMMANDLINE_ARGS=%COMMANDLINE_ARGS% ^
--ckpt-dir %A1111_HOME%/models/Stable-diffusion ^
--hypernetwork-dir %A1111_HOME%/models/hypernetworks ^
--embeddings-dir %A1111_HOME%/embeddings ^
--vae-dir %A1111_HOME%/models/vae ^
--controlnet-dir %A1111_HOME%/models/controlnet ^
--lora-dir %A1111_HOME%/models/Lora

call webui.bat
```

***

## [NVIDIA] Fooocus
Download the latest Fooocus build from here:<br>
https://github.com/lllyasviel/Fooocus/releases/download/v2.5.0/Fooocus_win64_2-5-0.7z<br>

Unzip the File into a Folder and launch the **run.bat** to start the installation and to start Fooocus in general.<br>
There are also two Presets which can be launched by running **run_anime.bat** and **run_realistic.bat**

***
***

## [AMD] Automatic1111 with ZLUDA<br>
**Install Automatic1111 on AMD Windows with Zluda:**<br>
[Supported GPUs](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
Requires AMD Adrenalin 24.1.1 Driver or newer.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first Python install screen check "Add Python to Path"<br>

**Getting the Automatic1111 AMD Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu && cd stable-diffusion-webui-amdgpu && git submodule init && git submodule update`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click), At the line **COMMANDLINE_ARGS=** You add: `--use-zluda --update-check --skip-ort`<br>
6. Optional: Move one 1.5 based model from your other existing webui into the models/stable-diffusion folder. Or skip this if you dont have one.<br>
7. Launch the webui-user.bat, you'll get an error. Just close and go with the next steps.<br>

**Setting up Zluda**<br>
If you have an an RX 580 move here: [Guide for ROCm 5.7](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#rocm-hip-sdk-57-with-zluda-setup)<br>

**Important:** If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **higher/newer than a RX6800**, then:<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Then restart your PC and skip to Step 4 below and proceed there with the Guide.<br>

If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **below/older than a RX 6800**, you need to do the following steps:<br>
- Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
- If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
- Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
- If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding at Step 4 (skip 1-3) of the Guide below.<br>


If your GPU is not supported by ROCm 6.2.4 then proceed with the Guide at Step 1 below:<br>
**IMPORTANT:** If your GPU is **higher/newer than a RX6800**, then **skip Step 3**<br>

1. Install AMD HIP SDK 6.1.2 from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Dont check the Pro Driver.<br>
2. Download the latest ZLUDA build for ROCm 6.1.2 as zip file from [here](https://github.com/lshqqytiger/ZLUDA/releases/tag/rel.c0804ca624963aab420cb418412b1c7fbae3454b)<br>
Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>

3. If your GPU is below a RX 6800, you need to do the following steps:<br>
Check your GPUs GFX Version here: [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
3.1 Download the corresponding .zip File for your GPUs GFX Version from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.1.2)<br>
For gfx900/906 - VEGA 56, 64 and Vii its [this](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/download/v0.6.1.2/rocBLAS-HIP6.1.2.7z)<br>
3.2 Go into `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
3.3 Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding.<br>

4. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

5. Launch the webui-user.bat. It will install everything and open in your default Browser.<br>
**Noteworthy: The first image generation can take from 15 up to 40 minutes. First time only.<br>**

If you want to link all models from an other Webui you can do that by adding `--ckpt-dir "Path/to/models/stable-diffusion" --lora-dir "Path/to/models/lora" --controlnet-dir "..." --embeddings-dir "..."` to the webui-user.bat, at the line set COMMANDLINE_ARGS=

***

## [AMD] Automatic1111 with DirectML
**Install Automatic1111 Directml Fork on Windows:**<br>
GPUs Supported: Every AMD GPU and even AMD Integrated GPUs<br>
DirectML is slower than Zluda and requires a lot more VRAM.<br>

**Important:**
If you tried to install SD before and failed, do this:
open up a cmd and type
`pip cache purge`
to remove the nvidia stuff.

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

1. Make a new Folder on your drive (not on Desktop, downloads, documents, Programms, Onedrive) and name it AI for example:
C:\AI\
2. You go into the folder you created in this case AI, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu && cd stable-diffusion-webui-amdgpu && git submodule init && git submodule update`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click), At the line **COMMANDLINE_ARGS=** You add: `--use-directml --medvram --opt-sub-quad-attention --opt-split-attention --no-half-vae --upcast-sampling`<br>
- If your GPU has only **8GB** VRAM or less and you run into out of memory, you may need to change `--medvram` to `--lowvram`.<br>
- **RX 5xx** cards additional need: `--no-half`<br>
6. After that save and launch the webui-user.bat inside the stable-diffusion-webui-ammdgpu folder.<br>
The Installation can take a while and when its done, the Webui will autolaunch in your Default Browser.<br>

***

## [AMD] Comfyui with ZLUDA

Option 1:
For an nearly full automated install follow the Guide of PatientX Comfyui AMD Fork:<br>
It supports HIP SDK 5.7, 6.1 and 6.2. You have to run the **patchzluda2.bat** after installing ComfyUI and HIP SDK. RX580 and VEGA 56/64 works with HIP SDK 5.7.<br>
Here are the [Install Instructions](https://github.com/patientx/ComfyUI-Zluda/issues/188).
Link to ComfyUI-Zluda by PatientX: https://github.com/patientx/ComfyUI-Zluda<br>
If you run into issues with it, please dont open up issues here and instead on his repo.

Option 2 - Manual setup:
**If you have a AMD RX 6000 or 7000 Series and want ROCm 6.2 or 6.1 support follow my manual Guide below:**<br>

**Install ComfyUI on AMD Windows with Zluda:**<br>
*For Advanced Users*<br>
[GPUs Supported](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
Requires AMD Adrenalin 24.1.1 Driver or newer.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

**Getting ComfyUI Zluda Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type cmd then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/LeagueRaINi/ComfyUI.git && cd ComfyUI && git checkout nodes-cudnn-patch`<br>
4. Press enter and after its done you can close the cmd. You should now have a ComfyUI folder. Press F5 to reload if its not visible.<br>
7. Download any Model from Civitai.com like for example [Dreamshaper v8](https://civitai.com/models/4384/dreamshaper) and move it into ComfyUI/models/checkpoints.<br>
You can also link your Existing models from other Webui's or Folders. For that checkout the Steps at the bottom.

**Launching ComfyUI**<br>
Now we need to create a Launch File to easily install and start ComfyUI:<br>
1. To create the File first click the link below:<br>
https://raw.githubusercontent.com/CS1o/Stable-Diffusion-Info/main/Resources/Start-ComfyUI.bat<br>
2. Then on the Site make a right click and select **"Save Site as/under"**<br>
3. Before Saving make sure to set the Filetype to **All Files (*.*)** then press Save.<br>
4. If it's still a .txt file, then you need to Enable the File Extensions in the File Explorer by clicking:<br>
in Win10 View > File Name Extensions<br>
in Win11 View > Show > File Name Extensions<br>
Then rename the File and change the .txt to .bat<br>
5. Move the **Start-ComfyUI.bat** into the ComfyUI Folder.<br>
6. Launch the **Start-Comfuyi.bat**. It will now install everything needed and when it's done the Webui opens in your default Browser.<br>
7. Launching Comfyui wont work as Zluda is needed, so close everything and proceed with the next steps.<br>

**Setting up Zluda:**<br>
**Important: If you already installed Automatic1111 or Forge Zluda Version with my Guide, you can jump directly to Step 5. of the Zluda setup.**

**Important:** If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **higher/newer than a RX6800**, then:<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Then restart your PC and skip to Step 4 below and proceed there with the Guide.<br>

If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **below/older than a RX 6800**, you need to do the following steps:<br>
- Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
- If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
- Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
- If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding at Step 4 (skip 1-3) of the Guide below.<br>


If your GPU is not supported by ROCm 6.2.4 then proceed with the Guide at Step 1 below:<br>
**IMPORTANT:** If your GPU is **higher/newer than a RX6800**, then **skip Step 3**<br>

1. Install AMD HIP SDK 6.1.2 from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Dont check the Pro Driver.<br>
2. Download the latest ZLUDA build for ROCm 6.1.2 as zip file from [here](https://github.com/lshqqytiger/ZLUDA/releases/tag/rel.c0804ca624963aab420cb418412b1c7fbae3454b)<br>
Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>

3. If your GPU is below a RX 6800, you need to do the following steps:<br>
Check your GPUs GFX Version here: [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
3.1 Download the corresponding .zip File for your GPUs GFX Version from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.1.2)<br>
For gfx900/906 - VEGA 56, 64 and Vii its [this](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/download/v0.6.1.2/rocBLAS-HIP6.1.2.7z)<br>
3.2 Go into `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
3.3 Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding.<br>

4. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

5. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the cublas.dll and the cusparse.dll and nvrtc.dll repaste them inside the folder.<br>
Rename the copies to cublas64_11.dll and cusparse64_11.dll and nvrtc64_112_0.dll<br>
Copy these three files into *ComfyUI\venv\Lib\site-packages\torch\lib* and overwrite if asked.<br>

6. Launch the **Start-Comfuyi.bat**. The Webui opens in your default Browser and is ready to Generate!<br>
**Noteworthy: The first image generation can take from 15 up to 40 minutes. First time only.<br>**

**If you get a NUMPY Error in the CMD do the following:**<br>
Install the Comfyui-Manager from below, then Click on Manager > Click on Install PIP Packages > type `numpy==1.26.4` > Click OK and restart the server as prompted.<br>
If you get a security warning you have to go into _ComfyUI\user\default\ComfyUI-Manager_ and there edit the config.ini.<br>
Change the Security Level to Weak, then save, restart ComfyUI and try install numpy again.<br>
After that set the Security Level back to normal and restart.<br>

**Getting ComfyUI-Manager:**<br>
1. After the installation is done go into **ComfyUI/custom_nodes folder**<br>
2. Click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/ltdrdata/ComfyUI-Manager.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Relaunch the **Start-ComfyUI.bat**

**If you get a missing GGUF module error, do this:**<br>
Go into the ComfyUI folder. Then click into the File Explorer bar (not searchbar).<br>
Type cmd and hit enter.<br>
Then run the following two commands one by one:<br>
`venv\Scripts\activate.bat`<br>
`pip install gguf`<br>

**Linking Models, Loras, etc. from other Webui's or Folders to ComfyUI:**<br>
If you want to link all models from an other Webui you can do that by renaming the `extra_model_paths.example.yaml` to `extra_model_paths.yaml`<br>
Then right click the file and edit it with Notepad or Notepad++.<br>
If you have Automatic1111 installed you only need to change the `base_path` line like in my Example that links to the Zluda Auto1111 Webui:<br>
`base_path: C:\SD-Zluda\stable-diffusion-webui-amdpgu`<br>
Then save and relaunch the Start-Comfyui.bat<br>

***

## [AMD] ComfyUI with DirectML
**Install ComfyUI with Directml on Windows:**<br>
GPUs Supported: Every AMD GPU and even AMD Integrated GPUs<br>
DirectML is slower than Zluda and requires a lot more VRAM.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

1. Make a new Folder on your drive (not on Desktop, downloads, documents, Programms, Onedrive) and name it AI for example:
C:\AI\
2. You go into the folder you created in this case AI, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/comfyanonymous/ComfyUI`<br>
4. Press enter and after its done you can close the cmd.<br>

**Launching ComfyUI**<br>
Now we need to create a Launch File to easily install and start ComfyUI:<br>
1. To create the File first click the link below:<br>
https://raw.githubusercontent.com/CS1o/Stable-Diffusion-Info/main/Resources/Start-ComfyUI-DirectML.bat<br>
2. Then on the Site make a right click and select **"Save Site as/under"**<br>
3. Before Saving make sure to set the Filetype to **All Files (*.*)** then press Save.<br>
4. If it's still a .txt file, then you need to Enable the File Extensions in the File Explorer by clicking:<br>
in Win10 View > File Name Extensions<br>
in Win11 View > Show > File Name Extensions<br>
Then rename the File and change the .txt to .bat<br>
5. Move the **Start-ComfyUI-DirectML.bat** into the ComfyUI Folder.<br>
6. Launch the **Start-ComfyUI-DirectML.bat**. It will now install everything needed and when it's done the Webui opens in your default Browser.<br>

**Getting ComfyUI-Manager:**<br>
1. After the installation is done go into **ComfyUI/custom_nodes folder**<br>
2. Click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you copy and paste this command:<br>
`git clone https://github.com/ltdrdata/ComfyUI-Manager.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Relaunch the **Start-ComfyUI-DirectML.bat**

**Linking Models, Loras, etc. from other Webui's or Folders to ComfyUI:**<br>
If you want to link all models from an other Webui you can do that by renaming the `extra_model_paths.example.yaml` to `extra_model_paths.yaml`<br>
Then right click the file and edit it with Notepad or Notepad++.<br>
If you have Automatic1111 installed you only need to change the `base_path` line like in my Example that links to the Zluda Auto1111 Webui:<br>
`base_path: C:\SD-Zluda\stable-diffusion-webui-directml`<br>
Then save and relaunch the Start-Comfyui.bat<br>

***

## [AMD] SwarmUI with ZLUDA
**Install SwarmUI on AMD Windows with Zluda:**<br>
*For Advanced Users*<br>
GPUs Supported: AMD VEGA, Vii, APUs, RX5600XT, 5700XT, RX 6600, 7700S and above.<br>
Requires AMD Adrenalin 24.1.1 Driver or newer.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

Install DotNET 8 SDK from https://dotnet.microsoft.com/en-us/download/dotnet/8.0 (Make sure to get the SDK x64 for Windows)<br>

**Getting SwarmUI:**<br>
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type cmd then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/mcmonkeyprojects/SwarmUI`<br>
4. Press enter and after its done you can close the cmd. You should now have a SwarmUI folder. Press F5 to reload if its not visible.<br>
5. Run the **launch-windows.bat**. It will open up in Browser. Click _1. Agree_, _2. No, for Default install (not AMD)_. _3. Just Install_.<br>
6. The installation can take a bit. After its done and launched in the browser, close the browser and the CMD.<br>
7. Download any Model from Civitai.com like for example [Dreamshaper v8](https://civitai.com/models/4384/dreamshaper) and move it into SwarmUI/Models/Stable-Diffusion.<br>

**Setting up Comfyui with ZLUDA as backend for SwarmUI:**<br>
1. For this you need to follow my [[AMD] Comfyui with ZLUDA](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Installation-Guides#amd-comfyui-with-zluda) Guide.
2. After you succesfully installed Comfyui with ZLUDA you need to go into the _SwarmUI\dlbackend\comfy_ Folder. There delete the exsiting ComfyUI Folder and copy your new ComfyUI Folder into.
3. When thats done you can launch the **launch-windows.bat** file in the SwarmUI Folder and your done.

***

## [AMD] SwarmUI with DirectML
**Install SwarmUI on AMD Windows with DirectML:**<br>
GPUs Supported: Every AMD GPU and even AMD Integrated GPUs<br>
DirectML is slower than Zluda and requires a lot more VRAM.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

Install DotNET 8 SDK from https://dotnet.microsoft.com/en-us/download/dotnet/8.0 (Make sure to get the SDK x64 for Windows)<br>

**Getting SwarmUI:**<br>
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type cmd then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/mcmonkeyprojects/SwarmUI`<br>
4. Press enter and after its done you can close the cmd. You should now have a SwarmUI folder. Press F5 to reload if its not visible.<br>
5. Run the **launch-windows.bat**. It will open up in Browser. Click _1. Agree_, _2. select Yes, for AMD DirectML_ _3. Just Install_.<br>
6. The installation can take a bit. After its done and launched in the browser your done.

***

## [AMD] Forge-Webui with ZLUDA<br>
**Install Forge on AMD Windows with Zluda:**<br>
[GPUs Supported](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
Requires AMD Adrenalin 24.1.1 Driver or newer.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

**Getting the Forge-Webui AMD Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click), At the line **COMMANDLINE_ARGS=** You add: `--use-zluda --cuda-stream --attention-quad`<br>
6. Optional: Move one 1.5 based model from your other existing webui into the models/stable-diffusion folder. Or skip this if you dont have one.<br>
7. Launch the webui-user.bat, you'll get an error. Just close and go with the next steps.<br>

**Setting up Zluda:**<br>
**Important: If you already installed Automatic1111 or ComfyUI Zluda Version with my Guide, you can jump directly to Step 5. of the Zluda setup.**<br>

**Important:** If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **higher/newer than a RX6800**, then:<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Then restart your PC and skip to Step 4 below and proceed there with the Guide.<br>

If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **below/older than a RX 6800**, you need to do the following steps:<br>
- Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
- If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
- If they are not available then you need to use and older HIP SDK Version ([5.7](https://github.com/patientx/ComfyUI-Zluda/issues/188) or 6.1)
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
- Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
- If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding at Step 4 (skip 1-3) of the Guide below.<br>




4. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

5. Launch the webui-user.bat. It will install everything and open in your default Browser.<br>
**Noteworthy: The first image generation can take from 15 up to 40 minutes. First time only.<br>**

Additional Step ONLY for RX580 Users:<br>
Go into the stable-diffusion-webui-amdgpu-forge folder and click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these three commands on by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision torchaudio -y`<br>
`pip install torch==2.2.1 torchvision==0.17.1 torchaudio==2.2.1 --index-url https://download.pytorch.org/whl/cu118`<br>

**Linking Models, Loras, etc. from other Webui's or Folders to Forge:**<br>
If you want to link all models from an other Webui you can do that by editing the webui-user.bat like this where you set the A1111_HOME to the Path where your Automatic1111 is installed or where you store your models. Here is an example:
```
@echo off

set PYTHON=
set GIT=
set VENV_DIR=
set COMMANDLINE_ARGS=--zluda

@REM Uncomment following code to reference an existing A1111 checkout.
set A1111_HOME=C:/SD-Zluda/stable-diffusion-webui-amdgpu
@REM
@REM set VENV_DIR=%A1111_HOME%/venv
set COMMANDLINE_ARGS=%COMMANDLINE_ARGS% ^
--ckpt-dir %A1111_HOME%/models/Stable-diffusion ^
--hypernetwork-dir %A1111_HOME%/models/hypernetworks ^
--embeddings-dir %A1111_HOME%/embeddings ^
--vae-dir %A1111_HOME%/models/vae ^
--controlnet-dir %A1111_HOME%/models/controlnet ^
--lora-dir %A1111_HOME%/models/Lora

call webui.bat
```

***

## [AMD] Forge-Webui with DirectML<br>
**Install Forge on AMD Windows with DirectML:**<br>
GPUs Supported: Every AMD GPU and even AMD Integrated GPUs<br>
DirectML is slower than Zluda and requires a lot more VRAM.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

**Getting the Forge-Webui AMD Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu-forge.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click), At the line **COMMANDLINE_ARGS=** You add: `--directml`<br>
- **RX 5xx** cards additional need: `--no-half`<br>
6. After that save and launch the webui-user.bat inside the stable-diffusion-webui-ammdgpu folder.<br>
The Installation can take a while and when its done, the Webui will autolaunch in your Default Browser.<br>

**Linking Models, Loras, etc. from other Webui's or Folders to Forge:**<br>
If you want to link all models from an other Webui you can do that by editing the webui-user.bat like this where you set the A1111_HOME to the Path where your Automatic1111 is installed or where you store your models. Here is an example:
```
@echo off

set PYTHON=
set GIT=
set VENV_DIR=
set COMMANDLINE_ARGS=--zluda

@REM Uncomment following code to reference an existing A1111 checkout.
set A1111_HOME=C:/SD-Zluda/stable-diffusion-webui-amdgpu
@REM
@REM set VENV_DIR=%A1111_HOME%/venv
set COMMANDLINE_ARGS=%COMMANDLINE_ARGS% ^
--ckpt-dir %A1111_HOME%/models/Stable-diffusion ^
--hypernetwork-dir %A1111_HOME%/models/hypernetworks ^
--embeddings-dir %A1111_HOME%/embeddings ^
--vae-dir %A1111_HOME%/models/vae ^
--controlnet-dir %A1111_HOME%/models/controlnet ^
--lora-dir %A1111_HOME%/models/Lora

call webui.bat
```

***

## [AMD] ReForge with ZLUDA<br>
**Install ReForge on AMD Windows with Zluda:**<br>
[GPUs Supported](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
Requires AMD Adrenalin 24.1.1 Driver or newer.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

**Getting ReForge:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
2. You go into the folder you created, in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/Panchovix/stable-diffusion-webui-reForge.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click), At the line **COMMANDLINE_ARGS=** You add: `--cuda-stream --attention-quad`<br>
6. Optional: Move one 1.5 based model from your other existing webui into the models/stable-diffusion folder. Or skip this if you dont have one.<br>
7. Launch the webui-user.bat, you'll get an error. Just close and go with the next steps.<br>

**Setting up Zluda:**<br>
**Important: If you already installed any Webui with Zluda from my Guide, you can jump directly to Step 5. of the Zluda setup.**<br>

**Important:** If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **higher/newer than a RX6800**, then:<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Then restart your PC and skip to Step 4 below and proceed there with the Guide.<br>

If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **below/older than a RX 6800**, you need to do the following steps:<br>
- Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
- If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
- Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
- If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding at Step 4 (skip 1-3) of the Guide below.<br>


If your GPU is not supported by ROCm 6.2.4 then proceed with the Guide at Step 1 below:<br>
**IMPORTANT:** If your GPU is **higher/newer than a RX6800**, then **skip Step 3**<br>

1. Install AMD HIP SDK 6.1.2 from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Dont check the Pro Driver.<br>
2. Download the latest ZLUDA build for ROCm 6.1.2 as zip file from [here](https://github.com/lshqqytiger/ZLUDA/releases/tag/rel.c0804ca624963aab420cb418412b1c7fbae3454b)<br>
Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>

3. If your GPU is below a RX 6800, you need to do the following steps:<br>
Check your GPUs GFX Version here: [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
3.1 Download the corresponding .zip File for your GPUs GFX Version from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.1.2)<br>
For gfx900/906 - VEGA 56, 64 and Vii its [this](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/download/v0.6.1.2/rocBLAS-HIP6.1.2.7z)<br>
3.2 Go into `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
3.3 Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding.<br>

4. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

5. Go into the stable-diffusion-webui-amdgpu-reforge folder and click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these three commands on by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision -y`<br>
`pip install torch==2.3.1 torchvision --extra-index-url https://download.pytorch.org/whl/cu118`<br>

6. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the cublas.dll and the cusparse.dll and nvrtc.dll repaste them inside the folder.<br>
Rename the copies to cublas64_11.dll and cusparse64_11.dll and nvrtc64_112_0.dll<br>
Copy these three files into *stable-diffusion-webui-reForge\venv\Lib\site-packages\torch\lib* and overwrite if asked.<br>

7. Now go to "C:\SD-Zluda\stable-diffusion-webui-reForge\modules\" and there search the `shared_init.py`<br>
Right click and edit it with Notepad/Notepad++ or IDLE 3.10.<br>
Below the line "from modules.shared import cmd_opts" make a new empty row (row 7) and add:<br>
```
import torch
torch.backends.cudnn.enabled = False
torch.backends.cuda.enable_flash_sdp(False)
torch.backends.cuda.enable_math_sdp(True)
torch.backends.cuda.enable_mem_efficient_sdp(False)
if hasattr(torch.backends.cuda, "enable_cudnn_sdp"):
    torch.backends.cuda.enable_cudnn_sdp(False)
```
Then save and close the file.<br>

8. Launch the webui-user.bat. It will install everything and open in your default Browser.<br>
**Noteworthy: The first image generation can take from 15 up to 40 minutes as it compiles zluda/cuda stuff in the background. First time only.<br>**

Additional Step ONLY for RX580 Users:<br>
Go into the stable-diffusion-webui-amdgpu-reforge folder and click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these three commands on by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision torchaudio -y`<br>
`pip install torch==2.2.1 torchvision==0.17.1 torchaudio==2.2.1 --index-url https://download.pytorch.org/whl/cu118`<br>

**Linking Models, Loras, etc. from other Webui's or Folders to ReForge:**<br>
If you want to link all models from an other Webui you can do that by editing the webui-user.bat like this where you set the A1111_HOME to the Path where your Automatic1111 is installed or where you store your models. Here is an example:
```
@echo off

set PYTHON=
set GIT=
set VENV_DIR=
set COMMANDLINE_ARGS=--cuda-stream --attention-quad

@REM Uncomment following code to reference an existing A1111 checkout.
set A1111_HOME="C:\SD-Zluda\stable-diffusion-webui-amdgpu"
@REM
@REM set VENV_DIR=%A1111_HOME%\\venv
set COMMANDLINE_ARGS=%COMMANDLINE_ARGS% ^
--ckpt-dir %A1111_HOME%\\models\\Stable-diffusion ^
--hypernetwork-dir %A1111_HOME%\\models\\hypernetworks ^
--embeddings-dir %A1111_HOME%\\embeddings ^
--lora-dir %A1111_HOME%\\models\\Lora ^
--controlnet-dir %A1111_HOME%\\models\\ControlNet

call webui.bat
```

***

## [AMD] Fooocus with ZLUDA
**Install Fooocus on AMD Windows with Zluda:**<br>
*For Advanced Users*<br>
[GPUs Supported](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
Requires AMD Adrenalin 24.1.1 Driver or newer.<br>

**Preparation:**<br>
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

1. Make a new Folder on your drive (not on Desktop, downloads, documents, Programms, Onedrive) and name it AI for example:
C:\AI\
2. Download Fooocus from here:
https://github.com/lllyasviel/Fooocus/releases/download/v2.5.0/Fooocus_win64_2-5-0.7z<br>
It has an Update script so it will always check and apply updates at every launch automaticly.<br>
3. Move the Fooocus .zip file into the Folder you created, in my case AI. Then Unzip the File.<br>

4. Go into the Folder where the run.bat is located. Click in the Explorer bar (not searchbar) and type `cmd` then press enter.
Then you copy and paste this command:<br>
`.\python_embeded\python.exe -m pip install torch==2.3.1 torchvision==0.18.1 torchaudio==2.3.1 --index-url https://download.pytorch.org/whl/cu118`<br>
5. Press enter, let it load and after its done you can close the cmd.<br>

6. Launch the **run.bat**. It will now install everything needed and when it's done the Webui opens in your default Browser.<br>
Its not Ready to use. Close everything and proceed with the next Steps.<br>

7. Now go into the `Fooocus\ldm_patched\modules` Folder<br>
There right click the `model_management.py` and edit it with Notepad or Notepad++.<br>
8. In the Script at line `259-262` it looks like this:<br>

```
try:
    print("Device:", get_torch_device_name(get_torch_device()))
except:
    print("Could not pick default device.")
```

Change/Replace it to this:<br>

```
try:
    torch_device_name = get_torch_device_name(get_torch_device())
    if "[ZLUDA]" in torch_device_name:
        print("Detected ZLUDA, support for it is experimental and Fooocus may not work properly.")
        if torch.backends.cudnn.enabled:
            torch.backends.cudnn.enabled = False
            print("Disabling cuDNN because ZLUDA does currently not support it.")

        torch.backends.cuda.enable_flash_sdp(False)
        torch.backends.cuda.enable_math_sdp(True)
        torch.backends.cuda.enable_mem_efficient_sdp(False)

        if ENABLE_PYTORCH_ATTENTION:
            print("Disabling pytorch cross attention because ZLUDA does currently not support it.")
            ENABLE_PYTORCH_ATTENTION = False

    print("Device:", torch_device_name)
except:
    print("Could not pick default device.")
```

9. Save and close the File. Proceed with the Next Steps for ZLUDA.<br>

**10. Setting up Zluda:**<br>
**Important: If you already installed Automatic1111, Forge or ComfyUI Zluda Version with my Guide, you can jump directly to Step 11.**

**Important:** If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **higher/newer than a RX6800**, then:<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Then restart your PC and skip to Step 4 below and proceed there with the Guide.<br>

If you want to use the latest ROCm HIP SDK 6.2.4 and your GPU is **below/older than a RX 6800**, you need to do the following steps:<br>
- Check if your GPU is supported by comparing the [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda) with the List of [GFX Library Files for 6.2.4](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4)<br>
- If the files are available for your GPU then you need to download them from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.2.4):<br>
- Download and install AMD HIP SDK 6.2.4 from [here](https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html)<br>
- Download the latest Zluda files for ROCm 6 from [here](https://github.com/lshqqytiger/ZLUDA/releases/)<br>
- Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
- Go into `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
- Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
- If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.2\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding at Step 11. down below.<br>


If your GPU is not supported by ROCm 6.2.4 then proceed with the three points below:<br>
**IMPORTANT:** If your GPU is **higher/newer than a RX6800**, then **skip Point 3**<br>

- Install AMD HIP SDK 6.1.2 from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Dont check the Pro Driver.<br>
- Download the latest ZLUDA build for ROCm 6.1.2 as zip file from [here](https://github.com/lshqqytiger/ZLUDA/releases/tag/rel.c0804ca624963aab420cb418412b1c7fbae3454b)<br>
Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>

- If your GPU is below a RX 6800, you need to do the following steps:<br>
Check your GPUs GFX Version here: [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
Download the corresponding .zip File for your GPUs GFX Version from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.1.2)<br>
For gfx900/906 - VEGA 56, 64 and Vii its [this](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/download/v0.6.1.2/rocBLAS-HIP6.1.2.7z)<br>
Go into `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding.<br>

11. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>
It should look like this [here](https://github.com/CS1o/Stable-Diffusion-Info/issues/7#issuecomment-2408541054)<br>

12. This Step ONLY for RX580 Users:<br>
Go into the Fooocus\python_embeded folder and click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these commands on by one:<br>
`pip uninstall torch torchvision torchaudio -y`<br>
`pip install torch==2.2.1 torchvision==0.17.1 torchaudio==2.2.1 --index-url https://download.pytorch.org/whl/cu118`<br>

13. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the cublas.dll and the cusparse.dll and nvrtc.dll repaste them inside the folder.<br>
Rename the copies to cublas64_11.dll and cusparse64_11.dll and nvrtc64_112_0.dll<br>
Copy these two three to *python_embeded\Lib\site-packages\torch\lib* and overwrite if asked.<br>

14. Launch the **run.bat**. It will launch in your default Browser.<br>
**Noteworthy: The first image generation can take from 15 up to 40 minutes. First time only.<br>**
_**VERY IMPORTANT NOTICE: Before Generating, enable the Advanced Settings. Then on the Right at **STYLE,** DISABLE **Fooocus V2**.**_
_**If not it will crash!**_

***

## [AMD] Fooocus with DirectML
**Install Fooocus for AMD on Windows with DirectML:**<br>
GPUs Supported: AMD GPUs with 8GB VRAM or more.<br>
DirectML is slower than Zluda and requires a lot more VRAM.<br>
Its not recommended to use Fooocus with DirectML as its only using large SDXL models. Better use any Zluda Webui Version or Auto1111 with DirectML.<br>

**Preparation:**
Make sure your Graphics Card Driver is updated.<br>
You need to download and install Git 64bit setup.exe from here: https://git-scm.com/download/win <br>
You need to download and install Python 3.11.9 64bit setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
In the first screen check "Add Python to Path"<br>

1. Make a new Folder on your drive (not on Desktop, downloads, documents, Programms, Onedrive) and name it AI for example:
C:\AI\
2. Download Fooocus from here:
https://github.com/lllyasviel/Fooocus/releases/download/v2.5.0/Fooocus_win64_2-5-0.7z<br>
It has an Update script so it will always check and apply updates at every launch automaticly.<br>
3. Move the Fooocus .zip file into the Folder you created, in my case AI. Then Unzip the File.<br>
4. Now you need to edit the 3 .bat files in there. You can do that with Notepad or Notepad++.<br>
Right click the ****run.bat**** and edit it, Delete everything in there and replace it with this:<br>
`.\python_embeded\python.exe -m pip uninstall torch torchvision torchaudio torchtext functorch xformers -y
.\python_embeded\python.exe -m pip install torch-directml
.\python_embeded\python.exe -s Fooocus\entry_with_update.py --directml
pause`<br>
For the ****run_anime.bat**** replace everything with:<br>
`.\python_embeded\python.exe -s Fooocus\entry_with_update.py --directml --preset anime
pause`<br>
for the ****run_realistic.bat**** replace everything with:<br>
`.\python_embeded\python.exe -s Fooocus\entry_with_update.py --directml --preset realistic
pause`<br>
6. After that save and launch the ****run.bat**** File inside the Fooocus folder.<br>
After the Installation which can take a while, is done, the Webui will autolaunch in your Default Browser.<br>

***

## Any Webui with TheRock by AMD:<br>
This is a very early setup of getting AMDs TheRock working with Webuis like Automatic1111 / ReForge / Forge / ComfyUI.<br>
This can also work with any other programm which uses cuda primarily.<br>
It currently supports gfx1100, gfx1101, gfx1102, gfx1103, gfx1151, and gfx1201 GPUs.<br>
Requires [Python 3.11.9 64bit](https://www.python.org/downloads/release/python-3119/) to be installed before starting.<br>

The Steps are very similar for each Webui.<br>
**Setup the prefered Webui:**<br>
1. Make a new Folder on an internal Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it TheRock for example:
C:\TheRock\
2. You go into the folder you created in this case TheRock, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
3. Then you use the git clone command to download the the prefered webui. For example here is ReForge.<br>
`git clone https://github.com/Panchovix/stable-diffusion-webui-reForge.git`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click, edit), At the line COMMANDLINE_ARGS=<br> 
For Forge and ReForge add: `--skip-python-version-check --cuda-stream`<br>
For Automatic1111 add `--skip-python-version-check --opt-sdp-attention` (Which is insane fast but breaks RESRGAN based upscaling).<br>
For ComfyUI launch it with `--use-pytorch-cross-attention --reserve-vram 0.5`<br>
6. Launch the webui-user.bat and let it install everything until it opens in the browser. Then close it.<br>

**Setup TheRock:**<br>
1. Download the three .whl files which include cp311 in their name from here: https://github.com/scottt/rocm-TheRock/releases/tag/v6.5.0rc-pytorch-gfx110x<br>
2. Copy these three files (torch, torchaudio, torchvision) to the folder of the Webui where the webui-user.bat or the venv is located.<br>
3. In that Folder (for example: stable-diffusion-webui-reForge), click in the File Explorer bar (not searchbar) and type `cmd` then press enter.<br>
4. Now run these commands one by one:<br>
`venv\Scripts\activate.bat`<br>
`pip uninstall torch torchvision torchaudio`<br>
`pip install torchaudio-2.7.0a0+52638ef-cp311-cp311-win_amd64.whl`<br>
`pip install torchvision-0.22.0+9eb57cd-cp311-cp311-win_amd64.whl`<br>
`pip install torch-2.7.0a0+rocm_git3f903c3-cp311-cp311-win_amd64.whl`<br>
5. Relaunch the webui-user.bat and your done.<br>

***

## ROCm HIP SDK 5.7 with ZLUDA Setup:

**Getting the Autoamatic1111 AMD Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu && cd stable-diffusion-webui-amdgpu && git submodule init && git submodule update`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click), At the line **COMMANDLINE_ARGS=** You add: `--use-zluda --update-check --skip-ort --medvram-sdxl`<br>
6. Optional: Move one 1.5 based model from your other existing webui into the models/stable-diffusion folder. Or skip this if you dont have one.<br>
7. Launch the webui-user.bat, you'll get an error. Just close and go with the next steps.<br>

To use HIP SDK 5.7 with ZLUDA you need to do the following steps:<br>
1. Install **AMD HIP SDK 5.7.1** from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Leave every setting as it is when installing.<br>

2. Download the ROCm 5.7 compatible ZLUDA build as zip file from here: https://github.com/lshqqytiger/ZLUDA/releases/download/rel.c0804ca624963aab420cb418412b1c7fbae3454b/ZLUDA-windows-rocm5-amd64.zip<br>
Unzip the ZLUDA-windows-rocm5-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>
For RX 6700 or 6700XT download [Optimised_ROCmLibs_gfx1031.7z](https://github.com/brknsoul/ROCmLibs/blob/main/Optimised_ROCmLibs_gfx1031.7z?download=)<br>
For RX 6600 or 6600XT download [Optimised_ROCmLibs_gfx1032.7z](https://github.com/brknsoul/ROCmLibs/raw/main/Optimised_ROCmLibs_gfx1032.7z?download=)<br>
For RX 580, 5600/XT, 5700/XT, VEGA 56, VEGA 64 and Radeon VII or RX7700S you need to download the [ROCmLibs.7z](https://github.com/brknsoul/ROCmLibs/raw/main/ROCmLibs.7z)<br>
For AMD 780M-APU you need to follow the steps here: https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU- <br>
ALternative ROCm Libs can be found here: https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.5.7<br>

3. Go into the `C:\Program Files\AMD\ROCm\5.7\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\5.7\bin\rocblas` folder.<br>
**Important:** Restart your PC after these Steps before proceeding.<br>

4. Add the `C:\ZLUDA` folder and `%HIP_PATH%bin` to your PATH in the System Variables. Like shown here:<br>
https://www.wikihow.com/Change-the-PATH-Environment-Variable-on-Windows<br>

5. Go into the `C:\ZLUDA\` Folder.<br>
There make copy of the cublas.dll and the cusparse.dll and nvrtc.dll repaste them inside the folder.<br>
Rename the copies to cublas64_11.dll and cusparse64_11.dll and nvrtc64_112_0.dll<br>
You can use these 3 files to replace them in torch folders of different webuis if needed.<br>

Additional Step ONLY for RX570/580 Users:<br>
Go into the main folder of the webui and click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these three commands one by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision torchaudio -y`<br>
`pip install torch==2.2.1 torchvision==0.17.1 torchaudio==2.2.1 --index-url https://download.pytorch.org/whl/cu118`<br>

6. Launch the webui-user.bat<br>
The Compiling of zluda will take 15-40 Minutes depending on the vram and RAM.<br>

The first image will also need to Compile 15-30 minutes before it generates.<br>
After that it doesn't need to compile anymore.<br>

RX580 Users need to relaunch the webui-user.bat everytime the cmd crashes while compiling.<br>
After 15-20 relaunchs the webui should open up and work.<br>

***
## ROCm HIP SDK 6.1 with ZLUDA Setup:

**Getting the Autoamatic1111 AMD Fork:**
1. Make a new Folder on your Drive (not on Desktop, Downloads, Documents, Programms, Onedrive) and name it SD-Zluda. <br>
Dont use the same if you had installed the DirectML webui before.<br>
2. You go into the folder you created in this case SD-Zluda, then click in the File Explorer bar (not searchbar) and type `cmd` then press enter.
3. Then you copy and paste this command:<br>
`git clone https://github.com/lshqqytiger/stable-diffusion-webui-amdgpu && cd stable-diffusion-webui-amdgpu && git submodule init && git submodule update`<br>
4. Press enter and after its done you can close the cmd.<br>
5. Edit the webui-user.bat (right click), At the line **COMMANDLINE_ARGS=** You add: `--use-zluda --update-check --skip-ort --medvram-sdxl`<br>
6. Optional: Move one 1.5 based model from your other existing webui into the models/stable-diffusion folder. Or skip this if you dont have one.<br>
7. Launch the webui-user.bat, you'll get an error. Just close and go with the next steps.<br>

**To use HIP SDK 6.1 with ZLUDA you need to do the following steps:**<br>

1. Install **AMD HIP SDK 6.1.2** from here: https://www.amd.com/en/developer/resources/rocm-hub/hip-sdk.html<br>
Leave every setting as it is when installing.<br>

2. Download the latest ZLUDA build for ROCm 6.1.2 as zip file from [here](https://github.com/lshqqytiger/ZLUDA/releases/tag/rel.c0804ca624963aab420cb418412b1c7fbae3454b)<br>
Unzip the ZLUDA-windows-rocm6-amd64.zip and move the zluda folder onto the C: Drive and rename it to ZLUDA<br>

3. If your GPU is below a RX 6800, you need to do the following steps:<br>
Check your GPUs GFX Version here: [GPU GFX List](https://github.com/CS1o/Stable-Diffusion-Info/wiki/Webui-Installation-Guides#amd-difference-of-directml-vs-zluda)<br>
3.1 Download the corresponding .zip File for your GPUs GFX Version from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/tag/v0.6.1.2)<br>
For gfx900/906 - VEGA 56, 64 and Vii its [this](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU/releases/download/v0.6.1.2/rocBLAS-HIP6.1.2.7z)<br>
3.2 Go into `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
There copy and rename the `library` folder to `old_library`<br>
3.3 Open the gfx .zip file and drag and drop all files of the `library` folder into the `library` folder. Not into the `old_library` folder.<br>
If the zip contains a rocblas.dll, copy that into the `C:\Program Files\AMD\ROCm\6.1\bin\rocblas` folder.<br>
**Important:** Restart your PC after this Step before proceeding.<br>

Additional Step ONLY for older GPUs like VEGA 56/64:<br>
Go into the main folder of the webui and click in the explorer bar (not searchbar)<br>
There Type cmd and hit enter and then run these three commands one by one:<br>
`venv\scripts\activate`<br>
`pip uninstall torch torchvision torchaudio -y`<br>
`pip install torch==2.2.1 torchvision==0.17.1 torchaudio==2.2.1 --index-url https://download.pytorch.org/whl/cu118`<br>

6. Launch the webui-user.bat<br>
The Compiling of zluda will take 15-40 Minutes depending on the vram and RAM.<br>

The first image will also need to Compile 15-30 minutes before it generates.<br>
After that it doesn't need to compile anymore.<br>

VEGA 56/64 Users may need to relaunch the webui-user.bat everytime the cmd crashes while compiling.<br>
After 15-20 relaunchs the webui should open up and work.<br>

***

## Troubleshooting Tips:<br>
**Here are some things to check before opening up an Issue:**<br>
- Make sure your Graphics Card Driver is updated.<br>
For NVIDIA: https://www.nvidia.com/en-us/drivers/<br>
For AMD: https://www.amd.com/en/support/download/drivers.html<br>

- Git 64bit needs to be installed, download the setup.exe from here: https://git-scm.com/download/win<br>
- Python 3.11.9 64bit needs to be installed, download the setup.exe from here: https://www.python.org/downloads/release/python-3119/<br>
- Python 3.10.9 works too but should be replaced by Python 3.11.9 as its newer has more bugs fixed and supports everything.<br>
In the first screen check "Add Python to Path", and Optional in the last Screen click "Disable Windows Path Lenght Limit"<br>

- Clear the Pip cache and the venv:<br>
Open up a CMD and type: `pip cache purge`<br>
- Delete the **venv** folder. Its in the Webui's main folder and then relaunch the Webui.<br>

**Specific for AMD:**<br>
- Make sure the correct HIP SDK Version is installed.
- Make sure the Environment Path Settings are correct like stated in the ZLUDA Guides.
- Make sure the correct ZLUDA Version is downloaded.
- Make sure the correct ROCm GFX library files are downloaded and replaced the old ones.
- Make sure the Computer got rebooted at least one time before trying to generate an Image.
- Make sure you let the Webui loading at least for 40 Minutes and relaunched when using a ZLUDA Guide.
- If Zluda tries to use GFX1036, that means it tried to use your CPUs iGPU (Radeon TM Graphics).<br>
You have two options to fix it:<br>
You can edit the webui-user.bat and add `set HIP_VISIBLE_DEVICES=1`<br>
Or you can disable the **Radeon TM Graphics** under Display Adapters in the Device Manager.<br>

**How to upgrade or downgrade ROCm and ZLUDA:**<br>
1. Uninstall all HIP SDK programms in the System control.<br>
2. Download the HIP SDK Verison you want to switch to and leave everything at default settings.<br>
3. Download the correct GFX Files for your GPU if it needs them, from [here](https://github.com/likelovewant/ROCmLibs-for-gfx1103-AMD780M-APU)<br>
Go into _C:\Program Files\AMD\ROCm\6.X\bin\rocblas_ folder.<br>
There copy and rename the library folder to old_library<br>
Open the gfx .zip file and drag and drop all files of the library folder into the library folder. Not into the old_library folder.<br>
If the .zip contains a rocblas.dll, copy that into the _C:\Program Files\AMD\ROCm\6.X\bin\rocblas_ folder.<br>
3. Reboot the PC.<br>
4. Delete the content of the C:\ZLUDA folder so that its empty.<br>
5. Download the correct ZLUDA Version depending on your installed HIP SDK Version from here:<br>
https://github.com/lshqqytiger/ZLUDA/releases/<br>
6. Extract the files into the C:\ZLUDA folder.<br>
7. There make copy of the cublas.dll and the cusparse.dll and nvrtc.dll repaste them inside the folder.<br>
Rename the copies to **cublas64_11.dll** and **cusparse64_11.dll** and **nvrtc64_112_0.dll**<br>
You can use these 3 files to replace them in torch folders of different webuis.<br>
8. Check the PATH in System Environment Variables.<br>
Make sure only the `%HIP_PATH%bin` is listed there or the correct path to the HIP SDK ROCm Version you installed.<br>
9. Delete the venv and the .zluda folder if a Webui has it and relaunch the Webui.<br>

***

