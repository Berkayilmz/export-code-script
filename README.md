# Project Exporter

---

## 🇹🇷 Türkçe

**Project Exporter**, verdiğiniz bir proje dizini içindeki **kaynak kodları** tek bir `.txt` dosyasında toplayan **terminal tabanlı** bir araçtır.  
Manuel olarak dosya dosya kod kopyalama ihtiyacını ortadan kaldırmak için geliştirilmiştir.

### 🚀 Özellikler
- Dil bağımsızdır (JavaScript, TypeScript, Python, C#, Java, Go, PHP vb.)
- Binary / görsel / medya dosyalarını otomatik olarak hariç tutar
- Dahil edilecek dosya uzantılarını kullanıcıya sorar
- Yaygın bağımlılık ve build klasörlerini otomatik dışlar
- **Node.js kurulumu gerektirmez**
- Çıktıyı doğrudan proje dizininin içine oluşturur

### 🖥️ Desteklenen İşletim Sistemleri
- macOS (Apple Silicon)
- Windows (x64)
- Linux (x64)

### 📦 Kurulum
Bu araç **binary (çalıştırılabilir dosya)** olarak dağıtılmaktadır.  
Kaynak kod paylaşılmamaktadır.  
İlgili işletim sistemi için uygun dosyayı **Releases** bölümünden indirmeniz yeterlidir.

### ▶️ Kullanım

**macOS / Linux**
```bash
chmod +x project-exporter-macos
./project-exporter-macos
```
macOS ilk çalıştırmada engellerse:
```bash
xattr -d com.apple.quarantine project-exporter-macos
```

**Windows**
```bat
project-exporter-win.exe
```
SmartScreen uyarısı çıkarsa: **More info → Run anyway**

### 📄 Çıktı
Araç, sizden proje dizin yolunu ister ve aynı dizin içinde aşağıdaki dosyayı oluşturur:
```
project_code_dump.txt
```

### ℹ️ Notlar
- Bu araç bir **CLI (Command Line Interface)** aracıdır
- Grafik arayüz içermez
- Terminal üzerinden çalıştırılır

---

## 🇬🇧 English

**Project Exporter** is a **terminal-based** tool that collects all **source code files** from a given project directory and exports them into a single `.txt` file.  
It eliminates the need to manually copy files one by one.

### 🚀 Features
- Language-agnostic (JavaScript, TypeScript, Python, C#, Java, Go, PHP, etc.)
- Automatically excludes binary, media, and non-text files
- Lets users customize included file extensions
- Automatically excludes common dependency and build directories
- **No Node.js installation required**
- Generates output directly inside the project directory

### 🖥️ Supported Operating Systems
- macOS (Apple Silicon)
- Windows (x64)
- Linux (x64)

### 📦 Installation
This tool is distributed as a **binary executable**.  
Source code is not included.  
Download the appropriate file from the **Releases** section.

### ▶️ Usage

**macOS / Linux**
```bash
chmod +x project-exporter-macos
./project-exporter-macos
```
If macOS blocks execution:
```bash
xattr -d com.apple.quarantine project-exporter-macos
```

**Windows**
```bat
project-exporter-win.exe
```
If SmartScreen appears: **More info → Run anyway**

### 📄 Output
The tool asks for a project directory path and creates the following file inside that directory:
```
project_code_dump.txt
```

### ℹ️ Notes
- This is a **CLI (Command Line Interface)** tool
- No graphical user interface is provided
- Must be run from a terminal
