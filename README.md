# 🌐 Network Time Protocol (NTP) Yapılandırma Rehberi

Bu döküman, ağ cihazlarının zaman senkronizasyonunu sağlamak için kullanılan **NTP (Network Time Protocol)** protokolünün temellerini, önemini ve Cisco cihazlar üzerindeki uygulama adımlarını içermektedir.

## 📝 NTP Nedir?
NTP (Ağ Zaman Protokolü), bir ağdaki bilgisayarların, routerların ve diğer ağ bileşenlerinin saatlerini bir referans zaman kaynağıyla senkronize etmek için kullanılan, internetin en eski ve en kritik protokollerinden biridir. **UDP 123** portunu kullanır.

### 🏗️ Stratum Yapısı
NTP, hiyerarşik bir yapı (Stratum seviyeleri) kullanır:
* **Stratum 0:** Atom saatleri ve GPS gibi en hassas kaynaklar. Ağa doğrudan bağlı değillerdir.
* **Stratum 1:** Doğrudan Stratum 0 cihazına bağlı sunucular (Primary Time Server).
* **Stratum 2:** İnternet üzerindeki genel NTP sunucuları gibi, zamanı Stratum 1'den alan cihazlar.

## 🚀 Neden NTP Kullanmalıyız? (Önemi)

1. **Log Tutarlılığı:** Bir siber saldırı veya ağ hatası durumunda, farklı cihazlardan gelen log kayıtlarının kronolojik olarak anlamlı olması gerekir. Saat farkı varsa, olayların sırasını çözmek imkansızlaşır.
2. **Güvenlik Protokolleri:** Kerberos gibi birçok güvenlik protokolü, "replay attack" riskine karşı zaman damgalarını kullanır. Cihazlar arası saat farkı bağlantıların reddedilmesine neden olabilir.
3. **Hata Ayıklama:** Ağdaki gecikme (latency) analizleri yapılırken cihazlar arası zaman farkı olmamalıdır.
4. **Veritabanı ve Görev Senkronizasyonu:** Yedekleme veya veri güncellemelerinin tüm ağda doğru sırada gerçekleşmesi için kritik öneme sahiptir.

## 🛠️ Cisco IOS NTP Yapılandırması

![NTP Ağ Topolojisi](topology.png)

Bir Cisco Router veya Switch üzerinde NTP istemcisi (client) yapılandırmak için aşağıdaki adımları izleyebilirsiniz.

### 1. Manuel Zaman Ayarı (Opsiyonel ama Önerilen)
NTP, mevcut saat ile hedef saat arasında çok büyük bir fark (örneğin yıllar) varsa senkronize olmayı reddedebilir. Bu yüzden saati başlangıçta elle yaklaştırmak süreci hızlandırır:

```bash
Router# clock set 21:30:00 31 March 2026
```

### 2. NTP Sunucusu Tanımlama
Cihazın zamanı alacağı hedef sunucuyu belirtin:

```bash
Router(config)# ntp server 192.168.1.100
```
*(Not: Birden fazla sunucu ekleyerek yedeklilik sağlayabilirsiniz.)*

## 🔍 Doğrulama ve İzleme (Verification)

Yapılandırmanın çalışıp çalışmadığını kontrol etmek için şu komutları kullanın:

| Komut | Açıklama |
| :--- | :--- |
| `show ntp status` | Senkronizasyon durumunu ("Clock is synchronized") ve Stratum seviyesini gösterir. |
| `show ntp associations` | Bağlı olunan NTP sunucularını ve durumlarını listeler. |
| `show clock` | Cihazın güncel saatini gösterir. |

> **Önemli İpucu:** `show ntp associations` çıktısında sunucu adresinin başında `*` (yıldız) işareti varsa, cihazınız o sunucuyla başarıyla senkronize olmuş demektir.

## ⚠️ Dikkat Edilmesi Gerekenler
* **Access-Lists (ACL):** NTP trafiğinin firewall veya ACL üzerinden geçmesine izin verilmelidir (UDP 123).
* **Zaman Alır:** Yapılandırma sonrası NTP'nin tam olarak senkronize olması birkaç dakika (genellikle 2-10 dk) sürebilir. Hemen güncellenmezse bekleyin.
* **Timezone:** Saatin doğru görünmesi için yerel saat diliminizi ayarlamayı unutmayın (Örn: `clock timezone TR 3 0`).

---
