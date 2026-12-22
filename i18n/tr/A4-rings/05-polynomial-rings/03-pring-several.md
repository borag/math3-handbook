---
title: Birkaç değişken
source: content/A4-rings/05-polynomial-rings/03-pring-several.md
source_hash: "6d3cfb3d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 + y^2 = 1$ çemberi, $y^2 = x^3$ eğrisi ve $x + y + z = 0$ düzlemi, iki ya da üç değişkenli polinomlarla verilir. Bu kısım, bu tür polinomların halkalarını tek değişkenli polinomların halkasından kurar ve $F[x]$ halkasından ilk büyük farkı gösterir: iki üretece ihtiyaç duyan bir ideal.

## İki değişkenli polinomlar

$R$ bir değişmeli halka olsun. $R[x]$ halkası yine bir değişmeli halkadır, bu yüzden kendi polinom halkası vardır. **Çok değişkenli polinom halkası** (polynomial ring in several variables) bu yolla kurulur:
$$ R[x, y] = (R[x])[y] , \qquad R[x_1, \dots, x_n] = (R[x_1, \dots, x_{n-1}])[x_n] . $$
$R[x, y]$ halkasının bir elemanı, katsayıları $x$ polinomları olan bir $y$ polinomudur. Parantezleri açarsanız bu eleman şu sonlu toplam olur:
$$ f = \sum_{i, j} a_{ij} x^i y^j , \qquad a_{ij} \in R , $$
burada $a_{ij}$ katsayıları tek türlü belirlidir. $x^i y^j$ çarpımları tek terimlilerdir. $x^i y^j$ tek terimlisinin toplam derecesi $i + j$'dir. $f \neq 0$ polinomunun toplam derecesi, $a_{ij} \neq 0$ olan tek terimlilerin toplam derecelerinin en büyüğüdür. Örneğin $x^3 y + 2xy^2 - 5$ polinomunun toplam derecesi $4$'tür. @fig:pring-monomials içindeki resim, tek terimlileri düzlemin noktaları olarak çiziyor.

$(R[y])[x]$ halkasını da kurabiliriz: katsayıları $y$ polinomları olan $x$ polinomları. İki halka da aynı işlemlerle $\sum a_{ij} x^i y^j$ sonlu toplamlarının aynı kümesidir, bu yüzden değişkenlerin sırası önemli değildir. @prop:pring-universal diliyle, $R$ üzerinde birim dönüşüm olan, $x$'i $x$'e ve $y$'yi $y$'ye gönderen $(R[x])[y] \to (R[y])[x]$ homomorfizmasının aynı türden bir tersi vardır.

::: figure fig:pring-monomials {fig=a4-pring-monomials width=0.6}
İki değişkenli $x^i y^j$ tek terimlileri, düzlemin $(i, j)$ noktaları olarak. Toplam derecesi en çok $4$ olan tek terimliler $15$ noktalık bir üçgeni doldurur. Her eğik doğru üzerindeki noktaların toplam derecesi aynıdır: köşede $0$, uzun kenarda $4$.
:::

@fig:pring-monomials içindeki resim, tek terimlileri düzlemin noktaları olarak gösteriyor. İki değişkende toplam derecesi tam olarak $d$ olan $d + 1$ tek terimli, toplam derecesi en çok $d$ olan $\binom{d + 2}{2}$ tek terimli vardır. $n$ değişkende tek terimliler $\{0, 1, 2, \dots\}^n$ kümesinin noktalarıdır.

Evrensel özellik, her seferinde bir değişken olmak üzere birkaç değişkene geçer. Bir değişmeli halkaya giden bir $\varphi : R \to S$ homomorfizması ve $S$'nin $s_1, \dots, s_n$ elemanları, $\varphi$'yi genişleten ve $x_i$'yi $s_i$'ye gönderen tek bir $R[x_1, \dots, x_n] \to S$ homomorfizması verir. $R^n$ kümesinin bir $(c_1, \dots, c_n)$ noktasında değerlendirme, $S = R$ durumudur.

## Tamlık bölgeleri ve tersinir elemanlar

::: proposition prop:pring-several-domain (Bir tamlık bölgesi üzerinde birkaç değişken)
$R$ bir tamlık bölgesi olsun. O zaman $R[x_1, \dots, x_n]$ bir tamlık bölgesidir ve tersinir elemanları $R$'nin tersinir elemanlarıdır.
:::

::: proof
$n$ üzerinden tümevarımla. $n = 1$ durumu @prop:pring-degree ve @prop:pring-units ile gelir. $R[x_1, \dots, x_n]$ halkası, $R[x_1, \dots, x_{n-1}]$ üzerinde $x_n$ değişkenli polinom halkasıdır ve tümevarım gereğince bu halka, tersinir elemanları $R$'nin tersinir elemanları olan bir tamlık bölgesidir. $n = 1$ durumunu bu halkaya uygulamak iddiayı verir.
:::

::: lean prop:pring-several-domain
:::

Bir tamlık bölgesi üzerinde bir çarpımın toplam derecesi, toplam derecelerin toplamıdır. $f = f_d + (\text{daha düşük toplam dereceli terimler})$ yazın; burada $f_d$, $d = \deg f$ olmak üzere toplam derecesi $d$ olan terimlerin toplamıdır. $g$ için de $g_e$ ile aynısını yapın. $fg$ içinde toplam derecesi $d + e$ olan terimler $f_d g_e$'dir ve $R[x, y]$ bir tamlık bölgesi olduğundan $f_d g_e \neq 0$ olur.

## Esas olmayan bir ideal

$F[x]$ halkasında her ideal esastır (@cor:ufd-polynomial-field). Bir değişken daha, bunu kaybetmek için yeter.

::: proposition prop:pring-not-principal ((x, y) ideali esas değildir)
$F$ bir cisim olsun. $F[x, y]$ halkasının $(x, y)$ ideali, sabit terimi $0$ olan polinomların kümesidir. Bu ideal maksimaldir ve esas değildir.
:::

::: proof
$(x, y)$ idealinin her $xg + yh$ elemanının sabit terimi $0$'dır. Tersine, sabit terimi $0$ olan bir polinomda her tek terimlinin bir çarpanı $x$ ya da $y$'dir. Bu yüzden polinom $(x, y)$ içindedir. Bu küme, $F$'ye giden ve örten olan, $(0, 0)$ noktasındaki değerlendirme dönüşümünün çekirdeğidir. Böylece $F[x, y]/(x, y) \cong F$ bir cisimdir ve @thm:rquo-prime-maximal gereğince $(x, y)$ maksimaldir.

$(x, y) = (h)$ olsun. O zaman $h$, $x$'i böler; $x = hk$ olsun. Toplam dereceler $\deg h + \deg k = 1$ verir. $\deg h = 0$ ise $h$ sıfırdan farklı bir sabittir, yani tersinirdir ve $(h) = F[x, y]$ olur. Ama $1$'in sabit terimi $1$'dir, bu yüzden $1 \notin (x, y)$ olur. $\deg h = 1$ ise $k$ sıfırdan farklı bir sabittir ve $h = k^{-1}x$ olur. O zaman $h$, $y$'yi böler; $y = k^{-1}x \, l$ olsun. $x = 0$ koyun: bu, $F[y]$ içinde $y = 0$ verir ve bu yanlıştır. Demek ki böyle bir $h$ yoktur.
:::

::: lean prop:pring-not-principal
:::

@fig:pring-not-principal içindeki resim, $(x, y)$ idealini tek terimliler resminde gösteriyor. $(0, 0)$ köşesi dışındaki her nokta idealin bir tek terimlisidir. $x$'in katları $i = 0$ ekseninin sağındaki sütunları, $y$'nin katları $j = 0$ ekseninin üstündeki satırları doldurur ve iki küme birlikte geri kalanı kaplar. $(x)$ esas ideali yalnızca kaydırılmış tek bir çeyrek düzlem kopyasının tek terimlilerini içerir, $(y)$ de öyle. Hiçbir kopya iki ekseni birden kaplamaz.

::: figure fig:pring-not-principal {fig=a4-pring-not-principal width=0.85}
Solda: $F[x, y]$ içindeki $(x, y)$ idealinin tek terimlileri, köşe dışındaki bütün noktalar. $x$'in katlarında $i \geq 1$, $y$'nin katlarında $j \geq 1$ vardır ve iki boyalı bölge $i, j \geq 1$ çeyrek düzleminde örtüşür. Sağda: $(x)$ esas idealinin tek terimlileri, kaydırılmış tek bir çeyrek düzlem; bu çeyrek düzlem $(0, j)$ noktalarını içermez.
:::

Aynı ispat, $\mathbb{Z}[x]$ içinde $(2, x)$ idealinin esas olmadığını gösterir (@exr:pring-two-x). Burada $2$ asalı ikinci değişkenin rolünü oynar. $F[x, y]$ ve $\mathbb{Z}[x]$ aynı türden tamlık bölgeleridir: PID değildirler ama @sec:pring-ufd bunların UFD olduğunu gösterir.

::: example ex:pring-several (İki değişkenli idealler ve bölüm halkaları)
1. $\mathbb{R}[x, y]$ halkasının $(y - x^2)$ ideali, $\mathbb{R}[x]$ üzerinde birim dönüşüm olan ve $y$'yi $x^2$'ye gönderen $\mathbb{R}[x, y] \to \mathbb{R}[x]$ dönüşümünün çekirdeğidir. Bunu görmek için $\mathbb{R}[x]$ üzerinde $y$'nin monik bir polinomu olarak $y - x^2$'ye bölün (@thm:pring-division). Kalan $x$'in bir polinomudur ve $f(x, x^2) = 0$ olduğunda sıfırdır. Böylece $\mathbb{R}[x, y]/(y - x^2) \cong \mathbb{R}[x]$ olur. Geometrik olarak, $y = x^2$ parabolü üzerindeki polinom fonksiyonlar $x$'in polinomlarıdır.
2. $(x - a, y - b)$ ideali, aynı bölmeyi iki kez yaparak, $(a, b)$ noktasındaki değerlendirme dönüşümünün çekirdeğidir. Bu yüzden maksimaldir. Bunlar, ideal olarak okunan düzlem noktalarıdır.
:::

::: check chk:pring-several
1. $(x + y)^3 - (x - y)^3$ ifadesini tek terimlilerin toplamı olarak yazın ve toplam derecesini verin.
2. Üç değişkende toplam derecesi tam olarak $3$ olan kaç tek terimli vardır?
3. $x^2 + xy$ polinomu $(x, y)$ idealinde midir? $1 + xy$ polinomu?
:::
