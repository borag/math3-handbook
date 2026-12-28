---
title: Maliyetli akışlar
source: content/C7-combinatorial-optimization/04-flows-cuts/04-fcut-costs.md
source_hash: "3c54b2de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P ve Q adlı iki fabrika X, Y ve Z adlı üç dükkâna mal sağlıyor. P'de 5 ton, Q'da 4 ton var. Dükkânlar 3, 2 ve 4 ton istiyor. Tabloda her güzergâhta bir tonun maliyeti vardır. Q'dan Z'ye giden kamyon yalnızca 3 ton taşıyabilir.

| | X (3) | Y (2) | Z (4) |
| --- | --- | --- | --- |
| P (5) | 2 | 3 | 6 |
| Q (4) | 4 | 1 | 2 |

İlk plan P'den X'e 3 ton, P'den Z'ye 2, Q'dan Y'ye 2 ve Q'dan Z'ye 2 ton gönderir. Maliyeti $6 + 12 + 2 + 4 = 24$'tür. Onu iyileştirebilir misiniz? Pahalı güzergâh PZ'dir. Oradan bir ton az, Q'dan Z'ye bir ton fazla gönderin. O zaman Q'nun Y için bir tonu eksik kalır ve bunu P gönderebilir. Değişikliğin maliyeti $-6 + 2 - 1 + 3 = -2$'dir. Yeni planın maliyeti 22'dir. Geriye iki soru kalır. Her iyileştirme bu türden, yani bir halka boyunca bir değişiklik midir? Ve 22'nin en iyisi olduğunu nasıl biliriz?

## Problem

::: definition def:fcut-min-cost (En küçük maliyetli akış)
$D = (V, A)$, $0 \le u(a) \le \infty$ kapasiteleri ve $c(a)$ gerçek maliyetleri olan bir yönlü çizge olsun. $b(v)$, $\sum_{v \in V} b(v) = 0$ olan gerçek sayılar, yani *arzlar* olsun. Bir *olurlu akış*, yaylar üzerinde $0 \le f \le u$ olan ve şunu sağlayan bir $f$ fonksiyonudur:
$$ f(\delta^+(v)) - f(\delta^-(v)) = b(v) \quad \text{her köşe için: } v \in V . $$ {#eq:fcut-supply}
Maliyeti $c(f) = \sum_{a \in A} c(a) f(a)$'dır. Maliyeti en küçük olan bir olurlu akışa **en küçük maliyetli akış** (minimum cost flow) denir.
:::

$b(v) < 0$ olan bir köşe bir müşteridir. C4'ün [[transportation-problem|ulaştırma problemi]] (@def:lpsx-transportation), her güzergâh için bir yay bulunan, örnekteki durumdur. $b(s) = k$, $b(t) = -k$ ve öbür bütün arzlar 0 ise olurlu akışlar, $s$'den $t$'ye değeri $k$ olan akışlardır. Bütün arzlar 0 ise bir olurlu akışa *dolaşım* denir. D12'de $-b(v)$ sayılarına talep denir ve bir en büyük akış hesabı, olurlu bir akış olup olmadığına karar verir (@prop:flw-circulation). Veriler tam sayıysa ve olurlu bir akış varsa bu hesap tam değerli bir olurlu akış da verir.

$D_f$ artık ağına maliyetler verilir. $a$ ileri yayının maliyeti $c(a)$'dır. $\bar a$ ters yayının maliyeti $-c(a)$'dır, çünkü bir birimi geri göndermek $c(a)$ kazandırır. $C$, $D_f$'de bir döngüyse, $x$ en çok $C$ üzerindeki en küçük boşluk olduğu sürece, $C$ boyunca $x$ birim gönderebiliriz. Fazlalıklar aynı kalır ve maliyet $x \cdot c(C)$ kadar değişir. İlk plan için P, Y, Q, Z, P döngüsünün maliyeti $3 - 1 + 2 - 6 = -2$'dir. @fig:fcut-residual bunu gösterir.

::: figure fig:fcut-residual {fig=c7-fcut-residual width=0.95}
Solda: maliyeti 24 olan ilk plan. Bir yayın üzerindeki sayı akışıdır ve kesikli yaylar hiçbir şey taşımaz. Sağda: bu planın artık ağı. Bir yayın üzerindeki sayı maliyetidir. Düz çizgili yaylar ileri yaylar, kesikli yaylar ters yaylardır. Kalın yaylar, maliyeti $3 - 1 + 2 - 6 = -2$ olan P, Y, Q, Z, P döngüsünü oluşturur.
:::

::: pitfall pit:fcut-two-arcs (Zıt yönlerde iki yay)
$a$, $v$'den $w$'ye giden ve maliyeti 2 olan bir yay, $a'$ ise $w$'den $v$'ye giden, maliyeti 5 olan ve biraz akış taşıyan bir yay olsun. O zaman $D_f$'de $v$'den $w$'ye giden iki yay vardır: maliyeti 2 olan $a$ yayı ve maliyeti $-5$ olan $\bar a'$. $(v, w)$ ikilisi için bir sayı ikisini birden betimleyemez. Yayları bu yüzden adlandırırız.
:::

## İki akışın farkı

Bütün iyileştirmeler döngülerden oluşur.

::: lemma lem:fcut-difference (İki akışın farkı) {lean="none: Mathlib has no network flows; checked by the Go tests"}
$f$ ve $f'$ olurlu akışlar olsun. O zaman $D_f$'de en çok $m$ tane $C_1, \dots, C_r$ döngüsü ve $x_1, \dots, x_r$ pozitif miktarları vardır; öyle ki her $i$ için $C_i$ boyunca $x_i$ birim gönderirsek $f$, $f'$'ye dönüşür. Hiçbir yay bir döngüde ileri, başka bir döngüde ters yönde kullanılmaz. $f'(a) > f(a)$ ise bir $C_i$, $a$'yı içerir; $f'(a) < f(a)$ ise bir $C_i$, $\bar a$'yı içerir. Ayrıca
$$ c(f') - c(f) = \sum_{i=1}^{r} x_i\, c(C_i) . $$ {#eq:fcut-difference}
:::

::: proof
İleri ve ters yaylar üzerinde bir $g$ fonksiyonu tanımlayın. $f'(a) > f(a)$ ise $g(a) = f'(a) - f(a)$ alın. $f'(a) < f(a)$ ise $g(\bar a) = f(a) - f'(a)$ alın. Başka her yerde $g$ 0'dır. $0 \le f' \le u$ olduğundan $g$'nin değerleri en çok $D_f$'deki boşluklardır. Her $v$ köşesi için $g$'nin fazlalığı $\operatorname{ex}_{f'}(v) - \operatorname{ex}_f(v) = -b(v) + b(v) = 0$'dır. Demek ki @thm:fcut-decomposition gereğince $g$, pozitif miktarları olan en çok $m$ döngünün toplamıdır. Bunlar yalnızca $g > 0$ olan yayları kullanır. $a$ ve $\bar a$'dan yalnızca biri böyle bir yaydır. Maliyet doğrusaldır ve bu, @eq:fcut-difference eşitliğini verir.
:::

Bir en küçük maliyetli akış ne zaman vardır? Olurlu bir akış bulunmalıdır. Ve $D$'nin maliyeti negatif olan hiçbir döngüsü yalnızca sonsuz kapasiteli yaylardan oluşmamalıdır, çünkü aksi hâlde onun boyunca gittikçe daha çok göndeririz. Bu iki koşul yeterlidir. Bunu görmek için bir $f$ olurlu akışını sabitleyin. $D_f$'nin maliyeti negatif olan bir döngüsünde boşluğu sonlu bir yay vardır, çünkü ters yayların boşluğu her zaman sonludur. Demek ki @eq:fcut-difference içinde her negatif döngünün $x_i$ miktarı en çok, yalnızca $f$'ye bağlı bir $M$ sınırıdır. Döngüler sonlu sayıdadır. Demek ki bütün olurlu $f'$ için $c(f') - c(f)$ alttan sınırlıdır. Olurlu çözümü olan ve sınırlı bir doğrusal programın optimal çözümü vardır (@cor:lpsx-three-outcomes).

## Fiyatlar

Şimdi ikinci soru: bir planın en iyi olduğunu ne ispatlar? Malın bir tonunun her yerde bir fiyatı olduğunu varsayın. Bir tüccar $v$'de $\pi(v)$'ye bir ton alır, taşıma için $c(a)$ öder ve onu $w$'de $\pi(w)$'ye satar. Zararı $c(a) + \pi(v) - \pi(w)$'dir. Bu tam olarak @def:spst-potential içindeki $c_\pi(a)$ [[reduced-cost|indirgenmiş maliyeti]]dir. Fiyatlar doğruysa, hâlâ yapılabilen hiçbir ticaret kâr getirmez.

::: theorem thm:fcut-optimality (Bir en ucuz akışın üç belirtisi) {lean="none: Mathlib has no network flows; checked by the Go tests"}
Bir $f$ olurlu akışı için aşağıdakiler denktir.

1. $f$ bir en küçük maliyetli akıştır.
2. $D_f$'de negatif döngü yoktur.
3. Her köşe için bir tane olmak üzere, şu koşulu sağlayan $\pi(v)$ sayıları vardır:
$$ c_\pi(a) \ge 0 \ \text{ şu durumda: } f(a) < u(a) \quad \text{ve} \quad c_\pi(a) \le 0 \ \text{ şu durumda: } f(a) > 0 . $$ {#eq:fcut-slack}
:::

::: proof
*1'den 2 çıkar.* $D_f$'de bir negatif döngü varsa onun boyunca pozitif bir miktar gönderin. Bu, akışı ucuzlatır.

*2'den 3 çıkar.* @sec:spst-potentials gereğince negatif döngüsü olmayan bir yönlü çizgenin olurlu bir potansiyeli vardır. $\pi$, maliyetleriyle birlikte $D_f$ için böyle bir potansiyel olsun. Bir $a = (v, w)$ ileri yayı için, yani $f(a) < u(a)$ için, $c_\pi(a) \ge 0$ der. $w$'den $v$'ye giden bir $\bar a$ ters yayı için, yani $f(a) > 0$ için, $-c(a) + \pi(w) - \pi(v) \ge 0$ der. Bu, $c_\pi(a) \le 0$'dır.

*3'ten 1 çıkar.* Koşul, $D_f$'nin bütün yaylarının indirgenmiş maliyetlerinin negatif olmadığını söyler. $f'$ bir olurlu akış olsun ve @lem:fcut-difference içindeki $C_i$ döngülerini alın. @eq:spst-telescope gereğince bir döngünün maliyeti $c$ ve $c_\pi$ için aynıdır. Demek ki her $c(C_i) = c_\pi(C_i) \ge 0$'dır ve @eq:fcut-difference gereğince $c(f') \ge c(f)$ olur.
:::

@eq:fcut-slack koşulunu üç tür yay için bir kural olarak okuyun. *Zarar eden bir yay hiçbir şey taşımaz. Kâr eden bir yay doludur. Kısmen kullanılan bir yay ne kâr ne zarar eder.* Bunlar, doğrusal programın tamamlayıcı gevşeklik koşullarıdır (@prop:pldy-slackness). Fiyatlar, dualinin bilinmeyenleridir. C4'te, kapasitesiz durumda yalnızca iki tür güzergâh vardır (@prop:lpsx-transport-dual).

::: example ex:fcut-transport (Dükkânlar için fiyatlar)
İkinci plan P'den X'e 3, P'den Y'ye 1, P'den Z'ye 1, Q'dan Y'ye 1 ve Q'dan Z'ye 3 gönderir. Maliyeti $6 + 3 + 6 + 1 + 6 = 22$'dir. P ve Q'da $\pi = 0, 2$, X, Y ve Z'de $2, 3, 6$ fiyatlarını alın. İndirgenmiş maliyetler şunlardır.

| | X | Y | Z |
| --- | --- | --- | --- |
| P | $2 + 0 - 2 = 0$ | $3 + 0 - 3 = 0$ | $6 + 0 - 6 = 0$ |
| Q | $4 + 2 - 2 = 4$ | $1 + 2 - 3 = 0$ | $2 + 2 - 6 = -2$ |

QX güzergâhının zararı 4'tür ve hiçbir şey taşımaz. QZ güzergâhının kârı 2'dir ve 3 tonla doludur. Öbür bütün güzergâhların indirgenmiş maliyeti 0'dır. Demek ki 22 en küçük maliyettir ve bunu beş sayı ispatlar.

Kârın kendi başına da bir anlamı vardır. QZ'deki kamyon dördüncü bir ton taşıyabilseydi maliyet 2 düşerdi. Kapasite 4 iken en iyi plan P'den X ve Y'ye 3 ve 2 ton, Q'dan Z'ye 4 ton gönderir ve maliyeti $6 + 6 + 8 = 20$'dir.
:::

::: pitfall pit:fcut-price-signs (Fiyat hangi yönde artar?)
Kullanılan bir yay boyunca fiyat en az taşıma maliyeti kadar artar: $\pi(w) \ge \pi(v) + c(a)$. Bu, Bölüm 3'ün işaretidir (@pit:spst-sign). Öbür işareti kullanan kitaplarda fiyatlar düşer. Formülünüzü dolu bir yayla deneyin; böyle bir yay kâr etmelidir.
:::

::: check chk:fcut-costs
1. X dükkânı 2 ton, Z dükkânı 5 ton istiyor. Olurlu bir plan var mıdır? En iyi planın maliyeti nedir ve @ex:fcut-transport içindeki fiyatlar bunu hâlâ ispatlar mı?
2. Bir plan P'den X'e 1 ton, P'den Z'ye 4 ton, Q'dan X'e 2 ton ve Q'dan Y'ye 2 ton gönderiyor. Artık ağında bir negatif döngü bulun.
3. Bütün maliyetler 1 artıyor. Şimdi en iyi planlar hangileridir? Bu, öbür her ağ için de doğru mudur?
:::
