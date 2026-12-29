---
title: "Hücrelerin verdikleri"
source: content/F8-model-theory/13-o-minimality/06-omin-consequences.md
source_hash: "da3c1256"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım tanımlanabilir bir kümenin parçalarını sayar, bütün bir aile için ortak bir sınır bulur ve başka yapılara geçer.

## Bileşenler

::: corollary cor:omin-components (Bileşenler)
$X \subseteq M^n$ tanımlanabilir ve boş olmayan bir küme olsun. O zaman $X$, $X$ içinde açık ve kapalı olan, sonlu sayıda boş olmayan, tanımlanabilir anlamda bağlantılı $X_1, \dots, X_r$ tanımlanabilir kümesinin ayrık birleşimidir. $X$'in tanımlanabilir anlamda bağlantılı her alt kümesi bunlardan birinin içindedir, dolayısıyla bu kümeler tektir.
:::

::: proof
$X$'i $C_1, \dots, C_k$ hücrelerinin ayrık birleşimi olarak yazın. Her $i$ için $P_i$, $C_i \subseteq Q \subseteq X$ olan, tanımlanabilir anlamda bağlantılı ve hücrelerden bazılarının birleşimi olan bütün $Q$ kümelerinin birleşimi olsun. @lem:omin-open-cell gereğince $C_i$ kümesi bu $Q$'lardan biridir ve @lem:omin-connected gereğince $P_i$ de bunlardan biridir. $P_i \cap P_j \neq \emptyset$ ise $P_i \cup P_j$ tanımlanabilir anlamda bağlantılıdır, dolayısıyla $P_i = P_j$'dir. $X_1, \dots, X_r$, $P_i$'ler arasındaki farklı kümeler olsun.

$P_i$'nin $X$ içinde kapalı olduğunu gösteririz. $a \in X$, $P_i$'nin kapanışında olsun ve $C_j$, $a \in C_j$ olan hücre olsun. O zaman $P_i \cup \{a\}$ tanımlanabilir anlamda bağlantılıdır ve $P_i \cup C_j$ de öyledir, çünkü ikisi de $a$'yı içerir. O hâlde $C_j \subseteq P_i$'dir. Demek ki bütün $X_l$'ler $X$ içinde kapalıdır. $X_l$'nin $X$ içindeki tümleyeni kapalı kümelerin sonlu bir birleşimidir, dolayısıyla $X_l$, $X$ içinde açıktır.

$Y \subseteq X$ tanımlanabilir anlamda bağlantılıysa ve $X_l$ ile kesişiyorsa $Y \cap X_l$, $Y$ içinde açık ve kapalıdır, dolayısıyla $Y \subseteq X_l$'dir.
:::

$X_1, \dots, X_r$ kümeleri $X$'in *tanımlanabilir anlamda bağlantılı bileşenleri*dir. $\mathbb{R}^2$ içindeki $y^2 = x^3 - x$ eğrisinin iki bileşeni vardır: $[-1, 0]$ üzerinde bir oval ve $[1, \infty)$ üzerinde bir kol. $xy = 1$ hiperbolünün de iki bileşeni vardır.

## Bütün bir aile için bir sınır

::: corollary cor:omin-uniform (Düzgün sınırlar)
$Z \subseteq M^{m+n}$ tanımlanabilir ve $\mathcal{D}$, $M^{m+n}$'nin $Z$ ile uyumlu bir ayrışımı olsun. Her $x \in M^m$ için, $C \in \mathcal{D}$ olan $C_x$ lifleri arasındaki boş olmayan kümeler, $M^n$'nin $Z_x$ ile uyumlu bir ayrışımını oluşturur.

Demek ki öyle bir $N$ sayısı vardır ki her $x \in M^m$ için $Z_x$ kümesi en çok $N$ hücrenin birleşimidir ve en çok $N$ tanımlanabilir anlamda bağlantılı bileşeni vardır. $n = 1$ için her $Z_x$, noktalardan ve aralıklardan oluşan en çok $N$ kümenin birleşimidir.
:::

::: proof
$n$ üzerinde tümevarım kullanın. $n = 0$ için $x$ noktası $M^m$'nin tam olarak bir hücresindedir ve ayrışım $M^0$'dır. $n \geq 1$ için $\mathcal{D}$'nin hücreleri, $M^{m+n-1}$'in bir ayrışımının $C$ hücreleri üzerinde durur. Tümevarım gereğince boş olmayan $C_x$ kümeleri $M^{n-1}$'in bir ayrışımını oluşturur. $f_1 < \dots < f_k$, $C$ üzerindeki fonksiyonlarsa $C_x$ üzerindeki $f_i(x, \cdot)$ fonksiyonları tanımlanabilir ve süreklidir, sıraları da aynıdır. $f_i$'lerin grafiklerinin ve bantlarının $x$ üzerindeki lifleri, $f_i(x, \cdot)$'lerin grafikleri ve bantlarıdır. Demek ki $M^n$'nin bir ayrışımını elde ederiz. $N$, $\mathcal{D}$'nin $Z$ içindeki hücrelerinin sayısı olsun. Her hücre tanımlanabilir anlamda bağlantılıdır, dolayısıyla bir bileşenin içindedir.
:::

@fig:omin-fibers bir sonlu kümeler ailesi gösterir. $Z_x$ kümesi $y^3 - 3y - x$'in gerçek köklerinden oluşur.

::: figure fig:omin-fibers {fig=f8-omin-fibers width=0.75}
Birinci eksen üzerinde bir sonlu kümeler ailesi olarak $x = y^3 - 3y$ eğrisi. $(-\infty, -2)$, $\{-2\}$, $(-2, 2)$, $\{2\}$, $(2, \infty)$ hücreleri üzerinde lifteki nokta sayısı sırasıyla $1$, $2$, $3$, $2$, $1$'dir. Resim, yine hücre olan, yaylar arasındaki bantları göstermez.
:::

@lem:omin-finiteness gereğince tanımlanabilir bir ailedeki sonlu kümeler arasında bütün büyüklükler birden bulunamaz. Yoğun olmayan $(\mathbb{Z}, <)$ yapısında $\{z : a < z < b\}$ kümelerinin ailesi ise her büyüklükte sonlu küme içerir.

## Aynı cümlelere sahip yapılar

O-minimalliğin tanımı, parametreleri bir yapıdan gelen kümelerden söz eder. Aynı cümlelere sahip iki yapının parametreleri farklıdır. Düzgün sınır bu boşluğu kapatır.

::: corollary cor:omin-elementary (O-minimallik teorinin bir özelliğidir)
$\mathfrak{M}$ o-minimal ve $\mathfrak{N}$, aynı dil için $\mathfrak{N} \equiv \mathfrak{M}$ olan bir yapı olsun. O zaman $\mathfrak{N}$ o-minimaldir.
:::

::: proof
$\mathfrak{N}$'nin sıralaması yoğun ve uç noktasızdır, çünkü cümleler bunu söyler. $\varphi(x, y)$ parametresiz bir formül olsun; burada $x$, $m$ değişkenli bir sıralı, $y$ ise bir değişkendir. @cor:omin-uniform gereğince öyle bir $K \geq 1$ vardır ki her $a \in M^m$ için $\varphi(\mathfrak{M}, a) = \{y : \mathfrak{M} \models \varphi(a, y)\}$ kümesi, noktalardan ve aralıklardan oluşan en çok $K$ kümenin birleşimidir. Bunların $M$ içinde toplam en çok $2K$ noktası ve ucu vardır. Demek ki $\mathfrak{M}$ içinde şu geçerlidir.

Bütün $x$'ler için öyle $z_1, \dots, z_{2K}$ vardır ki bütün $z_i$'lerden farklı olan ve bütün $i$'ler için $y < z_i \leftrightarrow y' < z_i$ koşulunu sağlayan bütün $y$ ve $y'$ için $\varphi(x, y) \leftrightarrow \varphi(x, y')$ olur.

Bu bir cümledir, dolayısıyla $\mathfrak{N}$ içinde geçerlidir. $b \in N^m$ olsun ve $x = b$ için $z_1, \dots, z_{2K} \in N$ alın. Bu noktalar $N$'yi sonlu sayıda aralığa ayırır ve her aralık $\varphi(\mathfrak{N}, b)$ içindedir ya da onunla kesişmez. Demek ki $\varphi(\mathfrak{N}, b)$, noktaların ve aralıkların sonlu bir birleşimidir.
:::

Sıralaması yoğun olan tam bir teoriye, bir modeli, dolayısıyla her modeli o-minimal ise o-minimal denir. $\operatorname{DLO}$, $\operatorname{DOAG}$ ve $\operatorname{RCF}$ teorileri örneklerdir. Bu üçü için her modelin o-minimal olduğunu niceleyici eleme sayesinde zaten biliyorduk. Üstel fonksiyonlu gerçek sayılar cismi için sonuç gereklidir: o-minimallik gerçek sayılar için ispatlanır ve aynı cümlelere sahip her yapıya geçer.

::: example ex:omin-nonstandard (Sonsuz elemanları olan bir cisim)
$R$, $\mathbb{R}$'yi ve bütün gerçek sayılardan büyük bir elemanı içeren gerçek kapalı bir cisim olsun. $\mathbb{R} \subseteq R$ kümesinin üst sınırı vardır, ama en küçük üst sınırı yoktur: $s$ bir üst sınırsa $s - 1$ de öyledir. @prop:omin-supremum gereğince $\mathbb{R}$ kümesi $R$ içinde tanımlanabilir değildir. En az bir gerçek sayının altında kalan bütün $x \in R$'lerin kümesinin de en küçük üst sınırı yoktur. Bu küme $R$ içinde açık ve kapalıdır. Demek ki $R$ tanımlanabilir anlamda bağlantılıdır, ama bağlantılı değildir.
:::

::: check chk:omin-consequences

1. $\mathbb{R}^2$ içindeki birim çemberin tümleyeninin kaç tanımlanabilir anlamda bağlantılı bileşeni vardır?
2. $c \in \mathbb{R}$ için $Z_c$, $y^4 - 2y^2 = c$ olan bütün $y$'lerin kümesi olsun. Bir $Z_c$ kümesindeki en büyük nokta sayısını ve ortaya çıkan bütün sayıları bulun.
3. @cor:omin-elementary ispatında her $\varphi(\mathfrak{M}, a)$ kümesinin noktaların ve aralıkların sonlu bir birleşimi olması neden yetmez?
:::
