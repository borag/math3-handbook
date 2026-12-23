---
title: "Bir kapalı alt şemanın patlatılması"
source: content/G13-schemes/07-proj/07-prj-blow-up.md
source_hash: "31f2467a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Rees cebiri bir şema verir

Düzlemin orijinini patlatmak için G7, $(x, y) \mapsto (x : y)$'nin grafiğinin kapanışını alır. Bir $A$ halkasının bir $I = (f_0, \dots, f_r)$ ideali için aynı biçimde $q \mapsto (f_0(q) : \dots : f_r(q))$'nun grafiğinin kapanışını isteriz. $f_i$'ler arasındaki, katsayıları $A$'da olan homojen bağıntılar, $A[It] = \bigoplus_{n \ge 0} I^nt^n$ [[rees-algebra|Rees cebirinin]] (@def:acmp-rees-algebra) $f_it$ elemanları arasındaki bağıntılardır. Demek ki Rees cebiri kapanışın koordinat halkasıdır. Yalnızca $I$'ya bağlıdır ve $I$'nın sonsuz sayıda üreteci olabilir.

::: definition def:prj-blow-up (Bir kapalı alt şemanın patlatılması) {lean="none: Mathlib has no blow-ups"}
$X = \operatorname{Spec} A$ ve $Z = \operatorname{Spec} A/I$ bir kapalı alt şema olsun. $X$'in $Z$ boyunca patlatması, yani **kapalı alt şemanın patlatılması** (blow-up of a closed subscheme), şu morfizmadır:
$$ b : \operatorname{Bl}_Z X = \operatorname{Proj} A[It] \to X . $$ {#eq:prj-blow-up}
$E = b^{-1}(Z) = Z \times_X \operatorname{Bl}_Z X$ kapalı alt şeması **patlatmanın istisnai böleni**dir (exceptional divisor of a blow-up).
:::

$f \in I$ için $A[I/f]$, $A_f$'nin, $A$'nın görüntüsünün ve $a \in I$ olan $a/f$ kesirlerinin ürettiği alt halkası olsun.

::: proposition prop:prj-blow-up-pieces (Bir patlatmanın parçaları) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
1. $f$, $I$'nın üreteçlerini tararsa $D_+(ft)$ kümeleri $\operatorname{Bl}_Z X$'i örter ve $D_+(ft) = \operatorname{Spec} A[I/f]$'dir.
2. $A[I/f]$'de $f$ elemanı sıfır bölen değildir ve $I \cdot A[I/f] = f \cdot A[I/f]$'dir. Demek ki $E$, $D_+(ft)$ üzerinde tek bir $f = 0$ denklemiyle verilir.
3. $b$ morfizması $X \setminus Z$ üzerinde bir izomorfizmadır ve $b^{-1}(X \setminus Z)$, $\operatorname{Bl}_Z X$'te yoğundur.
4. $E = \operatorname{Proj} \bigoplus_n I^n/I^{n + 1}$'dir.
5. $I$, $r + 1$ elemanla üretiliyorsa $\operatorname{Bl}_Z X$, $A$ üzerinde, $\mathbb{P}^r_A$'nın bir kapalı alt şemasıdır. Demek ki $b$ projektif ve hastır.
:::

::: proof
1. $ft$ elemanları $S_\bullet = A[It]$'nin $S_+$ idealini üretir, dolayısıyla $D_+(ft)$'ler örter. $S_{(ft)}$'nin bir elemanı, $a \in I^n$ ile $at^n/(ft)^n$'dir. Onu $a/f^n \in A_f$'ye göndeririz. $S_{(ft)}$'de, ancak ve ancak bir $m$ için $f^ma = 0$ ise $0$'dır ve bu, ancak ve ancak $A_f$'de $a/f^n = 0$ ise geçerlidir. Demek ki dönüşüm birebirdir ve görüntüsü, $a \in I^n$ olan bütün $a/f^n$'lerin kümesidir. Bu, $A[I/f]$'dir.
2. $A_f$'de $f$ elemanı tersinirdir, dolayısıyla bir alt halkada sıfır bölen değildir. $a \in I$ için $a = f \cdot (a/f)$'dir.
3. $a \in I$ olan $D(a)$ üzerinde ideal birim ideal olur ve @prop:prj-base-change gereğince $\operatorname{Proj} A_a[t] = \operatorname{Spec} A_a$'yı elde ederiz. Bu kümeler $X \setminus Z$'yi örter. $D_+(ft)$ üzerinde $X \setminus Z$'nin ters görüntüsü, 2. madde gereğince $D(f)$'dir. $f$ sıfır bölen olmadığından bu yoğundur: $D(fh) = \emptyset$ ise $fh$ nilpotenttir, dolayısıyla $h$ nilpotenttir.
4. Bu, $A \to A/I$ için @prop:prj-base-change önermesidir, çünkü $I^n \otimes_A A/I = I^n/I^{n + 1}$'dir.
5. $f_0, \dots, f_r$ üreteçleri için $x_i \mapsto f_it$ olan $A[x_0, \dots, x_r] \to A[It]$ homomorfizması örtendir. @prop:prj-maps ve @thm:prj-projective-proper kullanın.
:::

Herhangi bir $X$ şemasının bir $Z$ kapalı alt şeması için yapıştırırız. Bir $U = \operatorname{Spec} A$ afin açık kümesi ve $g \in A$ için $A[It]_g = A_g[I_gt]$'dir, dolayısıyla $U$'nun patlatması $D(g)$'nin patlatmasına kısıtlanır. İki $U$ ve $U'$ afin açık kümesinin kesişimi, $U$'da $D(g)$ biçiminde ve $U'$'de $D(g')$ biçiminde olan kümelerle örtülür. Böyle bir küme üzerinde iki patlatma da aynı halkanın aynı ideal boyunca patlatmasıdır. Bu özdeşleştirmeler daha küçük kümeler üzerinde uyuşur ve $b : \operatorname{Bl}_Z X \to X$'i ve $E$'yi elde ederiz (@thm:lrs-glue-spaces).

İdealin adı bekleyebileceğinizden daha az önemlidir. $I^d$'nin Rees cebiri, $A[It]$'nin, dereceleri $d$ ile bölünen parçasıdır. Demek ki @prop:prj-veronese gereğince $I$ ve $I^d$ ideallerinin patlatması aynıdır. Ama sıfır kümesi aynı olan $(x, y)$ ve $(x^2, y)$'nin patlatmaları farklıdır (@ex:prj-two-blow-ups). $I$ nilpotent ise bütün $D_+(ft)$'ler boştur, patlatma da öyle. Patlatmanın bir evrensel özelliği vardır: $I$'yı yerel olarak, sıfır bölen olmayan tek bir elemanla üretilir yapmanın en iyi yoludur. Bölüm 9'da, doğru demetleriyle, ifade edilir ve ispatlanır.

## Öz dönüşükler ve G7'nin patlatması

::: proposition prop:prj-strict (Öz dönüşük) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
$Y = \operatorname{Spec} A/J$, $X = \operatorname{Spec} A$'nın bir kapalı alt şeması olsun. O zaman $\operatorname{Bl}_{Y \cap Z} Y$, $\operatorname{Bl}_Z X$'in bir kapalı alt şemasıdır. $D_+(ft)$ üzerinde ideali, $A[I/f] \to (A/J)_f$'nin çekirdeğidir. $\operatorname{Bl}_Z X$'in, $b^{-1}(Y \setminus Z)$'yi içeren en küçük kapalı alt şemasıdır.
:::

::: proof
$\bar{I} = (I + J)/J$, $Y \cap Z = Y \times_X Z$'nin $A/J$'deki ideali olsun. $A[It] \to (A/J)[\bar{I}t]$ homomorfizması örtendir, dolayısıyla @prop:prj-maps patlatmaların bir kapalı daldırmasını verir. $D_+(ft)$ üzerinde bu $A[I/f] \to (A/J)[\bar{I}/f] \subseteq (A/J)_f$'dir ve bu, çekirdeği verir. $D_+(ft) \setminus E$ kümesi $D(f) = \operatorname{Spec} A_f$'dir ve $Y \setminus Z$ orada $\operatorname{Spec} (A/J)_f$'dir. $D_+(ft)$'nin, ideali $K$ olan bir kapalı alt şeması onu, ancak ve ancak $K$, $(A/J)_f$'de $0$'a giderse içerir. Demek ki çekirdek, mümkün olan en büyük $K$'dir.
:::

Bu kapalı alt şema $Y$'nin *öz dönüşüğüdür*. Herhangi bir $X$ şemasının bir $Y$ kapalı alt şeması için, $X$'in afin açık kümeleri üzerindeki öz dönüşükler, patlatmalar gibi, yapışır. Öz dönüşük $b^{-1}(Y)$ değildir; $b^{-1}(Y)$, $Y \cap Z$'nin her noktası üzerindeki lifin tamamını içerir. Bir yüzeyin pürüzsüz bir $p$ noktasından geçen bir $C$ eğrisi ve $Z = \{p\}$ için bu, bir sonraki önerme gereğince, @def:blw-transforms tanımının öz dönüşüğüdür.

::: proposition prop:prj-blow-up-g7 (G7 ile uyuşma) {lean="none: the statement uses blow-ups, which Mathlib does not have"}
$k$ cebirsel kapalı, $X \subseteq \mathbb{P}^n$, @thm:schm-varieties teoreminin $W$ şemasıyla bir kuazi projektif varyete ve $p \in X$ olsun. O zaman, indirgenmiş $\{p\}$ noktasıyla, $\operatorname{Bl}_{\{p\}} W$, @def:blw-variety tanımının $X$'in $p$'deki patlatması dediği varyetenin şemasıdır. $X$'e izdüşümler uyuşur.
:::

::: proof
İki kuruluş da $X$ üzerinde yereldir ve ikisi de $X \setminus \{p\}$ üzerinde birim dönüşümdür. Demek ki $X$'in yerine, bir $\mathbb{A}^n \subseteq \mathbb{P}^n$ afin uzayında, $p$ orijin olmak üzere, $p$'nin bir $U$ afin açık komşuluğunu koyabiliriz. $A = k[U]$ olsun. $x_1, \dots, x_n$ koordinatları $p$'nin $A$'daki $\mathfrak{m}$ idealini üretir. G7'de patlatma, $q \in U \setminus \{p\}$ olan bütün $(q, (x_1(q) : \dots : x_n(q)))$'lerin kümesinin $U \times \mathbb{P}^{n - 1}$'deki $\widetilde{U}$ kapanışıdır.

@prop:prj-blow-up-pieces gereğince $B = \operatorname{Bl}_{\{p\}} \operatorname{Spec} A$ şeması, $\mathbb{P}^{n - 1}_A = \operatorname{Spec} A \times_k \mathbb{P}^{n - 1}_k$'nin bir kapalı alt şemasıdır ve koordinatları $x_it$'lerdir. $x_j \ne 0$ parçası üzerinde, bir $q \ne p$ üzerindeki bir noktanın $x_i/x_j$ homojen koordinatları $x_i(q)/x_j(q)$ değerleridir. Demek ki $B$'nin $U \setminus \{p\}$ üzerindeki kapalı noktaları grafiğin noktalarıdır. 3\. madde gereğince $B$'de yoğundurlar. Bu yüzden $B$'nin kapalı noktaları $\widetilde{U}$'yu oluşturur. $A$ indirgenmiş olduğundan $A[\mathfrak{m}/x_j] \subseteq A_{x_j}$ halkaları indirgenmiştir. Demek ki $B$, bu küme üzerindeki indirgenmiş kapalı alt şemadır (@prop:fpr-reduced) ve bu, $\widetilde{U}$ varyetesinin şemasıdır. $X = \{p\}$ ise $\mathfrak{m} = 0$'dır ve iki patlatma da boştur.
:::

## İki örnek

::: example ex:prj-two-blow-ups (Düzlemin çift katlı bir noktanın ideali boyunca patlatması)
$A = k[x, y]$ olsun. $(x, y)$ boyunca patlatmanın parçaları $k[x, y/x]$ ve $k[y, x/y]$, yani iki düzlemdir (@ex:mph-blow-up). Şimdi $I = (x^2, y)$ olsun. Parçalar şunlardır:
$$ A[y/x^2] = k[x, s], \ y = sx^2 , \qquad A[x^2/y] = k[x, y, u]/(uy - x^2) , $$ {#eq:prj-blow-up-pieces}
ve $s = 1/u$ ile yapıştırılmışlardır. İkinci halka için $uy - x^2$'nin indirgenemez olduğuna, $y$'nin onun modülünde sıfır bölen olmadığına ve $y$'yi tersinir yaparsak iki halkanın da $k[x, y, y^{-1}]$ olduğuna dikkat edin. Birinci parça bir düzlemdir. İkincisi @fig:prj-homogeneous içindeki kuadrik konidir. $uy - x^2$'nin $-2x$, $u$, $y$ türevleri ve denklem, karakteristik $2$'de de, yalnızca orijinde birlikte sıfır olur. Demek ki pürüzsüz bir yüzeyin patlatmasının tekil bir noktası olabilir.

İstisnai bölen birinci parçada $x^2 = 0$, ikincisinde ise $y = 0$'dır ve orada geriye $k[x, u]/(x^2)$ kalır. Demek ki $E$, $k[x]/(x^2)$ üzerindeki projektif doğru, yani çift katlı bir doğrudur. $y = cx^2$ parabolü onunla $s = c$'de kesişir. $c \ne 0$ olan bir $y = cx$ doğrusunun öz dönüşüğü için $u = x/c$'dir ve öz dönüşük tekil noktadan geçer (@fig:prj-blow-up).
:::

::: figure fig:prj-blow-up {fig=g13-prj-blow-up width=0.95}
Düzlemin $(x^2, y)$ boyunca patlatması. Solda: üç $y = cx^2$ parabolü ve orijinden geçen bir doğru. Ortada: koordinatları $x$ ve $s$ olan parçada paraboller $s = c$ doğrularıdır. Sağda: $uy = x^2$ parçası bir konidir ve doğru onun tepe noktasından geçer. Kalın çizgi istisnai bölendir.
:::

::: example ex:prj-arithmetic-blow-up (Tam sayılar üzerindeki afin doğrunun bir kapalı noktası)
$A = \mathbb{Z}[x]$, $p$ bir asal sayı ve $I = (p, x)$, $p$ üzerindeki lifteki $0$ noktasının ideali olsun. Parçalar şunlardır:
$$ A[x/p] = \mathbb{Z}[s], \ x = ps , \qquad A[p/x] = \mathbb{Z}[x, u]/(ux - p) , $$ {#eq:prj-arithmetic-pieces}
ve $s = 1/u$ ile yapıştırılmışlardır. İstisnai bölen, birinci parçada, halkası $\mathbb{F}_p[s]$ olan $p = 0$, ikincide ise, halkası $\mathbb{F}_p[u]$ olan $x = 0$'dır. Demek ki $E = \mathbb{P}^1_{\mathbb{F}_p}$'dir.

Patlatmanın $\mathbb{Z}$'nin $p$ asalı üzerindeki lifi daha büyüktür. Birinci parçada $E$'dir. İkincide halkası $\mathbb{F}_p[x, u]/(xu)$'dur. Bu, $E$ ile $u = 0$ doğrusunun, yani $\mathbb{A}^1_{\mathbb{F}_p}$'nin öz dönüşüğünün birleşimidir ve bunlar tek bir noktada kesişir. Öteki bütün asallar üzerinde hiçbir şey değişmez.

Bir $c$ tam sayısı, $\mathbb{A}^1_{\mathbb{Z}}$'nin $x = c$ kapalı alt şemasını verir. Bu, ancak ve ancak $p \mid c$ ise noktadan geçer. Birinci parçada $s = c/p$ olur, dolayısıyla $E$ ile, $p$ modülünde $c/p$'de kesişir. Böyle iki $c$ ve $c'$ sayısını patlatma, ancak ve ancak $p^2$ modülünde $c \not\equiv c'$ ise ayırır. $p$ modülünde $c/p$ sayısı, $c$'nin $p$ asalında $0$'a giderkenki yönüdür.
:::

::: check chk:prj-blow-up
1. $k[x, y]$'nin $(x^2, y^2)$ boyunca patlatmasının iki parçasını ve istisnai bölenini hesaplayın. Parçalardan biri bir doğru boyunca tekil midir?
2. $\operatorname{Bl}_X X$ ve $\operatorname{Bl}_\emptyset X$ nedir?
3. $y^2 = x^3$ sivri noktalı eğrisinin öz dönüşüğünü, düzlemin orijindeki patlatmasının iki parçasında da bulun.
4. $p = 5$ için, $\mathbb{A}^1_{\mathbb{Z}}$'nin $x = 5$, $x = 10$, $x = 30$, $x = 6$ kapalı alt şemalarından hangileri $5$ üzerinde, $(5, x)$ boyunca patlatmadan önce, hangileri ondan sonra kesişir?
:::
