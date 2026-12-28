---
title: İzodiyametrik eşitsizlik
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/03-hcov-isodiametric.md
source_hash: "c067d756"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N6, Hausdorff ölçüsü ile hacim arasındaki kesin sabiti ispatsız olarak ifade etti. Eksik olan adım, tek bir küme hakkında bir teoremdir. İspat, kümeyi adım adım daha yuvarlak hâle getirir.

## Çapı d olan bir küme, çapı d olan bir yuvarın içinde olmayabilir

::: pitfall pit:hcov-ball (Yanlış ispat)
“Çapı $d$ olan bir küme, çapı $d$ olan bir yuvarın içindedir, bu yüzden hacmi en çok bu yuvarın hacmi kadardır.” İlk yarı yanlıştır. Kenarı $1$ olan bir eşkenar üçgenin çapı $1$'dir. Onu içeren en küçük diskin yarıçapı $\frac{1}{\sqrt3} = 0.577$'dir, $\frac12$ değildir.
:::

İddia, $A = -A$ koşulunu sağlayan bir $A$ kümesi için doğrudur. $x \in A$ ise $-x \in A$ olur, dolayısıyla $2|x| \le \operatorname{diam} A$ elde edilir. O hâlde plan, bir kümenin yerine, çapı büyütmeden, aynı hacme sahip simetrik bir küme koymaktır.

::: definition def:hcov-steiner (Steiner simetrizasyonu)
$e \in \mathbb{R}^n$ bir birim vektör, $e^\perp$ ise $e$'ye ortogonal vektörlerin uzayı olsun ve $A \subset \mathbb{R}^n$ bir Borel kümesi olsun. $x \in e^\perp$ için $A_x = \{ t \in \mathbb{R} : x + te \in A \}$ olsun. $A$'nın $e$ yönündeki **Steiner simetrizasyonu** (Steiner symmetrization) şudur:
$$ A^s = \big\{ x + te : x \in e^\perp , \ A_x \ne \varnothing , \ |t| \le \tfrac12 |A_x| \big\} . $$ {#eq:hcov-steiner}
:::

$e$'ye paralel her doğru, $A$'yı belli bir uzunluğu olan bir kümede keser. Simetrizasyon bu kümenin yerine, aynı uzunlukta olan ve orta noktası $e^\perp$ içinde bulunan bir doğru parçası koyar. Buradaki $s$ harfi “simetrizasyon” sözcüğünün yerine geçer ve bir boyut değildir.

::: example ex:hcov-triangle (İki yönde bir üçgen)
$T$, köşeleri $(0, 0)$, $(4, 0)$ ve $(1, 3)$ olan üçgen olsun. Alanı $6$, çapı $\sqrt{18} = 4.243$'tür. $(0, 1)$ yönünde, $x$ üzerindeki kirişin uzunluğu $0 \le x \le 1$ için $3x$, $1 \le x \le 4$ için $4 - x$'tir. Dolayısıyla $T^s$, köşeleri $(0, 0)$, $(1, \pm\frac32)$ ve $(4, 0)$ olan deltoittir. Alanı $6$, çapı $4$'tür.

Şimdi deltoidi $(1, 0)$ yönünde simetrize edin. $y$ yüksekliğindeki kirişinin uzunluğu $|y| \le \frac32$ için $4 - \frac83 |y|$ olur. Sonuç, köşeleri $(\pm 2, 0)$ ve $(0, \pm\frac32)$ olan eşkenar dörtgendir; alanı yine $6$, çapı yine $4$'tür. Bu küme orijine göre simetriktir, bu yüzden orijin merkezli, $2$ yarıçaplı diskin içindedir. @fig:hcov-steiner ilk adımı gösteriyor.
:::

::: figure fig:hcov-steiner {fig=n20-hcov-steiner width=0.95}
Düşey yönde Steiner simetrizasyonu. Üçgenin $x = 2$ üzerindeki kirişinin uzunluğu $2$'dir. Kiriş, orta noktası yatay eksenin üzerine gelene kadar kendi doğrusu boyunca hareket eder. Çap $4.243$'ten $4$'e iner.
:::

::: lemma lem:hcov-steiner (Hacim ve çap)
$A \subset \mathbb{R}^n$ kompakt ve $e$ bir birim vektör olsun. O zaman şunlar geçerlidir:

1. $A^s$ kompakttır ve $|A^s| = |A|$ olur;
2. $\operatorname{diam} A^s \le \operatorname{diam} A$;
3. $A^s$, $e^\perp$'e göre yansıma için simetriktir. $A$ kümesi, $e$'ye ortogonal bir $v$ birim vektörü ile $v^\perp$'e göre yansıma için simetrikse, $A^s$ de öyledir.
:::

::: proof
*Madde 1.* $A \ne \varnothing$ alabiliriz. $P \subset e^\perp$, $A_x \ne \varnothing$ koşulunu sağlayan $x$'lerin kümesi olsun. Bu küme $A$'nın ortogonal izdüşümüdür, bu yüzden kompakttır. Bütün $A_x$ kümeleri sınırlı ve ortak bir $J$ aralığının içindedir. $P$ içinde $x_k \to x$ olsun. Sonsuz sayıda $k$ için $t \in A_{x_k}$ ise, $A$ kapalı olduğundan $x + te \in A$ olur. Dolayısıyla $J$ üzerinde $\limsup_k 1_{A_{x_k}} \le 1_{A_x}$ olur. $J$ üzerindeki $1 - 1_{A_{x_k}} \ge 0$ fonksiyonları için Fatou lemması gereğince şu elde edilir:
$$ \limsup_{k \to \infty} |A_{x_k}| \le |A_x| . $$ {#eq:hcov-usc}
Şimdi $x_k + t_k e \in A^s$ noktaları $x + te$ noktasına yakınsasın. O zaman $x \in P$ ve $|t| = \lim_k |t_k| \le \limsup_k \frac12 |A_{x_k}| \le \frac12 |A_x|$ olur. Dolayısıyla $A^s$ kapalıdır, ayrıca sınırlıdır. $e^\perp$ ve $e$ boyunca alınan koordinatlarda Tonelli teoremi (@thm:fub-tonelli) gereğince, her iki hacim de $\int_P |A_x| \, dx$ integraline eşittir.

*Madde 2.* $x + te$ ve $y + ue$, $A^s$'nin noktaları olsun. $a$ ve $b$, $A_x$ içindeki en küçük ve en büyük sayı olsun; $c$ ve $d$ de $A_y$ için aynı sayılar olsun. O zaman $|t| \le \frac12 (b - a)$ ve $|u| \le \frac12 (d - c)$ olur, dolayısıyla şu elde edilir:
$$ |t - u| \le \tfrac12 \big( (b - a) + (d - c) \big) = \tfrac12 \big( (b - c) + (d - a) \big) \le \max(b - c, d - a) . $$ {#eq:hcov-chords}
Maksimumun $b - c$ olduğunu varsayalım. $x + be$ ve $y + ce$ noktaları $A$'ya aittir, bu yüzden $|x - y|^2 + (t - u)^2 \le |x - y|^2 + (b - c)^2 \le (\operatorname{diam} A)^2$ olur. Maksimum $d - a$ ise $x + ae$ ve $y + de$ noktalarını kullanın.

*Madde 3.* İlk önerme @eq:hcov-steiner eşitliğinden çıkar. $R$, $v^\perp$'e göre yansıma olsun. $R$, $e^\perp$'i kendisine gönderir ve $e$'yi sabit bırakır. $R(A) = A$ ise bütün $x \in e^\perp$ için $A_{Rx} = A_x$ olur, dolayısıyla $R(A^s) = A^s$ elde edilir.
:::

## Teorem

::: theorem thm:hcov-isodiametric (İzodiyametrik eşitsizlik)
Her $A \subset \mathbb{R}^n$ kümesi için şu geçerlidir:
$$ |A| \le \omega_n \Big( \frac{\operatorname{diam} A}{2} \Big)^n , $$
burada $|A|$ dış Lebesgue ölçüsüdür ve $\operatorname{diam} \varnothing = 0$ kabul edilir.
:::

::: proof
Boş küme için ve sınırsız bir küme için gösterilecek bir şey yoktur. Diğer durumda $A$'nın $K$ kapanışı kompakttır, çapı aynıdır ve $|A| \le |K|$ olur. $K$'yi $e_1$ yönünde, sonucu $e_2$ yönünde simetrize edin ve $e_n$'ye kadar böyle devam edin. @lem:hcov-steiner gereğince son küme $K'$ kompakttır ve $|K'| = |K|$ ile $\operatorname{diam} K' \le \operatorname{diam} K$ sağlanır. Her adım kendinden önceki adımların simetrilerini korur, bu yüzden $K'$, $n$ tane $x_i \mapsto -x_i$ yansımasının hepsi için simetriktir. Bunlar birlikte $K' = -K'$ verir. Dolayısıyla her $x \in K'$ için $2|x| \le \operatorname{diam} K'$ olur ve $K'$, $\frac12 \operatorname{diam} K$ yarıçaplı, $0$ merkezli yuvarın içindedir. Buradan $|A| \le |K'| \le \omega_n (\frac12 \operatorname{diam} A)^n$ elde edilir.
:::

Buna **izodiyametrik eşitsizlik** (isodiametric inequality) denir: çapı verilen bütün kümeler arasında en büyük hacme sahip olan yuvardır. Kompakt dışbükey kümeler arasında yalnızca yuvarlar eşitlik verir (@exr:hcov-isodiametric-equality).

::: example ex:hcov-reuleaux (Reuleaux üçgeni)
Kenarı $1$ olan bir eşkenar üçgen ve her köşenin çevresinde yarıçapı $1$ olan diski çizin. Üç diskin kesişimi *Reuleaux üçgeni*dir. Bu küme, üçgenden ve üç kapaktan oluşur. Açısı $\frac\pi3$ olan her disk diliminin alanı $\frac\pi6$'dır, bu yüzden her kapağın alanı $\frac\pi6 - \frac{\sqrt3}4$, toplam alan ise $\frac{\sqrt3}4 + 3 ( \frac\pi6 - \frac{\sqrt3}4 ) = \frac{\pi - \sqrt3}2 = 0.7048$ olur. Çapı $1$'dir ve ona değen iki paralel doğru arasındaki uzaklık her zaman $1$'dir. Disk de aynı iki özelliğe sahiptir ve alanı $\frac\pi4 = 0.7854$'tür. Reuleaux üçgeninin @ex:hcov-four-numbers içindeki $d^2/a$ sayısı $1/0.7048 = 1.419$ olurdu.
:::

@fig:hcov-isodiametric altı kümeyi karşılaştırıyor. Daha fazla köşenin işe yaradığı her zaman doğru değildir: düzgün beşgenin alanı düzgün altıgenin alanından büyüktür.

::: figure fig:hcov-isodiametric {fig=n20-hcov-isodiametric width=0.95}
Çapı $1$ olan altı küme ve alanları. Reuleaux üçgeninin genişliği her yönde $1$'dir, ama alanı diskin alanının yalnızca $\%90$'ıdır.
:::

::: check chk:hcov-isodiametric
1. $(0, 0)$ noktasından $(1, 1)$ noktasına giden doğru parçasını $(0, 1)$ yönünde simetrize edin. Önceki ve sonraki uzunluk ve çap nedir?
2. @thm:hcov-isodiametric için verilen ispat neden önce kapanışa geçer?
3. Düzlemdeki bir kümenin alanı $1$'dir. Olabilecek en küçük çap nedir?
4. @eq:hcov-chords içindeki maksimum neden en az $0$'dır?
:::
