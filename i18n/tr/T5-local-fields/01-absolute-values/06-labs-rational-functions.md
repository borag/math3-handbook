---
title: "k(t)'nin yerleri"
source: content/T5-local-fields/01-absolute-values/06-labs-rational-functions.md
source_hash: "2d4586c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir polinomdaki mertebeler

$k$ bir cisim ve $K = k(t)$ olsun. $\mathbb{C}$ üzerinde yerleri $t - a$ çarpanları verdi. Başka cisimler üzerinde, derecesi daha yüksek olan indirgenemez polinomlar da rol alır.

$P \in k[t]$ monik ve indirgenemez olsun. $f \in K^\times$ için $\operatorname{ord}_P(f)$, $f$'nin indirgenemez polinomlara ayrılışında $P$'nin üssü olsun; payda için üsler negatiftir. $g, h \in k[t]$ ile $f = \frac gh$ olsun. $\operatorname{ord}_\infty(f) = \deg h - \deg g$ koyuyoruz. Bu yalnızca $f$'ye bağlıdır. $c > 1$'i sabit tutuyor ve $f \neq 0$ için şunu tanımlıyoruz:
$$ \lvert f \rvert_P = c^{-\deg(P) \operatorname{ord}_P(f)} , \qquad \lvert f \rvert_\infty = c^{-\operatorname{ord}_\infty(f)} = c^{\deg g - \deg h} . $$ {#eq:labs-place-values}
$k$ sonlu ve $q$ elemanlıysa alışılmış seçim $c = q$'dur. O zaman $\lvert P \rvert_P = \frac{1}{q^{\deg P}}$'dir ve $q^{\deg P}$, $k[t]/(P)$'nin eleman sayısıdır. Demek ki bu, $\lvert p \rvert_p = \frac1p$ gibidir.

Bunlar Arşimetçi olmayan mutlak değerlerdir. $P$ için neden, bir asal sayı için olanla aynıdır. $\operatorname{ord}_P \geq n$ olan iki $f_1, f_2$ fonksiyonu, $P^n$ ile paydaları $P$'ye bölünmeyen kesirlerin çarpımıdır ve toplam da öyledir. Sonsuz için $t = \frac1u$ koyuyoruz. $a_n \neq 0$ olan bir $a_nt^n + \dots + a_0$ polinomu $u^{-n}(a_n + \dots + a_0u^n)$ olur ve parantez $u$'ya bölünmez. Demek ki $k(t)$ üzerindeki $\operatorname{ord}_\infty$, $k(u)$ üzerinde $u$ polinomundaki mertebedir.

::: theorem thm:labs-rational-places ($k(t)$'nin $k$ üzerinde aşikâr olan yerleri)
$k$ bir cisim, $\lvert f \rvert$ de $k(t)$ üzerinde, bütün $a \in k^\times$ için $\lvert a \rvert = 1$ olan, aşikâr olmayan bir mutlak değer olsun. O zaman şunlardan tam olarak biri geçerlidir:

1. $\lvert f \rvert$, tam olarak bir monik indirgenemez $P \in k[t]$ polinomu için $\lvert f \rvert_P$'ye denktir;
2. $\lvert f \rvert$, $\lvert f \rvert_\infty$'a denktir.

Kalan sınıfı cismi birinci durumda $k[t]/(P)$, ikinci durumda $k$'dir.
:::

::: lean thm:labs-rational-places
:::

Plan, Ostrowski teoremininkidir. $t$ büyük değilse küçük polinomlar bir asal ideal oluşturur ve bu ideal $P$'yi verir. $t$ büyükse sonucu en yüksek dereceli terim belirler ve sonsuzdayız.

::: proof
$n \cdot 1$ tam sayıları $k$'dedir, dolayısıyla büyüklükleri en çok $1$'dir. @prop:padl-nonarchimedean gereğince mutlak değer Arşimetçi değildir.

*Durum 1: $\lvert t \rvert \leq 1$.* O zaman güçlü üçgen eşitsizliği gereğince bütün $g \in k[t]$ için $\lvert g \rvert \leq 1$'dir. $\mathfrak{a} = \{g \in k[t] : \lvert g \rvert < 1\}$ olsun. Bu bir idealdir ve $1 \notin \mathfrak{a}$'dır. $g, h \notin \mathfrak{a}$ ise $\lvert gh \rvert = 1$ ve $gh \notin \mathfrak{a}$ olur. Demek ki $\mathfrak{a}$ bir asal idealdir. $0$ değildir, çünkü aksi hâlde sıfırdan farklı bütün polinomların ve bunların bütün oranlarının büyüklüğü $1$ olurdu. Demek ki tek bir monik indirgenemez $P$ polinomuyla $\mathfrak{a} = (P)$'dir. Her $f \in K^\times$, $n = \operatorname{ord}_P(f)$ ve $P$'ye bölünmeyen $g, h$ polinomlarıyla $P^n\frac gh$'dir. Demek ki $\lvert g \rvert = \lvert h \rvert = 1$ ve $\lvert f \rvert = \lvert P \rvert^{\operatorname{ord}_P(f)}$ olur. $0 < \lvert P \rvert < 1$ olduğundan bu, $\lvert f \rvert_P$'nin, üssü pozitif olan bir kuvvetidir.

*Durum 2: $\lvert t \rvert > 1$.* $a_n \neq 0$ ile $g = a_nt^n + \dots + a_0$ olsun. Sıfırdan farklı terimlerin büyüklükleri $\lvert t \rvert^i$'dir ve $\lvert t \rvert^n$ ötekilerden büyüktür. Demek ki $\lvert g \rvert = \lvert t \rvert^{\deg g}$ olur. $f = \frac gh$ için $\lvert f \rvert = \lvert t \rvert^{-\operatorname{ord}_\infty(f)}$ elde ederiz; bu, $\lvert f \rvert_\infty$'un, üssü pozitif olan bir kuvvetidir.

*Hiçbir ikisi denk değildir.* $P$ polinomu için $\lvert P \rvert_P < 1$ ve $\lvert P \rvert_\infty > 1$'dir. Başka bir monik indirgenemez $Q$ polinomu için $\lvert P \rvert_Q = 1$'dir. Denk mutlak değerler, bir büyüklüğün $1$'den küçük olup olmadığı sorusunda aynı cevabı verir.

*Kalan sınıfı cisimleri.* $\mathcal{O}$, $P$'nin değerleme halkası, $\mathfrak{m}$ de onun maksimal ideali olsun. $k[t] \to \mathcal{O}/\mathfrak{m}$ dönüşümünün çekirdeği $(P)$'dir. Dönüşüm örtendir: $P \nmid h$ ile $\frac gh \in \mathcal{O}$ olsun. $k[t]/(P)$ bir cisim olduğundan $hh' \equiv 1 \pmod P$ olan bir $h' \in k[t]$ vardır ve $\frac gh - gh' = \frac{g(1 - hh')}{h} \in \mathfrak{m}$ olur. Demek ki kalan sınıfı cismi $k[t]/(P)$'dir. $\infty$ yeri, $k(u)$'nun $u$ yeridir ve kalan sınıfı cismi $k[u]/(u) = k$'dir.
:::

$k$ sonluysa ya da sonlu bir cisim üzerinde cebirselse her mutlak değer, @prop:labs-characteristic-p gereğince, $k$ üzerinde aşikârdır. Demek ki teorem $k(t)$'nin bütün yerlerini verir. Arşimetçi olanı yoktur. $k = \mathbb{Q}$ için, @sec:labs-definition ve @sec:labs-gauss-norm kısımlarının gösterdiği gibi, daha pek çok yer vardır.

## İki elemanlı cisim üzerindeki yerler

$k(t)$'nin bir yerinin derecesi, kalan sınıfı cisminin $k$ üzerindeki derecesidir. $P$ için bu $\deg P$, $\infty$ için $1$'dir.

::: example ex:labs-places-f2 ($\mathbb{F}_2(t)$'nin derecesi küçük olan yerleri)
$\mathbb{F}_2$ üzerinde derecesi $2$ ya da $3$ olan bir polinom ancak ve ancak hiç sıfırı yoksa indirgenemezdir. $0$'da sıfır olmaması sabit terimin $1$ olduğu, $1$'de sıfır olmaması ise terimlerin sayısının tek sayı olduğu anlamına gelir. Bu, şu listeyi bırakır.

| derece | yerler | kalan sınıfı cismi |
| --- | --- | --- |
| $1$ | $t$, $t + 1$, $\infty$ | $\mathbb{F}_2$ |
| $2$ | $t^2 + t + 1$ | $\mathbb{F}_4$ |
| $3$ | $t^3 + t + 1$, $t^3 + t^2 + 1$ | $\mathbb{F}_8$ |

@fig:labs-places listeyi gösterir.
:::

::: figure fig:labs-places {fig=t5-labs-places width=0.95}
$\mathbb{F}_2(t)$'nin, derecesi en çok $3$ olan altı yeri. Yükseklik derecedir. Derecesi $d$ olan bir yer, $\mathbb{F}_2$'nin bir cebirsel kapanışı üzerinde, küçük noktalar olarak çizilen $d$ eşlenik noktanın yerine geçer.
:::

Neden birkaç nokta tek bir yer verir? $\alpha$ ve $\alpha + 1$, $t^2 + t + 1$'in $\mathbb{F}_4$'teki sıfırları olsun. $\alpha$'da sıfırı olan bir $f \in \mathbb{F}_2(t)$ fonksiyonunun $\alpha + 1$'de de sıfırı vardır, çünkü $\mathbb{F}_4$'ün aşikâr olmayan otomorfizması bunların yerini değiştirir ve $f$'nin katsayılarını değiştirmez. $\mathbb{F}_2$ üzerindeki fonksiyonlar iki noktayı ayıramaz. Demek ki bunlar tek bir yer oluşturur ve bu yer mertebelerin toplamında iki kez sayılır.

## Çarpım formülü

::: proposition prop:labs-product-formula ($k(t)$ için çarpım formülü) {lean="none: this library has the formula only for polynomials, not for rational functions"}
$f \in k(t)^\times$ olsun. O zaman sonlu sayıda $P$ dışında bütün $P$'ler için $\operatorname{ord}_P(f) = 0$'dır ve şu geçerlidir:
$$ \operatorname{ord}_\infty(f) + \sum_P \deg(P)\operatorname{ord}_P(f) = 0 , \qquad \text{yani} \qquad \lvert f \rvert_\infty \cdot \prod_P \lvert f \rvert_P = 1 . $$ {#eq:labs-product-formula}
Burada $P$, $k[t]$'deki monik indirgenemez polinomları dolaşır.
:::

::: proof
Tek türlü çarpanlama gereğince, $a \in k^\times$ ve hemen hemen hepsi $0$ olan $n_P = \operatorname{ord}_P(f)$ ile $f = a\prod_P P^{n_P}$ olur. Payın derecesi eksi paydanın derecesi $\sum_P n_P\deg P$'dir ve bu $-\operatorname{ord}_\infty(f)$'dir. İkinci biçim @eq:labs-place-values eşitliğinden çıkar.
:::

::: example ex:labs-product-f2 ($\mathbb{F}_2$ üzerinde bir fonksiyon)
$\mathbb{F}_2$ üzerinde $f = \frac{t^4 + t}{t^3 + t + 1}$ olsun. Pay $t(t^3 + 1) = t(t + 1)(t^2 + t + 1)$'dir. Mertebeler $t$'de, $t + 1$'de ve $t^2 + t + 1$'de $1$, $t^3 + t + 1$'de $-1$'dir ve $\operatorname{ord}_\infty(f) = 3 - 4 = -1$'dir. Derecelerin ağırlık olarak alındığı toplam $1 + 1 + 2 - 3 - 1 = 0$'dır. Ağırlıklar olmadan $1$'dir. $c = 2$ ile büyüklükler $\frac12, \frac12, \frac14, 8, 2$'dir ve çarpımları $1$'dir.
:::

Çarpım formülünün hemen bir ilk kullanımı vardır. Hiçbir yerde kutbu olmayan, sıfırdan farklı bir fonksiyonun sıfırı da yoktur (@exr:labs-no-pole).

$k(t)$'nin $t$ yerindeki tamlaması $k((t))$, $\infty$ yerindeki tamlaması $k((\frac 1t))$'dir. Bölüm 2, her yerdeki tamlamayı betimler.

::: check chk:labs-rational-functions
1. $\frac{t^2 + 1}{t^3 + t^2 + 1}$'in $\mathbb{F}_2$ üzerindeki bütün mertebelerini bulun ve çarpım formülünü kontrol edin.
2. $\mathbb{F}_3(t)$'nin derecesi $1$ olan ve derecesi $2$ olan kaçar yeri vardır?
3. $\mathbb{R}(t)$'nin $\mathbb{R}$ üzerinde aşikâr olan yerlerinin dereceleri nelerdir ve kalan sınıfı cisimleri nelerdir?
:::
