---
title: "İfade ve kanıtlar"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/01-anrh-opening.md
source_hash: "bf15b60d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kritik şeritteki ilk sıfırların yükseklikleri 14.1347, 21.0220 ve 25.0109'dur ve üçünün de gerçek kısmı $\frac12$'dir. [[riemann-hypothesis|Riemann hipotezi]], $\zeta(s)$'nin aşikâr olmayan her $\rho = \beta_\rho + i\gamma_\rho$ sıfırı için $\beta_\rho = \frac12$ olduğunu söyler. [[generalized-riemann-hypothesis|Genelleştirilmiş Riemann hipotezi]] aynısını bütün $\chi$ karakterlerinin $L(s, \chi)$ fonksiyonları için söyler (@def:anzr-grh). Aralık 2026 itibarıyla ikisinin de hakem değerlendirmesinden geçmiş bir ispatı ya da çürütmesi yoktur. OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, ikisini de ve her sayı cisminin zeta fonksiyonu için aynı ifadeyi öne sürüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.

## Dört nokta ya da iki nokta

Sıfırların iki simetrisi vardır (@prop:anzf-zeros). $\rho$ ile birlikte $\bar\rho$ ve $1 - \rho$ da sıfırdır, $1 - \bar\rho$ da öyledir. Doğrunun üzerinde $1 - \bar\rho = \rho$'dur ve sıfırlar çiftler hâlinde gelir. Doğrunun dışında bir sıfır, @fig:anrh-opening içindeki gibi, üç sıfırla daha birlikte gelirdi. Bu dördünden ikisinin yüksekliği aynıdır; bunlar doğrunun iki yanında, ondan aynı uzaklıktadır.

Fonksiyonu biraz değiştirip simetriyi koruduğumuzda, doğrunun üzerindeki basit bir sıfır doğruyu terk edemez. Demek ki @eq:gz-hardy-z içindeki gerçek $Z(t)$ fonksiyonunun bir işaret değişimi, yalnızca doğrunun yakınında değil, doğrunun *üzerinde* bir sıfır bulunduğunu ispatlar.

## Bir hesap ne gösterebilir

Bölüm 7'de $0 < \gamma_\rho \le 1000$ olan 649 sıfırı saydık ve $Z$'nin 649 işaret değişimini bulduk. Demek ki hipotez 1000 yüksekliğine kadar doğrudur. Aynı plan her yükseklik için işler. Platt ve Trudgian 2021'de bugünkü rekoru yayımladı: hipotez bütün $|\gamma_\rho| \le 3 \cdot 10^{12}$ için doğrudur [@platttrudgian2021]. Böyle bir hesap, $T$'ye kadar olan sıfırlar için bir ispattır. Hipotezi çürütebilirdi de. Ama onu ispatlayamaz, çünkü sonsuz sayıda sıfır vardır (@cor:anzf-infinitely-many).

Bilinen sıfırlar iyi bir kanıt mıdır? Bir bozulma, @def:anxf-argument ile verilen $S(T)$ fonksiyonunun büyük olduğu yerde daha olasıdır. Bu fonksiyon yavaş büyür, dolayısıyla yalnızca ilk değerlerini gördük. Sıradaki kısımdaki Mertens sanısı da bütün tablolarda doğruydu ve yanlıştır.

## Bu bölüm neyi ispatlar

Tablo, ispatladıklarımızı yalnızca ifade ettiklerimizden ayırır. İfade edilen her sonucun kaynağı metindedir.

| Sonuç | Durum | Kısım |
| --- | --- | --- |
| Hipotez, $M(x) = O_\varepsilon(x^{1/2 + \varepsilon})$ ifadesine denktir | ispatlandı | 12.2 |
| $\psi$, $\pi$ ve en küçük ortak kat için biçimler | ispatlandı | 12.2 |
| Robin'in ve Lagarias'ın ölçütleri, Mertens sanısı yanlıştır | ifade edildi | 12.2 |
| Sonsuz sayıda sıfır doğrunun üzerindedir (Hardy) | ispatlandı | 12.3 |
| Sıfırların pozitif bir oranı doğrunun üzerindedir (Selberg, Levinson, Conrey) | ifade edildi | 12.3 |
| $N(\sigma, T) = O(T^{4\sigma(1 - \sigma)} (\log T)^6)$ (Carlson) | ispatlandı | 12.4 |
| Ingham, Huxley, Guth ve Maynard'ın sınırları | ifade edildi | 12.4 |
| Bir $\theta < 1$ için $(x, x + x^\theta]$ içinde asallar (Hoheisel) | ispatlandı | 12.5 |
| Aynısı her $\theta > \frac34$ için | ifade edilen bir bölgeden ispatlandı | 12.5 |
| Hipotez, Lindelöf hipotezini gerektirir | ispatlandı | 12.6 |
| Lindelöf hipotezinin sıfırlarla ifadesi (Backlund) | ifade edildi | 12.6 |
| $S(t)$'nin integrali için bir sınırla Turing yöntemi | ispatlandı | 12.7 |
| Genelleştirilmiş hipotez altında, $p$ modülünde en küçük kalan olmayan $O(\log^2 p)$'dir (Ankeny) | ispatlandı | 12.8 |
| Bach'ın sabitleri, Miller testi, çift korelasyonu, de Bruijn ve Newman sabiti | ifade edildi | 12.8 |

::: check chk:anrh-opening
1. $0.6 + 100i$'nin bir sıfır olduğunu varsayalım. Bundan başka hangi sıfırlar çıkardı?
2. Bir program $0 < t \le 100$ için $Z(t)$'nin 28 işaret değişimini buluyor; $N(100) = 29$'dur. Eksik olan sıfır hakkında ne biliyorsunuz?
:::
