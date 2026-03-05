📌 Project Overview

Repositori ini berisi script latihan mata kuliah Artificial Intelligence yang mengimplementasikan sistem waypoint pada project 3D menggunakan Unity.

Pada project ini terdapat tiga GameObject utama:
1. Player
2. Point 1
3. Point 2

Sistem waypoint digunakan untuk mengatur pergerakan Player agar dapat berpindah secara otomatis dari Point 1 menuju Point 2 sesuai jalur yang telah ditentukan.
✅ Status: Implementasi waypoint telah berhasil berjalan dengan baik sesuai dengan tujuan praktikum.

⚙️ How It Works
1. Waypoint Setup
Point 1 dan Point 2 berfungsi sebagai target posisi (waypoints) yang akan dituju oleh Player.
2. Movement Logic
Script waypoint mengatur pergerakan Player dengan membaca posisi waypoint yang telah ditentukan. Player akan bergerak secara bertahap menuju target menggunakan perhitungan posisi dan kecepatan tertentu.
3. Target Transition
Setelah Player mencapai Point 1, sistem secara otomatis mengarahkan Player untuk melanjutkan pergerakan ke Point 2.
4. Continuous Execution
Pergerakan dijalankan secara real-time selama game berjalan melalui fungsi update pada Unity.
