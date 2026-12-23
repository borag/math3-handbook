---
title: "Polinomların sıfırları"
source: content/D5-coding-theory/09-reed-muller/04-rmc-zeros.md
source_hash: "0fee8f2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^{m-r}$ uzaklığı polinomlar hakkında bir olgudur: derecesi küçük, sıfırdan farklı, indirgenmiş bir polinom çok fazla noktada 0 olamaz. Şimdi bunu kodlar olmadan, her cisim için ispatlıyoruz ve sonra her değişkende daha yüksek derecelere izin veriyoruz.

## Koordinatları 0 ve 1 olan noktalar

::: proposition prop:rmc-zeros (Küp üzerinde sıfırdan farklı değerler) {lean="none: an induction on the number of the variables of a polynomial that is multilinear; the proof is long"}
$0 \le r \le m$ ve $F$ bir cisim olsun. $f \ne 0$, $F$ üzerinde $m$ değişkenli, her değişkende derecesi en çok 1 ve toplam derecesi en çok $r$ olan bir polinom olsun. O zaman $f$, $\{0, 1\}^m$'nin $2^{m-r}$ ya da daha çok noktasında sıfırdan farklıdır.
:::

::: proof
$m$ üzerinde tümevarım kullanın. $m = 0$ için polinom sıfırdan farklı bir sabittir ve bir tek nokta vardır. $m \ge 1$ olsun ve @eq:rmc-split eşitliğindeki gibi $f = g + x_m h$ yazın. $f$'nin değerleri, $x_m = 0$ olan noktalarda $g$'ninkiler, $x_m = 1$ olan noktalarda $g + h$'ninkilerdir. $g$ ve $g + h$ polinomlarının en az biri sıfırdan farklıdır.

$r = m$ olsun. $g$ ve $g + h$'den en az biri sıfırdan farklıdır; bu polinom $m - 1$ değişkenlidir ve derecesi en çok $m - 1$'dir. Tümevarım varsayımı gereğince bu polinom bir ya da daha çok noktada sıfırdan farklıdır. İddia budur.

$r \le m - 1$ olsun. $g$ ve $g + h$'nin ikisi de sıfırdan farklıysa, her birinin derecesi en çok $r$'dir ve böylece her biri $2^{m-1-r}$ ya da daha çok noktada sıfırdan farklıdır. Bu, birlikte $2^{m-r}$ verir. İkisinden yalnızca biri sıfırsa öteki $h$ ya da $-h$'dir. Demek ki $h \ne 0$'dır, bu da $r \ge 1$ gerektirir, ve $h$'nin derecesi en çok $r - 1$'dir. O zaman $h$, $2^{(m-1) - (r-1)} = 2^{m-r}$ ya da daha çok noktada sıfırdan farklıdır.
:::

$x_1 x_2 \cdots x_r$ tek terimlisi, sınırın her cisim için keskin olduğunu gösterir. $\mathbb{F}_2$ üzerinde önerme, @thm:rmc-distance teoreminin ikinci bir ispatıdır.

## Daha büyük bir cismin bütün noktaları

::: proposition prop:rmc-zeros-q ($\mathbb{F}_q$ üzerindeki sıfırlar)
$m \ge 1$ ve $f \ne 0$, $\mathbb{F}_q$ üzerinde $m$ değişkenli, toplam derecesi $d$ olan bir polinom olsun. O zaman $f$'nin $\mathbb{F}_q^m$'de en çok $d q^{m-1}$ sıfırı vardır.
:::

::: proof
$m$ üzerinde tümevarım kullanın. $m = 1$ için derecesi $d$ olan bir polinomun en çok $d$ kökü vardır (@thm:pring-roots). $m \ge 2$ olsun ve $f$'yi son değişkenin kuvvetlerine göre sıralayın:
$$ f = h_0 + h_1 x_m + \dots + h_t x_m^t , \qquad h_t \ne 0 , $$
burada $h_j$'ler $x_1, \dots, x_{m-1}$'in polinomlarıdır. O zaman $\deg h_t \le d - t$'dir.

Bir $x' \in \mathbb{F}_q^{m-1}$ noktasını sabit tutun ve $(x', x_m)$ sıfırlarını sayın. $h_t(x') = 0$ ise bunlardan en çok $q$ tane vardır. Tümevarım varsayımı gereğince bu, en çok $(d - t) q^{m-2}$ tane $x'$ noktası için olur. $h_t(x') \ne 0$ ise $f(x', x_m)$, $x_m$'nin derecesi $t$ olan bir polinomudur, dolayısıyla en çok $t$ sıfırı vardır. Böyle en çok $q^{m-1}$ nokta vardır. Hepsi birlikte en çok $(d - t) q^{m-2} \cdot q + t q^{m-1} = d q^{m-1}$ sıfır vardır.
:::

::: lean prop:rmc-zeros-q
:::

$d \le q$ için sınır keskindir. $\mathbb{F}_q$'nun $d$ farklı elemanını, $\alpha_1, \dots, \alpha_d$'yi ve $(x_1 - \alpha_1) \cdots (x_1 - \alpha_d)$ polinomunu alın. $d \ge q$ için sınır hiçbir şey söylemez, çünkü yalnızca $q^m$ nokta vardır. Üstelik o zaman sıfırdan farklı bir polinom her yerde sıfır değerini alabilir: $x_1^q - x_1$ böyledir.

::: example ex:rmc-two-bounds (İki sınır yan yana)
$m = 4$ ve toplam derece 2 olmak üzere $f = x_1 x_2 + x_3 x_4$ olsun. @prop:rmc-zeros gereğince $f$, her cisim üzerinde, $\{0, 1\}^4$'ün 4 ya da daha çok noktasında sıfırdan farklıdır. $\mathbb{R}$ üzerinde değer yalnızca iki çarpım da 0 ise 0'dır ve geriye $16 - 9 = 7$ nokta kalır. $\mathbb{F}_2$ üzerinde $(1, 1, 1, 1)$ noktası da bir sıfırdır ve 6 nokta kalır. @prop:rmc-zeros-q gereğince $\mathbb{F}_5$ üzerinde, 625 noktanın hepsi arasında en çok $2 \cdot 5^3 = 250$ sıfırı vardır.
:::

## Daha büyük cisimler üzerinde kodlar

$\operatorname{RM}(r, m)$'nin tanımı $\mathbb{F}_q$ üzerinde de anlamlıdır. Her $x \in \mathbb{F}_q$ için $x^q = x$'tir, dolayısıyla her üssü en çok $q - 1$'e indirgeyebiliriz. Farklı indirgenmiş polinomlar farklı fonksiyonlar verir (@exr:rmc-dim-q). Mertebesi $r$ olan genelleştirilmiş Reed-Muller kodu, toplam derecesi en çok $r$ olan bütün $f$ polinomları için $(f(x))_{x \in \mathbb{F}_q^m}$ kelimelerinden oluşur. Uzunluğu $q^m$'dir. $q = 2$ için $\operatorname{RM}(r, m)$'dir. $m = 1$ ve $r \le q - 1$ için, Bölüm 7'nin $\operatorname{RS}_q[q, r + 1]$ Reed-Solomon kodudur.

::: proposition prop:rmc-grm (Genelleştirilmiş kodların uzaklığı) {lean="none: the theorem of Kasami, Lin and Peterson on the generalized codes is not in Mathlib; the proof is long"}
$m \ge 1$ ve $0 \le r < m(q - 1)$ olsun. $a \ge 0$ ve $0 \le b < q - 1$ tam sayılarıyla $r = a(q - 1) + b$ yazın. O zaman $\mathbb{F}_q$ üzerinde $m$ değişkenli, mertebesi $r$ olan genelleştirilmiş Reed-Muller kodunun en küçük uzaklığı şudur:
$$ d = (q - b) \, q^{m - a - 1} . $$ {#eq:rmc-grm}
:::

Bu sonuç Kasami, Lin ve Peterson'ındır [@kasami1968] ve [@ghorpade2024, Kısım 2] onu tarihçesiyle birlikte ifade eder. $r = m(q - 1)$ için her fonksiyon ortaya çıkar ve uzaklık 1'dir.

$r \le q - 2$ için $a = 0$ ve $b = r$'dir; formül @prop:rmc-zeros-q önermesinden ve onun eşitlik durumundan çıkar. $q = 2$ için $b = 0$ ve $a = r$'dir ve formül $2^{m-r}$ verir. Bu bölümün programı, $q = 2, 3, 4, 5$ olan sekiz küçük durumda bütün polinomları denedi ve formül her seferinde doğru çıktı. Örneğin $q = 3$, $m = 2$ ve $r = 1, 2, 3$ olan kodların uzaklıkları 6, 3 ve 2'dir.

## Sıfır için rastgele bir test {#sec:rmc-link-d3 link=D3}

$\mathbb{F}_q^m$'nin rastgele bir noktasını alın. @prop:rmc-zeros-q gereğince, derecesi $d$ olan sıfırdan farklı bir polinom orada en çok $d/q$ olasılıkla 0'dır. D3 bunu, [[schwartz-zippel-lemma|Schwartz-Zippel lemması]] adıyla, değerlerin her sonlu kümesi için ispatlar (@thm:gmx-schwartz-zippel). Lemmayı, bir çizgenin mükemmel eşlemesi olup olmadığını test etmek için kullanır.

::: check chk:rmc-zeros
1. $\mathbb{F}_7$ üzerinde iki değişkenli, sıfırdan farklı bir polinomun toplam derecesi 3'tür. @prop:rmc-zeros-q onun sıfırları hakkında ne söyler?
2. $\mathbb{F}_4$ üzerinde iki değişkenli, mertebesi 4 olan genelleştirilmiş Reed-Muller kodunun uzaklığını bulun.
3. @prop:rmc-zeros neden her değişkende derecenin en çok 1 olmasını gerektirir?
:::
