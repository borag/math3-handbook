---
title: "Diskriminantın işareti ve kalanı"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/07-nrmd-stickelberger.md
source_hash: "fbbae3d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün diskriminantlarından bazıları $-23$, $-107$, $-108$, $-300$, $-503$, $125$ ve $2869$'dur. Pozitif olanlar da negatif olanlar da vardır. $4$ modülünde hepsi $0$ ya da $1$'dir. İki olgu da bir rastlantı değildir.

## İşaret

$r_1$, $K$'nin gerçek gömmelerinin sayısı, $r_2$ de karmaşık gömme çiftlerinin sayısı olsun; böylece $n = r_1 + 2r_2$ olur.

::: proposition prop:nrmd-sign (Diskriminantın işareti) {lean="none: this library has it only for the discriminant of the field, not for every basis"}
$K$'nin $\mathbb{Q}$ üzerindeki her $w_1, \dots, w_n$ tabanı için $\operatorname{disc}(w_1, \dots, w_n)$'nin işareti $(-1)^{r_2}$'dir. Özel olarak bu, $d_K$'nin işaretidir.
:::

@exr:nrmd-sign ispatı ister. Düşünce @prop:nrmd-square önermesindedir: karmaşık eşlenik alma, $(\sigma_i(w_j))$ matrisinin satırlarını permüte eder ve her karmaşık çiftin iki satırının yerini değiştirir.

Demek ki diskriminant kökler hakkında bilgi verir. Bir $a$ kökü olan, indirgenemez monik bir $f(x)$ polinomu için $\operatorname{disc} f$ ve $d_K$ sayılarının işareti aynıdır, çünkü oranları bir karedir. Diskriminantı negatif olan bir kübik cismin yalnız bir gerçek gömmesi, diskriminantı pozitif olanın ise üç gerçek gömmesi vardır. $x^5 - x - 1$ polinomunun diskriminantı $2869 > 0$'dır, dolayısıyla $r_2$ çift sayıdır. Yalnız bir gerçek kökü vardır, dolayısıyla $r_2 = 2$'dir.

## 4 modülündeki kalan

Bir kuadratik cisim için @eq:nrmd-quadratic gereğince $d_K \equiv 0$ ya da $1 \pmod 4$ olur. Aynısı her derecede doğrudur.

::: theorem thm:nrmd-stickelberger (Diskriminantlar üzerine Stickelberger teoremi) {lean="none: Mathlib does not have the theorem of Stickelberger that a discriminant is 0 or 1 modulo 4, whose proof splits the determinant into even and odd permutations"}
$w_1, \dots, w_n$, $K$'nin $\mathbb{Q}$ üzerinde, $K$'nin tam sayılarından oluşan bir tabanı olsun. O zaman şu geçerlidir:
$$ \operatorname{disc}(w_1, \dots, w_n) \equiv 0 \text{ ya da } 1 \pmod 4 . $$
Özel olarak $d_K \equiv 0$ ya da $1 \pmod 4$ olur.
:::

Bu, **Stickelberger diskriminant teoremi**dir (Stickelberger's discriminant theorem). İspat determinantı çift ve tek kısımlarına ayırır.

::: proof
$D = \det(\sigma_i(w_j))$ olsun; @prop:nrmd-square gereğince $D^2 = \operatorname{disc}(w_1, \dots, w_n)$ olur. Bir determinantın formülü, $\{1, \dots, n\}$'nin $\pi$ permütasyonları üzerinden bir toplamdır; çift permütasyonların işareti artı, tek permütasyonların işareti eksidir. Şöyle olsun:
$$ P = \sum_{\pi \text{ çift}} \prod_{i=1}^{n} \sigma_i(w_{\pi(i)}) , \qquad N = \sum_{\pi \text{ tek}} \prod_{i=1}^{n} \sigma_i(w_{\pi(i)}) , $$ {#eq:nrmd-even-odd}
burada boş bir toplam $0$'dır. O zaman $D = P - N$ olur.

$M \subset \mathbb{C}$, $\mathbb{Q}$'nun bütün $\sigma_i(K)$ cisimlerini içeren sonlu bir Galois genişlemesi olsun; örneğin $K$'nin bir ilkel elemanının minimal polinomunun bütün köklerinin ürettiği cisim. Onun Galois grubunda bir $\tau$ alın. $\tau\sigma_1, \dots, \tau\sigma_n$ dönüşümleri $K$'nin $n$ farklı gömmesidir, dolayısıyla başka bir sırayla $\sigma_i$'lerdir. Demek ki $\tau$, $(\sigma_i(w_j))$ matrisinin satırlarını permüte eder. Satırların bu permütasyonu çift ise $\tau(P) = P$ ve $\tau(N) = N$ olur. Tek ise $\tau(P) = N$ ve $\tau(N) = P$ olur. Her iki durumda $\tau$, $P + N$'yi ve $PN$'yi sabit bırakır.

Bu, bütün $\tau$'lar için doğrudur, dolayısıyla $P + N$ ve $PN$, $\mathbb{Q}$'nun içindedir. Bunlar aynı zamanda cebirsel tam sayıların çarpımlarının toplamlarıdır, dolayısıyla cebirsel tam sayılardır. Cebirsel tam sayı olan bir rasyonel sayı $\mathbb{Z}$'nin içindedir (A7, @prop:intx-ufd-normal). Demek ki $P + N$ ve $PN$, $\mathbb{Z}$'nin içindedir ve şu geçerlidir:
$$ \operatorname{disc}(w_1, \dots, w_n) = (P - N)^2 = (P + N)^2 - 4PN \equiv (P + N)^2 \pmod 4 . $$
Bir tam sayının karesi $4$ modülünde $0$ ya da $1$'dir.
:::

::: example ex:nrmd-even-odd (2. ve 3. derecede iki kısım)
$1, \sqrt5$ için matrisin satırları $(1, \sqrt5)$ ve $(1, -\sqrt5)$'tir. Demek ki $P = -\sqrt5$ ve $N = \sqrt5$'tir; $P + N = 0$, $PN = -5$ ve $D^2 = 20$ olur. $\omega = \frac{1 + \sqrt5}{2}$ olmak üzere $1, \omega$ için $P + N = 1$ ve $PN = -1$, ayrıca $D^2 = 1 + 4 = 5$ olur.

$x^3 - x - 1$'in bir kökünün $1, a, a^2$ kuvvetleri için, kökler $a_1, a_2, a_3$ olmak üzere, şunlar geçerlidir:
$$ P = a_2a_3^2 + a_3a_1^2 + a_1a_2^2 , \qquad N = a_3a_2^2 + a_1a_3^2 + a_2a_1^2 . $$
Burada $P + N = (a_1 + a_2 + a_3)(a_1a_2 + a_1a_3 + a_2a_3) - 3a_1a_2a_3 = 0 \cdot (-1) - 3 = -3$'tür. $D^2 = -23$ olduğundan $PN = (9 + 23)/4 = 8$ elde ederiz.
:::

Teorem, bir hesabın hızlı bir denetimidir. Bazı durumlarda bir indeksi de belirler. $m \equiv 2$ ya da $3 \pmod 4$ olmak üzere $\operatorname{disc}(w_1, \dots, w_n) = 4m$ olduğunu varsayalım. $\Lambda$, tabanın gerdiği grup olsun ve indeksinin bir $2j$ çift sayısı olduğunu varsayalım. @thm:nrmd-index gereğince $4m = (2j)^2d_K$, dolayısıyla $m = j^2d_K$ olur. $j$ çift sayı ise $4 \mid m$ olur, bu yanlıştır. $j$ tek sayı ise $j^2 \equiv 1$ ve $m \equiv d_K \equiv 0$ ya da $1 \pmod 4$ olur, bu da yanlıştır. Demek ki indeks tek sayıdır.

::: example ex:nrmd-quick (Kalanın belirlediği bir indeks)
$x^3 - x - 2$ polinomunun tam sayı kökü yoktur, dolayısıyla indirgenemezdir. Diskriminantı $4 - 108 = -104 = 4 \cdot (-26)$'dır ve $-26 \equiv 2 \pmod 4$'tür. Demek ki indeks tek sayıdır. Karesi $104 = 2^3 \cdot 13$'ü böler, dolayısıyla indeks $1$'dir ve cismin diskriminantı $-104$'tür.

$x^3 - x - 4$ için diskriminant $4 - 432 = -428 = 4 \cdot (-107)$'dir ve $-107 \equiv 1 \pmod 4$'tür. Teorem iki durumu da açık bırakır. Burada indeks $2$'dir, çünkü $(a + a^2)/2$ bir tam sayıdır. Karakteristik polinomu $x^3 - x^2 - 3x - 2$'dir.
:::

@fig:nrmd-stickelberger, $\lvert a\rvert, \lvert b\rvert \le 5$ olmak üzere $x^3 + ax + b$ ile verilen kübik cisimlerin diskriminantlarını gösterir. $-1175$'ten $473$'e kadar $42$ farklı diskriminant vardır. $2$ ve $3$ kalanlarının satırları boş kalır.

::: figure fig:nrmd-stickelberger {fig=t2-nrmd-stickelberger width=0.9}
$\lvert a\rvert, \lvert b\rvert \le 5$ olmak üzere $x^3 + ax + b$ kübik cisimlerinin $42$ diskriminantı, $4$ modülündeki kalana göre dört satırda. İki satır boştur.
:::

::: pitfall pit:nrmd-converse (Karşıtı yanlıştır)
$4$ modülünde $0$ ya da $1$ olan bazı tam sayılar hiçbir sayı cisminin diskriminantı değildir. $1$ sayısı, Bölüm 5'in ispatladığı gibi, yalnızca $\mathbb{Q}$'nun diskriminantıdır. $4$ sayısı hiçbir sayı cisminin diskriminantı değildir. 2. derecede @eq:nrmd-quadratic eşitliğinin $d = 1$ durumuna izin yoktur; 3 ya da daha yüksek derecede ise Bölüm 5'in sınırı $\lvert d_K\rvert > 12$ verir. $-23$ sayısı hem bir kübik cismin hem de $\mathbb{Q}(\sqrt{-23})$'ün diskriminantıdır.
:::

::: check chk:nrmd-stickelberger
1. $\mathbb{Q}(\sqrt[5]{2})$'nin diskriminantının işareti nedir?
2. Derecesi 4 olan bir cismin diskriminantı $-275$'tir. Kaç gerçek gömmesi vardır?
3. Bir polinomun bir $a$ kökü için $\operatorname{disc}(1, a, a^2) = -152 = 4 \cdot (-38)$'dir. $a$'nın indeksi nedir?
4. $x^3 + bx + c$'nin bir kökünün $1, a, a^2$ kuvvetleri için $P + N$'yi bulun.
:::
