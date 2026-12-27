---
title: "Değerlemeler"
source: content/T5-local-fields/01-absolute-values/04-labs-valuation.md
source_hash: "da2a785f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Büyüklüklerden mertebelere

$K$, Arşimetçi olmayan bir değerlemeli cisim olsun. Büyüklüklerin çarpıldığı yerde @sec:labs-opening kısmındaki mertebeler toplanır. Onlara bir logaritmayla geri dönüyoruz. Bir $c > 1$ sayısını sabit tutuyor ve şunu koyuyoruz:
$$ v(x) = -\log_c \lvert x \rvert \quad (x \neq 0), \qquad v(0) = \infty , \qquad \text{dolayısıyla} \quad \lvert x \rvert = c^{-v(x)} . $$ {#eq:labs-valuation}
$\lvert x \rvert$'in kuralları şu hâle gelir:
$$ v(xy) = v(x) + v(y) , \qquad v(x + y) \geq \min(v(x), v(y)) , $$ {#eq:labs-valuation-rules}
ve $v(x) \neq v(y)$ ise ikinci kuralda eşitlik vardır. Demek ki $v$, @def:dede-valuation anlamında bir değerlemedir ve değerleri gerçek sayılardır. Tersine, değerleri gerçek olan her değerleme @eq:labs-valuation ile Arşimetçi olmayan bir mutlak değer verir. Başka bir $c$ tabanı $v$'yi pozitif bir sabitle çarpar. Denk bir mutlak değer de aynısını yapar. Demek ki Arşimetçi olmayan bir yer, pozitif bir çarpan farkıyla, değerleri gerçek olan bir $v \neq 0$ değerlemesiyle aynı şeydir.

::: pitfall pit:labs-sign (Büyük mertebe küçük büyüklük demektir)
Değerlemesi büyük olan bir sayı küçüktür: $v_2(1024) = 10$ ve $\lvert 1024 \rvert_2 = \frac{1}{1024}$'tür. Birim disk $v(x) \geq 0$'dır ve bir fonksiyonun sıfırları, değerlemesinin pozitif olduğu noktalardır.
:::

## Halka, ideal ve kalan sınıfı cismi

$K$'nin birim diski bir halkadır, çünkü büyüklükler çarpılır ve bir toplamın büyüklüğü en çok terimlerinin en büyük büyüklüğü kadardır. Şunu koyuyoruz:
$$ \mathcal{O}_K = \{x \in K : \lvert x \rvert \leq 1\} , \qquad \mathfrak{m}_K = \{x \in K : \lvert x \rvert < 1\} . $$ {#eq:labs-ring}
@prop:dede-value-group gereğince birinci küme $K$'nin bir [[valuation-ring|değerleme halkasıdır]]: her $x \neq 0$ için $x$'i ya da $x^{-1}$'i içerir. Maksimal ideali $\mathfrak{m}_K$ olan bir yerel halkadır ve birimleri, büyüklüğü $1$ olan elemanlardır. Halka, ideal ve birimler $v$'nin düzeyleridir (@fig:labs-same-ring).

::: figure fig:labs-same-ring {fig=t5-labs-same-ring width=0.85}
Değerleri $\mathbb{Z}$ olan bir $v$ değerlemesinin düzeyleri. $v \geq 0$ diski $\mathcal{O}_K$ halkası, $v \geq 1$ diski ise $\mathfrak{m}_K$ idealidir. Aralarındaki $v = 0$ şeridi birimleri içerir.
:::

::: definition def:labs-residue-field (Kalan sınıfı cismi)
$K$, Arşimetçi olmayan bir değerlemeli cisim olsun. $\mathcal{O}_K$ halkası $K$'nin değerleme halkasıdır. $k = \mathcal{O}_K/\mathfrak{m}_K$ cismine $K$'nin kalan sınıfı cismi, yani bir **değerlemeli cismin kalan sınıfı cismi** (residue field of a valued field) denir. $x \in \mathcal{O}_K$'nin sınıfı için $\bar x \in k$ yazarız.
:::

::: lean def:labs-residue-field
:::

Aşikâr mutlak değer için $\mathcal{O}_K = K$, $\mathfrak{m}_K = 0$ ve $k = K$'dir.

::: example ex:labs-residue-fields (Üç kalan sınıfı cismi)
- $\lvert x \rvert_p$ ile $K = \mathbb{Q}$ olsun. O zaman $\mathcal{O}_K$, $p \nmid b$ olan $\frac ab$ kesirlerinden oluşur. $\mathcal{O}_K \to \mathbb{F}_p$, $\frac ab \mapsto \bar a\bar b^{-1}$ dönüşümü örtendir ve çekirdeği $\mathfrak{m}_K$'dir. Demek ki $k = \mathbb{F}_p$'dir. $p = 5$ için $\frac 23$'ün sınıfı $2 \cdot 2 = 4$'tür, çünkü $\frac13 \equiv 2 \pmod 5$'tir.
- $K = \mathbb{Q}_p$ olsun. Yine $k = \mathbb{F}_p$'dir. Tamlama yeni kalan sınıfları eklemez, çünkü her $x \in \mathbb{Q}_p$'nin, $1$'den küçük bir uzaklıkta bir rasyonel sayısı vardır.
- $k$ herhangi bir cisim olmak üzere, $\lvert f \rvert = c^{-\operatorname{ord}_0(f)}$ ile $K = k((t))$ olsun. O zaman $\mathcal{O}_K = k[[t]]$'dir ve $f \mapsto f(0)$ dönüşümü kalan sınıfı cisminin $k$ olduğunu gösterir.
:::

İki $x, y \in \mathcal{O}_K$ elemanının $k$'deki sınıfı ancak ve ancak $\lvert x - y \rvert < 1$ ise aynıdır. Demek ki kapalı birim disk, $k$'nin her elemanı için bir tane olmak üzere, açık birim disklerin ayrık birleşimidir. Bu, @fig:labs-tree içindeki üç sayısını açıklar. @ex:labs-triangles örneğindeki eksik üçgeni de açıklar. $\mathbb{Q}_2$'nin üç noktasının uzaklıkları eşitse $2$'nin bir kuvvetiyle çarpabilir ve bir noktayı $0$'a taşıyabiliriz. O zaman üçü de $\mathbb{Z}_2$'dedir, bütün uzaklıklar $1$'dir ve noktalar $2$ modülünde üç farklı sınıftadır. Ama yalnızca iki sınıf vardır.

$K$'nin karakteristiği $p > 0$ ise $\mathcal{O}_K$'de, dolayısıyla $k$'de de $p = 0$'dır. $K$'nin karakteristiği $0$ ise $k$ için hem $0$ hem $p$ olanaklıdır. $K$ için $0$ ve $k$ için $p$ ile $\mathbb{Q}_p$'nin durumuna *karma karakteristik* denir.

## Ayrık ya da yoğun

$\lvert K^\times \rvert = \{\lvert x \rvert : x \in K^\times\}$ büyüklükleri, pozitif gerçek sayıların bir alt grubunu oluşturur. $-\log_c$ altında bu, $v(K^\times) \subseteq \mathbb{R}$ [[value-group|değer grubu]] olur. “Değer grubu” sözcüklerini ikisi için de kullanıyoruz. $\mathbb{R}$'nin alt grupları iki türlüdür.

::: proposition prop:labs-value-group (Ayrık ya da yoğun)
$\Gamma \subseteq \mathbb{R}$, toplamsal grubun bir alt grubu olsun. O zaman ya tam olarak bir $a \geq 0$ için $\Gamma = a\mathbb{Z}$'dir ya da $\Gamma$, $\mathbb{R}$'de yoğundur.
:::

::: proof
$\Gamma \neq 0$ olsun. O zaman $\Gamma$'nın pozitif elemanları vardır. $a \geq 0$ bunların infimumu olsun.

$a > 0$ olsun. $a \notin \Gamma$ ise $a$ ile $2a$ arasında $\Gamma$'nın iki farklı elemanı vardır, çünkü $a$ infimumdur ve ona ulaşılmaz. Bunların farkı $\Gamma$'nın $0$ ile $a$ arasında bir elemanıdır, bu ise bir çelişkidir. Demek ki $a \in \Gamma$'dır. $\gamma \in \Gamma$ için $0 \leq \gamma - na < a$ olan bir $n \in \mathbb{Z}$ seçiyoruz. Bu fark $\Gamma$'dadır, dolayısıyla $0$'dır. Demek ki $\Gamma = a\mathbb{Z}$'dir. $a$ sayısı en küçük pozitif elemandır, dolayısıyla biriciktir ve $a\mathbb{Z}$ yoğun değildir.

$a = 0$ olsun. Her $\varepsilon > 0$ için $0 < \gamma < \varepsilon$ olan bir $\gamma \in \Gamma$ vardır. $\gamma$'nın katları, uzunluğu $\varepsilon$ olan her aralıkla kesişir. Demek ki $\Gamma$ yoğundur.
:::

::: lean prop:labs-value-group
:::

Aşikâr değilse ve $a > 0$ ile $v(K^\times) = a\mathbb{Z}$ ise mutlak değere *ayrık* denir. O zaman sabit çarpanı, değer grubu $\mathbb{Z}$ olacak biçimde seçebiliriz. Bu normalleştirilmiş değerleme bir [[discrete-valuation|ayrık değerlemedir]] ve onun için $v_K$ yazarız. $v_K(\pi) = 1$ olan bir $\pi$ elemanı bir [[uniformizer|yerel üreteçtir]]. Her $x \in K^\times$, $n = v_K(x)$ ve $\lvert u \rvert = 1$ ile $x = \pi^nu$'dur. $\mathcal{O}_K$ halkası bir ayrık değerleme halkasıdır ve sıfırdan farklı idealleri, $n \geq 0$ olmak üzere $\pi^n\mathcal{O}_K$'dir.

Değer grubu yoğunsa hiçbir yerel üreteç yoktur.

::: example ex:labs-dense (Yoğun bir değer grubu)
$k$ bir cisim ve $t_0 = t$ olsun. Her $n \geq 0$ için bir karekök ekliyoruz: $t_{n + 1}^2 = t_n$. $K$ cismi, $k(t_0) \subset k(t_1) \subset k(t_2) \subset \cdots$ cisimlerinin birleşimidir. $k(t_n)$ üzerinde $w_n(f)$, $f$'nin $t_n = 0$'daki mertebesinin $2^n$'ye bölünmüşü olsun. $t_n = t_{n + 1}^2$ olduğundan $t_{n + 1} = 0$'daki mertebe, $t_n = 0$'daki mertebenin iki katıdır. Demek ki $f \in k(t_n)$ için $w_{n + 1}(f) = w_n(f)$ olur ve $K$ üzerinde tek bir $v$ değerlemesi elde ederiz. Değer grubu, paydası $2$'nin bir kuvveti olan bütün kesirlerin kümesidir ve bu, $\mathbb{R}$'de yoğundur. Kalan sınıfı cismi $k$'dir. Bu cisimde $\mathfrak{m}_K = \mathfrak{m}_K^2$'dir, çünkü $t_n = t_{n + 1} \cdot t_{n + 1}$'dir ve $\mathfrak{m}_K$'nin her elemanı büyük $n$ için $t_n$'ye bölünür.
:::

Aşikâr olmayan bir mutlak değer için $\mathfrak{m}_K$ ideali ancak ve ancak mutlak değer ayrıksa esas idealdir. $\mathfrak{m}_K = \pi\mathcal{O}_K$ ise $\lvert \pi \rvert$, $1$'in altındaki en büyük büyüklüktür ve $\pi \neq 0$'dır. Demek ki değer grubu yoğun değildir. Öteki yönü yukarıda gördük.

## Bir yer bir halkadır

Arşimetçi olmayan bir yer bir değerleme halkası verir ve hiçbir şey yitirilmez.

::: proposition prop:labs-same-ring (Halka belirler)
$\lvert x \rvert_1$ ve $\lvert x \rvert_2$, bir $K$ cismi üzerinde, değerleme halkaları $\mathcal{O}_1$ ve $\mathcal{O}_2$ olan, Arşimetçi olmayan mutlak değerler olsun.

1. $\mathcal{O}_1 \subseteq \mathcal{O}_2$ ve $\mathcal{O}_2 \neq K$ ise iki mutlak değer denktir ve $\mathcal{O}_1 = \mathcal{O}_2$'dir.
2. İki mutlak değer ancak ve ancak $\mathcal{O}_1 = \mathcal{O}_2$ ise denktir.
:::

::: proof
1. İki halkadan hiçbiri $K$ olmadığından her iki mutlak değer de aşikâr değildir. $\lvert x \rvert_2 < 1$ ve $x \neq 0$ olsun. O zaman $\lvert x^{-1} \rvert_2 > 1$'dir, dolayısıyla $x^{-1} \notin \mathcal{O}_2$ olur. Demek ki $x^{-1} \notin \mathcal{O}_1$'dir ve bu, $\lvert x \rvert_1 < 1$ demektir. Dolayısıyla, iki mutlak değerin yeri değiştirilmiş olarak, @prop:padl-equivalent önermesinin 3. maddesi geçerlidir. Demek ki bunlar denktir. $\lvert x \rvert$'in bir kuvvetinin birim diski aynıdır, dolayısıyla halkalar eşittir.

2. Denk mutlak değerlerin halkasının aynı olduğunu gördük. Tersine, $\mathcal{O}_1 = \mathcal{O}_2$ olsun. Bu halka $K$ değilse 1. maddeyi kullanırız. $K$ ise bütün $x \neq 0$ için $\lvert x \rvert \leq 1$ ve $\lvert x^{-1} \rvert \leq 1$'dir. Demek ki her iki mutlak değer de aşikârdır ve bunlar eşittir.
:::

::: lean prop:labs-same-ring
:::

1\. madde, $\mathcal{O}_1$ ile $K$ arasında bu türden başka hiçbir halka olmadığını söyler. Gerçekte $\mathcal{O}_K$ ile $K$'nin kesin olarak arasında hiçbir halka yoktur. $R \subseteq K$, $\mathcal{O}_K$'yi ve bir $y$ elemanını daha içeren bir halka olsun, dolayısıyla $\lvert y \rvert > 1$'dir. Her $x \in K$ için $\lvert x \rvert \leq \lvert y \rvert^n$ olan bir $n$ vardır. Demek ki $xy^{-n} \in \mathcal{O}_K$ ve $x \in R$'dir. Bunu @exr:labs-rank-two alıştırmasında, hiçbir mutlak değerin vermediği değerleme halkaları bulmak için kullanıyoruz.

Demek ki Arşimetçi olmayan tek bir yerin üç betimlemesi vardır: bir mutlak değerler sınıfı, bir çarpan farkıyla gerçek bir değerleme ve bir değerleme halkası.

::: check chk:labs-valuation
1. $v = v_3$ ile $K = \mathbb{Q}$ olsun. $\frac{9}{5}$, $\frac{5}{9}$, $\frac{10}{7}$ sayılarından hangileri $\mathcal{O}_K$'dedir, hangileri $\mathfrak{m}_K$'dedir ve hangileri birimdir? $\frac{10}{7}$'nin $\mathbb{F}_3$'teki sınıfını bulun.
2. Bir değerlemeli cismin değer grubu, büyüklük olarak $\frac12$ ve $\frac13$'ü içerir. Mutlak değer ayrık mıdır?
3. $\mathbb{Q}$ üzerinde $\lvert x \rvert_1 = \lvert x \rvert_5$ ve $\lvert x \rvert_2 = \lvert x \rvert_5^2$ olsun. Bunların değerleme halkalarını ve normalleştirilmiş değerlemelerini karşılaştırın.
:::
