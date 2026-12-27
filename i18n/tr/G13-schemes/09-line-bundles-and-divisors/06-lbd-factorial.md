---
title: "İkisi ne zaman uyuşur"
source: content/G13-schemes/09-line-bundles-and-divisors/06-lbd-factorial.md
source_hash: "91b9fa24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Denklemlerden toplamlara

Bu kısımda $X$, Noether ve normal bir tamlık şemasıdır. İki bölen türü de onun üzerinde anlamlıdır. $D$, $U_i$ üzerindeki yerel denklemleri $f_i$ olan bir Cartier böleni olsun. Bir $Y$ asal böleni için $Y \cap U_i \neq \varnothing$ olan bir $i$ seçin ve $v_Y(D) = v_Y(f_i)$ koyun. $y$, $Y$'nin jenerik noktası olmak üzere, başka bir seçim $f_i$'yi $\mathcal{O}_{X, y}$'nin bir tersinir elemanı çarpanıyla değiştirir. Bu yüzden
$$ [D] = \sum_Y v_Y(D)\,Y $$ {#eq:lbd-associated-weil}
tanımlıdır. Toplam @lem:lbd-finite gereğince sonludur, çünkü $U_i$'lerden sonlu sayıda olanı $X$'i örtmeye yeter. $D \mapsto [D]$ dönüşümü bir homomorfizmadır ve $f$'nin esas bölenini $\operatorname{div} f$'ye gönderir. Demek ki bir $\operatorname{Pic}(X) \to \operatorname{Cl}(X)$ homomorfizması verir.

::: definition def:lbd-factorial (Yerel faktöriyel)
Bir **yerel faktöriyel şema** (locally factorial scheme), $\mathcal{O}_{X, x}$ yerel halkalarının hepsi tek türlü çarpanlama bölgesi olan bir şemadır.
:::

::: lean def:lbd-factorial
:::

::: theorem thm:lbd-factorial (Weil bölenleri ve Cartier bölenleri) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
$X$, Noether ve normal bir tamlık şeması olsun.

1. Cartier bölenlerinden Weil bölenlerine giden $D \mapsto [D]$ dönüşümü birebirdir, $\operatorname{Pic}(X) \to \operatorname{Cl}(X)$ de öyledir. $D$ böleni, ancak ve ancak $[D]$ efektif ise efektiftir.
2. $D \mapsto [D]$ dönüşümü, ancak ve ancak $X$ yerel faktöriyel ise birebir örtendir. Aynısı $\operatorname{Pic}(X) \to \operatorname{Cl}(X)$ için de doğrudur.
:::

::: proof
1. $[D] \geq 0$ ise her $f_i$, $U_i$'nin koboyutu bir olan noktalarında regülerdir. Demek ki @cor:lbd-codim-one gereğince $f_i \in \mathcal{O}_X(U_i)$'dir ve $D$ efektiftir. Karşıtı tanımdan çıkar. $[D] = 0$ ise aynı sonuç gereğince $f_i$'ler tersinir elemanlardır ve $D = 0$'dır. $[D] = \operatorname{div} f$ ise $D$, $f$'nin esas Cartier bölenidir, çünkü ikisinin de görüntüsü aynıdır.

2. Önce $X$ yerel faktöriyel olsun ve $Y$ bir asal bölen olsun. $[D] = Y$ olan bir $D$ Cartier böleni bulmak yeter. $x \in X$ olsun. $x \in Y$ ise $Y$, $\mathcal{O}_{X, x}$'te yüksekliği $1$ olan bir asalla verilir ve bu asalın bir $f_x \in \mathcal{O}_{X, x}$ üreteci vardır. $x \notin Y$ ise $f_x = 1$ olsun. $x$'ten geçen asal bölenler, $\mathcal{O}_{X, x}$'in yüksekliği $1$ olan asallarına karşılık gelir. Demek ki $x$'ten geçen hiçbir asal bölen $\operatorname{div} f_x - Y$'de ortaya çıkmaz. Ortaya çıkan sonlu sayıda asal böleni $X$'ten çıkarın. Geriye kalan $U_x$ açık kümesi üzerinde $\operatorname{div} f_x$ ve $Y$ uyuşur. $U_x \cap U_{x'}$ üzerinde $f_x/f_{x'}$'nün bütün mertebeleri $0$'dır, dolayısıyla @cor:lbd-codim-one gereğince orada tersinir bir elemandır. Bu yüzden $f_x$'ler bir $D$ Cartier böleninin yerel denklemleridir ve $[D] = Y$'dir.

Tersine, her asal bölenin bir $D$ Cartier böleni için $[D]$ olduğunu varsayın. $x \in X$ ve $\mathfrak{p}$, $B = \mathcal{O}_{X, x}$'in yüksekliği $1$ olan bir asalı olsun. Bu asal, $x$'ten geçen bir $Y$ asal bölenine aittir. $Y = [D]$ ve $f$, $D$'nin $x$ yakınındaki bir yerel denklemi olsun. O zaman $\operatorname{Spec} B$ üzerinde $\operatorname{div} f = V(\mathfrak{p})$'dir. @prop:lbd-factorial-ring önermesinin ispatı gereğince $\mathfrak{p} = (f)$'dir. Demek ki @prop:kpit-ufd gereğince $B$ bir tek türlü çarpanlama bölgesidir.

$\operatorname{Pic}(X) \to \operatorname{Cl}(X)$ örten ise her Weil böleni $[D] + \operatorname{div} f = [D + \operatorname{div} f]$'dir. Demek ki 2. maddedeki iki ifade denktir.
:::

Her [[regular-local-ring|düzenli yerel halka]] bir tek türlü çarpanlama bölgesidir. Bu, Auslander ve Buchsbaum'un bir teoremidir [@auslanderbuchsbaum1959] ve onu burada ispatlamıyoruz. Demek ki Weil bölenleri ve Cartier bölenleri, yerel halkaları düzenli olan, Noether olan her tamlık şeması üzerinde uyuşur. Bir cisim üzerindeki $\mathbb{P}^n$ için daha azı gerekir, çünkü $A_i$'ler polinom halkalarıdır ve bir tek türlü çarpanlama bölgesinin bir yerelleştirmesi de öyle bir bölgedir.

::: corollary cor:lbd-pic-pn (Projektif uzay üzerindeki doğru demetleri) {lean="none: the statement uses the Picard group of a scheme, which Mathlib does not have"}
$k$ bir cisim ve $n \geq 1$ olsun. O zaman $\operatorname{Pic}(\mathbb{P}^n_k) \cong \mathbb{Z}$'dir ve onu $\mathcal{O}(1)$ üretir.
:::

::: proof
@thm:lbd-factorial ve @thm:lbd-class-pn gereğince grup, $H = V_+(x_0)$ için $\mathcal{O}(H)$ üreteciyle, $\mathbb{Z}$'dir. @ex:lbd-hyperplane gereğince bu üreteç $\mathcal{O}(1)$'e izomorftur.
:::

## Koni

Kuadrik koni, iki grubun farklı olduğu en küçük örnektir (@fig:lbd-cone).

::: proposition prop:lbd-cone (Kuadrik koni) {lean="none: the statement uses the class group of a scheme, which this library has not stated yet"}
$k$ herhangi bir karakteristikten bir cisim, $A = k[u, v, w]/(uv - w^2)$ ve $X = \operatorname{Spec} A$ olsun. O zaman $X$ normaldir. $L = V(u, w)$ doğrusu, $\operatorname{div} u = 2L$ olan bir asal bölendir. Sınıfı $\operatorname{Cl}(X) \cong \mathbb{Z}/2$'yi üretir. Ama $\operatorname{Pic}(X) = 0$'dır.
:::

::: proof
*Normal.* $A$'nın her elemanı yalnız bir biçimde $a(u, v) + w\,b(u, v)$ olarak yazılır. $k[s, t]$'ye giden $u \mapsto s^2$, $v \mapsto t^2$, $w \mapsto st$ dönüşümü $u^iv^j$ ve $wu^iv^j$ tek terimlilerini farklı tek terimlilere gönderir. Demek ki $A$, derecesi tek sayı olan parçaları bulunmayan polinomların $k[s^2, t^2, st]$ halkasına izomorftur. Bu halka, @ex:vspc-cone-normal içindeki, her cisim üzerinde geçerli olan ispat gereğince tam kapalıdır.

*$L$'nin sınıfı üretir.* $A/(u, w) = k[v]$'dir. Demek ki $\mathfrak{p} = (u, w)$ asaldır ve $w^2 = uv$ olduğundan $(u)$ üzerinde minimaldir. Yüksekliği $1$'dir. $A_{\mathfrak{p}}$'de $v$ elemanı tersinirdir ve $u = w^2/v$'dir. Demek ki $w$ maksimal ideali üretir, $v_L(w) = 1$ ve $v_L(u) = 2$'dir. Yüksekliği $1$ olan başka hiçbir asal $u$'yu içermez. Bu yüzden $\operatorname{div} u = 2L$'dir. $L$'nin tümleyeni, bir tek türlü çarpanlama bölgesi olan $A_u = k[u, u^{-1}, w]$'nin spektrumudur. @prop:lbd-open gereğince $[L]$, $\operatorname{Cl}(X)$'i üretir ve $2[L] = 0$'dır.

*Sınıf, tepe noktasının yakınında da, sıfır değildir.* $\mathfrak{m} = (u, v, w)$ ve $B = A_{\mathfrak{m}}$ olsun. $\mathfrak{p}B = fB$ olduğunu varsayın. $\mathfrak{m}/\mathfrak{m}^2$ uzayının tabanı $u, v, w$'dir, çünkü $uv - w^2$'nin derecesi $2$'den küçük terimi yoktur. $f$'nin katlarının onun içindeki görüntüsünün boyutu en çok $1$'dir. Ama $u$ ve $w$ doğrusal bağımsızdır. Bu bir çelişkidir. Demek ki $\mathfrak{p}B$ esas değildir, bu yüzden $\mathfrak{p}$ de değildir. @prop:lbd-factorial-ring ya da onun ispatı gereğince $L$, ne $X$ üzerinde ne de $\operatorname{Spec} B$ üzerinde esastır.

*Doğru demetleri.* @thm:lbd-factorial gereğince $\operatorname{Pic}(X)$, $\operatorname{Cl}(X) = \{0, [L]\}$'nin bir alt grubudur. $[L]$'yi içeriyorsa bir $D$ Cartier böleni için $L = [D]$'dir. $D$'nin tepe noktasındaki bir yerel denklemi $L$'yi $\operatorname{Spec} B$ üzerinde esas yapardı. Demek ki $\operatorname{Pic}(X) = 0$'dır.
:::

::: figure fig:lbd-cone {fig=g13-lbd-cone width=0.85}
$uv = w^2$ konisi ve $u = 0$ düzlemi. Düzlem koniye $L$ doğrusu boyunca değer, dolayısıyla $u$'nun $L$ boyunca mertebesi $2$'dir. $L$'nin tepe noktası dışındaki her noktasının yakınında, $L$'yi $1$ mertebesiyle kesip çıkaran bir yüzey vardır.
:::

::: example ex:lbd-projective-cone (Projektif koni)
Koordinatları $u, v, w, z$ olan $\mathbb{P}^3_k$'de $Q = V_+(uv - w^2)$ ve $L = V_+(u, w)$ olsun. $u \neq 0$ için $v$'yi çözebiliriz, dolayısıyla $Q \setminus L \cong \mathbb{A}^2_k$'dir. Aynısı $v \ne 0$ için de geçerlidir ve $D_+(z) \cap Q$ afin konidir. Bu üç küme normal tamlık bölgelerinin spektrumlarıdır, herhangi ikisi kesişir ve $Q$'yu örterler. Demek ki $Q$ normal bir tamlık şemasıdır. @prop:lbd-open gereğince $L$'nin sınıfı $\operatorname{Cl}(Q)$'yu üretir. $mL = \operatorname{div} f$ ise $f$, $\mathbb{A}^2_k$ üzerinde bir tersinir elemandır, dolayısıyla sabittir ve $m = 0$'dır. Bu yüzden $\operatorname{Cl}(Q) = \mathbb{Z}[L]$'dir.

$H = V_+(z)$ düzlem kesiti için $\operatorname{div}(u/z) = 2L - H$'dir. Demek ki $\mathcal{O}_Q(1) \cong \mathcal{O}_Q(H)$'nin sınıfı $2$'dir. $L$'nin, katsayısı tek sayı olan bir katı Cartier böleni değildir, çünkü $L$ tepe noktasında öyle değildir ve $2L$ öyledir. Demek ki $\operatorname{Pic}(Q) = 2\mathbb{Z}$'dir.
:::

::: check chk:lbd-factorial
1. @prop:lbd-cone önermesinin konisi üzerinde $v$ ve $w$'nin bölenlerini bulun ve $\operatorname{div} u + \operatorname{div} v = 2\operatorname{div} w$'yi kontrol edin.
2. Koni üzerindeki doğrunun $\mathcal{I}_L$ demetinin tek bir noktada boyutu $2$ olan bir lifi vardır. Hangi noktada? $\mathcal{I}_L \otimes \mathcal{I}_L$ bu noktada tersinir midir?
3. $\operatorname{Pic}(\mathbb{A}^n_k) = 0$ olduğunu ve $X$ konisi için $\operatorname{Pic}(X \setminus \{\text{tepe noktası}\}) = \mathbb{Z}/2$ olduğunu gösterin. Koninin, yerel halkanın düzenli olmadığı yalnız bir noktası olduğunu kullanın.
4. $A = k[t^2, t^3]$ olsun. Sivri noktadaki yerel halkanın bir ayrık değerleme halkası olmadığını gösterin. $t^2$ ve $t^3$'ün $\operatorname{Spec} A$ üzerinde efektif Cartier bölenleri tanımladığını gösterin ve halkalarının $k$ üzerindeki boyutlarını bulun.
:::
