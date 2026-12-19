# Staj ve İş İlanı Panosu

**Geliştirici:** Bilgehan Yetkin  
**Canlı Site (GitHub Pages):** https://bilgehanyetkin.github.io/webtek-ilan-panosu/

ISE-201 Web Teknolojileri dersi dönem ödevi kapsamında geliştirilen, sunucu tarafı olmadan yalnızca HTML, CSS ve JavaScript ile çalışan staj ve iş ilanı panosu.

## Adım Adım Yapılanlar

* **Adım 0 — Depo ve yayın:** `webtek-ilan-panosu` deposu oluşturuldu, ilk `index.html` dosyası kök dizine eklendi ve GitHub Pages yayını açıldı.
* **Adım 1 — Anlamsal iskelet:** Sayfa `header`, `nav`, `main`, `section` ve `footer` öğeleriyle anlamsal HTML5 yapısına kavuşturuldu; ilan listesi için `#durum` ve `#ilanlar` öğeleri yerleştirildi.
* **Adım 2 — Başvuru formu:** `#basvuru` formunda zorunlu alanlar, e-posta/URL türleri, `05` ile başlayan 11 haneli telefon deseni (`pattern` ve `title`) ile bağlı `label` etiketleri kuruldu; `form.js` ile sayfa yenilenmeden `#basvuru-ileti` üzerinden bilgilendirme ve form sıfırlama eklendi.
* **Adım 3 — Tema:** `stil.css` dosyası oluşturularak `:root` içinde `--ton` ve `--ana` CSS özel değişkenleri tanımlandı; başlıklar, bağlantılar, düğmeler ve form elemanları bu tema üzerinden biçimlendirildi.
* **Adım 4 — Duyarlı ilan ızgarası:** `#ilanlar` listesi CSS Grid (`repeat(auto-fit, minmax(...))`) ile telefon genişliğinde tek sütun, geniş ekranda çok sütunlu olacak şekilde düzenlendi ve `.kart` stilleri eklendi.
* **Adım 5 — İlanları veriden üretmek:** `ilanlar.json` dosyasına `id` değerleri `9` ve `10` olan iki yeni hayali ilan eklendi; `app.js` içinde `fetch` yanıt kontrolü (durum koduyla hata fırlatma) ve JSON ayrıştırma tamamlanarak ilan kartları dinamik üretildi.
* **Adım 6 — Süzgeç ve arama:** İlanların üstüne `#alan` seçim kutusu ve `#arama` arama kutusu eklendi; pozisyon ve firma adında büyük/küçük harf duyarsız arama ile alan filtresinin birlikte çalışması sağlandı.
* **Adım 7 — Başvuracaklarım:** Her karta `.basvur` düğmesi, bölüm başlığının yanına `#liste-sayisi` sayacı eklendi; `#ilanlar` üzerinde olay delegasyonu ile seçilen ilan `id`'leri sayı dizisi olarak `localStorage`'daki `basvuracaklarim` anahtarında kalıcı hâle getirildi.
* **Adım 8 — Modüllere bölmek:** `fetch` ve JSON okuma mantığı `veri.js` dosyasına `export async function ilanlariGetir(adres)` olarak taşındı; `app.js` içinde `import` ile kullanıldı ve `index.html`'de betik `type="module"` olarak bağlandı.

## Yapay Zekâ Kullanımı

Adımların ödev yönergesindeki dosya, `id`, `class` ve `localStorage` kurallarına eksiksiz uyması, CSS tema ve ızgara düzeninin oluşturulması, JavaScript kodunun gözden geçirilmesi ve `README.md` metninin düzenlenmesi süreçlerinde yapay zekâ asistanından yararlanıldı. Tüm değişiklikler adım adım incelenerek ayrı commit'lerle depoya aktarıldı.
