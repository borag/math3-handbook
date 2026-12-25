---
title: "Yerel cisimler"
source: content/T5-local-fields/02-completions/06-lcmp-local-fields.md
source_hash: "e5da428e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sonlu sayıda basamak

$\mathbb{Z}_p$ kompakttır. T2 bunu basamakların seçimiyle ispatladı: sonsuz sayıda sayının ilk basamağı aynıdır, bunların sonsuz sayıda olanının ikinci basamağı aynıdır ve bu böyle sürer. İspat, sonlu sayıda basamak olmasını gerektirir. $\mathbb{C}[[t]]$'de ilk adımda durur ve $1, 2, 3, \ldots$ sabitlerinin yakınsak bir alt dizisi yoktur. Aralarındaki uzaklıkların hepsi 1'e eşittir. @fig:lcmp-compact iki durumu gösterir.

::: figure fig:lcmp-compact {fig=t5-lcmp-compact width=0.95}
(a) Kalan sınıfı cisminin $q = 3$ elemanı vardır. Yarıçapı $\lvert \pi \rvert$ olan üç disk $\mathcal{O}_K$'yi örter, yarıçapı $\lvert \pi \rvert^2$ olan dokuz disk de örter. (b) Kalan sınıfı cismi sonsuzdur. Yarıçapı $\lvert \pi \rvert$ olan diskler, ayrık açık kümelerden oluşan sonsuz bir örtüdür ve hiçbir disk dışarıda bırakılamaz.
:::

Teorem, kompaktlığın üç koşul altında geçerli olduğunu ve bunların hepsinin gerektiğini söyler.

::: theorem thm:lcmp-locally-compact (Yerel kompakt cisimler)
$K$, aşikâr olmayan ve Arşimetçi olmayan bir mutlak değeri olan bir cisim olsun. Aşağıdakiler denktir.

1. $K$ yerel kompakttır.
2. $\mathcal{O}_K$ kompakttır.
3. $K$ tamdır, değerlemesi ayrıktır ve kalan sınıfı cismi sonludur.
:::

::: proof
Plan şudur: 1'den 2'ye, küçük bir kompakt diski bir çarpmayla büyütürüz. 2'den 3'e, $\mathcal{O}_K$'yi tek bir diziyle, tek bir örtüyle ve tek bir sürekli fonksiyonla test ederiz. 3'ten 1'e basamakları sayarız.

*1'den 2'ye.* 0 noktası için $0 \in U \subseteq C$ olan bir $C$ kompakt kümesi ve bir $U$ açık kümesi vardır. Demek ki $C$, bir $r > 0$ için $\lvert x \rvert \leq r$ olan $x$'lerin diskini içerir. Mutlak değer aşikâr değildir, dolayısıyla $\lvert a \rvert \leq r$ olan bir $a \neq 0$ vardır. O zaman $a\mathcal{O}_K$, $C$ kompakt kümesinin kapalı bir alt kümesidir, dolayısıyla kompakttır. $a^{-1}$ ile çarpma $K$'nin bir homeomorfizmasıdır ve $a\mathcal{O}_K$'yi $\mathcal{O}_K$'ye götürür.

*2'den 3'e, tamlık.* $K$'deki bir Cauchy dizisi sınırlıdır. Mutlak değer aşikâr olmadığından $\lvert b \rvert$'si sınırdan büyük olan bir $b \in K^\times$ vardır. Demek ki dizi $b\mathcal{O}_K$ kompakt kümesinin içindedir ve yakınsak bir alt dizisi vardır. Yakınsak bir alt dizisi olan bir Cauchy dizisi yakınsar.

*Kalan sınıfı cismi.* $\mathcal{O}_K$'deki $a + \mathfrak{m}_K$ sınıfları açık ve ayrıktır ve $\mathcal{O}_K$'yi örter. Kompakt bir kümede bunlardan yalnızca sonlu sayıda vardır, dolayısıyla $k$ sonludur.

*Değerleme.* $\mathfrak{m}_K$ kümesi $\mathcal{O}_K$'de kapalıdır, dolayısıyla kompakttır. $\lvert x \rvert$ fonksiyonu süreklidir ve $\mathfrak{m}_K$ üzerinde bir en büyük değeri vardır; bu değeri $\pi$'de alsın. O zaman $\lvert \pi \rvert < 1$'dir ve mutlak değer aşikâr olmadığından $\pi \neq 0$'dır. $y \in K^\times$ olsun ve $\lvert \pi \rvert^{n + 1} < \lvert y \rvert \leq \lvert \pi \rvert^n$ olan $n \in \mathbb{Z}$'yi seçin. O zaman $\lvert \pi \rvert < \lvert y\pi^{-n} \rvert \leq 1$ olur. $\pi$'nin seçimi gereğince $y\pi^{-n}$ elemanı $\mathfrak{m}_K$'de değildir, dolayısıyla mutlak değeri 1'dir. Demek ki $\lvert y \rvert = \lvert \pi \rvert^n$'dir ve değerleme ayrıktır.

*3'ten 1'e.* $S$, $0 \in S$ olan sonlu bir temsilciler kümesi olsun. @thm:lcmp-expansion gereğince $\mathcal{O}_K$'nin her elemanı, $s_i \in S$ olan sonlu sayıda $s_0 + s_1\pi + \cdots + s_{n - 1}\pi^{n - 1}$ toplamından birine $\pi^n$ modülünde denktir. Demek ki her $n$ için yarıçapı $\lvert \pi \rvert^n$ olan sonlu sayıda disk $\mathcal{O}_K$'yi örter ve $\mathcal{O}_K$ [[totally-bounded|tümüyle sınırlıdır]]. $K$ tam uzayında kapalıdır, dolayısıyla kompakttır (@cor:cpt-closed-totally-bounded). Her $x \in K$, açık ve kompakt olan $x + \mathcal{O}_K$ kümesinin içindedir.
:::

::: lean thm:lcmp-locally-compact
:::

::: definition def:lcmp-local-field (Yerel cisim)
@thm:lcmp-locally-compact teoreminin koşullarını sağlayan, aşikâr olmayan ve Arşimetçi olmayan bir mutlak değeri olan bir $K$ cismine **yerel cisim** (local field) denir. Demek ki $K$ tamdır, ayrık bir değerlemesi ve sonlu bir kalan sınıfı cismi vardır. Denk mutlak değerler aynı yerel cismi verir.
:::

::: lean def:lcmp-local-field
:::

$\mathbb{Q}_p$ bir yerel cisimdir ve @prop:lcmp-laurent-field gereğince her $\mathbb{F}_q$ sonlu cismi için $\mathbb{F}_q((t))$ de öyledir. @ex:lcmp-f9 örneğindeki $\mathbb{F}_3(t)$'nin tamlaması, kalan sınıfı cisminde dokuz eleman olan bir yerel cisimdir. $\mathbb{C}((t))$ cismi, ayrık bir değerlemeyle tam olduğu hâlde, bir yerel cisim değildir.

1'den 2'ye adım ve tamlığın ispatı, $\mathcal{O}_K$ yerine $\lvert x \rvert \leq 1$ diskiyle, Arşimetçi bir mutlak değer için de geçerlidir. @thm:labs-archimedean gereğince böyle bir mutlak değeri olan yerel kompakt bir cisim $\mathbb{R}$ ya da $\mathbb{C}$'dir. Bu ikisine *Arşimetçi yerel cisimler* deriz.

::: example ex:lcmp-not-local (İki mutlak değerle $\mathbb{Q}$)
5-adik mutlak değerle $\mathbb{Q}$'nun ayrık bir değerlemesi ve $\mathbb{F}_5$ sonlu kalan sınıfı cismi vardır, ama $\mathbb{Q}$ tam değildir. Demek ki yerel kompakt değildir. Bunu gösteren bir dizi: $x_n$, $0 \leq x_n < 5^n$, $x_n \equiv 2 \pmod 5$ ve $x_n^2 \equiv -1 \pmod{5^n}$ olan tam sayı olsun. Bir alt dizinin $\mathbb{Q}$'daki bir limiti, $-1$'in rasyonel bir karekökü olurdu.

Aşikâr mutlak değerle $\mathbb{Q}$ ayrık bir uzaydır: $x$ merkezli, yarıçapı $\frac12$ olan disk $\{x\}$'tir. Bu küme açık ve kompakttır. Demek ki $\mathbb{Q}$ yerel kompakttır, ama kalan sınıfı cismi sonsuz olan $\mathbb{Q}$'dur ve değerleme bizim anlamımızda ayrık değildir, çünkü değer grubu $\{1\}$'dir. Teorem “aşikâr olmayan” sözünü gerektirir.
:::

Kompaktlık sonsuz sayıda denkliği tek bir denkleme dönüştürür.

::: corollary cor:lcmp-congruences (Bütün kuvvetler modülünde çözümler) {lean="none: the proof is long and is left to a later pass"}
$K$ bir yerel cisim ve $g_1, \ldots, g_r$, katsayıları $\mathcal{O}_K$'de olan $m$ değişkenli polinomlar olsun. Bunların $\mathcal{O}_K^m$'de bir ortak sıfırı ancak ve ancak her $n \geq 1$ için $(\mathcal{O}_K/\pi^n\mathcal{O}_K)^m$'de bir ortak sıfırları varsa vardır.
:::

::: proof
$\mathcal{O}_K^m$'deki bir sıfır, her $\pi^n$ modülünde sıfırlar verir. Tersine, $x_n \in \mathcal{O}_K^m$, $\pi^n$ modülünde bir sıfır olsun. $\mathcal{O}_K^m$ çarpımı kompakttır (@thm:tcpt-finite-product), dolayısıyla bir alt dizi bir $x$ noktasına yakınsar. Polinomlar süreklidir ve $\lvert g_i(x_n) \rvert \leq \lvert \pi \rvert^n$'dir, dolayısıyla bütün $i$'ler için $g_i(x) = 0$ olur.
:::

## Normalleştirilmiş mutlak değer

Denk mutlak değerler tek bir yerel cisme aittir ve bunlardan birini seçmek istiyoruz. Seçimi kalan sınıfı cismi sunar.

::: definition def:lcmp-normalized (Normalleştirilmiş mutlak değer)
$K$, kalan sınıfı cisminin $q$ elemanı olan bir yerel cisim olsun. $K$ üzerindeki **normalleştirilmiş mutlak değer** (normalized absolute value) şudur:
$$ \lvert x \rvert_K = q^{-v_K(x)} \quad (x \neq 0) , \qquad \lvert 0 \rvert_K = 0 . $$ {#eq:lcmp-normalized}
:::

::: lean def:lcmp-normalized
:::

$\mathbb{Q}_p$ için bu, $\lvert p \rvert_p = \frac1p$ olan alışılmış $\lvert x \rvert_p$'dir. $\mathbb{F}_q((t))$'de $\lvert t \rvert_K = \frac1q$'dur. $\mathbb{F}_3(t)$'nin $P = t^2 + 1$'deki tamlamasında $\lvert P \rvert_K = \frac19$'dur. Bu, $\mathbb{F}_q(t)$'nin çarpım formülünün üssüz geçerli olduğu seçimdir (@prop:labs-product-formula). Sınıfları da sayar: $x \neq 0$ olan $x \in \mathcal{O}_K$ için $\lvert x \rvert_K^{-1}$ sayısı, $x\mathcal{O}_K$'nin $\mathcal{O}_K$'deki indeksidir (@exr:lcmp-index).

::: check chk:lcmp-local-fields
1. Şu cisimlerden hangileri yerel kompakttır: $\mathbb{F}_5(t)$'nin sonsuzdaki tamlaması, $\mathbb{Q}(t)$'nin $t$'deki tamlaması, $t$ yerinin mutlak değeriyle $\mathbb{F}_5(t)$ cismi?
2. İspatta 1'den 2'ye adım, mutlak değerin aşikâr olmadığını nerede kullanır?
3. $K = \mathbb{Q}_5$ için $\lvert 50 \rvert_K$'yi ve $K = \mathbb{F}_3((t))$ için $\lvert t^3 - t \rvert_K$'yi bulun.
:::
