---
title: "Uzun tam diziyle çalışmak"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/03-shfc-sequences.md
source_hash: "dd6b46ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Demet kohomolojisiyle yapılan hesapların çoğu bir $0 \to \mathcal{F} \to \mathcal{G} \to \mathcal{H} \to 0$ kısa tam dizisiyle başlar. Bilmek istediğiniz demeti, daha iyi bildiğiniz iki demetin yanına koyarsınız. Bu kısım böyle dizilerin nereden geldiğini gösterir.

## Diziyi okumak

@fig:shfc-sequence uzun tam diziyi bir merdiven olarak gösterir. Tamlık üç kural verir ve bunların her biri grupların yalnızca birkaçını gerektirir.

::: figure fig:shfc-sequence {fig=g14-shfc-sequence width=0.95}
$0 \to \mathcal{F} \to \mathcal{G} \to \mathcal{H} \to 0$'ın uzun tam dizisi. Her satır bir derecedir ve $\delta$ bağlantı dönüşümleri bir satırın sonundan bir sonrakinin başına gider. İşaretli adım, $\mathcal{H}$'nin bir kesitinin $\mathcal{G}$'nin bir kesitine kaldırılıp kaldırılmadığını belirleyen adımdır.
:::

1. *Kaldırma.* $H^0(X, \mathcal{G}) \to H^0(X, \mathcal{H})$'nin koçekirdeği $H^1(X, \mathcal{F})$'nin bir alt modülüdür. $H^1(X, \mathcal{G}) = 0$ ise $H^1(X, \mathcal{F})$'nin tamamıdır.
2. *İki sıfır arasında.* $H^i(X, \mathcal{F}) = 0$ ve $H^i(X, \mathcal{H}) = 0$ ise $H^i(X, \mathcal{G}) = 0$'dır.
3. *Kaydırma.* $H^i(X, \mathcal{G}) = 0$ ve $H^{i+1}(X, \mathcal{G}) = 0$ ise $\delta : H^i(X, \mathcal{H}) \to H^{i+1}(X, \mathcal{F})$ bir izomorfizmadır. Bu, [[dimension-shifting|boyut kaydırmadır]].

Kural 2 yalnızca bir dereceye bakar. Onu sabit bir $i$ ile ve öteki dereceler hakkında hiçbir şey bilmeden kullanacağız.

## Birinci kaynak: kapalı alt şemalar

$i : Z \to X$, ideal demeti $\mathcal{I}_Z$ olan bir kapalı alt şema olsun. Birinci kaynak @eq:qcoh-ideal-sequence dizisi, yani $0 \to \mathcal{I}_Z \to \mathcal{O}_X \to i_\ast\mathcal{O}_Z \to 0$'dır. $X$ üzerindeki fonksiyonları $Z$ üzerindeki fonksiyonlarla karşılaştırır. Üçüncü demet $X$ üzerinde tanımlıdır, ama kohomolojisi $Z$'ninkidir. @prop:drvf-closed gereğince her $\mathcal{G}$ $\mathcal{O}_Z$-modülü için şu doğal izomorfizma vardır:
$$ H^i(X, i_\ast\mathcal{G}) \cong H^i(Z, \mathcal{G}) \qquad (i \geq 0) . $$ {#eq:shfc-closed}
Bu izomorfizma $\Gamma(X, \mathcal{O}_X)$ üzerinde doğrusaldır. Bunu görmek için $\mathcal{G}$'nin gevşek $\mathcal{O}_Z$-modülleriyle bir çözülümünü alın. $i_\ast$ funktörü kapalı bir alt küme için iki yandan tamdır, gevşek demetleri korur ve $\Gamma(X, i_\ast\mathcal{G}^n) = \Gamma(Z, \mathcal{G}^n)$'dir. Demek ki iki yan da aynı kompleksin kohomolojisidir. Bu nedenle $i_\ast\mathcal{G}$ yerine sık sık $\mathcal{G}$ yazarız.

$\mathcal{L}$ yerel olarak $\mathcal{O}_X$'e izomorf olduğundan dizi, bir $\mathcal{L}$ [[invertible-sheaf|tersinir demetiyle]] tensör çarpımından sonra da tam kalır. Demek ki $\mathcal{L}|_Z = i_\ast i^\ast\mathcal{L}$ olmak üzere $0 \to \mathcal{I}_Z \otimes \mathcal{L} \to \mathcal{L} \to \mathcal{L}|_Z \to 0$ dizisi de vardır. Bu dizi, bir doğru demetinin $X$ üzerindeki kesitlerini $Z$ üzerindekilerle karşılaştırır.

## İkinci kaynak: bir doğru demetinin bir kesiti

$\mathcal{L}$, $X$ üzerinde tersinir ve $s \in \Gamma(X, \mathcal{L})$ *düzenli* olsun: yerel olarak, $e$ bir taban ve $f$ sıfır bölen olmayan bir fonksiyon olmak üzere $s = f \cdot e$'dir. $D = Z(s)$, $s$'nin sıfırlarının kapalı alt şeması olsun. @prop:lbd-zeros gereğince $D$ bir efektif Cartier bölenidir ve ideal demeti, $s$ ile çarpmayla, $\mathcal{L}^{-1}$'e izomorftur. Şu iki diziyi elde ederiz:
$$ 0 \to \mathcal{L}^{-1} \xrightarrow{\ s\ } \mathcal{O}_X \to \mathcal{O}_D \to 0 , \qquad 0 \to \mathcal{O}_X \xrightarrow{\ s\ } \mathcal{L} \to \mathcal{L}|_D \to 0 . $$ {#eq:shfc-section}
İkincisi, birincisinin $\mathcal{L}$ ile tensör çarpımından sonraki hâlidir. Kısım 1.1'in birinci dizisi, $s = xy$ ve $\mathcal{L} = \mathcal{O}(2)$ ile bu türdendir.

::: example ex:shfc-points (Doğrunun r noktasındaki değerler)
$X = \mathbb{P}^1_k$ olsun ve $Z$, koordinatları $k$'de olan $r \geq 1$ farklı noktanın bir kümesi olsun. $r$ doğrusal formun bir $s$ çarpımı bu noktalarda, her birinde birinci mertebeden, sıfır olur. Her $d$ tam sayısı için $s$ kesiti şu diziyi verir:
$$ 0 \to \mathcal{O}(d - r) \xrightarrow{\ s\ } \mathcal{O}(d) \to \mathcal{O}(d)|_Z \to 0 . $$ {#eq:shfc-points}
Sağdaki demetin kesitleri, her nokta için bir değer olmak üzere, $k^r$'dir. @thm:qcoh-sections gereğince derecesi $d$ olan formların $\Gamma(X, \mathcal{O}(d))$ uzayının boyutu $d \geq 0$ için $d + 1$'dir ve uzay $d < 0$ için $0$'dır.

$0 \leq d < r$ olsun. Derecesi $d$ olan sıfırdan farklı bir formun en çok $d$ sıfırı vardır, dolayısıyla $\Gamma(X, \mathcal{O}(d)) \to k^r$ dönüşümü birebirdir. Kural 1 gereğince $H^1(X, \mathcal{O}(d - r))$ uzayı, boyutu $r - d - 1$ olan bir alt uzay içerir. $d = 0$ için bu, Kısım 1.1'in sayımıdır: iki noktada $1$ boyut, üç noktada $2$ boyut eksiktir. $d = r - 1$ için hiçbir şey eksik değildir. $r$ noktadaki değerleri verilmiş, derecesi $r - 1$ olan tam olarak bir form vardır; bu, Lagrange'ın interpolasyon formülüdür. $d = -1$ için form yoktur ve $H^1(X, \mathcal{O}(-1 - r))$, $k^r$'yi içerir.
:::

## Üçüncü kaynak: bir filtrasyon

Bir demet sık sık katmanlardan kurulur. O zaman kohomolojisini katmanlar denetler.

::: lemma lem:shfc-filtration (Katmanlar) {lean="none: the statement is left to a later pass, with the results that use it"}
$\mathcal{F}$, bir $X$ uzayı üzerinde, alt demetlerle şu sonlu filtrasyonu olan bir değişmeli grup demeti olsun:
$$ 0 = \mathcal{F}_0 \subseteq \mathcal{F}_1 \subseteq \cdots \subseteq \mathcal{F}_m = \mathcal{F} . $$ {#eq:shfc-filtration}
Bir $i \geq 0$ tam sayısını sabitleyin.

1. $j = 1, \dots, m$ için $H^i(X, \mathcal{F}_j/\mathcal{F}_{j-1}) = 0$ ise $H^i(X, \mathcal{F}) = 0$'dır.
2. $\mathcal{F}_j$'ler, $k$-doğrusal içermelerle, bir $k$ cismi üzerinde vektör uzayı demetleri olsun. O zaman $\dim_k H^i(X, \mathcal{F}) \leq \sum_{j=1}^m \dim_k H^i(X, \mathcal{F}_j/\mathcal{F}_{j-1})$'dir.
:::

::: proof
Şu dizileri
$$ 0 \to \mathcal{F}_{j-1} \to \mathcal{F}_j \to \mathcal{F}_j/\mathcal{F}_{j-1} \to 0 \qquad (j = 1, \dots, m) $$ {#eq:shfc-layers}
birbiri ardınca kullanırız. $H^i(X, \mathcal{F}_{j-1}) \to H^i(X, \mathcal{F}_j) \to H^i(X, \mathcal{F}_j/\mathcal{F}_{j-1})$ parçası tamdır. Demek ki dıştaki iki grup $0$ ise $H^i(X, \mathcal{F}_j) = 0$'dır; 2. maddede ise boyutu en çok onların boyutlarının toplamıdır. Başlangıç $H^i(X, \mathcal{F}_0) = 0$'dır ve $j$ üzerinde tümevarım $\mathcal{F}_m = \mathcal{F}$ ile biter. 2\. maddede diziler $\underline{k}$ sabit demeti üzerindeki modüllerin dizileridir, dolayısıyla bütün dönüşümler $k$-doğrusaldır.
:::

@fig:shfc-filtration tümevarımı üç katman için gösterir.

::: figure fig:shfc-filtration {fig=g14-shfc-filtration width=0.95}
Üç katmanlı bir $\mathcal{F}$ demeti ve onu kuran iki dizi. Önce $\mathcal{F}_1$ ve ikinci katman $\mathcal{F}_2$'yi, sonra $\mathcal{F}_2$ ve üçüncü katman $\mathcal{F}$'yi verir. Sabit bir $i$ için bütün katmanlarda $H^i = 0$ ise sıfır, iki dizi boyunca yukarı çıkar.
:::

2\. maddede $\leq$ işaretinin yerine $=$ konamaz. İki katman arasındaki bir bağlantı dönüşümü, $i$ derecesindeki bir sınıf ile $i + 1$ derecesindeki bir sınıfın birbirini götürmesine yol açabilir; bir alıştırma böyle bir demet kurar.

Lemmanın asıl kullanımı, nilpotent fonksiyonları olan bir şemadır. $\mathcal{J}$, $X$ üzerinde, bir $r \geq 1$ için $\mathcal{J}^r = 0$ olan bir kuazi koherent ideal demeti olsun. Nilpotent bir fonksiyon her asal idealde bulunduğundan, onun $X_0$ kapalı alt şemasının noktaları $X$'inkilerle aynıdır. Bir $X$ Noether şeması üzerinde bütün nilpotent fonksiyonların ideal demeti bu biçimdedir ve o zaman $X_0 = X_{\mathrm{red}}$'dir. Gerçekten de $X$ sonlu sayıda afin açık kümeyle örtülür ve bunların her biri üzerinde idealin sonlu sayıda üreteci vardır.

::: proposition prop:shfc-thickening (Nilpotent fonksiyonlar) {lean="none: the statement uses the cohomology of quasi-coherent sheaves, which Mathlib does not have"}
$X$ bir şema, $\mathcal{J}$, bir $r \geq 1$ için $\mathcal{J}^r = 0$ olan bir kuazi koherent ideal demeti ve $X_0$, $\mathcal{J}$'nin kapalı alt şeması olsun. Bir $i > 0$ tam sayısını sabitleyin. Aşağıdakiler denktir.

1. $X_0$ üzerindeki her $\mathcal{G}$ kuazi koherent demeti için $H^i(X_0, \mathcal{G}) = 0$'dır.
2. $X$ üzerindeki her $\mathcal{F}$ kuazi koherent demeti için $H^i(X, \mathcal{F}) = 0$'dır.

$X$ Noether ise iki ifadede de “kuazi koherent” yerine “koherent” konduğunda aynısı geçerlidir.
:::

::: proof
$\iota : X_0 \to X$ kapalı daldırma olsun. 2'yi varsayın ve $\mathcal{G}$, $X_0$ üzerinde kuazi koherent olsun. O zaman $\iota_\ast\mathcal{G}$, $X$ üzerinde kuazi koherenttir; $X$ Noether ve $\mathcal{G}$ koherent ise koherenttir. @eq:shfc-closed gereğince $H^i(X_0, \mathcal{G}) = H^i(X, \iota_\ast\mathcal{G}) = 0$ elde ederiz.

1'i varsayın ve $\mathcal{F}$, $X$ üzerinde kuazi koherent olsun. $m \geq 0$ için $\mathcal{J}^m\mathcal{F}$, $\mathcal{J}^{\otimes m} \otimes \mathcal{F} \to \mathcal{F}$'nin görüntüsü olsun. Kuazi koherenttir (@prop:qcoh-operations). $\mathcal{F} = \widetilde{M}$ ve $\mathcal{J} = \widetilde{J}$ olan bir $\operatorname{Spec} A$ afin açık kümesi üzerinde bu, $J^mM$'nin demetidir. Şu filtrasyonu elde ederiz:
$$ 0 = \mathcal{J}^r\mathcal{F} \subseteq \mathcal{J}^{r-1}\mathcal{F} \subseteq \cdots \subseteq \mathcal{J}\mathcal{F} \subseteq \mathcal{F} . $$ {#eq:shfc-powers}
Katmanları olan $\mathcal{Q}_m = \mathcal{J}^m\mathcal{F}/\mathcal{J}^{m+1}\mathcal{F}$'ler kuazi koherenttir ve $\mathcal{J}\mathcal{Q}_m = 0$'dır. Demek ki $\mathcal{O}_X$, $\mathcal{Q}_m$ üzerinde $\mathcal{O}_X/\mathcal{J} = \iota_\ast\mathcal{O}_{X_0}$ aracılığıyla etki eder. $X_0$ ve $X$ uzayları aynıdır, dolayısıyla bir $\mathcal{G}_m$ $\mathcal{O}_{X_0}$-modülü için $\mathcal{Q}_m = \iota_\ast\mathcal{G}_m$'dir. $\operatorname{Spec} A$ üzerinde bu, $J^mM/J^{m+1}M$ $A/J$-modülünün $\operatorname{Spec} A/J$ üzerindeki demetidir, dolayısıyla kuazi koherenttir. 1 ve @eq:shfc-closed gereğince her $m$ için $H^i(X, \mathcal{Q}_m) = H^i(X_0, \mathcal{G}_m) = 0$'dır. Şimdi @lem:shfc-filtration, $H^i(X, \mathcal{F}) = 0$ verir.

$X$ Noether ve $\mathcal{F}$ koherent ise $M$, $A$ Noether halkası üzerinde sonlu üretilmiştir. Alt modülleri ve bunların bölüm modülleri de öyledir ve ispattaki bütün demetler koherenttir.
:::

İspat sıfırı yalnızca $\mathcal{O}_{X_0}$ için değil, $X_0$ üzerindeki bütün $\mathcal{G}$ demetleri için gerektirir. $X_0$, üzerinde bir $\mathcal{L}$ tersinir demeti bulunan bir şema ve $X$, $\varepsilon^2 = 0$ olmak üzere $\mathcal{O}_{X_0} \oplus \mathcal{L}\varepsilon$ halka demetiyle birlikte aynı uzay olsun. O zaman $H^i(X, \mathcal{O}_X) = H^i(X_0, \mathcal{O}_{X_0}) \oplus H^i(X_0, \mathcal{L})$'dir. $X_0 = \mathbb{P}^1_k$ ve $\mathcal{L} = \mathcal{O}(-2)$ için, birinci toplanan ne olursa olsun, $i = 1$'de ikinci toplanan sıfırdan farklıdır.

## İki açık küme

Dördüncü bir araç demeti değiştirmez, uzayı keser. $U$ ve $V$ açık olmak üzere $X = U \cup V$ için @thm:drvf-mayer-vietoris teoreminin Mayer-Vietoris dizisi vardır.

::: example ex:shfc-two-origins (İki orijinli doğru)
$X$, bir $k$ cismi üzerinde iki orijinli doğru olsun (@ex:schm-two-origins). Her ikisi de $\mathbb{A}^1_k = \operatorname{Spec} k[t]$'ye eşit olan iki $U_1$ ve $U_2$ açık kümesinin birleşimidir ve $U_1 \cap U_2$, orijini çıkarılmış doğrudur. $\mathcal{O}_X$ için Mayer-Vietoris dizisinin başı şudur:
$$ 0 \to \Gamma(X, \mathcal{O}_X) \to k[t] \oplus k[t] \xrightarrow{\ (f, g) \mapsto f - g\ } k[t, t^{-1}] \xrightarrow{\ \delta\ } H^1(X, \mathcal{O}_X) . $$ {#eq:shfc-two-origins}
Demek ki $\Gamma(X, \mathcal{O}_X) = k[t]$'dir ve hiçbir fonksiyon iki orijini ayırmaz. Ortadaki dönüşümün görüntüsü $k[t]$'dir. Demek ki $H^1(X, \mathcal{O}_X)$, $t^{-1}, t^{-2}, \dots$ sonsuz tabanı olan $k[t, t^{-1}]/k[t]$ uzayını içerir.

$\mathbb{P}^1_k$ doğrusuyla karşılaştırın. Onun iki açık kümesi $t \mapsto t^{-1}$ ile yapıştırılmıştır, dolayısıyla ortadaki dönüşüm $k[t] \oplus k[t^{-1}] \to k[t, t^{-1}]$'dir. Bu örtendir ve hiçbir sınıf görmeyiz.
:::

Her iki durumda da dizinin bir sonraki terimi $H^1(\mathbb{A}^1_k, \mathcal{O})^2$'dir. Bölüm 2 bu grubun $0$ olduğunu ispatlar. Demek ki bütün sınıfları görürüz.

::: check chk:shfc-sequences

1. Her $i > 0$ için $H^i(X, \mathcal{F}) = 0$ olsun. $H^i(X, \mathcal{G}) \to H^i(X, \mathcal{H})$ dönüşümü hakkında $i = 0$ için ve $i > 0$ için ne bilirsiniz?
2. @ex:shfc-points örneğinde $r = 4$ ve $d = 1$ alın. $(1 : 0)$, $(1 : 1)$, $(1 : -1)$, $(0 : 1)$ noktaları ve $2$'den farklı karakteristik için, $k^4$'ün, hiçbir doğrusal formun değer vektörü olmayan bir vektörünü verin. $\alpha x + \beta y$'nin bu koordinatlardaki değerlerini kullanın.
3. $X = \operatorname{Spec} k[t]/(t^3)$ ve $\mathcal{J}$, $(t)$ idealinin demeti olsun. $\mathcal{F} = \mathcal{O}_X$ için @eq:shfc-powers filtrasyonunu yazın ve katmanlarını verin.
:::
