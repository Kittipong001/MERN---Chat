# MERN Chat Application

แอปพลิเคชันแชทแบบ Real-time ที่พัฒนาด้วย MERN Stack (MongoDB, Express.js, React, Node.js) ร่วมกับ Socket.IO สำหรับการรับส่งข้อความทันที และ Zustand สำหรับการจัดการ State ในส่วนของ Frontend

## ภาพรวมของโปรเจกต์ (Project Overview)

โปรเจกต์นี้แบ่งออกเป็น 2 ส่วนหลักๆ คือ **Frontend (Client)** และ **Backend (Server)** 

### 1. Frontend (`/client`)
ส่วนติดต่อผู้ใช้งาน (User Interface) พัฒนาด้วย React (ผ่าน Vite) 
* **React + Vite**: โครงสร้างหลักของหน้าเว็บ โหลดไวและมีประสิทธิภาพ
* **Zustand (`src/store`)**: ใช้สำหรับจัดการ State ของแอปพลิเคชัน แบ่งเป็น `useAuthStore` (จัดการล็อกอิน/ผู้ใช้), `useChatStore` (จัดการข้อความแชทและ Socket), และ `useThemeStore` (จัดการธีม)
* **Tailwind CSS & DaisyUI**: ใช้ในการตกแต่งหน้าเว็บให้สวยงามด้วย Utility classes และ Component แบบสำเร็จรูป
* **Socket.IO Client**: ตัวรับส่งข้อมูลแบบ Real-time กับเซิร์ฟเวอร์
* **Axios**: ส่ง HTTP Request (เช่น การ Login, Register, ดึงข้อมูลผู้ใช้)

### 2. Backend (`/server`)
ระบบหลังบ้านและฐานข้อมูล 
* **Node.js + Express.js**: สร้าง RESTful API สำหรับการจัดการข้อมูลต่างๆ
* **MongoDB + Mongoose (`src/models`)**: ระบบฐานข้อมูลสำหรับเก็บข้อมูลผู้ใช้งานและข้อความ
* **Socket.IO (`src/lib/socket.js`)**: WebSockets สำหรับทำระบบแชทแบบ Real-time โต้ตอบทันทีระหว่างผู้ใช้งาน
* **Cloudinary**: เข้าใจว่าใช้งานเข้าร่วมด้วยสำหรับการอัปโหลดรูปโปรไฟล์หรือรูปภาพในข้อความแชท
* **JWT (JSON Web Token)**: ระบบจัดการ Security สำหรับควบคุมการเข้าถึงข้อมูล (Authentication & Authorization)

---

## วิธีการติดตั้งและการใช้งาน (Getting Started)

### ข้อกำหนดเบื้องต้น (Prerequisites)
- [Node.js](https://nodejs.org/) (เวอร์ชัน 18 หรือสูงกว่า)
- [MongoDB](https://www.mongodb.com/) (หรือใช้งาน MongoDB Atlas)

### 1. การติดตั้ง (Installation)

1. **โคลนโปรเจกต์และติดตั้ง Backend (Server)**
   เปิด Terminal และเข้าไปที่โฟลเดอร์ `server`
   ```bash
   cd server
   npm install
   ```

2. **ติดตั้ง Frontend (Client)**
   เปิด Terminal ใหม่ และเข้าไปที่โฟลเดอร์ `client`
   ```bash
   cd client
   npm install
   ```

### 2. การตั้งค่า Environment Variables (`.env`)

คุณต้องสร้างไฟล์ `.env` ไว้ในทั้งโฟลเดอร์ `server` และ `client`

#### ไฟล์ `server/.env`
สร้างไฟล์ `server/.env` และตั้งค่าดังนี้:
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
BASE_URL=http://localhost:5173
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

#### ไฟล์ `client/.env`
(ถ้ามีใช้งาน) สร้างไฟล์ `client/.env` สำหรับตั้งค่าตัวแปรของฝั่ง React:
```env
VITE_API_URL=http://localhost:5000/api/v1
```

### 3. การรันโปรเจกต์ (Running the app)

การใช้งานบน Local จำเป็นต้องเปิดทั้ง Server และ Client พร้อมกัน

**เปิด Backend (Server):**
เข้าไปที่โฟลเดอร์ `server`
```bash
cd server
npm run dev
```
*(ถ้าขึ้น Error บน PowerShell ตอนใช้ `npm run dev` ให้รันผ่าน Command Prompt (`cmd`) หรือใช้คำสั่ง `node --watch index.js` แทน)*

**เปิด Frontend (Client):**
เข้าไปที่โฟลเดอร์ `client`
```bash
cd client
npm run dev
```

หลังจากนั้นระบบจะเปิดหน้าเว็บขึ้นมาที่ `http://localhost:5173` (โดยปกติ) และสามารถใช้งาน MERN Chat ได้เลย

---

## 🛠 ฟีเจอร์หลัก (Features)
- สมัครสมาชิก / เข้าสู่ระบบด้วย JWT Authentication
- อัปเดตข้อมูลโปรไฟล์ส่วนตัว
- ผู้ใช้ที่ออนไลน์จะแสดงสเตตัสเป้น Online (Real-time Online/Offline status)
- ส่งและรับข้อความหากันแบบ Real-time โดยใช้เทคโนโลยี Socket.IO
- รองรับระบบ Theme (เปลี่ยนสี Dark/Light ฯลฯ) ผ่าน Zustand + DaisyUI

---

## 🛠 ขั้นตอนการพัฒนาแอปพลิเคชัน (How It Was Built)

สำหรับผู้ที่ต้องการศึกษาว่าโปรเจกต์นี้ถูกสร้างขึ้นมาได้อย่างไร นี่คือลำดับขั้นตอนหลักๆ ในการสร้าง MERN Chat Application:

### ขั้นที่ 1: การวางโครงสร้างโปรเจกต์ (Project Setup)
1. **สร้างโฟลเดอร์ Backend:** เริ่มต้นโปรเจกต์ Node.js ด้วย `npm init` หรือ `npm init -y`
2. **ติดตั้ง Dependencies สำคัญฝั่ง Server:** เช่น `express`, `mongoose` (สำหรับ MongoDB), `dotenv` (สำหรับซ่อนตัวแปรระบบ), `cors`, `socket.io`
3. **สร้างโฟลเดอร์ Frontend:** สร้างโปรเจกต์ React.js ผ่าน Vite ด้วยตำสั่ง `npm create vite@latest` หรือ `npx create-vite`
4. **ติดตั้ง Dependencies ฝั่ง Client:** เช่น `axios`, `react-router-dom`, `zustand`, `socket.io-client`, `tailwindcss` และ `daisyui`

### ขั้นที่ 2: การพัฒนา Backend (Server & Database)
1. **เชื่อมต่อฐานข้อมูล (MongoDB):** สร้างไฟล์เชื่อมต่อ Mongoose เข้ากับ MongoDB URI
2. **สร้าง Schema (Models):** ออกแบบโครงสร้างข้อมูล 
   - `User`: เก็บชื่อ, อีเมล, รหัสผ่าน (ที่เข้ารหัสด้วย `bcryptjs`), รูปโปรไฟล์
   - `Message`: เก็บไอดีคนส่ง (`senderId`), ไอดีคนรับ (`receiverId`), ข้อความ (`text`), รูปภาพ (`image`)
3. **สร้างระบบ Authentication (Controllers & Routes):**
   - API สำหรับ สมัครสมาชิก (`/register`), เข้าสู่ระบบ (`/login`), ออกจากระบบ (`/logout`)
   - สร้างระบบความปลอดภัยด้วยการใช้ **JWT (JSON Web Token)** และเก็บเป็น HTTP-Only Cookie เพื่อป้องกันการขโมย Token
4. **สร้างระบบจัดการข้อความ (Messaging/Chat):**
   - ดึงรายชื่อผู้ติดต่อที่สามารถแชทด้วยได้
   - ดึงประวัติข้อความของคู่สนทนานั้นๆ
   - ส่งข้อความใหม่ และอัปโหลดรูปภาพผ่าน **Cloudinary**

### ขั้นที่ 3: การเชื่อมต่อ Real-time ด้วย Socket.IO
1. **ฝั่ง Server (`lib/socket.js`):**
   - นำ `http.createServer` มาครอบ Express App เพื่อให้รองรับ WebSockets
   - กำหนด `new Server(server, { cors: ... })` เพื่อรับการเชื่อมต่อจาก Frontend
   - เก็บรายชื่อและ `socket.id` ของผู้ใช้ที่ออนไลน์ไว้ใน `userSocketMap`
   - สร้าง Event ส่งสัญญาณให้ผู้ใช้งานทุกคนรู้ว่าใครออนไลน์บ้าง (`getOnlineUsers`)
   - เมื่อมีการส่งข้อความใน Controller ให้นำ `socket.id` ของคนรับมายิง Event ส่งข้อความ (`io.to(...).emit("newMessage", data)`)
2. **ฝั่ง Client (`useChatStore.js` / `useAuthStore.js`):**
   - เมื่อผู้ใช้ Login สำเร็จ -> ใช้ `io(URL)` เพื่อสร้างการเชื่อมต่อไปยัง Server
   - เมื่อคลิกเปิดแชทกับเพื่อน -> สั่ง `socket.on("newMessage", ...)` รอรับข้อความใหม่ตลอดเวลา
   - เมื่อเพื่อนส่งข้อความมาปุ๊บ -> Zustand State จะอัปเดตและแสดงข้อความบนหน้าจบทันทีโดยไม่ต้อง Refresh หน้าเว็บ

### ขั้นที่ 4: การพัฒนา Frontend (UI & State Management)
1. **Zustand Stores:**
   - สร้าง Store แยกเพื่อความสะอาดของโค้ด (`useAuthStore` สำหรับล็อกอิน, `useChatStore` สำหรับแชท, `useThemeStore` สำหรับระบบธีม)
2. **สร้าง UI Components ด้วย DaisyUI:**
   - ออกแบบหน้า Login, Register, Profile, และ Chat Layout (มี Sidebar รายชื่อผู้ใช้ และ Chat Container แสดงข้อความ)
3. **การจัดการสเตตัสและการแจ้งเตือน (Notification & UX):**
   - ใช้ Skeletons ระหว่างที่ข้อมูลกำลังโหลด (Loading state)
   - ใช้ `react-hot-toast` เพื่อแสดงการแจ้งเตือน Error หรือ Success (เช่น "เข้าสู่ระบบสำเร็จ" หรือ "เชื่อมต่อเซิร์ฟเวอร์ไม่ได้")
   - ใช้ `useEffect` และ `useRef` ในการเลื่อน (Scroll) แชทลงมาล่างสุดอัตโนมัติเมื่อมีข้อความใหม่
