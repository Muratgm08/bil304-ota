# BIL304 - İşletim Sistemleri: OTA (Over-The-Air) Firmware Güncelleme Simülasyonu

**Hazırlayan:** Murat GÜMÜŞ - 22060674

## 🎥 Proje Demo ve Anlatım Videosu
👉 *(https://youtu.be/nzCbtta6XFA?si=ykiK52YAd6oOMDLi)* 👈

---

## 📝 Proje Özeti
Bu proje kapsamında, kaynakları kısıtlı IoT cihazları (Z1 Mote) için Contiki-NG işletim sistemi üzerinde UDP tabanlı havadan yazılım güncelleme (OTA) süreci simüle edilmiştir. 130 KB'lık bir bellenim imajı (`.z1`), İstemci (Gönderici) düğümden parçalara ayrılarak ağa aktarılmış, Yönlendirici düğüm üzerinden geçerek Sunucu (Alıcı) düğüme ulaşmış ve başarıyla CFS (Coffee File System) kullanılarak diske yazılmıştır.

## ⚙️ Gerçeklenen Yöntemler ve Paket Uzunlukları

Sistemdeki bellek kısıtlamaları (RAM/ROM) göz önüne alınarak devasa firmware dosyası tek seferde gönderilmemiş, küçük veri bloklarına (chunks) bölünmüştür.

* **Toplam Payload (Veri) Uzunluğu:** 48 Bayt
* **Header (Başlık) Uzunluğu:** 8 Bayt
* **Toplam Paket Uzunluğu:** 56 Bayt

Ağ üzerindeki paket kayıplarını yönetmek için **Stop-and-Wait (Dur ve Bekle)** ARQ protokolü temel alınmıştır. Gönderici, her bir bloğu gönderdikten sonra alıcıdan `ACK` (Kabul) mesajı gelene kadar bekler. Zaman aşımı durumunda paketi tekrar gönderir (Duplicate handling).

## 🛡️ Alınan Güvenlik Önlemleri ve Doğrulama (Hash Alternatifi)

Gömülü sistemlerin kısıtlı işlem gücü ve enerji sınırları nedeniyle, SHA-256 gibi ağır kriptografik özet (hash) algoritmaları yerine, paket bütünlüğünü ve kaynağını doğrulamak için **Magic Number (Sihirli Sayı)** ve boyut kontrollerine dayalı hafif bir mekanizma tercih edilmiştir.

### 1. Magic Number (Sihirli Sayı) Kontrolü
Her paketin ilk iki baytına `0xf17e` değeri yerleştirilmiştir. Alıcı, paketi okumadan önce bu sayıyı kontrol eder. Eğer eşleşmezse paket ağdaki bir çöp veri olarak değerlendirilip reddedilir.

```c
// Alıcı tarafındaki Magic Number güvenlik kontrolü
magic = ((uint16_t)data[0] << 8) | data[1];
if(magic != FIRMWARE_PACKET_MAGIC) {
  LOG_INFO("Ignoring packet with wrong magic 0x%04x from ", magic);
  return;
}
```

2. Yapısal Bütünlük ve Offset Kontrolü
Gelen paketin datalen (veri uzunluğu) değerinin, beklenen Header + Payload uzunluğuna eşit olup olmadığı doğrulanır. Hatalı kesilmiş veya yolda bozulmuş paketler diske yazılmadan engellenir.

```C
// Paket uzunluk doğrulaması
if(datalen != FIRMWARE_PACKET_HEADER_LEN + payload_len) {
  LOG_INFO("Ignoring malformed chunk %u: datalen %u payload_len %u\n",
           chunk_no, datalen, payload_len);
  return;
}
```

3. Sıralı Yazma ve Duplicate Tolere Etme
Paketler UDP üzerinden geldiği için sırasız veya tekrar ederek (duplicate) gelebilir. Verinin diske (new_firmware.bin) yazılması aşamasında sayaçlara güvenmek yerine, doğrudan paketin içinden çıkan offset değeri kullanılarak dosya imleci (cfs_seek) doğru konuma oturtulur.

```C
// CFS ile kalıcı belleğe güvenli yazma
fd = cfs_open("new_firmware.bin", CFS_WRITE | CFS_APPEND);
if(fd >= 0) {
  cfs_seek(fd, offset, CFS_SEEK_SET); // Gelen offset'e göre konumlan
  cfs_write(fd, data + FIRMWARE_PACKET_HEADER_LEN, payload_len);
  cfs_close(fd);
}
```
