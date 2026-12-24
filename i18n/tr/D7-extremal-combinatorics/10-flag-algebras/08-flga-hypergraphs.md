---
title: Hiperçizgeler
source: content/D7-extremal-combinatorics/10-flag-algebras/08-flga-hypergraphs.md
source_hash: "646fe08f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üçlüler için aynı düzenek

@sec:flga-flags ile @sec:flga-semidefinite arasındaki kısımlarda (ikisi de dâhil) hiçbir şey ayrıtların iki köşeli olmasına bağlı değildir. *3-çizge*, 3-düzgün bir hiperçizgedir. Tip, $[k]$ üzerinde bir 3-çizgedir; bayrak, tipi geren, numaralanmış $k$ tane kökü olan bir 3-çizgedir; yoğunluklar, çarpımlar, ortalamalar ve sertifikalar da aynı sözcüklerle tanımlanır. Bütün ispatlar aynı kalır, çünkü yalnızca rastgele köşe kümelerinden söz ederler.

Başlıca çözülmemiş durum, Bölüm 2'deki Turán problemidir: $\pi(K_4^{(3)})$ değerini, yani hiçbir dört noktanın dört üçlüsünün hepsini içermediği üçlülerin en büyük yoğunluğunu bulun. @prop:esst-turan-construction gereğince bu değer en az $\frac59$'tir ve Turán bunun $\frac59$ olduğu sanısını ortaya atmıştır [@turan1941].

::: example ex:flga-first-bounds (Dörtyüzlü için ilk sınırlar)
$\mathcal{G}$, $K_4^{(3)}$ içermeyen 3-çizgelerin sınıfı olsun. Hiç kare kullanmadan, @thm:flga-certificate şunu söyler: $\pi(K_4^{(3)})$, $\mathcal{G}$'nin $m$ köşeli bir üyesinin en büyük yoğunluğundan büyük değildir. $m = 4$ için bu $\frac34$'tür. $m = 5$ için $\frac{7}{10}$'dir, çünkü 10 üçlünün en çok 7'si mümkündür (@ex:esst-decaen-small).

Şimdi $m = 4$ ile bir kare alalım. Büyüklüğü 2 olan tipi ve büyüklüğü 3 olan bayrakları kullanalım: iki kökün ve üçüncü köşenin bir ayrıt olduğu $e$ bayrağı ve bunların bir ayrıt olmadığı $\bar e$ bayrağı. $i = 0, 1, 2, 3$ için 4 köşe üzerinde $i$ ayrıtlı tek bir 3-çizge $T_i$ vardır. İki kök seçelim ve öteki köşelere $x$ ve $y$ diyelim. Köklerin $x$ ile ve $y$ ile oluşturduğu üçlüler, dört üçlünün rastgele bir ikilisidir. Bu yüzden $T_i$'de her ikisinin ayrıt olma olasılığı $\binom i2 / 6$, tek birinin ayrıt olma olasılığı $i(4 - i)/6$, hiçbirinin ayrıt olmama olasılığı $\binom{4-i}{2}/6$'dır. $(e - 2\bar e)^2$ ifadesinin değeri bu üç durumda $1$, $-2$ ve $4$'tür. Buna göre
$$ [\![ (e - 2 \bar e)^2 ]\!] = 4\, T_0 + T_1 - \tfrac12 T_2 - \tfrac12 T_3 . $$ {#eq:flga-tetrahedron-square}
$T_0, \dots, T_3$'ün ayrıt yoğunlukları $0, \frac14, \frac12, \frac34$'tür. Karenin altıda biriyle $\frac23, \frac{5}{12}, \frac{5}{12}, \frac23$ değerlerini elde ederiz. O hâlde $\pi(K_4^{(3)}) \le \frac23$.
:::

Bu, @thm:esst-decaen ile verilen de Caen sınırıdır, şimdi bir satırlık aritmetik olarak. Daha iyi bir sınır daha büyük $m$ gerektirir.

## Yıllara göre sınırlar

Tablo ve @fig:flga-tetrahedron, $\pi(K_4^{(3)})$ için literatürde bulduğumuz üst sınırları gösteriyor.

| Yıl | Üst sınır | Kaynak | Durum |
|---|---|---|---|
| 1983 | $\frac23 = 0.666\dots$ | de Caen [@decaen1983] | ispat, @thm:esst-decaen |
| 1999 | $\frac{3 + \sqrt{17}}{12} = 0.59359\dots$ | Chung ve Lu [@chunglu1999] | ispat |
| 2010 | $0.561666$ | Razborov [@razborov2010] | bayrak cebirleri, sayısal hesaplama |
| 2012 | $0.5615$ | Baber [@baber2012] | bayrak cebirleri, ön baskı |
| 2026 | $0.557789$ | Jeong ve diğerleri [@jeong2026] | ön baskı, ikinci sürüm, Ekim 2026, hakem denetiminden geçmemiş |

::: figure fig:flga-tetrahedron {fig=d7-flga-tetrahedron width=0.9}
$K_4^{(3)}$'ün Turán yoğunluğu için yıllara göre üst sınırlar. Yatay doğru, Turán'ın kuruluşundan gelen $\frac59 = 0.555\dots$ alt sınırıdır. Dolu noktalar hakemli makalelerdeki ispatlar, içi boş daireler sayısal sonuçlar ya da ön baskılardır. Soldaki ölçek 0.55'ten başlar.
:::

Sanı hâlâ çözülmemiştir. 2026 yılının iki ön baskısı yeni sayılar getirdi. Aralık 2026'da ikisi de hakem denetiminden geçmemişti ve bu bölümde hiçbir şey onlara bağlı değildir. G. Jeong ve diğerlerinin 23 Eylül 2026 tarihli ön baskısı, 2 Ekim tarihli ikinci sürümünde $\pi(K_4^{(3)}) < 0.557789$ sınırını iddia ediyor. Yedi köşe için, dereceler üzerinde ek bir koşulla, kesin bir sertifika ve Lean 4'te biçimsel bir ispat bildiriyor [@jeong2026]. B. Lidický ve J. Volec'in 24 Ekim 2026 tarihli ön baskısı daha büyük yarı tanımlı programlar çözüyor ve bu problem için sayısal hesaplamayla $0.55753$ değerini bildiriyor [@lidickyvolec2026]. Sertifikaları kontrol etmedik.

Problemin zor olmasının bir nedeni, en iyi olduğu sanılan 3-çizgenin biricik olmamasıdır. Yoğunluğu $\frac59$ olan üstel sayıda farklı kuruluş vardır [@keevash2011] ve @exr:esst-second-construction bunların bazılarını verir. @prop:flga-sharp gereğince bunların her biri, keskin bir sertifika için zorunlu eşitlikler verir. A. A. Razborov, bir koşulun daha eklendiği bir durumu çözdü. Bir 3-çizge $K_4^{(3)}$ içermiyorsa ve ayrıca gerdiği ayrıt sayısı tam olarak 1 olan dört köşe yoksa, yoğunluğu en çok $\frac59 + o(1)$'dir [@razborov2010]. Bunu ispatsız ifade ediyoruz.

## İki akraba

*Bir ayrıtı eksik dörtyüzlü.* $K_4^{(3)-}$, dört köşesi ve üç ayrıtı olan 3-çizge olsun. P. Frankl ve Z. Füredi'nin yinelemeli bir kuruluşu $\pi(K_4^{(3)-}) \ge \frac27 = 0.2857\dots$ verir [@franklfuredi1984]. R. Baber ve J. Talbot, bayrak cebirleriyle $0.2871$ üst sınırını ispatladı [@babertalbot2011]. [@lidickyvolec2026] ön baskısı, yine sayısal hesaplamayla, $0.2865$ değerini bildiriyor. Kesin değer bilinmiyor.

*Sıkı döngüler.* $C_\ell^{(3)}$ sıkı döngüsünün köşeleri $0, \dots, \ell - 1$, ayrıtları da $\ell$ modülüne göre bütün $\{i, i+1, i+2\}$ kümeleridir. $\ell$, 3 ile bölünüyorsa bu döngü tam 3-parçalı bir 3-çizgenin içinde bulunur, dolayısıyla Turán yoğunluğu 0'dır (@cor:esst-partite-zero). N. Kamčev, S. Letzter ve A. Pokrovskiy, 3 ile bölünmeyen yeterince büyük bütün $\ell$ değerleri için yoğunluğun $2\sqrt3 - 3 = 0.464\dots$ olduğunu ispatladı [@kamcev2024]. Bunu ispatsız ifade ediyoruz. 3 Haziran 2025 tarihli, hakem denetiminden geçmemiş bir ön baskı, aynısını 3 ile bölünmeyen her $\ell \ge 7$ için iddia ediyor [@bodnar2025]. Bu sayı irrasyonel olduğundan, rasyonel matrisli hiçbir sertifikanın $B$ sınırı değildir.

Birçok kesin sonuç da vardır. V. Falgas-Ravry ve E. R. Vaughan, yarı tanımlı yöntemle çeşitli 3-çizge ailelerinin Turán yoğunluklarını buldu ve Flagmatic adlı programları ücretsiz kullanılabilir [@falgasravry2013].

::: check chk:flga-hypergraphs
1. İzomorfizma farkıyla 4 köşeli kaç 3-çizge vardır? Bu sayı neden bu kadar küçüktür?
2. @ex:flga-first-bounds, $m = 4$ ile ve hiç kare kullanmadan $\pi(K_4^{(3)-})$ için ne verir?
3. Tablodaki satırlardan hangisi bu kitapta kâğıt üzerinde tam bir ispattır?
:::
