# WeatherFootfall

WeatherFootfall เป็นโปรเจกต์สำหรับการเก็บและวิเคราะห์ข้อมูล **สภาพอากาศ (Weather Data)** และ **การเคลื่อนไหวของผู้คน (Motion/Footfall Data)**  
โดยใช้ฐานข้อมูล MySQL, Flask API และ Jupyter Notebook เพื่อสำรวจความสัมพันธ์ระหว่าง **สภาพอากาศ** และ **จำนวนผู้คน**

---

## 📌 Features
- 🌤 **Weather Data Collection**  
  - ดึงข้อมูลจาก Weather API (`weather-api.yaml`)  
  - เก็บข้อมูล เช่น อุณหภูมิ ความชื้น พิกัด (lat/lon)

- 🚶 **Motion Detection**  
  - ตรวจจับและเก็บข้อมูลการเคลื่อนไหว (`motion.sql`, `Motion_Detection.sql`)  
  - เก็บ timestamp, location, sensor id, และ temp

- 🗄 **Database**  
  - ใช้ MySQL  
  - ตารางหลัก:  
    - `temperature` – ข้อมูลอุณหภูมิรายชั่วโมง  
    - `motion_detection` – ข้อมูลการเคลื่อนไหว  

- ⚡ **Flask REST API**  
  - Endpoints สำหรับอ่าน/เขียนข้อมูล (`controller.py`)  
  - ใช้ DBUtils Connection Pool  

- 📊 **Data Analysis**  
  - EDA & Visualization (`weather_footfall.ipynb`)  
  - วิเคราะห์ความสัมพันธ์ระหว่าง **weather กับ footfall**

---

## ⚙️ Installation

1. Clone repository  
   ```bash
   git clone https://github.com/<your-username>/WeatherFootfall.git
   cd WeatherFootfall
   ```

2. ติดตั้ง dependencies
    ```bash
    pip install -r requirements.txt
    ```

3. Import Database Schema
    ```bash
    mysql -u <user> -p <dbname> < database/motion.sql
    mysql -u <user> -p <dbname> < database/temperature.sql
    mysql -u <user> -p <dbname> < database/Motion_Detection.sql
    ```

4. ตั้งค่า Environment Variables (สร้าง .env)
    ```bash
    DB_HOST=localhost
    DB_USER=root
    DB_PASSWORD=yourpassword
    DB_NAME=weather_api
    ```

---

## ▶️ Usage

1. Run Flask API
    ```bash
    python controller.py
    ```

2. Run Data Analysis
    ```bash
    jupyter notebook weather_footfall.ipynb
    ```
---

## 🔮 Roadmap
 - รวม schema motion.sql และ Motion_Detection.sql เป็น motion_detection เดียว
 - ย้าย DB config ไป .env
 - เพิ่มระบบ Authentication สำหรับ API
 - พัฒนาโมเดล Machine Learning สำหรับการคาดการณ์ footfall

 ---

 ## 👩‍💻 Members

1. 6510545276 Kantapon Hemmadhun
2. 6510545497 Tanapoom Srikaewkheaw

---