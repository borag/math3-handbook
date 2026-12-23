---
title: Neden yeni bir dönüşüm
source: content/P3-probability-theory/06-characteristic-functions/01-chf-why.md
source_hash: "a2ae89b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1'deki $M_X(t) = \mathbb{E}[e^{tX}]$ moment üreten fonksiyonu, bağımsız değişkenlerin toplamlarını çarpımlara çevirir ve limitleri limit dağılımlarını verir. Ancak yalnızca hafif kuyruklu dağılımlar için vardır. Cauchy dağılımında $t > 0$ için $x \to \infty$ iken, $t < 0$ için $x \to -\infty$ iken $e^{tx} / (1 + x^2) \to \infty$ olur. Bu yüzden her $t \ne 0$ için $M_X(t) = \infty$ olur. Lognormal dağılımda her $t > 0$ için $M_X(t) = \infty$ olur. Sağ kuyruğu $x$'in bir kuvveti gibi azalan her dağılım için de durum aynıdır. Çare, $t$ yerine $it$ koymaktır. $e^{itx}$ fonksiyonunun modülü $1$'dir, bu yüzden beklenen değeri her dağılım için vardır.

## Çember üzerindeki noktalar

::: example ex:chf-circle (Çember üzerindeki noktaların ortalaması)
Ortalaması $1$ olan üstel dağılımdan, tohum $2$ ile, $200$ değer $x_1, \ldots, x_{200}$ çekin. Sabit bir $t$ için her değer, karmaşık düzlemdeki birim çemberin $e^{itx_j} = \cos t x_j + i \sin t x_j$ noktasını verir. Bu noktaların ortalaması $\frac{1}{200} \sum_j e^{itx_j}$, kapalı birim diskin bir noktasıdır, çünkü disk dışbükeydir. Go programı şunu verir:

| $t$ | $e^{itx_j}$ ortalaması | modülü | $1/(1 - it)$ |
| --- | --- | --- | --- |
| $0.5$ | $0.8041 + 0.4083i$ | $0.9018$ | $0.8 + 0.4i$ |
| $1$ | $0.4858 + 0.5458i$ | $0.7307$ | $0.5 + 0.5i$ |
| $3$ | $0.0245 + 0.2731i$ | $0.2742$ | $0.1 + 0.3i$ |

Küçük bir $t$ için noktalar $1$'e yakın kalır ve ortalama çembere yakındır. Büyük bir $t$ için $t x_j$ açıları çemberin çevresine yayılır, noktalar birbirini götürür ve ortalama $0$'a doğru gider. Son sütun, @prop:chf-table ile hesaplanan kesin ortalama $\mathbb{E}[e^{itX}]$ değeridir. $200$ değerle hata yaklaşık $1/\sqrt{200} = 0.07$ kadardır.
:::

@fig:chf-circle, $t$'nin üç değeri için noktaları ve ortalamalarını çizer.

::: figure fig:chf-circle {fig=p3-chf-circle width=1.0 panels=3}
Birim çember üzerinde, $200$ üstel değer $x_j$ için $e^{itx_j}$ noktaları, ortalamaları (büyük nokta) ve kesin değer $1/(1 - it)$ (halka). (a) $t = 0.5$. (b) $t = 1$. (c) $t = 3$. Değerler numpy üretecinden, tohum $2$ ile alınmıştır.
:::

## Karmaşık üstel fonksiyon

Karmaşık bir sayının üstelini kullanmamız gerekir. $z \in \mathbb{C}$ için şunu tanımlayın:
$$ e^z = \sum_{k=0}^{\infty} \frac{z^k}{k!} . $$ {#eq:chf-exp-series}
Seri mutlak yakınsaktır, çünkü $\sum_k \lvert z \rvert^k / k! = e^{\lvert z \rvert}$ olur. Gerçek $z$ için bu, N1'deki üstel fonksiyondur.

::: lemma lem:chf-complex-exp (Karmaşık üstel fonksiyon)
Karmaşık $z, w$ ve gerçek $\theta$ için:

1. $e^{z + w} = e^z e^w$;
2. $e^{i\theta} = \cos \theta + i \sin \theta$, $\overline{e^{i\theta}} = e^{-i\theta}$ ve $\lvert e^{i\theta} \rvert = 1$;
3. gerçek $x, y$ için $e^{x + iy} = e^x (\cos y + i \sin y)$, dolayısıyla $\lvert e^z \rvert = e^{\operatorname{Re} z}$;
4. gerçek $x$ değişkenli $x \mapsto e^{zx}$ fonksiyonunun türevi $z e^{zx}$'tir.
:::

::: proof
1. Mutlak yakınsak iki serinin Cauchy çarpımı, binom teoremi gereğince $\sum_{j + k = n} z^j w^k / (j! \, k!) = (z + w)^n / n!$ terimlerinin serisidir. @thm:cauchy-product teoreminin ispatı karmaşık seriler için değişmeden işler ve $e^z e^w = e^{z + w}$ sonucunu verir.
2. $e^{i\theta}$ serisini çift ve tek terimlere ayırın. $i^{2k} = (-1)^k$ ve $i^{2k+1} = (-1)^k i$ olduğundan, çift terimler @def:cos içindeki kosinüs serisini, tek terimler ise @def:sin içindeki sinüs serisinin $i$ katını verir. $e^{i\theta}$ serisinin eşleniği $e^{-i\theta}$ serisidir. Sonra 1. madde gereğince $\lvert e^{i\theta} \rvert^2 = e^{i\theta} \, \overline{e^{i\theta}} = e^{i\theta} e^{-i\theta} = e^0 = 1$ olur.
3. Bu, 1. ve 2. maddelerin $z = x$ ve $w = iy$ için uygulanmasıdır.
4. $z = a + ib$ yazın. 3. madde gereğince $e^{zx} = e^{ax} \cos bx + i e^{ax} \sin bx$ olur. Gerçek ve sanal kısımların türevini @thm:sin-cos-derivatives ile alıp terimleri toplayın: türev $(a + ib) e^{ax} (\cos bx + i \sin bx) = z e^{zx}$ olur.
:::

$z = i\alpha$ ve $w = i\beta$ için 1. madde $e^{i(\alpha + \beta)} = e^{i\alpha} e^{i\beta}$ der. Gerçek ve sanal kısımları, @prop:elem-addition içindeki toplam formülleridir. $e^{i\theta}$ ile çarpmak, düzlemi $\theta$ açısı kadar döndürmektir.

## Karmaşık rastgele değişkenler

Gerçek ve sanal kısımları integrallenebilir olan karmaşık bir fonksiyon integrallenebilirdir ve integrali kısım kısım alınır.

::: definition def:chf-complex-expectation (Karmaşık rastgele değişken ve beklenen değeri)
Bir olasılık uzayından $\mathbb{C}$'ye giden ve gerçek kısmı $U$ ile sanal kısmı $V$ birer rastgele değişken olan bir $Z = U + iV$ dönüşümüne **karmaşık rastgele değişken** (complex random variable) denir. $\mathbb{E}\lvert Z \rvert < \infty$ ise integrallenebilirdir ve o zaman beklenen değeri şudur:
$$ \mathbb{E}[Z] = \mathbb{E}[U] + i \, \mathbb{E}[V] . $$
:::

$\max(\lvert U \rvert, \lvert V \rvert) \le \lvert Z \rvert \le \lvert U \rvert + \lvert V \rvert$ olduğundan, $Z$ ancak ve ancak $U$ ve $V$ integrallenebilir ise integrallenebilirdir. Beklenen değer karmaşık katsayılar için doğrusaldır: $\mathbb{E}[cZ + W] = c \, \mathbb{E}[Z] + \mathbb{E}[W]$. Bunu $cZ$'nin gerçek ve sanal kısımlarını yazarak kontrol edebilirsiniz. Ayrıca $\mathbb{E}[\overline{Z}] = \overline{\mathbb{E}[Z]}$ olur. $X$ dağılımı $\mu$ olan bir rastgele değişken, $g : \mathbb{R} \to \mathbb{C}$ bir Borel fonksiyonu ve $Z = g(X)$ ise, değişken değiştirme formülü (@thm:pexp-change-variables) gerçek ve sanal kısımlara uygulanınca $\mathbb{E}[g(X)] = \int g \, d\mu$ eşitliğini verir.

Karmaşık sayılar için üçgen eşitsizliği beklenen değerlere geçer. Her karakteristik fonksiyonu birim diskte tutan sınır budur.

::: lemma lem:chf-modulus (Bir beklenen değerin modülü)
$Z$ integrallenebilir bir karmaşık rastgele değişken ise $\lvert \mathbb{E}[Z] \rvert \le \mathbb{E}\lvert Z \rvert$ olur.
:::

::: proof
$\mathbb{E}[Z] = 0$ ise ispatlanacak bir şey yoktur. Değilse $w = \overline{\mathbb{E}[Z]} / \lvert \mathbb{E}[Z] \rvert$ olsun. Böylece $\lvert w \rvert = 1$ ve $w \, \mathbb{E}[Z] = \lvert \mathbb{E}[Z] \rvert$ olur. O zaman $\mathbb{E}[wZ] = \lvert \mathbb{E}[Z] \rvert$ gerçektir, yani gerçek kısmına eşittir:
$$ \lvert \mathbb{E}[Z] \rvert = \mathbb{E}[\operatorname{Re}(wZ)] \le \mathbb{E}\lvert wZ \rvert = \mathbb{E}\lvert Z \rvert . $$
:::

@ex:chf-circle örneğinde, modülü $1$ olan noktaların ortalamasının modülü $t = 3$ için $0.2742$'dir. @lem:chf-modulus içinde eşitlik yalnızca noktalar hemen hemen kesin olarak tek bir yönde olduğunda geçerlidir. Bunun her $t$ için olması da yalnızca $X$ sabitken mümkündür.

::: check chk:chf-why
1. $X$, $0$ ve $1$ değerlerini $\frac12$'şer olasılıkla alsın. $\mathbb{E}[e^{itX}]$ değerini $t = \pi$ ve $t = 2\pi$ için hesaplayın.
2. $U$, $[0, 2\pi]$ üzerinde düzgün dağılsın ve $Z = e^{iU}$ olsun. $\mathbb{E}[Z]$ ve $\mathbb{E}\lvert Z \rvert$ değerlerini hesaplayın.
3. $\mathbb{E}[e^{itX}]$ her $X$ rastgele değişkeni ve her gerçek $t$ için varken, $\mathbb{E}[e^{tX}]$ neden olmayabilir?
:::
