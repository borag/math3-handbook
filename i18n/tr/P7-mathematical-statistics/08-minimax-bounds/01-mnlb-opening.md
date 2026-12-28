---
title: Yarıya indirmenin bedeli
source: content/P7-mathematical-statistics/08-minimax-bounds/01-mnlb-opening.md
source_hash: "b67aaf12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N(0, 1)$ dağılımından $n$ bağımsız değer alın. Örneklem ortalamasının hatası $E (\bar X - 0)^2 = \frac1n$'dir. Demek ki hatanın yarısı iki kat veriye mal olur.

Şimdi dağılımın normal olduğunu bilmediğimizi ve onun $f$ yoğunluğunu istediğimizi varsayın. P2'nin [[kernel-density-estimate|çekirdek kestirimi]] $\hat f_h$ (@def:desc-kde), her gözleme genişliği $h$ olan küçük bir tümsek koyar. Hatasını $E \int (\hat f_h - f)^2 \, dx$ integralli hata kareler ortalamasıyla ölçeriz. Normal çekirdek ve normal veri için bu sayının bir formülü vardır:
$$ \frac{1}{2 \sqrt\pi} \Big( \frac{1}{nh} + \frac{1 - \frac1n}{\sqrt{1 + h^2}} - \frac{2 \sqrt 2}{\sqrt{2 + h^2}} + 1 \Big) . $$ {#eq:mnlb-normal-mise}
Bu, normal yoğunlukların çarpımlarının integrallerinden çıkar (@chk:mnlb-opening). Tablo, hatası en küçük olan $h$'yi alır. Son sütun, bu hatanın yarısına ulaşan gözlem sayısını verir.

| $n$ | Ortalamanın hatası | En iyi $h$ | Yoğunluk için hata | Yarısı için veri |
| --- | --- | --- | --- | --- |
| $100$ | $0.01$ | $0.445$ | $0.00541$ | $267$ |
| $1000$ | $0.001$ | $0.272$ | $0.00103$ | $2527$ |
| $10\,000$ | $0.0001$ | $0.170$ | $0.000181$ | $24\,599$ |

Yoğunluk için hatanın yarısı, verinin yaklaşık $2.5$ katına mal olur. Hatanın mertebesi $n^{-4/5}$ olduğundan çarpan yavaşça $2^{5/4} = 2.38$ limitine düşer (@fig:mnlb-price).

## Yöntem mi, problem mi?

Belki daha akıllıca bir yöntemin hatası $\frac1n$ mertebesindedir. Bütün yöntemler hakkında bir ifadeye ihtiyacımız var. İki yoğunluğun bir $x_0$ noktasında $2s$ kadar farklı olduğunu, ama hiçbir testin onları $n$ gözlemden ayırt edemediğini varsayın. O zaman $x_0$'daki değerin hiçbir kestirimi, iki yoğunluk altında birden gerçek değere yakın olamaz. Hatası küçük olan bir kestirim böyle bir test olurdu.

Demek ki Kısım 4.9'daki gibi bütün testler için bir sınır, bütün kestirimler için bir sınır verir. Cevap, $\frac45$ üssünün probleme ait olduğu olacaktır: ikinci türevi için ortak bir sınır olan bir yoğunluklar sınıfı üzerinde hiçbir yöntemin üssü daha iyi değildir.

::: check chk:mnlb-opening
1. $\varphi_a$, $N(0, a)$'nın yoğunluğu olsun. $\int \varphi_a \varphi_b \, dx = \frac{1}{\sqrt{2\pi (a + b)}}$ eşitliğini kullanarak normal veri ve normal çekirdek için $\int E \hat f_h \cdot f \, dx$'i bulun. Bu, @eq:mnlb-normal-mise formülünün hangi terimidir?
2. Bir hatanın mertebesi $n^{-r}$'dir. Hatanın yarısı için $n$ kaç katına çıkmalıdır?
3. $n$ büyüdüğünde en iyi bant genişliği neden düşer?
:::
