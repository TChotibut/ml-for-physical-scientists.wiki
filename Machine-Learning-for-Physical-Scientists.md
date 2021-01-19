Welcome to the ml-for-physical-scientists wiki!

## Setup environment for Windows:
1. Download 64-bit Anaconda GUI installer [official](https://www.anaconda.com/products/individual#windows)
2. Run Anaconda Installer.exe with default options
3. Search "Anaconda" in Windows Search then you will get 2 options as following:
   I. (Recommended) Anaconda Prompt (anaconda3) is command prompt that activate base environment of Anaconda which already includes scikit-learn, numpy, scipy, Jupyter ... and more. 
   II. Anaconda Navigator which is GUI base to easily search & navigate packages, you can launch JupyterLab or JupyterNotebook from here too.
4. click Anaconda prompt (may be you can pin on taskbar for accessibility)
   it will launch us to our user home directory which is full of directories like Desktop, Downloads, Documents, and so on.
```
mkdir my_ml_workspace
cd my_ml_workspace
pip install nbgitpuller           # install nbgitpuller for pulling updates
jupyter lab
```
5. there you Go! Jupyter lab at http://localhost:8888

## Workflow for keep your content update to date with this repos

References:
1. (Jupyter lab via Anaconda using command prompt)[https://mycarta.wordpress.com/2019/07/09/from-zero-to-jupyterlab-pro-on-windows-10/]
2. Jupyter lab on Window Subsystem Linux (WSL2)  https://davidbailey.codes/blog/2020-07-10-setting-up-jupyterlab-on-windows-10
ขออณุญาตโพส
การ set up environment เบื้องต้น ตามนี้ก่อนนะครับผม

# สำหรับการ install jupyter บน Windows มี 2 ท่านะครับ


Linux จะลงคล้ายๆ ข้อ 2 ตอนท้ายๆ นะครับ แต่ encourage ให้ลงเป็น virtual environment ผ่าน Anaconda / miniconda3 ให้ใช้งานง่าย package ไม่ตีกันครับ
----------------------------------------------------------

# สำหรับการ pull materials จะแนะนำเป็น 
nbgitpuller นะครับ เพื่อสะดวกต่อการ pull และ update content รวมถึงหากเราแก้ notebook แล้ว update เรื่อยๆ นะครับ จะไม่ตีกันอย่างการใช้ git clone ตรงๆ นะครับ
ref: https://jupyterhub.github.io/nbgitpuller/index.html#
***การ install และใช้งานเบื้องต้นมีดังนี้ครับ 
>pip install nbgitpuller
>jupyter lab

จากนั้น กดคลิก url ด้านล่างนี้ เค้าจะ redirect เราไปยัง jupyterlab ที่เราเปิดอยู่ครับ (ถ้า port ไม่ตรง redirect ไม่ได้สามารถแก้จาก link ด้านล่างแล้วคลิก ที่ลิ้งค์อีกครั้งนะครับ)
http://localhost:8888/git-pull?repo=https%3A%2F%2Fgithub.com%2FTChotibut%2Fml-for-physical-scientists&urlpath=lab%2Ftree%2Fml-for-physical-scientists%2FREADME.md&branch=main

https://stackoverflow.com/questions/57843695/jupyter-notebook-gives-error-could-not-open-static-file-on-macos
https://github.com/jupyter/notebook/issues/4810

http://localhost:8888/git-pull?repo=https%3A%2F%2Fgithub.com%2FTChotibut%2Fml-for-physical-scientists&urlpath=lab%2Fworkspaces%2Fauto-8%2Ftree%2Fml-for-physical-scientists%2FREADME.md&branch=main