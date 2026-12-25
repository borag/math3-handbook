---
title: "Noktalar ve topoloji"
source: content/G13-schemes/02-spectrum-of-a-ring/02-aff-points.md
source_hash: "ddbbfd96"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Noktalar ve cisimleri

A7'den hatırlayın: $\operatorname{Spec} A$'nın noktaları $A$'nın asal idealleridir (@def:prsp-spectrum). Bir noktadan söz ettiğimizde onun için çoğu zaman $x$, asal ideal için $\mathfrak{p}_x$ yazarız. Kapalı kümeler, bir $I$ idealini içeren asalların $V(I)$ kümeleridir ve
$$ D(f) = \{ x \in \operatorname{Spec} A : f \notin \mathfrak{p}_x \} , \qquad f \in A , $$
kümeleri, $D(f) \cap D(g) = D(fg)$ olmak üzere, topolojinin bir tabanını oluşturur. Her $D(f)$ kuazi kompakttır (@exr:prsp-basic-open). Sıfır halkasının asal ideali yoktur, dolayısıyla spektrumu boştur.

$\mathfrak{p}_x$ asalının bir kalan sınıfı cismi vardır (@def:lclz-residue-field). Bu kitapta bu cisim noktaya aittir.

::: definition def:aff-residue-field (Kalan sınıfı cismi ve değer)
$x$, $\operatorname{Spec} A$'nın, asal ideali $\mathfrak{p} = \mathfrak{p}_x$ olan bir noktası olsun. Bu $x$ için **noktanın kalan sınıfı cismi** (residue field of a point),
$$ \kappa(x) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}} , $$
cismidir; bu, $A/\mathfrak{p}$'nin kesirler cismidir. Bir $f \in A$ elemanının $x$'teki $f(x) \in \kappa(x)$ *değeri*, $f$'nin $A \to A/\mathfrak{p} \to \kappa(x)$ altındaki görüntüsüdür.
:::

::: lean def:aff-residue-field
:::

$A \to \kappa(x)$'in çekirdeği $\mathfrak{p}_x$'tir. Demek ki $f(x) = 0$ olması, ancak ve ancak $f \in \mathfrak{p}_x$ ise doğrudur. A7'deki gibi $V(I)$, $I$'nın elemanlarının ortak sıfırlarının kümesi, $D(f)$ ise $f$'nin sıfır olmadığı kümedir. Bir $a/s \in A_{\mathfrak{p}}$ kesrinin de $x$'te bir değeri vardır; $s(x) \ne 0$ olduğundan bu, $a(x)/s(x)$ oranıdır. $\mathfrak{p}$ bir maksimal ideal ise $A/\mathfrak{p}$ zaten bir cisimdir ve $\kappa(x)$'tir. Maksimal idealler kapalı noktalardır, çünkü $x$'in kapanışı $V(\mathfrak{p}_x)$'tir (@ex:prsp-closure-point).

::: example ex:aff-z12 ($\mathbb{Z}/12$'nin spektrumu)
$\mathbb{Z}/12$'nin asal idealleri $(2)$ ve $(3)$'tür. İkisi de maksimaldir ve kalan sınıfı cisimleri $\mathbb{F}_2$ ve $\mathbb{F}_3$'tür. Demek ki $\operatorname{Spec}\mathbb{Z}/12$'nin iki kapalı noktası vardır. $n$'nin sınıfının birinci noktadaki değeri $2$ modülünde $n$, ikinci noktadaki değeri $3$ modülünde $n$'dir. Altı değer ikilisi, ama on iki eleman vardır. $6$ elemanının iki noktadaki değeri de $0$'dır ve $\mathbb{Z}/12$'de $6 \ne 0$'dır. Bu, $6^2 = 36 = 0$ olduğu için mümkündür. @thm:prsp-nilradical gereğince bir halkanın bir elemanının bütün noktalardaki değeri, ancak ve ancak eleman nilpotent ise $0$'dır.
:::

## Bir cisim üzerinde afin doğru

$k$ bir cisim olsun. $k[x]$ halkası bir esas ideal bölgesidir. Demek ki asal idealleri $(0)$ ve monik, indirgenemez bir $f$ polinomuyla $(f)$ idealleridir. İkinci türdekiler kapalı noktalardır ve kalan sınıfı cismi $k[x]/(f)$'dir; bu, $k$'nin $\deg f$ dereceli bir genişlemesidir. Asalı $(0)$ olan $\eta$ noktası [[generic-point|jenerik noktadır]]. Kapanışı bütün doğrudur ve kalan sınıfı cismi $k(x)$'tir. Bir polinomun $\eta$'daki değeri, $k(x)$'in bir elemanı olarak, polinomun kendisidir.

$k$ cebirsel kapalı ise indirgenemez monik polinomlar $a \in k$ olmak üzere $x - a$'lardır. Demek ki kapalı noktalar $k$'nin elemanlarıdır, kapalı noktaların bütün kalan sınıfı cisimleri $k$'dir ve $f$'nin $(x - a)$'daki değeri $f(a)$'dır. $\eta$ noktası dışında bu, G7'nin afin doğrusudur.

$\mathbb{R}$ üzerinde iki tür kapalı nokta vardır. $a \in \mathbb{R}$ olan $(x - a)$ ideallerinin kalan sınıfı cismi $\mathbb{R}$'dir. $b^2 < 4c$ olan $(x^2 + bx + c)$ ideallerinin kalan sınıfı cismi $\mathbb{R}[x]/(x^2 + bx + c) \cong \mathbb{C}$'dir. Böyle bir polinomun $\mathbb{C} \setminus \mathbb{R}$'de $z$ ve $\bar z$ olmak üzere iki kökü vardır. Demek ki $\operatorname{Spec}\mathbb{R}[x]$'in kapalı noktaları, karmaşık eşlenik almanın $\mathbb{C}$ üzerindeki yörüngeleridir (@exr:prsp-real-line) ve onları kapalı bir yarı düzlem olarak çizebiliriz. Bu, @fig:aff-line içindeki resmin sağ tarafıdır.

::: figure fig:aff-line {fig=g13-aff-line width=0.95}
Solda: $\operatorname{Spec}\mathbb{C}[x]$'in kapalı noktaları karmaşık sayılardır. Sağda: $\operatorname{Spec}\mathbb{R}[x]$'in kapalı noktaları, kenar üzerinde gerçek sayılar ve yarı düzlemin içinde eşlenik sayı ikilileridir. Soldaki $1 + i$ ve $1 - i$ noktaları, sağdaki ortak bir $(x^2 - 2x + 2)$ noktasının üzerindedir. İçi boş nokta jenerik noktadır.
:::

Resimler iki şeyi gizler. Jenerik noktanın onlarda bir yeri yoktur. Bu nokta boş olmayan her açık kümenin içindedir. Ayrıca topoloji kâğıdın topolojisi değildir. Bütün uzaydan farklı bir kapalı küme, kapalı noktaların sonlu bir kümesidir. Demek ki birim diskin kapalı noktaları $\operatorname{Spec}\mathbb{C}[x]$'te yoğundur ve boş olmayan herhangi iki açık küme kesişir.

## Tam sayılar üzerinde afin doğru

$\operatorname{Spec}\mathbb{Z}[x]$ uzayına **tam sayılar üzerinde afin doğru** (affine line over the integers) denir. @exr:prsp-dim-zx gereğince dört tür noktası vardır. Tabloda $p$ bir asal sayı, $f \in \mathbb{Z}[x]$ pozitif dereceli, ilkel ve indirgenemez bir polinom, $g \in \mathbb{Z}[x]$ ise $p$ modülünde indirgemesi $\bar g$ indirgenemez olan monik bir polinomdur.

| asal ideal | kalan sınıfı cismi | noktanın kapanışı |
| --- | --- | --- |
| $(0)$ | $\mathbb{Q}(x)$ | bütün uzay |
| $(p)$ | $\mathbb{F}_p(x)$ | $p$ üzerindeki lif, $\operatorname{Spec}\mathbb{F}_p[x]$'in bir kopyası |
| $(f)$ | $\mathbb{Q}[x]/(f)$ | $V(f)$ eğrisi |
| $(p, g)$ | $\mathbb{F}_p[x]/(\bar g)$ | nokta |

$\mathbb{Z} \to \mathbb{Z}[x]$ içermesi bir $\operatorname{Spec}\mathbb{Z}[x] \to \operatorname{Spec}\mathbb{Z}$ dönüşümü verir ve bu dönüşüm bir $P$ asalını $P \cap \mathbb{Z}$'ye gönderir. $(p)$ noktasının üzerinde $p$'yi içeren asallar vardır. Bunlar $\mathbb{F}_p$ üzerindeki afin doğrunun noktalarıdır. $(0)$ noktasının üzerinde $(0)$ ve $(f)$ asalları vardır ve bunlar $\mathbb{Q}$ üzerindeki afin doğrunun noktalarıdır. Demek ki $\mathbb{Z}$ üzerindeki afin doğru, bütün asal cisimler üzerindeki afin doğruların ailesidir. Bir $F \in \mathbb{Z}[x]$ polinomu bu aile üzerinde bir fonksiyondur ve $F$ ilkel ve pozitif dereceli ise sıfırları, sonlu sayıda lif dışında bütün liflerle kesişen bir eğri oluşturur. @fig:aff-zx, $x^2 + 1 = 0$ eğrisini ve $2x - 1$ fonksiyonunu gösterir.

::: figure fig:aff-zx {fig=g13-aff-zx width=0.95}
$2$, $3$, $5$ ve $7$ üzerindeki lifleriyle $\operatorname{Spec}\mathbb{Z}[x]$ uzayı. Noktaları bir program buldu. $(p, x - r)$ noktasının, lifi içindeki yüksekliği $r/p$'dir. Eğri üzerindeki noktalar: $V(x^2 + 1)$'in noktaları. $2$ üzerinde iki kez sayılan tek bir nokta vardır. $3$ ve $7$ üzerinde, kalan sınıfı cisminin derecesi $2$ olan, içi boş çizilmiş tek bir nokta vardır. $5$ üzerinde iki nokta vardır. Kareler: $2x - 1$'in sıfırları. $2$ üzerinde hiç yoktur. Liflerin arasında eğri yalnızca bir çizimdir. $3$ ve $7$ üzerindeki kesişmeler tekil noktalar değildir.
:::

::: example ex:aff-gauss-points ($x^2 + 1 = 0$'ın $2$, $3$ ve $5$ üzerindeki noktaları)
$V(x^2 + 1)$'in $p$ üzerindeki $(p, g)$ noktaları, $x^2 + 1$'in $\mathbb{F}_p[x]$'teki indirgenemez $\bar g$ çarpanlarıyla verilir.

1. $p = 2$: burada $x^2 + 1 = (x + 1)^2$'dir. Biricik nokta, kalan sınıfı cismi $\mathbb{F}_2$ olan $(2, x + 1)$'dir.
2. $p = 3$: $\mathbb{F}_3$'teki kareler $0$ ve $1$'dir, dolayısıyla $-1 = 2$ bir kare değildir ve $x^2 + 1$ indirgenemezdir. Biricik nokta $(3, x^2 + 1)$'dir. Kalan sınıfı cisminin $9$ elemanı vardır.
3. $p = 5$: $2^2 = 4 = -1$'dir, dolayısıyla $x^2 + 1 = (x - 2)(x - 3)$'tür. İki nokta, kalan sınıfı cismi $\mathbb{F}_5$ olan $(5, x - 2)$ ve $(5, x - 3)$'tür.

Eğrinin bir noktası daha vardır: $(x^2 + 1)$ asalının kendisi. $(0)$'ın üzerindedir ve kalan sınıfı cismi $\mathbb{Q}(i)$'dir. Bütün bu noktalar birlikte $V(x^2 + 1)$ kapalı kümesidir; bu, @prop:prsp-functorial gereğince $\operatorname{Spec}\mathbb{Z}[x]/(x^2 + 1) = \operatorname{Spec}\mathbb{Z}[i]$'nin bir kopyasıdır. @sec:aff-fibres onları bütün $p$'ler için sayar.
:::

::: example ex:aff-half ($2x - 1$ fonksiyonu)
$F = 2x - 1$'in değerinin $0$ olduğu kapalı noktaları arıyoruz. Bir $(p, x - r)$ noktasındaki değer $2r - 1 \in \mathbb{F}_p$'dir. $p > 2$ asalı için bu, yalnız bir $r$ sınıfı için, $2$'nin tersi için $0$'dır ve bu $r = (p + 1)/2$'dir. Demek ki sıfırlar $(3, x - 2)$, $(5, x - 3)$, $(7, x - 4)$ ve böyle devam eder; her $p > 2$ asalı için bir tane vardır. $\mathbb{F}_p[x]$'te $2x - 1$ polinomunun derecesi $1$'dir. Demek ki $\deg g \ge 2$ olan hiçbir $(p, g)$ noktası bir sıfır değildir.

$p = 2$ için polinom $-1 = 1$'dir. Demek ki $2$ üzerindeki lifte fonksiyonun her noktadaki değeri $1$'dir ve orada sıfırı yoktur. Eğri, kutbu $2$'de olan $1/2$ sayısının grafiğidir.
:::

::: pitfall pit:aff-fibre-dot (Bir eğrinin bir lifte, bir resmin gösterdiğinden çok noktası olabilir)
$V(x^2 + 1)$'in $3$ üzerindeki noktasının $\mathbb{F}_3$'te bir koordinatı yoktur, dolayısıyla $0$, $1$, $2$ yükseklikleri olan bir çizimde onun için yer yoktur. Yalnızca $\mathbb{F}_p$'deki kökleri ararsanız, derecesi en az $2$ olan bütün noktaları kaçırırsınız. Lifin noktaları kökler değil, indirgenemez çarpanlardır.
:::

::: check chk:aff-points
1. $\operatorname{Spec}\mathbb{Q}[x]$'in, $x^4 - 4$'ün sıfır olduğu noktalarını kalan sınıfı cisimleriyle bulun.
2. $10$'un sınıfı $\operatorname{Spec}\mathbb{Z}/12$'nin hangi noktalarında sıfırdır? $\mathbb{Z}/12$'nin hangi elemanlarının bütün noktalardaki değerleri $10$'unkilerle aynıdır?
3. $k$ cebirsel kapalı olsun. $x^2 + 1$'in $\operatorname{Spec} k[x]$'in jenerik noktasındaki değeri nedir? Bir $k$ için sıfır olur mu?
4. $V(3x - 1) \subseteq \operatorname{Spec}\mathbb{Z}[x]$'in $2$, $3$ ve $5$ üzerindeki noktalarını bulun.
:::
