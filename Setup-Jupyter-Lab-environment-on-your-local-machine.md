
## for Windows 10:
1. Download 64-bit Anaconda GUI installer [official](https://www.anaconda.com/products/individual#windows)
2. Run Anaconda Installer.exe with default options
3. Search "Anaconda" in Windows Search then you will get 2 options as following:<br/>
           I. (Recommended) Anaconda Prompt (anaconda3) is command prompt that activate base environment of Anaconda which already includes scikit-learn, numpy, scipy, Jupyter ... and more. <br/>
           [[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/SearchAnacondaPrompt.png|alt=AnacondaPrompt| width=500px ]]<br/>
           II. Anaconda Navigator which is GUI base to easily search & navigate packages, you can launch JupyterLab or JupyterNotebook from here too.<br/>
           [[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/jupyterlabFromNavigator.jpg|alt=jupyterlabFromNavigator| width=500px]]
4. click Anaconda prompt (may be you can pin on taskbar for accessibility) <br/>
   then it will launch us to our user home directory which is full of directories like Desktop, Downloads, Documents, and so on.
```
mkdir my_ml_workspace             # or just change to any directory as you wish for example `cd D:\Codes\ml-for-physical-scientists`
cd my_ml_workspace

pip install nbgitpuller           # install nbgitpuller for pulling updates
jupyter lab
```
<br/>
[[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/launch_anaconda_prompt.png|alt=launch_anaconda_prompt | width=1000px]]<br/>
5. there you Go! Jupyter lab at http://localhost:8888 <br/>
6. Happy Jupyting! :))
<br/>

### References:
1. [Jupyter lab via Anaconda using command prompt](https://mycarta.wordpress.com/2019/07/09/from-zero-to-jupyterlab-pro-on-windows-10/)
2. [Jupyter lab on Window Subsystem Linux (WSL2)](https://davidbailey.codes/blog/2020-07-10-setting-up-jupyterlab-on-windows-10)

***Linux จะลงคล้ายๆ ข้อ 2 ตอนท้ายๆ นะครับ แต่ encourage ให้ลงเป็น virtual environment ผ่าน Anaconda / miniconda3 ให้ใช้งานง่าย package ไม่ตีกันครับ
<hr/>
[[Next: 3. Workflow to keep materials up to date|Workflow to keep materials up to date]]