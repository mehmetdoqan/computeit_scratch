# Kod İzleyen

[Compute It](https://compute-it.toxicode.fr/) tarzında, mBlock/Scratch bloklarıyla bir **kod okuma** oyunu.

Öğrenci kod yazmaz: soldaki blok programını okur, kafasında çalıştırır ve kare karakteri ok tuşlarıyla programın yapacağı yoldan adım adım yürütür. Her adım programın gerçek yoluyla karşılaştırılır.

**Oyna:** https://mehmetdoqan.github.io/computeit_scratch/

![Kod İzleyen ekran görüntüsü: solda blok programı, sağda renkli tahta ve kare karakter](ekran-goruntusu.png)

## Özellikler
- 100 bölüm, 10 konu: sıralı komutlar, tekrarla, iç içe döngü, eğer / değilse / değil, olana kadar tekrarla, kendi bloğunu tanımlama, özyineleme, değişkenler bunları karıştıran zor “Usta” bölümleri ve 75–100 arası çok zor “Efsane” bölümleri
- Değişken blokları: “değişkenini … yap”, “değişkenini … değiştir”, karşılaştırma (>, <, =), “ve / veya”, toplama, çıkarma, çarpma, bölme, mod; değişkenlerin anlık değeri tahtanın üstünde gösterilir (kapatılabilir)
- Parametreli bloklar (“tanımla dal (n)”), birbirini çağıran bloklar ve dallanan özyineleme (ağaç, Fibonacci, Hanoi)
- Karakter her adımda gittiği yöne doğru takla atarak bir sonraki kareye geçer
- Kenardan geçiş: karakter tahtanın kenarından çıkınca karşı kenardan girer
- Koşullar karakterin o an durduğu karenin rengine bakar (orijinal oyunun renkleri)
- Yanlış adımda başa dönme, iki hatadan sonra “Çözümü izle”
- Bölüm sonunda yıldızlar ve 2 saniye sonra otomatik geçiş; ilerleme tarayıcıda saklanır
- Klavye ok tuşları ve dokunmatik yön tuşları

## Nasıl oynanır
1. Soldaki blok programını yukarıdan aşağıya oku.
2. Programın karakteri hangi yöne götüreceğini bul ve o yönün ok tuşuna bas. Her tuş bir kare ilerletir.
3. Döngüler ve koşullar tuş gerektirmez; yalnızca “… git” bloklarının ürettiği hareketleri girersin.
4. Koşul bloğu (ör. “zemin turuncu mu?”) karakterin **o an durduğu** karenin rengine bakar.
5. Karakter kenardan çıkarsa karşı kenardan girer.
6. Yanlış tuşa basarsan karakter başa döner. Bütün yolu doğru yürütünce bölüm biter.

## Öğretmenler için
- **Kurulum yok:** Bağlantıyı paylaşın ya da `index.html` dosyasını akıllı tahtada açın. İnternet yalnızca yazı tipi için gerekir; çevrimdışı da çalışır.
- **Süre:** İlk 20 bölüm yaklaşık bir ders saatine uygundur (Hour of Code / CodeWeek etkinlikleri için). Bölümlerin tamamı birkaç ders sürer.
- **Bölüm seçimi:** Üstteki numaralardan istediğiniz bölüme geçebilirsiniz; bütün bölümler açıktır. Konu grupları çizgilerle ayrılmıştır.
- **Yıldızlar:** Hatasız 3 yıldız, 1–2 hata 2 yıldız, daha fazla hata ya da çözümü izledikten sonra 1 yıldız. İlerleme o bilgisayarın tarayıcısında saklanır.
- **Değişken değerlerini göster:** Değişkenli bölümlerde tahtanın üstündeki kutucuklar her adımdan sonra değerleri gösterir. Öğrencinin değerleri kafasında izlemesini isterseniz kapatın.
- **Çalışan bloğu parlat:** Açıkken her doğru adımda o adımı yapan blok parlar. Daha zorlayıcı olsun isterseniz kapatın.
- **İpuçları:** Cevap vermek yerine öğrenciye “şu an hangi bloktasın?” ve “karakter hangi renkte duruyor?” diye sorun. Uzun bölümlerde yolu kâğıda kare kare çizdirmek işe yarar.
- **mBlock bağlantısı:** Bloklar mBlock/Scratch'teki karşılıklarıyla aynı renk ve adlardadır: hareket (mavi), kontrol (turuncu), algılama (açık mavi), operatörler (yeşil), değişkenler (koyu turuncu), bloklarım (pembe). Orijinal oyundaki `iken` döngüsü, mBlock'ta olduğu gibi “… olana kadar tekrarla” ile ve koşulu tersine çevrilerek gösterilir.

## Bölümler
| # | Konu | Bölüm | Tahta | Adım |
|---|---|---|---|---|
| 1 | Sıralı | İlk adımlar | 8×6 | 3 |
| 2 | Sıralı | Köşeyi dön | 8×6 | 5 |
| 3 | Sıralı | Geri geri | 8×6 | 7 |
| 4 | Sıralı | Kare çiz | 8×6 | 7 |
| 5 | Sıralı | Uzun yol | 8×6 | 9 |
| 6 | Tekrarla | Dünya yuvarlak | 5×1 | 7 |
| 7 | Tekrarla | Alttan çık, üstten gir | 3×4 | 7 |
| 8 | Tekrarla | Beş adım | 8×6 | 5 |
| 9 | Tekrarla | Merdiven | 8×6 | 8 |
| 10 | Tekrarla | Önce ve sonra | 8×6 | 9 |
| 11 | Tekrarla | Sayıya dikkat | 8×6 | 7 |
| 12 | Tekrarla | Aşağı in | 8×6 | 7 |
| 13 | Tekrarla | Geri sayım | 8×6 | 9 |
| 14 | Tekrarla | İkişer ikişer | 8×6 | 8 |
| 15 | Tekrarla | Üçlü paket | 8×6 | 9 |
| 16 | İç içe | Basamaklar | 8×6 | 9 |
| 17 | İç içe | Testere | 8×6 | 16 |
| 18 | İç içe | Kale duvarı | 10×6 | 15 |
| 19 | İç içe | Sarmal | 8×6 | 20 |
| 20 | İç içe | Üç katlı | 8×6 | 14 |
| 21 | İç içe | Dalga | 8×6 | 18 |
| 22 | Eğer | Turuncu çeker | 5×2 | 13 |
| 23 | Eğer | Gel git | 2×5 | 12 |
| 24 | Eğer | Kırmızıda in | 8×6 | 6 |
| 25 | Eğer | Mavi zıplatır | 8×6 | 8 |
| 26 | Eğer | Tersini düşün | 8×6 | 6 |
| 27 | Eğer | Üç yol | 8×6 | 7 |
| 28 | Eğer | Sarı kare | 8×6 | 5 |
| 29 | Eğer | Mavi geri iter | 8×6 | 11 |
| 30 | Eğer | Değil değil | 8×6 | 5 |
| 31 | Eğer | İki renk | 8×6 | 8 |
| 32 | Eğer | Döngüde karar | 8×6 | 9 |
| 33 | Olana kadar | Yeşili bul | 8×6 | 6 |
| 34 | Olana kadar | Engelden kaç | 8×6 | 8 |
| 35 | Olana kadar | Aşağı kay | 8×6 | 5 |
| 36 | Olana kadar | Çapraz | 8×6 | 8 |
| 37 | Olana kadar | Zıplayarak | 8×6 | 8 |
| 38 | Olana kadar | Döngü içinde döngü | 8×6 | 7 |
| 39 | Olana kadar | Mora ulaş | 6×9 | 15 |
| 40 | Olana kadar | Paket paket | 8×6 | 6 |
| 41 | Bloklar | Kendi bloğun | 8×6 | 7 |
| 42 | Bloklar | Zikzak | 8×6 | 13 |
| 43 | Bloklar | Blok içinde blok | 8×6 | 9 |
| 44 | Bloklar | Kare blok | 8×6 | 14 |
| 45 | Bloklar | Döngülü blok | 8×6 | 8 |
| 46 | Bloklar | Tırmanış | 8×6 | 10 |
| 47 | Bloklar | Akıllı blok | 8×6 | 6 |
| 48 | Bloklar | İki blok | 8×6 | 8 |
| 49 | Özyineleme | Git ve dön | 8×6 | 6 |
| 50 | Özyineleme | Koyu yol | 9×5 | 12 |
| 51 | Özyineleme | Yeşile koş | 8×6 | 6 |
| 52 | Özyineleme | Tırman ve dön | 8×6 | 8 |
| 53 | Özyineleme | Ayna | 8×6 | 7 |
| 54 | Özyineleme | Kat kat | 8×6 | 8 |
| 55 | Değişkenler | Sayaç | 8×6 | 3 |
| 56 | Değişkenler | Değiştir | 8×6 | 6 |
| 57 | Değişkenler | Büyüyen adım | 8×6 | 9 |
| 58 | Değişkenler | Geri sayım | 8×6 | 5 |
| 59 | Değişkenler | Eşik | 8×6 | 6 |
| 60 | Değişkenler | Renk sayacı | 8×6 | 8 |
| 61 | Değişkenler | İki değişken | 8×6 | 11 |
| 62 | Değişkenler | Değişkenli blok | 8×6 | 9 |
| 63 | Değişkenler | Ve | 8×6 | 7 |
| 64 | Usta | Son görev | 8×6 | 11 |
| 65 | Usta | Final | 10×6 | 13 |
| 66 | Usta | Sayan robot | 8×6 | 8 |
| 67 | Usta | Sarı hızlandırır | 8×6 | 13 |
| 68 | Usta | Merdiven ve dönüş | 8×6 | 9 |
| 69 | Usta | Topla ve dön | 8×6 | 9 |
| 70 | Usta | Ya da | 8×6 | 7 |
| 71 | Usta | Fibonacci merdiveni | 8×6 | 11 |
| 72 | Usta | Pembe say | 8×6 | 8 |
| 73 | Usta | Büyüyen kareler | 8×6 | 24 |
| 74 | Usta | Büyük final | 8×6 | 8 |
| 75 | Efsane | Ping pong | 8×6 | 12 |
| 76 | Efsane | Kat sayısı | 12×6 | 18 |
| 77 | Efsane | Çarpım merdiveni | 8×6 | 10 |
| 78 | Efsane | Üçte bir | 8×6 | 10 |
| 79 | Efsane | Merdiven (n) | 8×6 | 18 |
| 80 | Efsane | Renkli labirent | 10×8 | 28 |
| 81 | Efsane | Kenar ustası | 4×4 | 30 |
| 82 | Efsane | Hanoi'nin izi | 10×6 | 21 |
| 83 | Efsane | Tek ve çift | 10×6 | 9 |
| 84 | Efsane | Collatz | 12×8 | 16 |
| 85 | Efsane | Pembe zinciri | 10×6 | 10 |
| 86 | Efsane | Sarmal | 10×10 | 42 |
| 87 | Efsane | Dönen yön | 10×10 | 28 |
| 88 | Efsane | Ağaç | 6×6 | 28 |
| 89 | Efsane | Sayan labirent | 12×8 | 28 |
| 90 | Efsane | Fibonacci ağacı | 10×6 | 22 |
| 91 | Efsane | İkili sayı | 10×8 | 20 |
| 92 | Efsane | Asal adımlar | 8×6 | 8 |
| 93 | Efsane | Renk ve parametre | 8×6 | 10 |
| 94 | Efsane | Basamak toplamı | 12×6 | 18 |
| 95 | Efsane | Gizli harita | 12×8 | 18 |
| 96 | Efsane | Kesirli dönüş | 12×6 | 19 |
| 97 | Efsane | Ağaç ve renk | 8×8 | 18 |
| 98 | Efsane | Sayı labirenti | 12×8 | 13 |
| 99 | Efsane | Üçlü dallanma | 6×6 | 52 |
| 100 | Efsane | Efsane final | 12×8 | 26 |

Bölüm 22, 23, 39 ve 50 orijinal Compute It oyunundaki bölümlerin uyarlamasıdır; çözümleri orijinaliyle aynıdır.

## Dosyalar
- `index.html`: oyunun tamamı (HTML, CSS ve JavaScript tek dosyada)
- Yeni bölüm eklemek için `index.html` içindeki `LEVELS` dizisine bir satır eklemeniz yeterli: tahta harflerle çizilir (`.` gri, `o` turuncu, `p` pembe, `g` yeşil, `b` mavi, `y` sarı, `v` mor, `d` koyu; `S` başlangıç).

## Teşekkür ve lisans
Oyun fikri [Toxicode](https://compute-it.toxicode.fr/) ekibinin *Compute It* oyunundan esinlenmiştir. Bu proje Toxicode ile bağlantılı değildir; kodu ve görselleri sıfırdan yazılmıştır.

[MIT lisansı](LICENSE) ile paylaşılmıştır.
