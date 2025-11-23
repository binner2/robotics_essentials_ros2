# 🤖 Robotics & ROS 2 Essentials - Proje Dokümantasyonu

## 📋 Genel Bakış

**Robotics & ROS 2 Essentials**, ROS 2 (Robot Operating System 2) kullanarak temel robotik becerilerini öğretmek için tasarlanmış açık kaynaklı, kapsamlı bir eğitim materyali deposudur. Bu proje, University of Eastern Finland (UEF) ve Henki Robotics işbirliğiyle geliştirilmiş olup, 2024 yılı "Robotics & XR" yüksek lisans dersi için hazırlanmıştır.

### 🎯 Projenin Amacı

Bu repo, öğrencilere ve robotik meraklılarına:
- ROS 2 framework'ünü öğretmek
- Gazebo simülasyon ortamında pratik deneyim kazandırmak
- Otonom navigasyon ve haritalama becerilerini geliştirmek
- Docker teknolojisiyle izole geliştirme ortamı sağlamak
- Python ile robotik yazılım geliştirme yeteneklerini artırmak

### 🌟 Temel Özellikler

- ✅ **Ön Bilgi Gerektirmez**: ROS 2 veya Docker deneyimi gerektirmez
- 🐳 **Docker Tabanlı**: Tüm bağımlılıklar konteyner içinde, kurulum gerektirmez
- 🎮 **Simülasyon Odaklı**: Gazebo ile güçlü 3D robot simülasyonu
- 🐍 **Python Kodlama**: Tüm pratik egzersizler Python ile yapılır
- 🤖 **Gerçek Robot**: Ekumen'in açık kaynaklı Andino robotu kullanılır
- 📚 **Kapsamlı Materyaller**: Egzersizler, ders slaytları ve belgeler

---

## 📁 Proje Klasör Yapısı

```
robotics_essentials_ros2/
│
├── 📂 0-setup/                          # Kurulum ve başlangıç
├── 📂 1-ros_2_introduction/             # ROS 2'ye giriş
├── 📂 2-slam_and_navigation_demo/       # SLAM ve navigasyon demosu
├── 📂 3-create_ros_2_package/           # ROS 2 paketi oluşturma
├── 📂 4-robot_odometry/                 # Robot odometrisi
├── 📂 5-path_planning/                  # Yol planlama
│
├── 📂 docker/                           # Docker konfigürasyonları
│   ├── docker-compose.yaml              # Docker Compose dosyası
│   ├── Dockerfile                       # Container imaj tanımı
│   └── andino_requirements.txt          # Gerekli paketler listesi
│
├── 📂 packages/                         # Özel ROS 2 paketleri
│   ├── custom_nav2_planner/             # Özel Nav2 planlayıcı eklentisi
│   └── create_plan_msgs/                # Yol planlama mesaj tanımları
│
├── 📂 lecture_slides/                   # Ders slaytları
│   ├── theme_1_robotics_in_society/     # Robotik ve toplum
│   ├── theme_2_robotics_applications/   # Robotik uygulamalar
│   ├── theme_3_robot_control_theory/    # Robot kontrol teorisi
│   ├── theme_4_navigation/              # Navigasyon
│   ├── theme_5_robotics_ai/             # Robotik ve yapay zeka
│   └── theme_6_xr_applications_robotics/# XR uygulamaları
│
├── 📂 images/                           # Proje görselleri
└── 📄 README.md                         # Ana README dosyası
```

---

## 📚 Egzersiz Modülleri Detaylı Analizi

### 📦 Modül 0: Setup (Kurulum)

**Dosya Konumu**: `0-setup/`

#### 🎯 Amaç
Öğrencilerin geliştirme ortamını hazırlamasını ve ilk simülasyonu başarıyla çalıştırmasını sağlamak.

#### 📖 İçerik
- **Docker Kurulumu**: Detaylı Docker ve Docker Compose kurulum adımları
- **Sistem Gereksinimleri**: Ubuntu 22.04, x64 işlemci mimarisi
- **Apple Silicon Desteği**: UTM kullanarak macOS'ta Ubuntu kurulum kılavuzu
- **USB Stick Kurulumu**: Taşınabilir Ubuntu geliştirme ortamı oluşturma
- **NVIDIA GPU Desteği**: NVIDIA Container Toolkit kurulumu (opsiyonel)
- **İlk Simülasyon**: Andino robotunun Gazebo'da çalıştırılması

#### 🔑 Önemli Dosyalar
- `README.md`: Ana kurulum kılavuzu
- `Docker Cheat Sheet.md`: Docker komutları referansı
- `apple_silicon_UTM_installation_steps.md`: macOS kullanıcıları için
- `USB_stick_instructions.md`: USB'den çalışan Ubuntu oluşturma

#### 💡 Öğrenilen Kavramlar
- Docker ve konteynerizasyon temelleri
- Gazebo simülatörü
- ROS 2 workspace yapısı

---

### 🚀 Modül 1: ROS 2 Introduction (ROS 2'ye Giriş)

**Dosya Konumu**: `1-ros_2_introduction/`

#### 🎯 Amaç
ROS 2'nin temel yapı taşlarını öğretmek ve simülasyon araçlarıyla tanıştırmak.

#### 📖 İçerik

##### **Temel Kavramlar**
- **ROS 2**: Açık kaynaklı robot yazılım framework'ü
- **Gazebo**: 3D fizik tabanlı simülasyon ortamı
- **RViz**: ROS 2 veri görselleştirme aracı
- **Andino Robot**: Eğitim amaçlı açık kaynaklı mobil robot

##### **ROS 2 Topics (Konular)**
- Publisher/Subscriber mimarisi
- Topic listesi görüntüleme (`ros2 topic list`)
- Topic'lerden veri okuma (`ros2 topic echo`)
- Topic'lere veri gönderme (`ros2 topic pub`)
- `/cmd_vel`: Robot hareket kontrolü
- `/scan`: LiDAR sensör verisi
- `/image_raw`: Kamera görüntüleri

##### **TF Frames (Koordinat Dönüşümleri)**
- **map**: Global referans koordinat sistemi
- **odom**: Odometri koordinat sistemi
- **base_footprint**: Robot taban izdüşümü
- **base_link**: Robot ana gövdesi
- **laser_link**: Lazer sensör konumu

#### 📝 Pratik Egzersizler
1. Gazebo'da robot kontrolü (teleoperasyon)
2. `/scan` topic'inden LiDAR verisi okuma
3. `/cmd_vel` ile robotu hareket ettirme
4. Robotu yerinde döndürme (angular velocity)
5. RViz'de kamera görüntüsü ekleme
6. TF frame'lerini görselleştirme

#### 💡 Öğrenilen Kavramlar
- ROS 2 topic sistemi
- Publish/Subscribe modeli
- Koordinat dönüşümleri (TF)
- Twist mesajları (linear/angular velocity)
- RViz görselleştirme

---

### 🗺️ Modül 2: SLAM and Navigation Demo

**Dosya Konumu**: `2-slam_and_navigation_demo/`

#### 🎯 Amaç
SLAM (Simultaneous Localization and Mapping) ve otonom navigasyon konularını demo ile tanıtmak.

#### 📖 İçerik

##### **Temel Teknolojiler**
1. **Slam-toolbox**
   - 2D SLAM çözümü
   - Online (gerçek zamanlı) haritalama
   - Loop closure (döngü kapatma)
   - Yaşam boyu haritalama desteği

2. **Nav2 (Navigation2)**
   - Otonom navigasyon framework'ü
   - Yol planlama (path planning)
   - Yol takibi (path following)
   - Engel önleme (obstacle avoidance)
   - Modüler mimari

3. **AMCL (Adaptive Monte Carlo Localization)**
   - Parçacık filtresi tabanlı lokalizasyon
   - Bilinen haritada robot konumunu belirleme
   - LiDAR verisi kullanımı

##### **Pratik Uygulamalar**
1. **Haritalama (Mapping)**
   - slam-toolbox ile gerçek zamanlı haritalama
   - Robotu teleop ile ortamda gezdirme
   - 2D harita oluşturma
   - Haritayı kaydetme (`map_saver_cli`)

2. **Otonom Navigasyon**
   - Nav2 başlatma
   - Özel harita yükleme (ROS service ile)
   - 2D Pose Estimate verme
   - Nav2 Goal belirleme
   - Otonom hareket izleme

##### **ROS 2 Services (Servisler)**
- Request/Response modeli
- `/map_server/load_map`: Harita yükleme servisi
- Service listesi (`ros2 service list`)
- Service çağırma (`ros2 service call`)

#### 💡 Öğrenilen Kavramlar
- SLAM algoritmaları
- Harita oluşturma ve kaydetme
- Otonom navigasyon
- ROS 2 services
- AMCL lokalizasyon
- Nav2 mimarisi

---

### 📦 Modül 3: Create ROS 2 Package

**Dosya Konumu**: `3-create_ros_2_package/`

#### 🎯 Amaç
Öğrencilere kendi ROS 2 Python paketlerini nasıl oluşturacaklarını öğretmek.

#### 📖 İçerik

##### **Paket Oluşturma**
- **Turtle Nest**: GUI tabanlı paket oluşturma aracı
- Paket adı: `ros2_exercises`
- Python tabanlı paket
- İlk node: `odometry_publisher`

##### **ROS 2 Workspace**
- `exercises_ws/src`: Paketlerin saklandığı yer
- Docker volume mount ile senkronizasyon
- Host ve container arasında paylaşım

##### **Build ve Source**
```bash
cd /home/user/exercises_ws/
colcon build --symlink-install
source install/setup.bash
```
- **colcon**: ROS 2 build sistemi
- **--symlink-install**: Python kod değişikliklerinde rebuild gerektirmez
- **source**: ROS ortamını aktif etme

##### **Paket Yapısı**
```
ros2_exercises/
├── ros2_exercises/              # Python kodları
│   ├── __init__.py
│   └── odometry_publisher.py    # Ana node
├── setup.py                     # Python kurulum dosyası
├── package.xml                  # ROS paket metadata
└── resource/                    # Paket kaynakları
```

##### **setup.py**
- Node giriş noktaları (entry points)
- Paket bağımlılıkları
- Maintainer bilgileri

##### **package.xml**
- Paket metadatası
- ROS bağımlılıkları
- Lisans bilgisi
- Maintainer ve açıklama

##### **Python Node Yapısı**
- rclpy import
- Node sınıfı (class inheritance)
- `__init__` fonksiyonu
- `main` fonksiyonu
- `rclpy.spin()`: Node'u aktif tutma

#### 💡 Öğrenilen Kavramlar
- ROS 2 paket yapısı
- colcon build sistemi
- Python node anatomisi
- package.xml ve setup.py
- ROS 2 workspace organizasyonu

---

### 🧮 Modül 4: Robot Odometry

**Dosya Konumu**: `4-robot_odometry/`

#### 🎯 Amaç
Tekerlek sensörlerinden robot odometrisini hesaplamayı öğretmek.

#### 📖 İçerik

##### **Odometri Nedir?**
Robot odometrisi, robotun zaman içinde pozisyon ve yönelimini tahmin etme tekniğidir. Mobil robotikta lokalizasyon, haritalama ve navigasyon için temeldir.

##### **Odometri Türleri**
1. **Wheel Odometry**: Tekerlek encoder verisi
2. **Visual Odometry**: Kamera/derinlik sensörleri
3. **Inertial Odometry**: IMU sensörleri
4. **Sensor Fusion**: Birden fazla sensör kombinasyonu

##### **Matematiksel Model**

Andino robot parametreleri:
- Tekerlek ayrımı: 0.137 m
- Tekerlek yarıçapı: 0.033 m

**Formüller**:
```
v_left = left_wheel_angular_vel × wheel_radius
v_right = right_wheel_angular_vel × wheel_radius

linear_velocity = (v_right + v_left) / 2.0
angular_velocity = (v_right - v_left) / wheel_separation

delta_x = linear_velocity × cos(theta) × dt
delta_y = linear_velocity × sin(theta) × dt
delta_theta = angular_velocity × dt

x += delta_x
y += delta_y
theta += delta_theta
```

##### **Pratik Uygulama**
- `/joint_states` topic'inden tekerlek hızlarını okuma
- Zaman delta hesaplama
- Açısal hızları lineer hıza dönüştürme
- Robot pozisyonu güncelleme
- Odometry mesajı yayınlama (`/robot_odometry`)
- Quaternion dönüşümü (euler to quaternion)

##### **Görselleştirme**
- Matplotlib ile yol görselleştirme
- PathVisualizer sınıfı
- Gerçek zamanlı pozisyon takibi
- Odometri hatasını gözlemleme

#### 📝 TODO Listesi
1. `/joint_states` topic'ine subscribe olma
2. Sol ve sağ tekerlek hızlarını okuma
3. Delta time hesaplama
4. Lineer ve açısal hız hesaplama
5. Pozisyon güncelleme (x, y, theta)
6. Odometry mesajı oluşturma
7. Frame ID'leri ayarlama (odom → base_link)
8. Quaternion dönüşümü
9. Odometry yayınlama

#### 💡 Öğrenilen Kavramlar
- Robot kinematik modeli
- Diferansiyel sürüş (differential drive)
- Odometri hesaplama
- ROS mesaj oluşturma
- Subscriber/Publisher implementasyonu
- Koordinat dönüşümleri
- Odometri drift ve hata kaynakları

---

### 🛣️ Modül 5: Path Planning (Yol Planlama)

**Dosya Konumu**: `5-path_planning/`

#### 🎯 Amaç
Yol planlama algoritmalarını ve Nav2 entegrasyonunu öğretmek. Basit bir "Straight Line Planner" (Düz Çizgi Planlayıcısı) implementasyonu.

#### 📖 İçerik

##### **Temel Kavramlar**

1. **Static Map (Statik Harita)**
   - 2D grid tabanlı ortam temsili
   - Her hücre: boş, dolu veya bilinmiyor
   - Global navigasyon planlaması için

2. **Global Costmap**
   - Tüm bilinen ortamı temsil eder
   - Engelleri ve boş alanları vurgular
   - Üst seviye yol planlaması

3. **Local Costmap**
   - Robot çevresindeki yakın alan
   - Dinamik güncellemeler
   - Beklenmeyen engellere tepki

4. **Path Planner (Yol Planlayıcı)**
   - Başlangıç → hedef arası yol hesaplama
   - Global costmap kullanımı
   - "Global Plan" üretimi
   - Algoritmalar: A*, Dijkstra, RRT, vb.

5. **Controller (Kontrolcü)**
   - Planlanan yolu düşük seviyeli komutlara çevirme
   - Hız ve yön komutları
   - Gerçek zamanlı kontrol

6. **Behavior Trees (Davranış Ağaçları)**
   - Robot karar verme mekanizması
   - Hiyerarşik eylem yapısı
   - Yeniden planlama, kurtarma davranışları

##### **Nav2 Entegrasyonu**

**Launch File**: `andino_gz.launch.py`
- Nav2 bringup çağrısı
- Tüm navigasyon node'larını başlatır

**Parameter File**: `nav2_params.yaml`
- planner_server parametreleri
- controller_server parametreleri
- AMCL parametreleri
- Costmap konfigürasyonları

##### **Custom Planner Mimarisi**

Proje, öğrencilerin Python ile planner yazabilmesi için özel bir sistem içerir:

1. **C++ Plugin**: `custom_nav2_planner.cpp`
   - Nav2 GlobalPlanner plugin interface implementasyonu
   - ROS service çağrısı yapar: `/create_plan`
   - Python node'dan plan alır

2. **ROS Service**: `CreatePlan.srv`
   ```
   geometry_msgs/PoseStamped start
   geometry_msgs/PoseStamped goal
   ---
   nav_msgs/Path path
   ```

3. **Python Node**: `path_planner_node.py`
   - Service server oluşturur
   - Start ve goal pozisyonlarını alır
   - Path hesaplar ve döndürür

##### **Straight Line Planner Implementasyonu**

**Algoritma**:
1. Başlangıç ve hedef pozisyonlarını al
2. İki nokta arası koordinatları interpolate et (0.1m aralıklarla)
3. Her interpolate nokta için PoseStamped mesajı oluştur
4. Tüm noktaları Path mesajına ekle
5. Path'i service response olarak döndür

**Özellikler**:
- Engelleri dikkate almaz (basit demo)
- Euclidean mesafe hesabı
- Lineer interpolasyon
- Nav2 ile tam entegrasyon

##### **Pratik Adımlar**
1. `nav2_params.yaml` düzenleme
2. Planner'ı `CustomPlanner` olarak değiştirme
3. `ros2_ws` rebuild ve source
4. Yeni Python paketi oluşturma: `path_planner_example`
5. `path_planner_node.py` implementasyonu
6. Service callback yazma
7. Koordinat interpolasyonu
8. PoseStamped mesajları oluşturma
9. Test ve görselleştirme

#### 💡 Öğrenilen Kavramlar
- Path planning algoritmaları
- Nav2 mimarisi
- Plugin sistemi
- ROS services (server implementasyonu)
- Costmap kavramları
- Global vs Local planlama
- Behavior trees
- C++ - Python entegrasyonu
- Nav2 parametrizasyonu

---

## 🔧 Docker ve Geliştirme Ortamı

### 📦 Docker Yapısı

**Dosya Konumu**: `docker/`

#### docker-compose.yaml Analizi

```yaml
services:
  robotics_essentials_ros2:
    image: robotics_essentials_ros2
    container_name: robotics_essentials_ros2
    network_mode: host          # Host ağ erişimi
    privileged: true            # Tam sistem erişimi
    volumes:
      - $HOME/exercises_ws/src:/home/user/exercises_ws/src  # Kod paylaşımı
      - /tmp/.X11-unix:/tmp/.X11-unix                       # GUI desteği
    environment:
      - DISPLAY                  # X11 ekran yönlendirmesi
      - QT_X11_NO_MITSHM=1      # Qt uyumluluk
      - ROS_DOMAIN_ID=42        # ROS 2 network izolasyonu
```

#### Temel Özellikler
- **Base Image**: ROS 2 Humble + Ubuntu 22.04
- **Grafik Desteği**: X11 forwarding ile Gazebo ve RViz
- **Volume Mount**: Host-container kod senkronizasyonu
- **Network Mode**: Host ağ ile kolay erişim
- **Privileged**: USB cihazlar ve donanım erişimi için

#### andino_requirements.txt

Kurulu paketler:
- ROS 2 Humble base
- `andino-description`: Robot URDF modeli
- `andino-slam`: SLAM entegrasyonu
- `nav2-bringup`: Navigasyon stack
- Python 3 ve pip
- Development tools (git, gdb, nano, tmux)
- Joystick desteği

---

## 🎁 Özel ROS 2 Paketleri

### 1️⃣ custom_nav2_planner

**Dosya Konumu**: `packages/custom_nav2_planner/`

#### 🎯 Amaç
Python ile yol planlayıcı yazılabilmesi için Nav2 plugin köprüsü.

#### 📂 Yapı
```
custom_nav2_planner/
├── src/
│   └── custom_nav2_planner.cpp     # Ana plugin kodu
├── include/
│   └── custom_nav2_planner/
│       └── custom_nav2_planner.hpp # Header dosyası
├── global_planner_plugin.xml        # Plugin tanımı
├── CMakeLists.txt                   # Build konfigürasyonu
└── package.xml                      # Paket metadata
```

#### 🔧 Teknik Detaylar

**Plugin Interface**: `nav2_core::GlobalPlanner`

**Önemli Metodlar**:
- `configure()`: Plugin başlatma
- `createPlan()`: Yol hesaplama (ana fonksiyon)
- `cleanup()`: Temizlik
- `activate()` / `deactivate()`: Yaşam döngüsü

**Çalışma Mantığı**:
1. Nav2'den `createPlan()` çağrısı gelir
2. Start ve goal pose'ları alır
3. ROS service client oluşturur: `/create_plan`
4. Python node'a service request gönderir
5. 1 saniye timeout ile yanıt bekler
6. Gelen path'i Nav2'ye döndürür

**Lisans**: BSD-3-Clause
**Orijinal Kaynak**: nav2 straight_line_planner

#### 🔗 Bağımlılıklar
- nav2_core
- nav2_costmap_2d
- nav2_util
- pluginlib
- create_plan_msgs (custom)

---

### 2️⃣ create_plan_msgs

**Dosya Konumu**: `packages/create_plan_msgs/`

#### 🎯 Amaç
Custom planner için service mesaj tanımları.

#### 📂 Yapı
```
create_plan_msgs/
├── srv/
│   └── CreatePlan.srv              # Service tanımı
├── CMakeLists.txt
└── package.xml
```

#### 📝 Service Tanımı: CreatePlan.srv

**Request (İstek)**:
```
geometry_msgs/PoseStamped start     # Başlangıç pozisyonu
geometry_msgs/PoseStamped goal      # Hedef pozisyonu
```

**Response (Yanıt)**:
```
nav_msgs/Path path                  # Hesaplanan yol
```

#### 🔧 Teknik Detaylar
- **Package Type**: ament_cmake
- **Generator**: rosidl_default_generators
- **Interface Package**: Otomatik C++, Python binding'leri
- **Bağımlılıklar**: geometry_msgs, nav_msgs

---

## 📖 Ders Slaytları (Lecture Slides)

**Dosya Konumu**: `lecture_slides/`

### Tema 1: Robotics in Society (Robotik ve Toplum)
- Robotların toplumsal etkisi
- Etik ve yasal konular
- Robotların günlük hayattaki yeri

### Tema 2: Robotics Applications (Robotik Uygulamalar)
- Endüstriyel robotlar
- Servis robotları
- Medikal robotik
- Tarım ve lojistik

### Tema 3: Robot Control Theory (Robot Kontrol Teorisi)
- Kinematik ve dinamik
- PID kontrolü
- Durum uzayı kontrolü
- Sensör füzyonu

### Tema 4: Navigation (Navigasyon)
- Lokalizasyon algoritmaları
- SLAM teknikleri
- Path planning
- Obstacle avoidance

### Tema 5: Robotics & AI (Robotik ve Yapay Zeka)
- Makine öğrenmesi entegrasyonu
- Computer vision
- Pekiştirmeli öğrenme
- Karar verme sistemleri

### Tema 6: XR Applications in Robotics (Robotik'te XR Uygulamaları)
- Sanal gerçeklik simülasyonu
- Artırılmış gerçeklik arayüzler
- Teleoperation
- Digital twins

---

## 🛠️ Kullanılan Teknolojiler ve Araçlar

### 🤖 Robotik Framework ve Araçlar

| Teknoloji | Versiyon | Açıklama |
|-----------|----------|----------|
| **ROS 2** | Humble Hawksbill | Robot Operating System 2, yeni nesil robotik framework |
| **Gazebo** | Latest | 3D fizik tabanlı robot simülatörü |
| **RViz** | ROS 2 Humble | 3D veri görselleştirme aracı |
| **Nav2** | Latest | Navigation2 stack, otonom navigasyon |
| **slam_toolbox** | Latest | ROS 2 SLAM implementasyonu |
| **AMCL** | Nav2 built-in | Adaptive Monte Carlo Localization |

### 🐳 Konteynerizasyon

| Teknoloji | Açıklama |
|-----------|----------|
| **Docker** | Konteyner platformu |
| **Docker Compose** | Multi-container orkestrasyon |
| **X11 Forwarding** | GUI uygulamaları için |

### 🐍 Programlama

| Dil | Kullanım Alanı |
|-----|---------------|
| **Python 3** | Tüm pratik egzersizler, ROS nodes |
| **C++** | Custom Nav2 plugin |
| **CMake** | C++ paket build sistemi |

### 📦 Python Kütüphaneleri

- **rclpy**: ROS 2 Python client library
- **nav2_simple_commander**: Nav2 Python API
- **tf_transformations**: Koordinat dönüşümleri
- **matplotlib**: Veri görselleştirme

### 🔧 Geliştirme Araçları

- **colcon**: ROS 2 build tool
- **Turtle Nest**: GUI paket oluşturma aracı
- **PyCharm**: Önerilen Python IDE
- **nano/vim**: Terminal metin editörleri

---

## 📊 Proje İstatistikleri

### 📁 İçerik Özeti
- **Egzersiz Modülleri**: 6 adet (0-5)
- **Ders Temaları**: 6 adet
- **Özel ROS 2 Paketleri**: 2 adet
- **Markdown Dokümantasyonu**: 10+ dosya
- **Docker Konfigürasyonları**: 3 dosya

### 🎓 Öğrenme Hedefleri
1. ✅ Docker ve konteynerizasyon
2. ✅ ROS 2 temel kavramları (topics, services, nodes)
3. ✅ Gazebo simülasyon
4. ✅ RViz görselleştirme
5. ✅ SLAM ve haritalama
6. ✅ Otonom navigasyon (Nav2)
7. ✅ ROS 2 paket oluşturma
8. ✅ Python node geliştirme
9. ✅ Robot kinematik ve odometri
10. ✅ Path planning algoritmaları
11. ✅ C++ - Python entegrasyonu
12. ✅ Plugin sistemi

### 🎯 Hedef Kitle
- Robotik öğrencileri (lisans/yüksek lisans)
- Robotik meraklıları ve hobiciler
- ROS 2 öğrenmek isteyenler
- Otonom navigasyon öğrenmek isteyenler

---

## 🚀 Hızlı Başlangıç Rehberi

### 1. Ön Gereksinimler
```bash
# Ubuntu 22.04 (önerilir)
# Docker kurulu olmalı
# Git kurulu olmalı
```

### 2. Repo Klonlama
```bash
git clone https://github.com/henki-robotics/robotics_essentials_ros2.git
cd robotics_essentials_ros2
```

### 3. Workspace Oluşturma
```bash
mkdir -p $HOME/exercises_ws/src
```

### 4. Docker Başlatma
```bash
xhost +
cd robotics_essentials_ros2/docker/
docker compose up
```

### 5. Container'a Bağlanma
```bash
# Yeni terminal
docker exec -it robotics_essentials_ros2 bash
```

### 6. İlk Simülasyon
```bash
# Container içinde
ros2 launch andino_gz andino_gz.launch.py
```

---

## 🎓 Öğrenme Yolu Önerisi

### Başlangıç Seviyesi (1-2 hafta)
1. ✅ Modül 0: Setup ve Docker
2. ✅ Modül 1: ROS 2 giriş, topics, TF
3. ✅ Modül 2: SLAM ve navigasyon demo (sadece izle)
4. 📚 Tema 1-2 slaytları

### Orta Seviye (2-3 hafta)
5. ✅ Modül 3: ROS 2 paketi oluşturma
6. ✅ Modül 4: Odometry implementasyonu
7. ✅ Modül 2: SLAM ve navigasyon (detaylı)
8. 📚 Tema 3-4 slaytları

### İleri Seviye (2-3 hafta)
9. ✅ Modül 5: Path planning
10. 💡 Kendi path planning algoritmanı yaz (A*, Dijkstra)
11. 💡 Kendi controller'ını yaz
12. 📚 Tema 5-6 slaytları

### Proje Geliştirme (opsiyonel)
- Kendi robotunu simüle et
- Multi-robot sistemler
- Vision entegrasyonu
- AI/ML entegrasyonu

---

## 🤝 Katkıda Bulunma

### Nasıl Katkıda Bulunulur?
1. **Issue Açma**: Hata veya öneri bildirimi
2. **Pull Request**: Düzeltme veya iyileştirme
3. **Dokümantasyon**: Çeviri veya açıklama ekleme
4. **Egzersiz Önerileri**: Yeni modül fikirleri

### Katkıda Bulunma Kuralları
- Kod standartlarına uyum (PEP8 for Python)
- Açıklayıcı commit mesajları
- Test edilmiş kod
- Dokümantasyon güncellemeleri

---

## 👥 Proje Ekibi

### 🎓 Akademik Partner
**University of Eastern Finland (UEF)**
- **Koordinatör**: Prof. Dr. Ilkka Jormanainen
- **Destek**: Md Sajib Pramanic, Haris Mashood

### 🤖 Endüstri Partneri
**Henki Robotics Oy**
- **Kurucu & Ana Geliştirici**: Janne Karttunen
- **Kurucu & Ana Geliştirici**: George-Cosmin Porusniuc

### 🙏 Teşekkürler
Bu proje, "Robotics & XR" dersi kapsamında 2024-2025 akademik yılında UEF'de geliştirilmiştir.

---

## 📜 Lisans ve Telif Hakları

### Proje Lisansı
Bu repository çeşitli lisanslar içerir:
- **Eğitim Materyalleri**: Açık kullanım
- **custom_nav2_planner**: BSD-3-Clause (nav2'den türetilmiş)
- **create_plan_msgs**: Apache-2.0
- **Andino Robot**: Ekumen OS lisansı

### Telif Hakları
- © 2024-2025 Henki Robotics Oy
- © 2024-2025 University of Eastern Finland
- Original nav2 code: © 2020 Shivang Patel

---

## 🔗 Faydalı Bağlantılar

### Resmi Dokümantasyonlar
- [ROS 2 Humble Docs](https://docs.ros.org/en/humble/)
- [Gazebo Docs](https://gazebosim.org/docs)
- [Nav2 Documentation](https://navigation.ros.org/)
- [slam_toolbox](https://github.com/SteveMacenski/slam_toolbox)

### Proje Bağlantıları
- [GitHub Repository](https://github.com/henki-robotics/robotics_essentials_ros2)
- [Andino Robot](https://github.com/Ekumen-OS/andino)
- [Andino Gazebo](https://github.com/Ekumen-OS/andino_gz)
- [Henki Robotics](https://henkirobotics.com/)
- [UEF](https://www.uef.fi/en)

### Öğrenme Kaynakları
- ROS 2 Tutorials (official)
- Nav2 Plugin Tutorials
- Gazebo Tutorials
- Python rclpy Examples

---

## 📞 İletişim ve Destek

### 🐛 Hata Bildirimi
GitHub Issues: https://github.com/henki-robotics/robotics_essentials_ros2/issues

### 💬 Soru ve Cevap
- GitHub Discussions
- Issue tracker
- Maintainer'larla iletişim

### 📧 Email İletişim
- Janne Karttunen: janne@henkirobotics.com
- George-Cosmin Porusniuc: george@henkirobotics.com

---

## 🎉 Sonuç

**Robotics & ROS 2 Essentials** kapsamlı, iyi yapılandırılmış ve başlangıç dostu bir robotik eğitim projesidir. Docker tabanlı yaklaşımı, karmaşık kurulum süreçlerini ortadan kaldırarak öğrencilerin doğrudan robotik konseptlere odaklanmasını sağlar.

### ⭐ Projenin Güçlü Yönleri
1. ✅ **Sıfırdan İleri Seviyeye**: Adım adım ilerleyen modüller
2. ✅ **Pratik Odaklı**: Her modülde hands-on egzersizler
3. ✅ **Modern Teknolojiler**: ROS 2, Docker, Python 3
4. ✅ **Gerçek Robot**: Andino açık kaynaklı robot
5. ✅ **Akademik + Endüstri**: Güçlü işbirliği
6. ✅ **Açık Kaynak**: Topluluk katkısına açık
7. ✅ **İyi Dokümante**: Detaylı README'ler ve yorumlar
8. ✅ **Çözümler İçerir**: Öğrenme için çözüm örnekleri

### 🎯 Kim Kullanmalı?
- Robotik öğrenmek isteyen herkes
- ROS 2'ye geçiş yapan ROS 1 kullanıcıları
- Otonom navigasyon öğrenmek isteyenler
- Simülasyon tabanlı eğitim arayanlar
- Açık kaynak robotik projelere katkı yapmak isteyenler

### 🚀 Gelecek Potansiyeli
Bu proje, robotik eğitiminde güçlü bir temel oluşturur ve şunlar için genişletilebilir:
- Gerçek robot implementasyonları
- Yapay zeka entegrasyonu
- Multi-robot sistemler
- Advanced path planning (RRT*, D*)
- Vision-based navigation
- Manipülatör kontrol

---

**📅 Dokümantasyon Tarihi**: 2025
**📝 Versiyon**: 1.0
**✍️ Hazırlayan**: Claude AI Assistant (Anthropic)
**🎯 Amaç**: Proje analizi ve kapsamlı dokümantasyon

---

> "Robotik geleceği şekillendiriyor. Bu proje, o geleceği yaratacak mühendisleri yetiştiriyor." 🤖✨
