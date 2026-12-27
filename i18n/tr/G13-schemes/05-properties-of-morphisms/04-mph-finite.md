---
title: "Sonlu, tam ve kuazi sonlu"
source: content/G13-schemes/05-properties-of-morphisms/04-mph-finite.md
source_hash: "ed05ea90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir doğru üzerinde üç eğri

$\mathbb{A}^1_k = \operatorname{Spec} k[t]$ doğrusuna giden üç morfizmaya bakın (@fig:mph-finite).

- $\operatorname{Spec} k[t, x]/(x^2 - t)$ parabolü. $x^2 = t$ denklemi $x$'e göre moniktir, dolayısıyla hiçbir kök sonsuza gitmez.
- $\operatorname{Spec} k[t, x]/(tx - 1)$ hiperbolü. $t$, $0$'a gittiğinde $t$ üzerindeki nokta sonsuza gider.
- Bir doğru ile bir düşey doğrunun birleşimi, $\operatorname{Spec} k[t, x]/(tx)$. $t = 0$ üzerinde bütün bir doğru vardır.

Üçü de sonlu tiplidir. Birincisi için $k[t] \oplus k[t]x$ halkası $k[t]$ üzerinde sonlu üreteçli bir modüldür.

::: figure fig:mph-finite {fig=g13-mph-finite width=0.95}
Doğruya giden üç morfizma. Solda: her lifinde en çok iki nokta olan sonlu bir morfizma. $t < 0$ üzerinde lif, kalan sınıfı cismi $\mathbb{C}$ olan tek bir noktadır ve gerçek resim bunu göstermez. Ortada: sonlu lifler ve kapalı olmayan bir görüntü. Sağda: sonsuz bir lif.
:::

::: definition def:mph-finite (Sonlu, tam ve kuazi sonlu morfizmalar)
$f : X \to Y$ şemaların bir morfizması olsun.

1. $f$ afin ise ve $Y$'nin her $V$ afin açık kümesi için $\mathcal{O}_X(f^{-1}(V))$ sonlu bir $\mathcal{O}_Y(V)$-cebiri ise $f$ bir **şemaların sonlu morfizması**dır (finite morphism of schemes). Bu, onun bir modül olarak sonlu üreteçli olduğu anlamına gelir (@def:intx-finite-algebra).
2. $f$ afin ise ve $Y$'nin her $V$ afin açık kümesi için $\mathcal{O}_X(f^{-1}(V))$, $\mathcal{O}_Y(V)$'nin görüntüsü üzerinde tam ise $f$ bir **tam morfizma**dır (integral morphism).
3. $f$ sonlu tipli ise ve her lifin sonlu sayıda noktası varsa $f$ bir **kuazi sonlu morfizma**dır (quasi-finite morphism).
:::

::: lean def:mph-finite
:::

G7'de bir [[finite-morphism|sonlu morfizma]], afin açık kümeler üzerinde aynı koşulu sağlayan bir varyete morfizmasıdır (@def:vdim-finite). @thm:schm-varieties teoreminin denkliği bir kavramı ötekine taşır.

::: pitfall pit:mph-finite-words (Sonlu ve sonlu tipli)
“Sonlu” bir modülün üreteçlerinden, “sonlu tipli” bir cebirin üreteçlerinden söz eder. Bir nokta üzerindeki doğru, $\operatorname{Spec} k[x] \to \operatorname{Spec} k$, sonlu tiplidir. Sonlu değildir, çünkü $1, x, x^2, \dots$, $k$ üzerinde doğrusal bağımsızdır.
:::

::: proposition prop:mph-finite-local (Sonlu ve tam için testler)
1. $f : X \to Y$'nin sonlu ya da tam olduğunu göstermek için, koşulu $Y$'nin bir afin açık örtüsünün üyeleri için kontrol etmek yeter.
2. Sonlu ve tam morfizmalar bileşke altında ve taban değişimi altında korunur. Kuazi sonlu morfizmalar bileşke altında korunur.
3. Bir morfizma, ancak ve ancak tam ve sonlu tipli ise sonludur.
:::

::: proof
1. @lem:mph-communication lemmasını kullanıyoruz. “Afin” kısmı @thm:mph-affine-local teoremidir. $V = \operatorname{Spec} A$ ve $f^{-1}(V) = \operatorname{Spec} B$ olsun. *Aşağı* geçerlidir, çünkü $B$ modülünün üreteçleri $B_a$'yı $A_a$ üzerinde üretir ve monik bir denklem monik kalır. *Yukarı* için $a_1, \dots, a_n$, $A$ idealini üretsin.

   Her $B_{a_i}$, $A_{a_i}$ üzerinde sonlu olsun. $B$'den gelen üreteçler alıyoruz, her $i$ için sonlu sayıda. $M \subseteq B$, bunların hepsiyle üretilen $A$-modülü olsun. O zaman bütün $i$'ler için $(B/M)_{a_i} = 0$'dır, dolayısıyla $B = M$ sonlu üreteçli bir modüldür.

   Her $B_{a_i}$, $A_{a_i}$ üzerinde tam ve $b \in B$ olsun. Sonlu durum gereğince $A[b]$ cebiri $A$ üzerinde sonludur, çünkü her $A_{a_i}[b]$, $A_{a_i}$ üzerinde sonludur. Demek ki $b$, $A$'nın görüntüsü üzerinde tamdır (@thm:intx-integral-criteria).
2. Madde 1 gereğince bu, cebirler üzerine bir sorudur. $b_1, \dots, b_m$, $B$ $A$-modülünü ve $c_1, \dots, c_n$, $C$ $B$-modülünü üretiyorsa $b_ic_j$ çarpımları $C$ $A$-modülünü üretir. Tam genişlemeler @prop:intx-tower gereğince kuleler oluşturur. $b_1, \dots, b_m$, $B$'yi $A$ üzerinde üretiyorsa $b_i \otimes 1$'ler $B \otimes_A A'$'nü $A'$ üzerinde üretir. $B$, $A$ üzerinde tam ise $b \otimes 1$ elemanları $A'$ üzerinde tamdır ve $B \otimes_A A'$ cebirini üretir. Kuazi sonlu morfizmalar için @prop:mph-finite-type-permanence önermesini kullanın ve sonlu kümelerin sonlu bir birleşiminin sonlu olduğuna dikkat edin.
3. Bu, cebirler için @prop:intx-tower önermesidir: sonlu bir cebir tamdır ve sonlu sayıda üreteci olan tam bir cebir sonludur. Bunu @exr:mph-lean alıştırmasında Lean'de ispatlarsınız.
:::

::: lean prop:mph-finite-local
:::

::: proposition prop:mph-finite-closed (Sonlu morfizmalar kapalıdır ve lifleri sonludur)
$f : X \to Y$ şemaların bir morfizması olsun.

1. $f$ tam ise $X$'in her $Z$ kapalı alt kümesi için $f(Z)$, $Y$'de kapalıdır.
2. $f$ sonlu ise $f$ kuazi sonludur. $\mathcal{O}_X(f^{-1}(V))$ $\mathcal{O}_Y(V)$-modülü $n$ elemanla üretiliyorsa $V$'nin bir noktası üzerindeki her lifin en çok $n$ noktası vardır. Bir lifin her noktası bu lifte kapalıdır.
:::

::: proof
1. $Y$'nin bir alt kümesi, bir açık örtünün her üyesiyle kesişimi orada kapalı olduğunda kapalıdır. Demek ki $Y = \operatorname{Spec} A$, $X = \operatorname{Spec} B$ ve $Z = V(J)$ olsun. $I$, $J$'nin $A$'daki ters görüntüsü olsun. O zaman $A/I \to B/J$ birebirdir ve $B/J$, $A/I$ üzerinde tamdır. @thm:intx-lying-over gereğince $A$'nın $I$'yı içeren her asalı, $B$'nin $J$'yi içeren bir asalının ters görüntüsüdür. Demek ki $f(Z) = V(I)$'dır; bu, kapalı bir kümedir.
2. Sonlu bir cebir sonlu tiplidir. $y \in V$ ve $B = \mathcal{O}_X(f^{-1}(V))$ olsun. Lif, $F = B \otimes \kappa(y)$ ile $\operatorname{Spec} F$'dir; $F$, $\kappa(y)$ üzerinde, boyutu en çok $n$ olan bir vektör uzayıdır. $F$'nin bir $\mathfrak{q}$ asalı için $F/\mathfrak{q}$ tamlık bölgesi $\kappa(y)$ cismi üzerinde tamdır, dolayısıyla @prop:intx-field gereğince bir cisimdir. Demek ki bütün asallar maksimaldir ve bütün noktalar kapalıdır. $\mathfrak{q}_1, \dots, \mathfrak{q}_r$ farklı maksimal idealler ise @thm:rcrt-crt gereğince $F \to F/\mathfrak{q}_1 \times \dots \times F/\mathfrak{q}_r$ örtendir. Sağ tarafın boyutu en az $r$'dir, dolayısıyla $r \le n$'dir.
:::

::: lean prop:mph-finite-closed
:::

Sonlu bir morfizmanın taban değişimi sonludur, dolayısıyla kapalı bir kümenin görüntüsü her taban değişiminden sonra kapalı kalır. Bölüm 6 bu özelliğe bir ad verir ve has morfizma kavramını onun üzerine kurar.

::: example ex:mph-root-five (Tam sayılar üzerinde sonlu bir morfizma)
$\mathbb{Z}[\sqrt{5}] = \mathbb{Z}[x]/(x^2 - 5)$ ile $X = \operatorname{Spec}\mathbb{Z}[\sqrt{5}]$ olsun. $\mathbb{Z}$ üzerinde bir modül olarak halkanın tabanı $1, \sqrt{5}$'tir. Demek ki $X \to \operatorname{Spec}\mathbb{Z}$ sonludur ve bir $p$ asalı üzerindeki her lif, $\mathbb{F}_p$ üzerindeki boyutu $2$ olan bir cebirin spektrumudur.

| $p$ | $p$ modülünde $x^2 - 5$ | lif |
| --- | --- | --- |
| $2$ | $(x + 1)^2$ | tek bir çift katlı nokta |
| $3$ | indirgenemez | kalan sınıfı cisminde $9$ eleman olan tek bir nokta |
| $5$ | $x^2$ | tek bir çift katlı nokta |
| $11$ | $(x - 4)(x + 4)$ | iki nokta |

$2$ boyutu hep oradadır: noktaların sayısı olarak, bir kalan sınıfı cisminde ya da nilpotent fonksiyonlarda. @sec:mph-normal kısmında $2$ ve $5$ üzerindeki çift katlı noktalar arasında bir fark buluruz.
:::

## Kuazi sonlu daha zayıftır

::: example ex:mph-hyperbola (Kuazi sonlu olan ve sonlu olmayan)
1. $tx = 1$ hiperbolünün $t$-doğrusuna izdüşümü, $D(t)$ açık kümesi üzerine bir izomorfizmadır. Demek ki $0$'ı çıkarılmış doğrunun doğruya içermesidir. Bütün liflerin en çok bir noktası vardır ve morfizma sonlu tiplidir. $D(t)$ görüntüsü kapalı değildir, dolayısıyla @prop:mph-finite-closed gereğince morfizma sonlu değildir.
2. Görüntüsü kapalı olan kuazi sonlu bir morfizma sonlu mudur? Hayır. Eksik noktayı kaynağa ekleyin: $X$, $D(t)$ ile $\{0\}$ noktasının ayrık birleşimi olsun. O zaman $X \to \mathbb{A}^1_k$ birebir örten ve kuazi sonludur. Sonlu olsaydı $X$'in $D(t)$ kapalı alt kümesine kısıtlamasının görüntüsü kapalı olurdu.
:::

## Özelliklerin bir haritası

Son üç kısmın özellikleri birbirini @fig:mph-table içindeki gibi gerektirir. Bir kapalı daldırma sonludur (@exr:mph-closed-immersion-finite). Sonlu, tam ile sonlu tiplinin birlikte olmasıdır ve bir tam morfizma tanım gereğince afindir. Bir afin morfizma kuazi kompakttır. Hiçbir ok ters çevrilemez.

::: figure fig:mph-table {fig=g13-mph-table width=0.95}
Morfizmaların özellikleri. Bir ok, birinci özelliğin ikincisini gerektirdiği anlamına gelir. Bir okun üzerindeki yazı, ikinci özelliği taşıyan, ama birincisini taşımayan bir morfizmadır. Burada $D(t)$ orijini çıkarılmış doğru, $\mathbb{A}^2 \setminus 0$ orijini çıkarılmış düzlem, $\overline{\mathbb{Q}}$ cebirsel sayılar cismi, “pt” ise $\operatorname{Spec} k$'dir.
:::

Örneklerin ikisi, sol ve sağ sütun arasında hiçbir okun eksik olmadığını da gösterir. $\overline{\mathbb{Q}}$ cismi $\mathbb{Q}$ üzerinde tamdır ve sonlu tipli değildir, çünkü sonlu üreteçli bir cebirsel genişlemenin derecesi sonludur. $\mathbb{A}^2 \setminus 0 \to \mathbb{A}^2$ içermesi kuazi sonludur ve afin değildir.

::: check chk:mph-finite
1. $\operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$ sonlu mudur? Kuazi sonlu mudur? Ya $\operatorname{Spec}\mathbb{F}_2 \to \operatorname{Spec}\mathbb{Z}$?
2. $\varepsilon^2 = 0$ ile $\operatorname{Spec} k[\varepsilon] \to \operatorname{Spec} k$'nin sonlu ve birebir örten olduğunu gösterin. Bir izomorfizma mıdır?
3. $\mathbb{A}^1_k \to \mathbb{A}^1_k$, $t \mapsto t^n$ morfizması hangi $n$ için sonludur? Bir nokta üzerindeki lifin en çok kaç noktası vardır?
4. $X \to Y$ sonlu ve $Y$ Noether olsun. $X$ Noether midir?
:::
