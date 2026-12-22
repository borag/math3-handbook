---
title: "Alt Gauss değişkenler"
source: content/C5-data-analysis/10-random-projections/02-jll-subgaussian.md
source_hash: "17329169"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$Gx$'in her elemanı, bağımsız terimlerin bir $\sum_j g_j x_j$ toplamıdır. Bir işaret matrisi için bu toplam normal değildir, ama kuyrukları normal kuyruklar kadar hızlı düşer.

## Tanım

::: definition def:jll-subgaussian (Alt Gauss rastgele değişken)
$\sigma \ge 0$ olsun. $\operatorname{E} X = 0$ ise ve aşağıdaki eşitsizlik sağlanıyorsa $X$ rastgele değişkenine, **varyans vekili** (variance proxy) $\sigma^2$ olan bir **alt Gauss** (sub-Gaussian) değişken denir:
$$ \operatorname{E} e^{tX} \le e^{\sigma^2 t^2 / 2} \quad \text{şu değerlerin her biri için: } t \in \mathbb{R} . $$ {#eq:jll-subgaussian}
$X \in \operatorname{subG}(\sigma^2)$ yazarız.
:::

::: lean def:jll-subgaussian
:::

@eq:jll-subgaussian eşitsizliğinin sağ tarafı, beklenen değeri 0 ve varyansı $\sigma^2$ olan bir normal değişkenin moment üreten fonksiyonudur (@prop:mgf-normal). Buradan hemen üç olgu çıkar. $X \in \operatorname{subG}(\sigma^2)$ ise her gerçek $c$ için $cX \in \operatorname{subG}(c^2 \sigma^2)$ ve her $\tau \ge \sigma$ için $X \in \operatorname{subG}(\tau^2)$ olur. $X$'in varyansı en çok $\sigma^2$'dir (@exr:jll-variance-proxy).

::: proposition prop:jll-gaussian-bounded (Normal ve sınırlı değişkenler)
1. $X$, beklenen değeri 0 ve varyansı $\sigma^2$ olan bir normal değişkense $X \in \operatorname{subG}(\sigma^2)$'dir.
2. $a \le X \le b$ ve $\operatorname{E} X = 0$ ise $X \in \operatorname{subG}\big((b - a)^2/4\big)$'tür.

Özel olarak, rastgele bir işaret ve $[-1, 1]$ üzerinde düzgün dağılımlı bir değişken $\operatorname{subG}(1)$ içindedir.
:::

::: proof
Madde 1 için @prop:mgf-normal, $\operatorname{E} e^{tX} = e^{\sigma^2 t^2/2}$ verir, dolayısıyla @eq:jll-subgaussian eşitlikle sağlanır. Madde 2 için Hoeffding lemması (@lem:lln-hoeffding-lemma) şunu verir:
$$ \operatorname{E} e^{tX} \le e^{t^2 (b - a)^2 / 8} = e^{\sigma^2 t^2 / 2} \quad \text{burada } \sigma^2 = \frac{(b - a)^2}{4} . $$
Rastgele bir işaretin ve düzgün dağılımlı değişkenin beklenen değeri 0'dır ve ikisi de $[-1, 1]$ içindedir, dolayısıyla $\sigma^2 = 2^2/4 = 1$'dir.
:::

::: lean prop:jll-gaussian-bounded
:::

Madde 2'nin vekili her zaman en küçük vekil değildir: $[-1, 1]$ üzerinde düzgün dağılımlı değişken $\operatorname{subG}(\frac13)$ içindedir (@exr:jll-uniform-proxy).

## Kuyruk sınırı

::: proposition prop:jll-subgaussian-tail (Alt Gauss kuyruklar)
$\sigma > 0$ ve $X \in \operatorname{subG}(\sigma^2)$ olsun. Her $s \ge 0$ için şunlar geçerlidir:
$$ P(X \ge s) \le e^{-s^2/(2\sigma^2)} , \qquad P(\lvert X \rvert \ge s) \le 2 e^{-s^2/(2\sigma^2)} . $$ {#eq:jll-subgaussian-tail}
:::

::: proof
Chernoff sınırından (@thm:chernoff-bound) ve @eq:jll-subgaussian eşitsizliğinden, her $t \ge 0$ için şunu elde ederiz:
$$ P(X \ge s) \le e^{-ts} \operatorname{E} e^{tX} \le \exp\Big( -ts + \frac{\sigma^2 t^2}{2} \Big) . $$
Üs en küçük değerini $t = s/\sigma^2$ noktasında alır ve orada $-s^2/(2\sigma^2)$'ye eşittir. Bu, birinci sınırdır. $-X$ değişkeninin beklenen değeri 0'dır ve $\operatorname{E} e^{t(-X)} = \operatorname{E} e^{(-t)X} \le e^{\sigma^2 t^2/2}$'dir, dolayısıyla $-X \in \operatorname{subG}(\sigma^2)$ ve $P(X \le -s) \le e^{-s^2/(2\sigma^2)}$ olur. Birleşim sınırı (@thm:union-bound) iki kuyruğu toplar.
:::

::: lean prop:jll-subgaussian-tail
:::

@fig:jll-subgaussian içindeki resim sınırı üç kesin kuyrukla karşılaştırır.

::: figure fig:jll-subgaussian {fig=c5-jll-subgaussian width=1}
$\operatorname{subG}(1)$ içindeki üç değişkenin iki taraflı $P(\lvert X \rvert \ge s)$ kuyrukları, $s$'ye karşı, logaritmik ölçekte: standart normal bir değişken, rastgele bir işaret ve $[-1, 1]$ üzerinde düzgün dağılımlı bir değişken. Kesikli eğri, @prop:jll-subgaussian-tail önermesinin $2 e^{-s^2/2}$ sınırıdır. İşaretin ve düzgün dağılımlı değişkenin $s = 1$'in ötesinde kuyruğu yoktur.
:::

Standart normal bir $Z$ değişkeni için $P(\lvert Z \rvert \ge 3) = 0.0027$'dir, sınır ise $2 e^{-4.5} = 0.0222$'dir. Sınır fazla büyüktür, ama üssü doğrudur.

## Bağımsız değişkenlerin toplamları

::: theorem thm:jll-subgaussian-sum (Alt Gauss değişkenlerin toplamları)
$X_1, \dots, X_n$, $X_i \in \operatorname{subG}(\sigma_i^2)$ olan bağımsız rastgele değişkenler ve $a_1, \dots, a_n$ gerçek sayılar olsun. O zaman şu geçerlidir:
$$ \sum_{i=1}^n a_i X_i \in \operatorname{subG}\Big( \sum_{i=1}^n a_i^2 \sigma_i^2 \Big) . $$ {#eq:jll-subgaussian-sum}
:::

::: proof
Beklenen değerin doğrusallığından (@thm:linearity-expectation) toplamın beklenen değeri 0'dır. Her $t$ için $e^{t a_i X_i}$ değişkenleri bağımsızdır, dolayısıyla çarpımlarının beklenen değeri beklenen değerlerinin çarpımıdır (@thm:expectation-product-independent). $t a_i$ noktasında @eq:jll-subgaussian ile şunu elde ederiz:
$$ \operatorname{E} \exp\Big( t \sum_{i=1}^n a_i X_i \Big) = \prod_{i=1}^n \operatorname{E} e^{(t a_i) X_i} \le \prod_{i=1}^n e^{\sigma_i^2 a_i^2 t^2 / 2} = \exp\Big( \frac{t^2}{2} \sum_{i=1}^n a_i^2 \sigma_i^2 \Big) . $$
:::

::: lean thm:jll-subgaussian-sum
:::

İspat bağımsızlığı gerektirir. Bağımsızlık olmadan, $X + X = 2X$ değişkeni $\operatorname{subG}(4\sigma^2)$ içindedir, ama genel olarak $\operatorname{subG}(2\sigma^2)$ içinde değildir (@exr:jll-independence).

Teorem, P1'in Hoeffding eşitsizliğini (@thm:hoeffding) iki satırda verir. $X_1, \dots, X_n$ bağımsız ve $a_i \le X_i \le b_i$ olsun; $S = \sum_i X_i$ olsun. @prop:jll-gaussian-bounded gereğince $X_i - \operatorname{E} X_i \in \operatorname{subG}((b_i - a_i)^2/4)$'tür. @thm:jll-subgaussian-sum ve @prop:jll-subgaussian-tail gereğince şu geçerlidir:
$$ P(S - \operatorname{E} S \ge s) \le \exp\Big( -\frac{2 s^2}{\sum_i (b_i - a_i)^2} \Big) . $$ {#eq:jll-hoeffding}

## Bir izdüşümün bir satırı

$g \in \mathbb{R}^d$'nin elemanları bağımsız ve $\operatorname{subG}(1)$ içinde, normal ya da işaret olsun; $x \in \mathbb{R}^d$ sabit olsun. @thm:jll-subgaussian-sum gereğince $g^{\mathsf T} x \in \operatorname{subG}(\lVert x \rVert^2)$'dir ve @prop:jll-subgaussian-tail gereğince şu geçerlidir:
$$ P\big( \lvert g^{\mathsf T} x \rvert \ge s \lVert x \rVert \big) \le 2 e^{-s^2/2} . $$
Demek ki $Gx$'in her elemanının $\lVert x \rVert$ ölçeğinde normal bir kuyruğu vardır. Sonraki kısım, böyle elemanların $k$ tane bağımsız karesinin toplamı olan $\lVert Gx \rVert^2$'nin kuyruğunu sınırlar.

::: check chk:jll-subgaussian
1. $X$, $1$ ve $-1$ değerlerinin her birini $\frac12$ olasılıkla alsın. $\operatorname{E} e^{tX} = \cosh t$ olduğunu gösterin. @prop:jll-gaussian-bounded hangi vekili verir ve $3X$ için hangi vekili verir?
2. $X \in \operatorname{subG}(\sigma^2)$ olsun. $X + X$, $\operatorname{subG}(2\sigma^2)$ içinde midir? @thm:jll-subgaussian-sum teoreminin hangi varsayımı bozulur?
3. Hilesiz bir paranın 100 atışı için @eq:jll-hoeffding, $P(\lvert S - 50 \rvert \ge 20)$ için ne verir?
:::
