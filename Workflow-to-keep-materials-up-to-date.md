----------------------------------------------------------
เราจะใช้ plugin [nbgitpuller](https://jupyterhub.github.io/nbgitpuller/) ในการ pull materials จาก repository นี้ลงบน jupyter ทั้งบน local และ บน jupyterhub ในอนาคตนะครับ

nbgitpuller สร้างขึ้นโดยมี assumption ว่า จะเกิดการแก้ไข ทั้งฝั่ง instructor และ students ไปพร้อมๆ กันโดย instructor update เนื้อหาของคอร์ส และ ผู้เรียน pull notebook มาทั้งเพื่อลองรัน ลองเล่นบน materials โดยตรง หรือเพื่อทำการบ้านเขียน code <br/>
    โดยถ้ามีการ pull materials & homeworks มาใหม่ nbgitpuller จะ merge ให้อัตโนมัติ โดยยึดหลักว่าสิ่งที่ผู้เรียนแก้สำคัญที่สุด จะไม่มีการ merge ทับ

### โดย workflow การ pull materials ตลอดทั้ง course จะเป็น One-click update ดังนี้
1. ติดตั้ง nbgitpuller ด้วยคำสั่ง pip จากนั้นเปิด jupyter lab
```
pip install nbgitpuller
jupyter lab
```
2. เมื่อเปิด jupyter lab หรือ jupyter hub (chics hub) ที่ login แล้ว ให้ click link update ในหน้าแรกของ course ตามภาพด้านล่าง<br/>
    [[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/nbgitpullers.jpg|alt=nbgitpuller|width=1000px]]<br/><br/>
   จากนั้น link จะทำการ pull materials และ redirect ไปยัง jupyter lab หรือ jupyter hub ที่เปิดอยู่<br/><br/>
    [[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/nbgitpullerLoading.png|alt=nbgitpullerLoading|width=500px]]<br/><br/>
   เมื่อ pull เสร็จจะเป็นตามภาพด้านล่า้งในครั้งแรก ด้วยหน้า README ของ repo ใน edit mode<br/><br/>
    [[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/markdownWithoutPreview.png|alt=markdownWithoutPreview|width=600px]]<br/><br/>
4. แก้ setting เกี่ยวกับ Markdown เล็กน้อยเพื่อให้สะดวกในการกด update ในครั้งถัดไป ดังนี้<br/>
   4.1 เลือก Settings -> Advanced Settings Editor <br/><br/>
   [[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/setting1.jpg|alt=setting1|width=800px]] <br/><br/>
   4.2 จากนั้น เลือก Document Manager แก้ไข Setting users ให้ defaultViewers.markdown = "Markdown Preview" แล้วกด save  <br/><br/>
   [[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/setting2.jpg|alt=setting2|width=800px]] <br/><br/>
5. กลับสู่หน้า README.md จะพบว่า เมื่อกดเปิดใหม่ หรือ ทำการ pull ในครั้งใหม่จะเป็น markdown ใน mode Preview ไม่ใช่ editor แล้ว <br/>
   ***หากเราแก้ code การบ้าน หรือ material ซักพัก จนเละแล้ว อยากกลับไปสู่จุดเริ่มต้น ให้ delete file นั้นๆ และกด update link นะครับ
   [[https://github.com/TChotibut/ml-for-physical-scientists/blob/main/images/finish.jpg|alt=finish|width=1000px]] <br/><br/>
6. Happy Jupyting! :))
 

*** สำหรับการสร้าง link nbgitpuller จะมี [link generator](https://jupyterhub.github.io/nbgitpuller/link.html) <br/>
*** ในส่วนท้ายสุด ของ README.md หน้าแรกของ course จะมี extra link ของ Quantum machine learning edX course ของอาจารย์ Peter Wittek ที่มี exercises และ assignments ที่น่าสนใจนะครับ

### Trouble shooting:
1. [Error could not open static file on mac] <br/>
https://stackoverflow.com/questions/57843695/jupyter-notebook-gives-error-could-not-open-static-file-on-macos <br/>
https://github.com/jupyter/notebook/issues/4810
2. [WinError 2] The system cannot find the file specified<br/>
https://github.com/jupyter/notebook/issues/4079
