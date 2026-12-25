---
title: "Yerel cisimler nereden gelir"
source: content/T5-local-fields/02-completions/08-lcmp-global.md
source_hash: "d3a76c16"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## $e$ ve $f$ için bir sınır

$L$, $K$'nin derecesi $n$ olan sonlu bir genişlemesi olsun, Arşimetçi olmayan bir mutlak değeri olsun ve $K$'ye bunun kısıtlamasını verin. İki sayı bu cisimleri karşılaştırır. Birincisi, $\lvert K^\times \rvert$'in $\lvert L^\times \rvert$'teki indeksi olan $e$'dir. $K$'nin $k$ kalan sınıfı cismi, $L$'nin $\ell$ kalan sınıfı cisminin bir alt cismidir ve ikinci sayı, $\ell$'nin $k$ üzerindeki derecesi olan $f$'dir. Bu noktada ikisi de sonsuz olabilir.

::: lemma lem:lcmp-ef-bound ($ef \leq n$ sınırı) {lean="none: the proof is long and is left to a later pass"}
$L$, $K$'nin derecesi $n$ olan, Arşimetçi olmayan bir mutlak değeri olan sonlu bir genişlemesi olsun ve $e$ ile $f$ yukarıdaki gibi olsun. O zaman $ef \leq n$ olur. Özel olarak $e$ ve $f$ sonludur.
:::

::: proof
$x_1, \ldots, x_r \in \mathcal{O}_L$'nin $\ell$'deki kalan sınıfları $k$ üzerinde doğrusal bağımsız olsun. $y_1, \ldots, y_s \in L^\times$'in mutlak değerleri $\lvert K^\times \rvert$'in farklı yan kümelerinde olsun. $rs$ tane $x_iy_j$ çarpımının $K$ üzerinde doğrusal bağımsız olduğunu gösteririz. O zaman $rs \leq n$ olur ve bu, iddiayı verir.

Önce hepsi birden 0 olmayan $a_1, \ldots, a_r \in K$ alalım. $\lvert \sum a_ix_i \rvert = \max_i \lvert a_i \rvert$ olduğunu iddia ediyoruz. Mutlak değeri en büyük olan bir $a_i$'ye bölün. O zaman bütün $a_i$'ler $\mathcal{O}_K$'dedir ve bunlardan biri 1'dir. $\sum a_ix_i$'nin $\ell$'deki sınıfı, bağımsız elemanların, bir katsayısı 1 olan bir doğrusal bileşimidir, dolayısıyla 0 değildir. Demek ki $\lvert \sum a_ix_i \rvert = 1$ olur.

Şimdi hepsi birden 0 olmayan $a_{ij} \in K$ ile $z = \sum_j \bigl( \sum_i a_{ij}x_i \bigr) y_j$ olsun. İddia gereğince 0 olmayan her toplananın mutlak değeri, $a \in K^\times$ olmak üzere, $\lvert a \rvert \lvert y_j \rvert$'dir. Farklı $j$'ler için bunlar farklı yan kümelerdedir, dolayısıyla farklı sayılardır. Demek ki tam olarak bir toplanan en büyüktür ve $z \neq 0$ olur.
:::

$K = \mathbb{Q}$ ve bir $L$ sayı cismi için $e$ ve $f$, bir asalın [[ramification-index-prime|dallanma indeksi]] ve [[residue-degree|kalan sınıfı derecesidir]]. Bu sınırda eşitsizlik kesin olabilir: $\mathbb{Q}(i)$ ve 5'in üstündeki bir yer için $e = f = 1$ ve $n = 2$'dir. 5'in üstündeki iki yer dereceyi paylaşır. Bölüm 5, $L$'nin her zaman $K$'ninkini genişleten en az bir mutlak değeri olduğunu gösterir ve bunları sayar.

::: corollary cor:lcmp-discrete-extension (Ayrık değerlemeler ve sonlu kalan sınıfı cisimleri) {lean="none: the proof needs the bound ef at most n, which this library has not stated yet"}
$L$ ve $K$ lemmadaki gibi olsun. $K$'nin bir ayrık değerlemesi varsa $L$'nin de vardır. $K$'nin kalan sınıfı cismi sonluysa $L$'ninki de sonludur.
:::

::: proof
$c < 1$, $\lvert K^\times \rvert$'i üretsin. $y \in L^\times$ için $\lvert y \rvert^e$ kuvveti $\lvert K^\times \rvert$'tedir, dolayısıyla $\lvert y \rvert$, $c^{1/e}$ ile üretilen gruptadır. Sonsuz bir devirli grubun aşikâr olmayan bir alt grubu sonsuz devirlidir. İkinci iddia, $f$ sonlu olduğundan geçerlidir.
:::

## Global cisimler

::: definition def:lcmp-global-field (Global cisim)
Bir sayı cismine ya da bir $\mathbb{F}_q$ sonlu cismi için $\mathbb{F}_q(t)$ cisminin sonlu bir genişlemesine **global cisim** (global field) denir.
:::

::: lean def:lcmp-global-field
:::

::: proposition prop:lcmp-global (Global cisimlerin tamlamaları) {lean="none: the proof needs the finiteness of the residue fields of a global field, which this library has not stated yet"}
$F$, aşikâr olmayan ve Arşimetçi olmayan bir mutlak değeri olan bir global cisim olsun. O zaman $F$'nin tamlaması bir yerel cisimdir.
:::

::: proof
$F$ bir sayı cismiyse $F_0 = \mathbb{Q}$, değilse $F_0 = \mathbb{F}_q(t)$ olsun. Önce, mutlak değer $F_0$ üzerinde aşikâr değildir. Orada aşikâr olduğunu varsayın. $x \neq 0$ olan her $x \in F$, $n \geq 1$ ve $c_i \in F_0$ ile $x^n = -(c_{n - 1}x^{n - 1} + \cdots + c_0)$ eşitliğini sağlar. $\lvert x \rvert > 1$ ise sol taraf sağdaki her terimden daha büyüktür, bu bir çelişkidir. Aynısı $x^{-1}$ için de geçerlidir. Demek ki bütün $x \neq 0$ için $\lvert x \rvert = 1$'dir ve $F$'nin mutlak değeri aşikârdır.

$\mathbb{Q}$ üzerinde mutlak değer, @thm:padl-ostrowski gereğince, bir $p$-adik mutlak değere denktir. Değerlemesi ayrıktır ve kalan sınıfı cismi $\mathbb{F}_p$'dir. $\mathbb{F}_q(t)$ üzerinde, sonlu $\mathbb{F}_q$ cisminde aşikârdır. Demek ki @thm:labs-rational-places gereğince monik indirgenemez bir $P$ polinomuna ya da sonsuza aittir. Değerlemesi ayrıktır ve kalan sınıfı cismi, sonlu bir cisim olan $\mathbb{F}_q[t]/(P)$ ya da $\mathbb{F}_q$'dur.

@cor:lcmp-discrete-extension gereğince $F$'nin bir ayrık değerlemesi ve sonlu bir kalan sınıfı cismi vardır. @prop:lcmp-invariants gereğince tamlamasının da bunlar vardır ve tamlama tamdır.
:::

@fig:lcmp-global en küçük iki durumu yan yana koyar. Her $F$ global cisminin çevresinde, Arşimetçi olmayan her yer için bir tane olmak üzere, $F_v$ yerel cisimleri vardır. Bir sayı cisminin Arşimetçi tamlamaları da vardır, $\mathbb{F}_q(t)$'nin bir genişlemesinin ise hiç yoktur (@prop:labs-characteristic-p). Tersine, her yerel cisim bir global cismin bir tamlamasıdır. Bunu karakteristik $p$'de Bölüm 4, karakteristik 0'da Bölüm 5 gösterir.

::: figure fig:lcmp-global {fig=t5-lcmp-global width=0.95}
(a) $\mathbb{Q}$ ve tamlamaları: her asal için bir tane ve $\mathbb{R}$. (b) $\mathbb{F}_2(t)$ ve $P = t^2 + t + 1$ olmak üzere, derecesi 1 ve 2 olan dört yerdeki tamlamaları. Her çizgi, yerinin adında biter ve noktalar öteki bütün yerlerin yerini tutar. Bir cismin sağındaki sayı, kalan sınıfı cisminin eleman sayısı olan $q$'dur. (b)'de sonsuzdaki yer ötekilerle aynı türdendir.
:::

::: example ex:lcmp-gauss-completions ($\mathbb{Q}(i)$'nin ve $\mathbb{F}_3(\sqrt t)$'nin tamlamaları)
$w$, $F = \mathbb{Q}(i)$'nin $p$ asalının üstündeki bir yeri olsun. $p = 2$ için $2 = -i(1 + i)^2$'dir, dolayısıyla $e = 2$ ve $f = 1$'dir ve $1 + i$, $F_w$'nin bir yerel üretecidir. Basamaklar 0 ve 1'dir. $p = 3$ için kalan sınıfı cismi $-1$'in bir karekökünü içerir, dolayısıyla $f = 2$ ve $e = 1$'dir. Yerel üreteç 3'tür ve basamaklar, $a, b \in \{0, 1, 2\}$ olan dokuz $a + bi$ sayısıdır.

$p = 5$ için $e = f = 1$'dir. O zaman 5, $F_w$'nin bir yerel üretecidir ve $0, 1, 2, 3, 4$ basamaklardır. @thm:lcmp-expansion gereğince $F_w$'nin her elemanı bir $\sum s_i5^i$ serisidir ve bu, $\mathbb{Q}_5$'in bir elemanıdır. Demek ki, @ex:lcmp-gaussian örneğindeki gibi, $F_w = \mathbb{Q}_5$ olur. Kanıtlama geneldir: $e = f = 1$ ise $F_w$, $F_0$'ın tamlamasıdır.

$\mathbb{F}_3(\sqrt t)$ cismi, $s = \sqrt t$'nin rasyonel fonksiyonlarının bir cismidir. $\mathbb{F}_3(t)$'nin $t$ yerinin üstünde, $s^2 = t$ olan $s$ yeri vardır, dolayısıyla $e = 2$'dir. Tamlama, $\mathbb{F}_3((t))$'nin derecesi 2 olan bir genişlemesi olan $\mathbb{F}_3((s))$'dir.
:::

::: check chk:lcmp-global
1. $L = \mathbb{Q}(\sqrt[3]{2})$ olsun ve $L$ üzerinde 2-adik mutlak değeri genişleten bir mutlak değer alın. $e = 3$ ve $f = 1$ olduğunu gösterin.
2. $\mathbb{Q}(t)$ neden bir global cisim değildir? Onun, yerel kompakt olmayan bir tamlamasını verin.
3. $L$'nin mutlak değeri aşikârsa $e$ ve $f$ nedir?
:::
