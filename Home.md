<h1>Butakane Wiki</h1>

![neko_tsukareta1](https://user-images.githubusercontent.com/99577123/184343150-af565533-eac3-4c82-aace-1da97265e9e9.png)

<h2> Source Code depository or Source Code Control </h2>

<h3>GitHub (GitHub desktop)</h3>

![Github](https://user-images.githubusercontent.com/99577123/184364545-34503f80-4e33-48f2-bcd6-1726229dc012.png)

Download : [Click Me !](https://desktop.github.com/)

<h3>Git</h3>

<img src="https://user-images.githubusercontent.com/99577123/184365411-118a4ddc-039f-4dd1-aae7-e65a8720d6ac.png" width="200" height="200" />


Use in PowerShell: `winget install --id Git.Git -e --source winget`

<h2> Cloud for App Deployment </h2>

<img src="https://user-images.githubusercontent.com/99577123/184366400-26fb6c2c-85b2-409c-83ed-00c2d8d78c85.png" width="300" />

<h3> Heroku </h3>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;เป็นบริการคลาวด์แบบ Platform as a Service (Paas) ที่ให้บริการสำหรับนักพัฒนาซอฟต์แวร์ สามารถรองรับภาษาต่างๆ เช่น Java , Python , PHP ,Ruby, Go และ Node.js เป็นต้น โดยนักพัฒนาซอฟต์แวร์ใช้ Heroku ในการ deploy และจัดการแอปพลิชัน เพราะ Heroku มี Add-ons สำหรับเพิ่มเติมบริการอื่นๆ เช่น PostgreSQL, MongoDB, Redis เป็นต้น

### วิธีสมัครใช้งาน Heroku
- ไปที่ [www.heroku.com](http://www.heroku.com/) แล้วกด sign up

![image](https://user-images.githubusercontent.com/99577109/184367518-a5bcfe19-bd4e-4917-b655-fcbb7d472f2d.png)

- กรอกรายละเอียดต่างๆ ให้ครบจากนั้น Create Account
 
![image](https://user-images.githubusercontent.com/99577109/184367791-38650db3-473a-4dd7-ae51-5828d4eba15c.png)

- ตรวจสอบที่ email ที่ใช้สมัคร เพื่อยืนยัน account

![image](https://user-images.githubusercontent.com/99577109/184367848-fba02ef7-861d-4e67-980a-2a2c82092d1f.png)
![image](https://user-images.githubusercontent.com/99577109/184367896-f056b3b0-6f5e-4897-acf4-4e19f210b211.png)

- ตั้งค่ารหัสผ่าน 

![image](https://user-images.githubusercontent.com/99577109/184367932-0a32a0d5-deb5-4e06-97f6-5aafb3a46659.png)

- เสร็จสิ้นการสมัคร สามารถ Deploy project ได้ทันที

![image](https://user-images.githubusercontent.com/99577109/184367990-ee90a664-d65f-43ba-b76c-70ee484ec198.png)


<h2> Development Framework  </h2>
<h3> MERN STACK </h3>
<h4>MongoDB</h4>

เป็น Open Source Database ซึ่งเก็บข้อมูลเป็น JSON (JavaScript Object Notation) การบันทึกค่าใน 1 record จะถูกเรียกว่า Document

![image](https://user-images.githubusercontent.com/99577109/184368654-ff594cee-8445-4529-8d71-a22194808531.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ซึ่งใน Document จะประกอบด้วย _id เปรียบเสมือน Primary Key ของข้อมูล และ ประกอบด้วยข้อมูลของ Document ซึ่งหลายๆ Document จะถูกเก็บอยู่ใน Collection (เปรียบเสมือน Table) ซึ่ง MongoDB เป็นที่นิยมมากในปัจจุบันเนื่องจากใช้งานได้ง่ายและความยืดหยุ่นสูง

<h4>วิธีติดตั้ง MongoDB</h4>
- ไปที่ www.mongodb.com

![image](https://user-images.githubusercontent.com/99577109/184369345-da52462a-faef-4a77-8a50-2fa0b382ea41.png)

- จากนั้นไปที่ Product และเข้าไปที่ Community Server
 
![image](https://user-images.githubusercontent.com/99577109/184369387-fe82c381-7bfe-4723-ac4f-fb2004272852.png)

- เลือก Platform เป็น Windows จากนั้น Download
 
![image](https://user-images.githubusercontent.com/99577109/184369413-ea4daf04-d3fa-407c-aaa3-7fe6b212bef0.png)

- จากนั้นทำการ Download MongoDB Shell โดยเข้าไปที่ Tools

![image](https://user-images.githubusercontent.com/99577109/184369437-1c272ea6-b90e-4b56-b0a0-1fa0701eff45.png)

- เข้าไปที่ MongoDB Shell เลือก Platform Windows แล้ว Download 
 
![image](https://user-images.githubusercontent.com/99577109/184369467-c2a908f7-cad9-437e-b901-05dc8be26b07.png)

- จากนั้นเปิดไฟล์ mongodb-windows-x86_64-6.0.0-signed.msi เพื่อทำการติดตั้ง MongoDB แล้วกด Next

![image](https://user-images.githubusercontent.com/99577109/184369521-7ea14d0f-513e-4ec3-85f6-b5ec6ca32fc1.png)

- Check ตรง **I accept the terms in the License Agreement** แล้วกด Next

![image](https://user-images.githubusercontent.com/99577109/184369566-1143398a-8e98-4361-b1ea-5d29d60d284f.png)

- เลือก Complete

![image](https://user-images.githubusercontent.com/99577109/184369663-c12e6082-1821-40bd-9042-3b599b115871.png)

- เลือก **Run service as Network Service user** แล้วกด Next

![image](https://user-images.githubusercontent.com/99577109/184369686-9fb6b40a-33b7-4d84-81c9-58ddf77d9a36.png)

- จากนั้นกด Next เพื่อติดตั้ง MongoDB Compass

![image](https://user-images.githubusercontent.com/99577109/184369755-19923a43-ec57-48cc-a2c1-ee0c9a1bcbe2.png)

- กด Install 
 
![image](https://user-images.githubusercontent.com/99577109/184369808-6251ae50-c04e-45f7-9358-cd8307e30ad4.png)

- เมื่อติดตั้งเสร็จสิ้นแล้ว กด Finish

![image](https://user-images.githubusercontent.com/99577109/184369837-7cb1a781-da6f-45f0-b9c9-89bcc0b48fca.png)
 
- จากนั้นติดตั้ง MongoDB Shell โดยเปิด mongosh-1.5.4-x64.msi จากนั้นกด Next
 
![image](https://user-images.githubusercontent.com/99577109/184369866-bce62501-da37-468d-a299-6bf92bb90902.png)

- กด Next

![image](https://user-images.githubusercontent.com/99577109/184369897-5c2812e3-0891-4b2c-8c17-bd257bb2c198.png)

- กด Install 

![image](https://user-images.githubusercontent.com/99577109/184369939-456ac740-02dd-4332-a37d-1ddeb20da93e.png)

- เมื่อติดตั้งเสร็จสิ้นแล้ว กด Finish จากนั้นเปิดโปรแกรม MongoDB Compass ที่ติดตั้งแล้วขึ้นมา 

![image](https://user-images.githubusercontent.com/99577109/184370016-1e2837e6-96a0-45fd-a55b-db7d89c49664.png)

- กด Next จนถึงหน้าสุดท้าย 

![image](https://user-images.githubusercontent.com/99577109/184370047-2c584574-1053-442a-a261-7829e03ea23c.png)

- จากนั้นกด Get Started

![image](https://user-images.githubusercontent.com/99577109/184370092-a78b6467-1f2b-4975-ab66-f28fd7847981.png)
 
- จะได้ MongoDB ที่พร้อมใช้งาน 

![image](https://user-images.githubusercontent.com/99577109/184370128-47ca7f81-5934-4870-9e3d-b18a9e84e672.png)

<h4>NodeJS</h4>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;เป็น JavaScript Runtime ที่ทำให้ JavaScript ที่ปกติเขียนอยู่บนเว็บ ในส่วนของ Front End ให้สามารถใช้งานในส่วนของ Back End หรือ server ได้ ซึ่งตัว NodeJS จะถูกเขียนด้วยภาษา JavaScript

<h4>วิธีติดตั้ง NodeJS</h4>
- ไปที่ nodejs.org เเล้วเลือกไปที่ Current แล้ว download

![image](https://user-images.githubusercontent.com/99577109/184372012-b3a326ae-7ee1-4c47-89de-371f35a77cdb.png)

- จากนั้นเปิดไฟล์ที่ download รอสักครู่แล้วกด Next
 
![image](https://user-images.githubusercontent.com/99577109/184372130-288aec2c-c9f5-4264-af66-2d2139f088d9.png)

- กด I accept the terms in the License Agreement แล้วกด Next

![image](https://user-images.githubusercontent.com/99577109/184372169-fda241b5-96bc-441a-a4c4-edb12ba39208.png)

- กด Next 

![image](https://user-images.githubusercontent.com/99577109/184372239-6e65ebb8-a437-4437-b729-3c8122f018f2.png)

- กด Next 

![image](https://user-images.githubusercontent.com/99577109/184372300-4bccb14c-9849-4480-a4da-c75ce0ca6544.png)

- กด Next 

![image](https://user-images.githubusercontent.com/99577109/184372414-443ba998-c341-4830-9b12-d358a7b67179.png)

- กด Install 

![image](https://user-images.githubusercontent.com/99577109/184372482-3205be55-1693-412e-a6cc-a8901acdb7b1.png)

- เมื่อติดตั้งเสร็จสิ้นแล้ว กด Finish

![image](https://user-images.githubusercontent.com/99577109/184372510-d136cbdc-30f6-4ce6-bb1c-a173a3f5354a.png)

<h4>ReactJS</h4>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;เป็น Front End Framework ซึ่งเป็น JavaScript Library ที่ทีม Facebook เป็นคนพัฒนาขึ้นมา และเปิดให้คนทั่วไปนำมาใช้ฟรี ซึ่งเว็บไซต์ในปัจจุบันของ Facebook.com ก็ใช้ React อยู่เช่นกัน
<h4>วิธีติดตั้งและสร้าง Project</h4>
- เปิด Visual Studio Code แล้วไปที่ Folder ที่เราต้องการบันทึกงาน แล้วสร้าง Terminal ใหม่ขึ้นมา 
 
![image](https://user-images.githubusercontent.com/99577109/184372987-7e42d5e1-6765-4f87-90bd-262def233245.png)

- พิมพ์คำสั่ง npm i -g create-react-app

![image](https://user-images.githubusercontent.com/99577109/184373003-7b2488f9-62f0-410e-9aac-109fa45fbbb6.png)

- เมื่อ run คำสั่งเสร็จแล้ว ให้พิมพ์คำสั่ง npx create-react-app project-name เพื่อสร้าง Project

![image](https://user-images.githubusercontent.com/99577109/184373024-0ece01f2-069f-4373-ba73-5dab1d62b23e.png)

- จากนั้นจะได้ folder ที่ชื่อว่า project-name ที่ด้านในเป็น file project ReactJS
 
![image](https://user-images.githubusercontent.com/99577109/184373063-b5a2782a-ce39-42e5-aad6-8a0465ac5fc9.png)

- เมื่อต้องการทดสอบ project ให้พิมพ์คำสั่ง cd project-name ตามด้วย npm start  

![image](https://user-images.githubusercontent.com/99577109/184373083-e80259ec-695e-4886-a868-5461cc0b7043.png)

- จะได้หน้า Web application ของ ReactJS ขึ้นมา 

![image](https://user-images.githubusercontent.com/99577109/184373110-c0fd7eca-f69a-4282-9266-3e867bb9160e.png)

<h4>ExpressJS</h4>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;เป็น Framework ที่รันอยู่บน NodeJS (ถูกสร้างมาเพื่อใช้กับ NodeJS) ซึ่ง ExpressJS จะเป็นตัวที่คอยจัดการกับ Route ให้กับเว็บไซต์ รวมถึง Middleware อื่นๆที่สามารถรันผ่าน ExpressJS ได้
<h4>วิธีติดตั้ง ExpressJS</h4>
- เป็น library ตัวหนึ่งภายใต้ JavaScript ดังนั้นจึงสามารถติดตั้งภายใน project reactJS ที่สร้างขึ้นได้เลย โดยพิมพ์คำสั่ง npm i --save express ที่ terminal ของ project

![image](https://user-images.githubusercontent.com/99577109/184373437-5076238f-0362-4a6c-bca7-63766bff1fbd.png)

<h2> Software Tools and Library </h2>
- Visual Studio Code

![image](https://user-images.githubusercontent.com/99577123/184373659-e4223e76-842c-4971-8dd3-bd2d675b6f2f.png)

