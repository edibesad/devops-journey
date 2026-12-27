# Hafta 1: Linux: komut satırı, servisler

**Kaynak:** [Linux Journey](https://labex.io/linuxjourney), Grasshopper ve Journeyman

## Bölümler

- [ ] Getting Started
- [ ] Command Line
- [ ] Text-Fu
- [ ] Advanced Text-Fu
- [ ] User Management
- [ ] Permissions
- [ ] Processes
- [ ] Packages
- [ ] Devices
- [ ] The Filesystem
- [ ] Boot the System
- [ ] Kernel
- [ ] Init
- [ ] Process Utilization
- [ ] Logging

## Uygulama

- [ ] VPS'te yeni kullanıcı aç
- [ ] SSH'ı anahtarla girişe geçir, yeni girişi ikinci pencereden dene
- [ ] Parolayla girişi kapat
- [ ] Güvenlik duvarını kur, SSH portuna izin vermeden etkinleştirme
- [ ] Basit bir servisi systemd ile çalıştır

**Bitti ölçütü:** Parolayla giriş kapalı ve sunucu yeniden başlayınca servis kendiliğinden kalkıyor

### Nasıl yaptım

Adımlar ve kullandığın komutlar.

```bash

```

# Linux Notları

## Temel Kavramlar

- **Terminal**: Komutları yazdığımız pencere.
- **Shell**: Terminalin içinde çalışan ve komutları yorumlayan program (bash, zsh).
- **Kernel**: İşletim sisteminin donanımı, process'leri ve belleği yöneten çekirdeği.
- **`$`**: Shell'in normal kullanıcıyla komut almaya hazır olduğunu gösterir.
- **`#`**: Shell'in root kullanıcısıyla çalıştığını gösterir.

## Path ve Dizinler

- **Absolute path**: `/` ile başlar, kök dizinden itibaren tam yoldur. Örn: `/home/pete/test.txt`
- **Relative path**: `/` ile başlamaz, bulunulan dizine göre yoldur. Örn: `belgeler/test.txt`

| Kısayol | Anlamı |
|---|---|
| `.` | İçinde bulunulan dizin |
| `..` | Bir üst dizin |
| `~` | Kişisel ana dizin (`/home/pete` gibi) |
| `cd -` | Bir önceki dizine döner |

- **`pwd`**: Print working directory. İçinde bulunulan dizini yazdırır.
- **`cd`**: Çalışılan dizini değiştirir.

## Dosya Komutları

### `ls`: Dizin içeriğini listeler

| Seçenek | Görevi |
|---|---|
| `-a` | Gizli dosyaları da gösterir |
| `-l` | Uzun format (yetki, sahip, boyut, tarih) |
| `-h` | `-l` ile birlikte boyutları okunabilir gösterir (KB, MB) |
| `-r` | Sıralamayı ters çevirir |
| `-t` | Değiştirilme tarihine göre sıralar |
| `-S` | Dosya boyutuna göre sıralar |
| `-d` | Dizinin içeriğini değil, kendisini gösterir |

Seçenekler birleştirilebilir: `ls -lah`

### `touch`: Zaman damgasını günceller, dosya yoksa boş dosya oluşturur

| Seçenek | Görevi |
|---|---|
| `-a` | Sadece erişim tarihini günceller |
| `-m` | Sadece değişiklik tarihini günceller |
| `-d` | Belirtilen tarihi atar |
| `-r` | Başka bir dosyanın tarihini referans alıp atar |
| `-c` | Dosya yoksa oluşturmaz |

### `cp`: Kopyalar

| Seçenek | Görevi |
|---|---|
| `-r` | Dizinleri içeriğiyle birlikte kopyalar |
| `-a` | Yapıyı ve özellikleri (yetki, tarih) koruyarak kopyalar |
| `-i` | Üzerine yazmadan önce onay ister |
| `-n` | Var olan dosyaların üzerine yazmaz |

### Diğerleri

- **`mv`**: Dosyayı taşır veya yeniden adlandırır.
- **`file`**: Dosyanın tipini gösterir.
- **`cat`**: Dosya içeriğini yazdırır, birden fazla dosyayı birleştirir.
- **`less`**: Dosyayı kaydırarak okumayı sağlar, içinde arama yapılabilir (`/kelime`, çıkış `q`).

## stdin, stdout, stderr

| Kanal | fd | Görevi | Varsayılan |
|---|---|---|---|
| **stdin** | 0 | Programın girdi okuduğu yer | Klavye |
| **stdout** | 1 | Normal çıktının yazıldığı yer | Ekran |
| **stderr** | 2 | Hata ve uyarıların yazıldığı yer | Ekran |

## Yönlendirme

| Kullanım | Görevi |
|---|---|
| `komut < dosya` | stdin'i dosyadan alır |
| `komut > dosya` | stdout'u dosyaya yazar, eski içeriği siler |
| `komut >> dosya` | stdout'u dosyanın sonuna ekler |
| `komut 2> dosya` | stderr'i dosyaya yazar |
| `komut 2> /dev/null` | Hataları yok sayar |
| `komut > dosya 2>&1` | stdout ve stderr'i aynı dosyaya yazar |
| `komut << EOF` | stdin'i `EOF` satırına kadar yazılan metinden alır (heredoc) |
| `komut <<< "metin"` | stdin'i tek bir metinden alır |
| `komut1 \| komut2` | komut1'in stdout'unu komut2'nin stdin'ine bağlar |

- **Kural**: Komuttan komuta `|`, komut ile dosya arasında `<` ve `>`.
- Girdiyi dosyadan alıp çıktıyı dosyaya yazmak: `komut < test.txt > output.txt`
- Girdi ve çıktı aynı dosya olmamalı: `sort < test.txt > test.txt` dosyayı boşaltır.

### `cat test.txt` ve `cat < test.txt` farkı

- `cat test.txt`: Dosyayı `cat` açar, dosya adını bilir.
- `cat < test.txt`: Dosyayı shell açıp `cat`'in stdin'ine bağlar, `cat` dosya adını bilmez.


## Takıldığım yer

- **Belirti:**
- **Neden:**
- **Çözüm:**
