---
title: "Ölçüsü 0 olan bir küme"
source: content/N13-harmonic-analysis/12-kakeya/03-hkk-besicovitch.md
source_hash: "02d668f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ağaçların limiti

Ağacın alanı pozitiftir ve yalnızca tek bir üçgenin yönlerinde doğru parçaları vardır. Şimdi kuruluşu gittikçe küçülen komşulukların içinde yineleriz. Bunun için üçgenlerin uzağa gitmemesi gerekir.

::: lemma lem:hkk-refine (Bir komşuluktaki ağaçlar) {lean="none: new; Mathlib has no such construction"}
$T$ bir üçgen, $U \supset T$ bir açık küme ve $\varepsilon > 0$ olsun. $U$'nun içinde, birleşimlerinin alanı $\varepsilon$'dan küçük olan ve aşağıdaki özelliği taşıyan sonlu sayıda üçgen vardır. $T$'nin köşesinden tabanının bir noktasına giden her doğru parçasının, bu üçgenlerden birinin köşesini tabanının bir noktasıyla birleştiren ötelenmiş bir kopyası vardır.
:::

::: proof
$d > 0$, $T$'nin $U$'nun tümleyenine uzaklığından küçük olsun. $T$'nin tabanını uzunlukları $d$'den küçük parçalara bölün ve bölme noktalarını köşeyle birleştirin. Elde ettiğimiz üçgenlerin her birine @thm:hkk-perron teoremini, @eq:hkk-perron içindeki çarpan $\varepsilon/|T|$'den küçük olacak biçimde $\alpha$ ve $k$ ile uygulayın. O zaman ağaçların alanlarının toplamı $\varepsilon$'dan küçüktür. İnce bir üçgen tabana paralel hareket eder ve tabanı, uzunluğu $d$'den küçük olan bir doğru parçasının içinde kalır. Demek ki $d$'den az yer değiştirir ve $U$'nun içinde kalır. $T$'nin köşesinden tabana giden her doğru parçası ince üçgenlerden birinin içindedir ve onunla birlikte taşınır.
:::

::: theorem thm:hkk-besicovitch (Besicovitch) {lean="none: new; Mathlib has no Besicovitch sets"}
$\mathbb{R}^2$'de, ölçüsü $0$ olan ve her yönde bir birim doğru parçası içeren kompakt bir küme vardır.
:::

Küme, ağaçların bir limiti olmalıdır. Ama doğru parçalarının bir limiti kümenin içinde kalmalıdır, bu yüzden küçülen kapalı komşulukların kesişimini alırız.

::: proof
$T$, köşeleri $(-1, 0)$, $(1, 0)$ ve $(0, 1)$ olan üçgen olsun. $(0, 1)$'den tabana giden doğru parçalarının uzunluğu en az $1$'dir. Yönleri, düşey eksenle en çok $\frac\pi4$'lük bir açı yapan yönlerdir.

Üçgenlerin sonlu $F_0, F_1, \dots$ birleşimlerini ve sınırlı $U_0, U_1, \dots$ açık kümelerini şöyle kurarız:
$$ F_i \subset U_i , \qquad \overline{U_{i+1}} \subset U_i , \qquad |\overline{U_i}| \le 2^{-i} \quad (i \ge 1) . $$ {#eq:hkk-nested}
$F_0 = T$ olsun ve $U_0$, $T$'yi içeren sınırlı bir açık küme olsun. $F_i$ ve $U_i$ biliniyorsa @lem:hkk-refine lemmasını $F_i$'nin her üçgenine $U_i$ içinde uygulayın. Bütün yeni üçgenlerin $F_{i+1}$ birleşiminin alanı $2^{-i-1}$'den küçük olabilir. Bu, $U_i$'nin kompakt bir alt kümesidir. $F_{i+1}$'in kapalı $\eta$ komşulukları $\eta \to 0$ için azalarak $F_{i+1}$'e gider, alanları da öyle. Demek ki küçük bir $\eta$ için açık $\eta$ komşuluğu $U_{i+1}$, @eq:hkk-nested özelliklerini taşır.

$K_1 = \bigcap_i \overline{U_i}$ olsun. Bu küme kompakttır ve alanı $0$'dır. $I$, $T$'nin köşesinden tabana giden bir doğru parçası olsun. @lem:hkk-refine lemmasındaki özellik ve tümevarım gereğince $F_i$ ötelenmiş bir $I + v_i$ kopyası içerir. $v_i$ vektörleri sınırlıdır, çünkü $U_0$ sınırlıdır. Demek ki bir alt dizi bir $v$ vektörüne yakınsar. Her $m$ ve bütün $i \ge m$ için $I + v_i \subset U_i \subset \overline{U_m}$'dir. $\overline{U_m}$ kapalı olduğundan $I + v \subset \overline{U_m}$'dir. Dolayısıyla $I + v \subset K_1$'dir.

Demek ki $K_1$, düşey eksenle açısı en çok $\frac\pi4$ olan her yönde bir birim doğru parçası içerir. $K_1$'in $\frac\pi2$ açısıyla dönmüşünde öteki yönler vardır ve iki kümenin birleşiminde yönlerin hepsi vardır.
:::

Bu $B$ kümesiyle $B \times [0, 1]$ kümesi $\mathbb{R}^3$'te bir Besicovitch kümesidir (@exr:hkk-product) ve aynı biçimde $n \ge 2$ olan her $\mathbb{R}^n$'de bir tane vardır.

::: pitfall
İspat, iğnenin $K_1$ içinde dönebildiğini söylemez. Birbirine yakın iki yönün doğru parçaları birbirinden uzak olabilir, çünkü ince üçgenler yer değiştirmiştir. İğneyi döndürmek için aralarında yollar gerekir.
:::

## İğne döner

$T_j$ ince üçgeninde iğne köşenin çevresinde, $T_j$'nin bir kenarından ötekine dönebilir. Sıradaki ince üçgen aynı yönle, ama başka bir yerde başlar. Demek ki paralel iki doğru parçası arasında, az alana mal olan bir yol gerekir.

::: lemma lem:hkk-pal (Pál bağlantıları) {lean="none: new; Mathlib has no such construction"}
$I$ ve $I'$ düzlemde paralel birim doğru parçaları ve $\eta > 0$ olsun. Alanı $\eta$'dan küçük olan ve içinde bir iğnenin $I$'dan $I'$'ne sürekli hareket edebildiği kompakt bir küme vardır.
:::

::: proof
$I$ ve $I'$ aynı doğru üzerindeyse iğne onun boyunca hareket eder ve alan $0$'dır. Değilse $h$, paralel iki doğrunun uzaklığı ve $0 < \varphi < \min(\eta, \frac\pi2)$ olsun. Birinci doğruyu bir $A$ noktasında, ikinci doğruyu bir $A'$ noktasında, $\varphi$ açısıyla kesen bir doğru alın. İğne, bir ucu $A$'ya gelinceye dek birinci doğru üzerinde hareket eder. $A$'nın çevresinde $\varphi$ açısıyla döner ve aynı uç $A'$'ne gelinceye dek üçüncü doğru boyunca hareket eder. $A'$'nün çevresinde $\varphi$ açısıyla geri döner ve ikinci doğru üzerinde $I'$'ne gider. Doğru parçalarının alanı $0$'dır. Yarıçapı $1$ olan iki daire diliminin her birinin alanı $\frac\varphi2$'dir (@fig:hkk-pal).
:::

::: figure fig:hkk-pal {fig=n13-hkk-pal width=0.9}
Paralel doğrular üzerindeki iki iğne arasında, $\varphi = 12^\circ$ olan bir Pál bağlantısı. İki daire diliminin alanı $\varphi = 0.209$'dur. Daha küçük bir açı, doğrular arasında daha uzun bir yol ama daha az alan gerektirir.
:::

::: theorem thm:hkk-needle (Küçük bir alanda iğne) {lean="none: new; Mathlib has no such construction"}
Her $\varepsilon > 0$ için, alanı $\varepsilon$'dan küçük olan ve içinde bir birim iğnenin, sonunda iki ucu yer değiştirmiş olacak biçimde, sürekli hareket edebildiği kompakt bir küme vardır.
:::

::: proof
$T$, @thm:hkk-besicovitch teoreminin ispatındaki üçgen olsun. Yüksekliği $1$'dir ve köşesindeki açı diktir. @thm:hkk-perron gereğince $T$'nin, $N = 2^k$ olmak üzere, alanı $\frac\varepsilon4$'ten küçük olan bir $T_1, \dots, T_N$ ağacı vardır. $T_j$'nin $V_j$ köşesindeki $1$ yarıçaplı daire dilimi $T_j$'nin içindedir, çünkü $T_j$'nin yüksekliği $1$'dir. Demek ki iğne $T_j$'nin içinde, bir ucu $V_j$'de olmak üzere, sol kenardan sağ kenara dönebilir.

$T_j$'nin sağ kenarı ile $T_{j+1}$'in sol kenarı, $T$'nin aynı doğru parçasının ötelenmiş kopyalarıdır. Demek ki @lem:hkk-pal gereğince bir iğne $T_j$'nin sağ kenarından $T_{j+1}$'in sol kenarına, alanı $\frac{\varepsilon}{4N}$'den küçük bir kümenin içinde gidebilir. Böyle $N - 1$ bağlantıyla iğne, alanı $\frac\varepsilon2$'den küçük bir $K_1$ kümesinin içinde $\frac\pi2$ açısıyla döner.

$K_2$, $K_1$'in $\frac\pi2$ açısıyla dönmüşü olsun. $K_1$'deki son konum $K_2$'deki ilk konuma paraleldir ve $T_N$'nin köşesindeki uç, ilk köşedeki uca karşılık gelir. Demek ki tek bir bağlantı $K_1$'den $K_2$'ye götürür. $K_2$'den sonra iğne $\pi$ açısıyla dönmüştür. Son bir bağlantı onu, uçları yer değiştirmiş olarak, ilk konumunun doğrusuna getirir. İki bağlantının da alanı, toplam alan $\varepsilon$'dan küçük olacak kadar küçük olabilir.
:::

Ölçüsü $0$ olan, bu türden bir iğne kümesi yoktur (@exr:hkk-pal). İğne dönerken bir miktar alan taramak zorundadır ve yalnızca infimum $0$'dır.

::: check chk:hkk-besicovitch
1. @thm:hkk-besicovitch teoreminin ispatı, $\overline{U_i}$'lerin kapalı ve iç içe olmasını nerede kullanır?
2. @lem:hkk-refine neden önce $T$'yi kısa tabanlı üçgenlere böler?
3. $h = 1$ ve $\varphi = 0.001$ olan bir bağlantıda üçüncü doğru boyunca yol ne kadar uzundur?
4. Bütün $F_i$'ler bağlantılıysa ilk ispattaki $K_1$ kümesi bağlantılı mıdır?
:::
