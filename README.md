# 🎞️ ASCII Terminal Video Player 👉 [Get Code](https://devcodejourney.gumroad.com/l/ASCII-video-renderer?layout=profile)
```text
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@@@@@@%%%%#*+=--::..   .::-=+*#
@@@@%#*+=-:.              .:-=+
@@#*=-:.      .......        :-
@#+-     .:-=+*###*+=-:.       
@*:    :=*#@@@@@@@@@@#*=:      
%+    -*@@@@@@@@@@@@@@@@*-     
#=   :#@@@@@@@@@@@@@@@@@@#:    
*=   +@@@@@@@@@@@@@@@@@@@@+    
+=   *@@@@@@@@@@@@@@@@@@@@*    
```
> [Get This Code](https://devcodejourney.gumroad.com/l/ASCII-video-renderer?layout=profile)
Mode `--color` akan menampilkan ASCII dengan warna asli video menggunakan ANSI escape code langsung di terminal.

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)
![NumPy](https://img.shields.io/badge/NumPy-1.20+-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)
## [Get This Code](https://devcodejourney.gumroad.com/l/ASCII-video-renderer?layout=profile)
Pemutar video berbasis terminal yang mengubah setiap frame menjadi tampilan ASCII langsung di CLI. Mendukung mode hitam-putih cepat maupun rendering warna ANSI untuk visual yang lebih menarik.

## ✨ Fitur
* Mode warna & monochrome
* Playback langsung di terminal
* Dukungan loop video
* Pengaturan lebar ASCII
* Frame skipping untuk performa lebih ringan
* Info metadata video
* Bisa dijalankan via CLI atau mode interaktif

## 📦 Install
```bash
pip install opencv-python numpy
```

## ▶️ Cara Pakai
### Interaktif
```bash
python ascii_player.py
```

### CLI
```bash
python ascii_player.py video.mp4 --color
```

Contoh:
```bash
python ascii_player.py movie.mp4 --width 120
python ascii_player.py movie.mp4 --skip 2 --loop
```

## ⚙️ Argumen
| Argumen   | Fungsi                |
| --------- | --------------------- |
| `--color` | Aktifkan warna ANSI   |
| `--width` | Atur lebar ASCII      |
| `--skip`  | Lewati beberapa frame |
| `--loop`  | Putar ulang otomatis  |
| `--info`  | Tampilkan info video  |

## ⌨️ Kontrol
Tekan `Ctrl + C` untuk keluar kapan saja.

## 💡 Tips
* Terminal modern memberi hasil lebih mulus
* Mode tanpa warna lebih ringan
* Kecilkan font terminal jika tampilan terpotong

# ASCII Video Player Code 👉 [Get Code](https://devcodejourney.gumroad.com/l/ASCII-video-renderer?layout=profile)