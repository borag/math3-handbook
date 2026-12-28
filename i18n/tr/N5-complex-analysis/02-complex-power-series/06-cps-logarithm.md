---
title: Logaritmalar
source: content/N5-complex-analysis/02-complex-power-series/06-cps-logarithm.md
source_hash: "818ced77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek sayı doğrusunda üstel fonksiyon birebirdir ve tersi [[natural-logarithm|doğal logaritma]] olan $\ln$ fonksiyonudur (@def:log). Karmaşık üstel fonksiyon, @thm:cps-exp-periodic gereğince birebir değildir, bu yüzden $e^w = z$ denkleminin birçok çözümü vardır. $z \ne 0$ için $z = |z| e^{i\theta}$ yazın; burada $\theta$, $z$'nin bir argümanıdır. O zaman
$$ e^w = z \iff w = \ln |z| + i(\theta + 2\pi k) \text{ şu tam sayılardan biri için: } k . $$ {#eq:cps-all-logs}
Gerçekten de $e^w = z$, $e^{\operatorname{Re} w} = |z|$ demektir ve $\operatorname{Im} w$, $z$'nin bir argümanıdır. Bu sayılar $z$'nin logaritmalarıdır. Bir düşey doğru üzerinde, birbirinden $2\pi$ uzaklıkta dururlar. $0$ sayısının logaritması yoktur. Bir fonksiyon elde etmek için her $z$ için bir logaritma seçmeliyiz ve seçimin sürekli olmasını isteriz.

::: definition def:cps-branch-log (Logaritmanın dalı)
$U \subseteq \mathbb{C} \setminus \{0\}$ açık bir küme olsun. Her $z \in U$ için $e^{L(z)} = z$ olan sürekli bir $L \colon U \to \mathbb{C}$ fonksiyonuna $U$ üzerinde **logaritmanın dalı** (branch of the logarithm) denir.
:::

::: lean def:cps-branch-log
:::

## Dallar hakkında iki olgu

::: theorem thm:cps-branches (Logaritmanın dalları)
$L$, açık bir $U$ kümesi üzerinde logaritmanın bir dalı olsun.

1. $L$ fonksiyonu $U$ üzerinde holomorftur ve $L'(z) = 1/z$ olur.
2. $U$ bir bölgeyse ve $L_1$, $U$ üzerinde başka bir dal ise, tek bir $k$ tam sayısı için $L_1 = L + 2\pi i k$ olur.
:::

::: proof
1. $z \in U$ sabit olsun ve $z + h \in U$ olacak şekilde $h \ne 0$ küçük olsun. $w = L(z)$ ve $w_h = L(z + h)$ alın. O zaman $e^{w_h} - e^{w} = h \ne 0$ olduğundan $w_h \ne w$ ve
$$ \frac{L(z + h) - L(z)}{h} = \frac{w_h - w}{e^{w_h} - e^{w}} . $$
$h \to 0$ iken $L$'nin sürekliliğinden $w_h \to w$ olur. $(e^{w_h} - e^w)/(w_h - w)$ bölümü, üstel fonksiyonun $w$ noktasındaki türevi olan $e^w = z$'ye yakınsar ve $z \ne 0$'dır. Yani $L$'nin fark bölümü $1/z$'ye yakınsar.
2. $k(z) = (L_1(z) - L(z))/(2\pi i)$ fonksiyonu $U$ üzerinde süreklidir. $e^{L_1(z)} = e^{L(z)}$ olduğundan ve @thm:cps-exp-periodic gereğince değerleri tam sayıdır. Bağlantılı bir küme üzerinde tam sayı değerli sürekli bir fonksiyon sabittir (@prop:mcon-constant).
:::

::: lean thm:cps-branches
:::

Yani bir bölge üzerindeki bir dal, tek bir noktadaki değeriyle belirlenir.

## Esas logaritma

Bölüm 1'deki esas argüman $\operatorname{Arg} z \in (-\pi, \pi]$, yarıklı düzlem
$$ \mathbb{C}^- = \mathbb{C} \setminus (-\infty, 0] , $$
üzerinde süreklidir ve negatif gerçek eksenden geçerken $2\pi$ sıçrar (@def:hol-argument).

::: definition def:cps-principal-log (Esas logaritma)
$\mathbb{C} \setminus \{0\}$ üzerinde aşağıdaki eşitlikle verilen fonksiyona **esas logaritma** (principal logarithm) denir:
$$ \operatorname{Log} z = \ln |z| + i \operatorname{Arg} z . $$ {#eq:cps-principal-log}
:::

::: lean def:cps-principal-log
:::

@eq:cps-all-logs gereğince, her $z \ne 0$ için $e^{\operatorname{Log} z} = z$ olur. $\ln |z|$ ve $\operatorname{Arg} z$ sürekli olduğundan, $\operatorname{Log}$ yarıklı düzlemde süreklidir. Yani $\mathbb{C}^-$ üzerinde logaritmanın bir dalıdır ve @thm:cps-branches gereğince orada holomorftur, türevi $1/z$'dir. Pozitif gerçek eksende doğal logaritmadır. @prop:cps-exp-strip içindeki şerit üzerinde üstel fonksiyonun tersidir: ancak ve ancak $-\pi < \operatorname{Im} w \le \pi$ ise $\operatorname{Log}(e^w) = w$ olur.

Negatif gerçek eksende $\operatorname{Log}$ sürekli değildir: $\operatorname{Log}(-1) = i\pi$ ama $-1$'in altındaki noktaların logaritmaları $-i\pi$'ye yakındır.

Başka kesimler başka dallar verir. Gerçek bir $\alpha$ için $\arg_\alpha z$, $z$'nin $(\alpha, \alpha + 2\pi]$ içindeki argümanı olsun. O zaman $\ln |z| + i \arg_\alpha z$, düzlemden $0$ noktasından çıkan $\alpha$ açılı ışın çıkarılarak elde edilen küme üzerinde logaritmanın bir dalıdır. $\alpha = -\pi$ için bu dal $\operatorname{Log}$'dur.

## Delinmiş düzlemde logaritma yoktur

@fig:cps-log-branch, $t$, $0$'dan $2\pi$'ye giderken $e^{it}$ noktasının argümanını sürekli olarak izler. Argüman $0$'da başlar ve $2\pi$'de biter, oysa nokta $1$'e geri dönmüştür. Sürekli bir logaritmanın ilk değerine geri dönmesi gerekirdi. İspat bu resmi bir akıl yürütmeye çevirir.

::: figure fig:cps-log-branch {fig=n5-cps-log-branch width=0.65}
Birim çemberin $e^{it}$ noktasının argümanı, $0 \le t \le 2\pi$ için. Sürekli izlendiğinde $t$ olur ve bir turdan sonra $2\pi = 6.283$ kazanır (düz çizgi). Esas argüman $\operatorname{Arg} e^{it}$ (kesikli) $t = \pi$'ye kadar onunla aynıdır, sonra $2\pi$ aşağı sıçrar.
:::

::: proposition prop:cps-no-global-log (Delinmiş düzlemde logaritma yoktur)
$|z| = 1$ birim çemberi üzerinde $e^{L(z)} = z$ koşulunu sağlayan sürekli bir $L$ fonksiyonu yoktur. Özellikle $\mathbb{C} \setminus \{0\}$ üzerinde logaritmanın bir dalı yoktur ve birim çemberi içeren hiçbir açık küme üzerinde de yoktur.
:::

::: proof
Böyle bir $L$ fonksiyonu olduğunu varsayın. Gerçek $t$ için $L(e^{it})$ ve $it$ sayılarının ikisi de $e^{it}$'nin logaritmalarıdır. @thm:cps-exp-periodic gereğince, bir $k(t)$ tam sayısı için
$$ L(e^{it}) = it + 2\pi i \, k(t) $$
olur. $k(t) = (L(e^{it}) - it)/(2\pi i)$ fonksiyonu $[0, 2\pi]$ aralığında süreklidir ve tam sayı değerlidir, bu yüzden @prop:mcon-constant gereğince sabittir. Ama $e^{i \cdot 0} = e^{2\pi i}$ olduğundan $L(e^{i \cdot 0}) = L(e^{2\pi i})$, yani $2\pi i \, k(0) = 2\pi i + 2\pi i \, k(2\pi)$ olur. Bu $k(0) = 1 + k(2\pi)$ verir ve bir çelişkidir.
:::

::: lean prop:cps-no-global-log
:::

Bölüm 3, $0$'ı içermeyen ve deliği olmayan her bölgede bir dalın var olduğunu gösterir.

## $\operatorname{Log}(1 + z)$ serisi

N1'deki $\ln(1 + x)$ gerçek serisi birim diske genişler.

::: proposition prop:cps-log-series (Logaritmanın serisi)
$|z| < 1$ için
$$ \operatorname{Log}(1 + z) = \sum_{n=1}^{\infty} \frac{(-1)^{n+1} z^n}{n} = z - \frac{z^2}{2} + \frac{z^3}{3} - \cdots . $$ {#eq:cps-log-series}
:::

::: proof
Serinin yakınsaklık yarıçapı $1$'dir. Toplamına $g(z)$ deyin. @thm:cps-holomorphic gereğince
$$ g'(z) = \sum_{n=1}^{\infty} (-1)^{n+1} z^{n-1} = \frac{1}{1 + z} . $$
Disk üzerinde $h(z) = (1 + z) e^{-g(z)}$ olsun. O zaman $h'(z) = e^{-g(z)} - (1 + z) g'(z) e^{-g(z)} = 0$ olur. Bir bölgede türevi $0$ olan fonksiyon sabittir (@thm:hol-zero-derivative), bu yüzden $h(z) = h(0) = 1$ ve $e^{g(z)} = 1 + z$ olur. Böylece $g(z)$, disk üzerinde $1 + z$'nin logaritmasının bir dalıdır.

$|z| < 1$ için $1 + z$ noktası yarıklı düzlemde bulunur, bu yüzden $\operatorname{Log}(1 + z)$ ikinci böyle bir daldır. İkisi de $z = 0$'da sıfır olur, dolayısıyla @thm:cps-branches gereğince aynıdırlar.
:::

::: lean prop:cps-log-series
:::

$z$ yerine $-z$ konunca önerme, $|z| < 1$ için $-\operatorname{Log}(1 - z) = \sum_{n \ge 1} z^n/n$ eşitliğini verir.

::: pitfall pit:cps-log-identities
$\operatorname{Log} z + \operatorname{Log} w$ sayısı $zw$'nin bir logaritmasıdır ama esas logaritma olmak zorunda değildir. $z = w = -1$ için değeri $2\pi i$'dir, oysa $\operatorname{Log}(1) = 0$'dır. Bu yüzden $\ln(xy) = \ln x + \ln y$ eşitliğine dayanan $\ln$ formülleri, genel olarak $\operatorname{Log}$ için geçersizdir. $\operatorname{Log}(e^w) = w$ formülü de öyledir; o yalnızca $-\pi < \operatorname{Im} w \le \pi$ için geçerlidir. Güvenli kural şudur: aynı sayının iki logaritması, $2\pi i$'nin bir tam sayı katı kadar farklıdır.
:::

::: check chk:cps-logarithm
1. $\operatorname{Log}(-3i)$ ve $\operatorname{Log}(\sqrt3 + i)$ değerlerini hesaplayın.
2. $e^w = 1 + i$ olan bütün $w$ sayılarını bulun.
3. Düzlemden pozitif sanal eksenin $[0, i\infty)$ ışını çıkarılarak elde edilen küme üzerinde logaritmanın bir dalını ve bu dalın $-1$'deki değerini verin.
:::
