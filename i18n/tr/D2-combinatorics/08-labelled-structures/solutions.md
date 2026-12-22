---
title: Çözümler
source: content/D2-combinatorics/08-labelled-structures/solutions.md
source_hash: "f0706562"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lbl-classes
1. $[0], [1], [2], [3]$ kümelerinin involüsyonlarının sayıları $1, 1, 2, 4$'tür, bu yüzden seri $1 + x + x^2 + \frac23 x^3$ ile başlar.
2. Simetriler ayrıtın iki ucunun ve öteki iki köşenin yerlerini değiştirir, bu yüzden $s = 4$ olur ve $24/4 = 6$ çizge vardır, her köşe çifti için bir tane.
3. Yeniden etiketlenen kelime $4 9 3 8$'dir ve $9 3 8 4$ kelimesinin indirgemesi $4 1 3 2$'dir.
:::

::: answer chk:lbl-constructions
1. @eq:lbl-product ile $\binom{5}{1} \cdot 1 \cdot 3! = 30$ tane vardır. Her biri, tek bir etiket ile öteki dört etiketin bir devirli permütasyonundan oluşur.
2. $1/(2 - \exp x)$ ifadesinin katsayıları 75 verir. Örten fonksiyon sayıları $1, 14, 36, 24$'tür ve toplamları 75'tir.
3. Bunlar $\operatorname{SET}_2(\operatorname{CYC}(\mathcal{Z}))$ sınıfını oluşturur ve serileri $\frac12 \bigl( \log \frac{1}{1 - x} \bigr)^2$'dir. $x^4$'ün katsayısı $\frac12 \bigl( \frac23 + \frac14 \bigr) = \frac{11}{24}$'tür, yani 11 tane vardır: 8 tanesi bir 3-devir ve bir sabit nokta içerir, 3 tanesi iki 2-devir içerir.
:::

::: answer chk:lbl-exponential
1. $c_5 = 1024 - (1 \cdot 1 \cdot 64 + 4 \cdot 1 \cdot 8 + 6 \cdot 4 \cdot 2 + 4 \cdot 38 \cdot 1) = 1024 - 296 = 728$.
2. $c_1, c_2, c_3, c_4 = 1, 1, 3, 16$ ile: $g_2 = 2$, $g_3 = 2 + 2 + 3 = 7$ ve $g_4 = 7 + 6 + 9 + 16 = 38$.
3. @eq:lbl-exp-bivariate içindeki $u^2$'nin katsayısı $\frac12 C(x)^2$'dir. Burada $C(x)$, @eq:lbl-connected serisidir.
:::

::: answer chk:lbl-restricted
1. $t_7 = 76 + 6 \cdot 26 = 232$ ve $t_8 = 232 + 7 \cdot 76 = 764$.
2. Seri $\exp(x^2/2)$'dir ve $x^6/6!$'in katsayısı $6!/(2^3 \cdot 3!) = 15$'tir.
3. Çarpım $u^4 + 6u^3 + 11u^2 + 6u$'dur, bu yüzden $c(4, 2) = 11$.
:::

::: answer chk:lbl-trees
1. $\exp T$ içindeki $x^3$'ün katsayısı $\frac32 + 1 + \frac16 = \frac83$'tür, bu yüzden $t_4 = 4! \cdot \frac83 = 64 = 4^3$.
2. Devirli noktalar, bir 3-devir oluşturan 1, 2, 3 ile 6 sabit noktasıdır. 1'in ağacı 4 ve 5'i içerir: 4, 1'in çocuğudur ve 5, 4'ün çocuğudur. 2, 3 ve 6'nın ağaçları tek köşelidir.
3. Bir orman üç yalnız köşeden oluşur. Altı ormanda bir ayrıt ve bir yalnız köşe vardır: ayrıt için 3, onun kökü için 2 seçim vardır. Dokuz orman köklü ağaçtır. Toplam $16 = 4^2$'dir.
:::

::: answer chk:lbl-alternating
1. 1324, 1423, 2314, 2413 ve 3412.
2. $2 E_5 = 5 + 4 \cdot 2 + 6 \cdot 1 + 4 \cdot 2 + 5 = 32$, bu yüzden $E_5 = 16$.
3. 4\. satır $0, 2, 4, 5, 5$ ve 5. satır $0, 5, 10, 14, 16, 16$'dır. Böylece $E_4 = 5$, $E_5 = 16$ olur ve $E_6 = 61$, 5. satırın toplamıdır.
:::

## Alıştırmalar

::: solution exr:lbl-small-egf
1. Büyüklüğü en az 2 olan kavanozların serisi $\exp x - 1 - x$'tir. Uzunluğu $2m$ olan devirli permütasyonların sayısı $(2m - 1)!$'dir, bu yüzden serileri $\sum_m x^{2m}/(2m) = \frac12 \log \frac{1}{1 - x^2}$'dir.
2. Bir $f$ fonksiyonu $[n]$ kümesini $f^{-1}(1), \dots, f^{-1}(m)$ küme dizisine ayırır; bunların bazıları boş olabilir ve hiçbirinin üzerinde bir yapı yoktur. Böylece fonksiyonlar $\operatorname{SEQ}_m(\mathcal{U}) = \mathcal{U} \star \dots \star \mathcal{U}$ sınıfını oluşturur ve @lem:smb-exp-log gereğince bu sınıfın serisi $(\exp x)^m = \exp(mx)$'tir. Serinin $m^n$ katsayıları fonksiyonların sayısıyla uyuşur.
3. Bu $\mathcal{Z} \star \mathcal{U}$'dur: işaretli bir etiket ve ötekilerin kavanozu. Büyüklüğü $n$ olan $n! \, [x^n] \, x \exp x = n$ nesne vardır, işaretli etiketin her seçimi için bir tane.
:::

::: solution exr:lbl-involutions-small
1. Birim permütasyon; altı transpozisyon $(12), (13), (14), (23), (24), (34)$; ve üç çarpım $(12)(34)$, $(13)(24)$, $(14)(23)$.
2. Değerler $1, 1, 2, 4, 10, 26, 76$'dır. $n = 6$ için toplam $1 + 15 + 45 + 15 = 76$'dır ve $t_5 + 5 t_4 = 26 + 50 = 76$.
:::

::: solution exr:lbl-connected-small
1. Orta köşesi 1, 2 ya da 3 olan üç yol ve üçgen.
2. Yol için $s = 2$ ve yol 12 çizge verir. Yıldız için $s = 6$ ve yıldız 4 çizge verir; döngü için $s = 8$ ve döngü 3 çizge verir. Kuyruklu üçgen için $s = 2$ ve 12 çizge verir; kirişli döngü için $s = 4$ ve 6 çizge verir; tam çizge için $s = 24$ ve 1 çizge verir. Toplam 38'dir.
3. Pay $n = 10$ için yaklaşık $0.98045$, $n = 12$ için yaklaşık $0.99414$'tür ve $1 - n/2^{n-1}$ değerine yakındır.
:::

::: solution exr:lbl-cycles-three
1. $A = \exp(x + x^2/2 + x^3/3)$, bu yüzden @lem:smb-exp-log gereğince $A' = (1 + x + x^2) A$. $x^n/n!$'in katsayısı indirgeme bağıntısını verir.
2. $1, 1, 2, 6, 18, 66, 276, 1212$.
3. $[5]$ kümesinin bir 4-devir içeren bir permütasyonunun tek bir sabit noktası vardır, bu yüzden bunlardan $5 \cdot 3! = 30$ tane vardır; ayrıca $4! = 24$ tane 5-devir vardır. Böylece $a_5 = 120 - 30 - 24 = 66$.
:::

::: solution exr:lbl-blocks-two-three
1. @prop:lbl-restricted-blocks gereğince $\exp(x^2/2 + x^3/6)$.
2. $n = 0, \dots, 9$ için $1, 0, 1, 1, 3, 10, 25, 105, 385, 1540$.
3. Üç ikiliye $6!/(2^3 \cdot 3!) = 15$ bölüntü, iki üçlüye $\frac12 \binom{6}{3} = 10$ bölüntü vardır; toplam 25.
:::

::: solution exr:lbl-no-fixed-maps
1. Her $i$ için $f(i) \ne i$ olacak biçimde $n - 1$ seçim vardır, bu yüzden $(n - 1)^n$ tane vardır.
2. Bir sabit nokta, ağaçlardan oluşan devirlerin kümesinde uzunluğu 1 olan bir devirdir. Uzunluğu 1 olan devirler $\operatorname{CYC}_1(\mathcal{T})$ sınıfını oluşturur ve serisi $T$'dir. Böylece sabit noktası olmayan dönüşümler, öteki devirlerin $\operatorname{SET}$ sınıfını oluşturur ve serisi $\exp \bigl( \log \frac{1}{1 - T} - T \bigr) = \exp(-T)/(1 - T)$'dir.
3. $T = x + x^2 + \frac32 x^3 + \dots$ ile $\exp(-T) = 1 - x - \frac12 x^2 - \frac23 x^3 + \dots$ ve $1/(1 - T) = 1 + x + 2x^2 + \frac92 x^3 + \dots$ elde ederiz. Çarpım $1 + 0 \cdot x + \frac12 x^2 + \frac43 x^3 + \dots$'tür ve $n = 1, 2, 3$ için $0, 1, 8$ verir.
:::

::: solution exr:lbl-zigzag-eight
1. 6'dan 8'e kadar satırlar $0, 16, 32, 46, 56, 61, 61$, sonra $0, 61, 122, 178, 224, 256, 272, 272$, sonra $0, 272, 544, 800, 1024, 1202, 1324, 1385, 1385$'tir. Böylece $E_7 = 272$, $E_8 = 1385$ olur ve $E_9 = 7936$, 8. satırın toplamıdır.
2. $2 E_8 = 2 (E_0 E_7 + 7 E_1 E_6 + 21 E_2 E_5 + 35 E_3 E_4) = 2 (272 + 427 + 336 + 350) = 2 \cdot 1385$.
3. $E_n/n!$ değerinin $2 (2/\pi)^{n+1}$'e oranı $n = 5$ için $1.0014$, $n = 10$ için yaklaşık $1 - 6 \cdot 10^{-6}$'dır. Oran hızla 1'e yakınsar. Bölüm 11 bunu $\sec x + \tan x$ fonksiyonunun $x = \pi/2$ noktasındaki kutbuyla açıklar.
:::

::: solution exr:lbl-fubini
1. $(2 - \exp x) A = 1$ eşitliğinden $2A = 1 + \exp x \cdot A$ buluruz. $n \ge 1$ için $x^n/n!$'in katsayısı $2 a_n = \sum_{k=0}^{n} \binom{n}{k} a_{n-k}$ verir ve $k = 0$ terimi $a_n$'dir. İddiayı elde etmek için bunu çıkarın. Sözle söylersek, ilk blok $k$ etiketten oluşan boş olmayan bir kümedir ve öteki bloklar geri kalanın sıralı bir küme bölüntüsünü oluşturur.
2. $1, 1, 3, 13, 75, 541, 4683$.
3. $k$ bloklu sıralı bir küme bölüntüsü, $k$ bloklu bir küme bölüntüsü ile bloklarının bir sıralamasıdır ve $k!$ sıralama vardır.
:::

::: solution exr:lbl-rooted-forests
1. $[2]$ üzerinde iki yalnız köşe ile kökü 1 ya da 2 olan ayrıt vardır, yani $3 = 3^1$. $[3]$ üzerinde @chk:lbl-trees içinde olduğu gibi 16 tane vardır.
2. Yeni $n + 1$ köşesini ormanın her ağacının köküne bağlayın ve kök olarak $n + 1$'i alın. $n + 1$ kökünü çıkarmak bunu geri alır. $r$ ve $n + 1$ etiketlerinin yer değiştirmesi, kökü $r$ olan ağaçlardan kökü $n + 1$ olan ağaçlara bir eşlemedir, bu yüzden $n + 1$ kökün her biri için ağaç sayısı aynıdır.
:::

::: solution exr:lbl-even-cycles
1. $L = \sum_{m \ge 1} x^{2m}/(2m)$ olsun. O zaman $L' = x/(1 - x^2)$, dolayısıyla $B' = L' B$. Ayrıca $2L = \log \frac{1}{1 - x^2}$, bu yüzden @lem:smb-exp-log gereğince $B^2 = \exp(2L) = 1/(1 - x^2)$.
2. $(1 - x^2) B' = x B$ içindeki $x^n/n!$'in katsayıları $b_{n+1} - n (n - 1) b_{n-1} = n \, b_{n-1}$ verir, yani $b_{n+1} = n^2 b_{n-1}$. $b_0 = 1$ ve $b_1 = 0$ ile bu, iddiaları verir.
3. $n = 4$ için: 6 tane 4-devir ve iki 2-devirden oluşan 3 permütasyon, bütün devirlerinin uzunluğu çift sayı olan 9 permütasyon verir. Birim permütasyon ve bir 3-devri olan 8 permütasyon, bütün devirlerinin uzunluğu tek sayı olan 9 permütasyon verir.
:::

::: hint exr:lbl-exp-formula-proof
Madde 2 için, teoremin ispatındaki gibi $\exp C$'nin türevini alın ve $n$ üzerinden tümevarım kullanın. Madde 3'te yalnızca $c_1$ sıfırdan farklıdır: $g_n = 1$ olan nesneler kavanozlardır ve bağlantılı parçaları tek etiketlerdir.
:::

::: hint exr:lbl-dobinski-polynomial
Madde 1'de $u^k x^n/n!$ teriminin katsayısı $S(n, k)$'dır ve Cauchy çarpımının ikinci serisi, toplamı $e^{-u}$ olan $\sum_i (-u)^i/i!$ olur. Madde 3'te türev, $u \exp x$ ile serinin çarpımıdır.
:::

::: hint exr:lbl-connected-mappings
Değerler $1, 3, 17, 142, 1569$'dur. $k$ devirli noktası olan bağlantılı bir dönüşüm, $k$ noktanın bir seçimi, bu noktalar üzerinde bir devir ve kökleri bu $k$ nokta olan, $[n]$ üzerinde köklü bir ormandır. $[n]$ üzerindeki, kökleri verilmiş $k$ nokta olan köklü ormanların sayısının $k \, n^{n-k-1}$ olduğunu kullanın.
:::

::: hint exr:lbl-mean-cycles
$u^{\overline{n}} = \prod_{j=0}^{n-1} (u + j)$ ifadesinin $u$'ya göre türevi $u^{\overline{n}} \sum_j 1/(u + j)$'dir. Madde 3 için, verilen $k$ etiketlik bir kümenin $\sigma$'nın bir devri olma olasılığı $(k - 1)! \, (n - k)!/n!$'dir ve böyle $\binom{n}{k}$ küme vardır.
:::

::: hint exr:lbl-andre
Madde 1'de, @thm:lbl-andre teoreminin ispatındaki gibi seri için bir diferansiyel denklem arayın. Madde 2'de en büyük etiket köktür ve onun solundaki ve sağındaki parçalar iki alt ağacı verir. Madde 3'te bir elemanın ancak ve ancak sol komşusu kendisinden küçükse bir sol çocuğu, ancak ve ancak sağ komşusu kendisinden küçükse bir sağ çocuğu vardır.
:::

::: hint exr:lbl-riddell
$y^e$ ağırlığı bileşenler üzerinde çarpımsaldır, bu yüzden @thm:lbl-exponential-formula ispatı ağırlıklarla da işler. $[4]$ üzerindeki bağlantılı çizgelerden 3, 4, 5 ve 6 ayrıtlı olanların sayıları sırasıyla $16, 15, 6, 1$'dir.
:::

::: hint exr:lbl-gilbert
Halkalara izin verilirse $[n]$ üzerinde $2^{\binom{n}{2} + n}$ çizge vardır. $[1], [2], [3]$ üzerindeki bağlantılı olanların sayıları $2, 4, 32$'dir: halkalar bağlantılı bir basit çizge üzerinde serbestçe seçilebilir.
:::

::: hint exr:lbl-joyal
Bir tür, her sonlu $U$ kümesini bir sonlu $F[U]$ kümesine ve her $U \to V$ eşlemesini bir $F[U] \to F[V]$ eşlemesine, bileşkeye uyacak biçimde gönderir. Madde 3 için, fazladan nokta bir devri keser ve onu, kendisinden sonra başlayan bir diziye çevirir.
:::
