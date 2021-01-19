----------------------------------------------------------

## Workflow for keep your content update to date with this repos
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