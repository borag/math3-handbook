---
title: Toplamlar
source: content/P8-high-dimensional-probability/01-sub-gaussian/04-sgv-sums.md
source_hash: "67172168"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Normu 1 olan $n$ eşit değişkenin toplamının normu $n$'dir. Ortalaması 0 olan bağımsız değişkenler birbirini götürür ve toplamlarının normu yalnızca $\sqrt{n}$ mertebesindedir.

## Bir toplamın normu

::: proposition prop:sgv-sum (Bağımsız toplamlar) {lean="none: Mathlib has no Orlicz norm"}
$X_1, \ldots, X_n$, ortalaması 0 olan bağımsız alt Gauss değişkenler olsun. O zaman şu geçerlidir:
$$ \Big\lVert \sum_{i=1}^n X_i \Big\rVert_{\psi_2}^2 \le \frac{16}{3} \sum_{i=1}^n \lVert X_i \rVert_{\psi_2}^2 . $$
:::

::: proof
$K_i = \lVert X_i \rVert_{\psi_2}$, $V = \sum_i K_i^2$ ve $S = \sum_i X_i$ olsun. $K_i = 0$ olan değişkenleri dışarıda bırakabiliriz. $S$'nin moment üreten fonksiyonu, $n$ tane $\mathbb{E}[e^{\lambda X_i}]$ fonksiyonunun çarpımıdır (@thm:mgf-sum-independent). @thm:sgv-equivalence gereğince (3), (4)'ü verir, dolayısıyla şunu elde ederiz:
$$ \mathbb{E}[e^{\lambda S}] = \prod_{i=1}^n \mathbb{E}[e^{\lambda X_i}] \le \prod_{i=1}^n e^{K_i^2\lambda^2} = e^{V\lambda^2} \qquad \text{bütün şu değerler için: } \lambda \in \mathbb{R} . $$ {#eq:sgv-sum-mgf}
Bu, $S$ için $\sqrt{V}$ sabitiyle (4) önermesidir. Aynı teorem, $S$ için $\frac{4}{\sqrt{3}}\sqrt{V}$ ile (3)'ü verir.
:::

Demek ki varyanslar gibi normların kareleri de toplanır. $\frac{16}{3}$ çarpanı bir kez ortaya çıkar, her yeni terim için yeniden çıkmaz.

## Bir toplamın kuyruğu

::: theorem thm:sgv-hoeffding (Alt Gauss toplamları için Hoeffding eşitsizliği)
$X_1, \ldots, X_n$ bağımsız, ortalamaları 0 ve $\lVert X_i \rVert_{\psi_2} \le K_i$ olsun; burada $\sum_i K_i^2 > 0$'dır. O zaman her $t \ge 0$ için şunlar geçerlidir:
$$ \mathbb{P}\Big(\sum_{i=1}^n X_i \ge t\Big) \le \exp\Big(-\frac{t^2}{4\sum_i K_i^2}\Big) , \qquad \mathbb{P}\Big(\Big|\sum_{i=1}^n X_i\Big| \ge t\Big) \le 2\exp\Big(-\frac{t^2}{4\sum_i K_i^2}\Big) . $$
Bütün $K_i \le K$ ise, $a \ne 0$ olan her $a \in \mathbb{R}^n$ vektörü için şu geçerlidir:
$$ \mathbb{P}\Big(\Big|\sum_{i=1}^n a_iX_i\Big| \ge t\Big) \le 2\exp\Big(-\frac{t^2}{4K^2|a|^2}\Big) . $$ {#eq:sgv-hoeffding-weights}
:::

::: proof
$V = \sum_i K_i^2$ olsun. Chernoff sınırı ve @eq:sgv-sum-mgf gereğince, her $\lambda \ge 0$ için $\mathbb{P}(S \ge t) \le e^{V\lambda^2 - \lambda t}$ olur. Üs en küçük değerini $\lambda = t/(2V)$ noktasında alır ve orada $-t^2/(4V)$'ye eşittir. $-X_i$ değişkenleri aynı varsayımları sağlar ve iki kuyruğun toplamı ikinci sınırı verir. Üçüncü sınır için, $a_iX_i$'nin ortalaması 0, normu en çok $|a_i|K$'dir ve $\sum_i a_i^2K^2 = K^2|a|^2$ olur.
:::

Sabit ne kadar iyidir? @sec:sgv-opening kısmındaki madenî paralar için $2H - 1000$, $K^2 = 1/\log 2$ olan 1000 rastgele işaretin toplamıdır. $\mathbb{P}(2H - 1000 \ge 200)$ için sınır $e^{-10\log 2} = 2^{-10} \approx 9.8 \cdot 10^{-4}$'tür. Üs, P1'deki 20 üssünden $\frac{2}{\log 2} \approx 2.9$ çarpanı kadar küçüktür.

Bir rastgele işaret için $\mathbb{E}[e^{\lambda\varepsilon_1}] = \cosh\lambda \le e^{\lambda^2/2}$ olur, çünkü üstel seride $(2k)! \ge 2^k\,k!$ geçerlidir. Dolayısıyla (4), $K^2 = \frac{1}{2}$ ile geçerlidir ve ispat en iyi üssü verir:
$$ \mathbb{P}\Big(\Big|\sum_i a_i\varepsilon_i\Big| \ge t\Big) \le 2e^{-t^2/(2|a|^2)} , \qquad \Big\lVert \sum_i a_i\varepsilon_i \Big\rVert_{\psi_2} \le \sqrt{\tfrac{8}{3}}\,|a| . $$ {#eq:sgv-signs}
$\sqrt{8/3}$ sayısı burada daha küçük olamaz. $a = (1, \ldots, 1)/\sqrt{n}$ için toplamlar, dağılımda bir standart Gauss değişkeni $g$'ye yakınsar. $s$, bu toplamların bütün normları için bir sınır olsun. Her $m$ için $x \mapsto \min(e^{x^2/s^2}, m)$ fonksiyonu sınırlı ve süreklidir ve ortalaması her toplam için en çok 2'dir, dolayısıyla $g$ için de öyledir. $m \to \infty$ alalım. O zaman $\mathbb{E}\exp(g^2/s^2) \le 2$ olur, dolayısıyla $s \ge \sqrt{8/3}$ elde ederiz.

## Bir toplamın momentleri

Ortalaması 0 olan bir Gauss değişkeni için bütün $\lVert \cdot \rVert_{L^p}$ normları karşılaştırılabilirdir. Ortalaması 0, varyansı 1 ve alt Gauss normu en çok $K$ olan bağımsız değişkenlerin $\sum_i a_iX_i$ toplamları için de bu böyledir; üstelik terim sayısına ve katsayılara göre düzgün olarak.

::: theorem thm:sgv-khinchin (Alt Gauss toplamları için Khinchin eşitsizliği) {lean="none: not in Mathlib"}
$X_1, \ldots, X_n$ bağımsız, $\mathbb{E}[X_i] = 0$, $\mathbb{E}[X_i^2] = 1$ ve $\lVert X_i \rVert_{\psi_2} \le K$ olsun. $a \in \mathbb{R}^n$ ve $S = \sum_i a_iX_i$ olsun. O zaman şunlar geçerlidir:
$$ |a| \le \lVert S \rVert_{L^p} \le 2K\sqrt{p}\,|a| \quad (p \ge 2) , \qquad (4K)^{2 - 4/p}\,|a| \le \lVert S \rVert_{L^p} \le |a| \quad (0 < p < 2) . $$
:::

Buna **alt Gauss toplamları için Khinchin eşitsizliği** (Khinchin's inequality for sub-Gaussian sums) deriz. $p \ge 2$ için alt sınır kendiliğinden gelir, üst sınır ise @thm:sgv-hoeffding içindeki kuyruktan gelir. $p < 2$ için üst sınır kendiliğinden gelir. Alt sınır için, $S$'nin çoğu zaman 0'a yakın olması durumunu dışlamamız gerekir. Bunun nedeni, $S$'nin dördüncü momentinin ikinci momentinin karesinden çok daha büyük olmamasıdır.

::: proof
$X_i$'ler bağımsız, ortalamaları 0 ve varyansları 1 olduğundan $\mathbb{E}[S^2] = \sum_i a_i^2 = |a|^2$ olur. $\lVert S \rVert_{L^p}$ normu, Jensen eşitsizliği gereğince $p$ ile artar. Bu, $p \ge 2$ için alt sınırı ve $p < 2$ için üst sınırı verir.

$p \ge 2$ ve $a \ne 0$ olsun. @eq:sgv-hoeffding-weights gereğince, @thm:sgv-equivalence içindeki (1) önermesi $S$ için $2K|a|$ sabitiyle geçerlidir. $p \ge 2$ için (1)'den (2)'ye geçiş adımının sabiti 1'dir. Dolayısıyla $\lVert S \rVert_{L^p} \le 2K\sqrt{p}\,|a|$ olur.

$0 < p < 2$ ve $a \ne 0$ olsun. $\frac{1}{2} = \frac{\theta}{p} + \frac{1 - \theta}{4}$, yani $\theta = \frac{p}{4 - p}$ olacak şekilde $\theta \in (0, 1)$ seçelim. $S^2 = |S|^{2\theta}\,|S|^{2(1 - \theta)}$ için, çarpmaya göre terslerinin toplamı 1 olan $\frac{p}{2\theta}$ ve $\frac{4}{2(1 - \theta)}$ üsleriyle Hölder eşitsizliği (@thm:lsp-holder) şunu verir:
$$ |a| = \lVert S \rVert_{L^2} \le \lVert S \rVert_{L^p}^\theta\,\lVert S \rVert_{L^4}^{1 - \theta} \le \lVert S \rVert_{L^p}^\theta\,(4K|a|)^{1 - \theta} . $$
Son adımda birinci iddiayı $p = 4$ ile kullandık. $\lVert S \rVert_{L^p}$ için çözelim. $\frac{1 - \theta}{\theta} = \frac{4}{p} - 2$ olduğundan, bu $\lVert S \rVert_{L^p} \ge (4K)^{-(4/p - 2)}\,|a|$ verir.
:::

Alt sınırdaki sabit $K$'ye ve $p$'ye bağlıdır, ama $n$'ye ya da $a$'ya bağlı değildir. $K$'ye bağımlılıktan kaçınılamaz (@exr:sgv-khinchin-l1). Rastgele işaretler ve $p = 1$ için en iyi sabit $1/\sqrt{2}$'dir ve bunu @exr:sgv-best-constant ispatlar.

@fig:sgv-sums momentlerin büyümesini gösterir. Çok sayıda işaret için $L^p$ normu, bir Gauss değişkeninin $\sqrt{p/e}$'ye yakın olan normunu izler.

::: figure fig:sgv-sums {fig=p8-sgv-sums width=0.8}
$n$ rastgele işaretin $S_n$ toplamı için $\lVert S_n \rVert_{L^p}/\sqrt{n}$ normunun $\sqrt{p}$'ye göre grafiği, $n = 10$ (alttaki noktalar) ve $n = 100$ (üstteki noktalar) için. Düz çizgili eğri, bir standart Gauss değişkeni $g$ için $\lVert g \rVert_{L^p}$'dir. Kesikli çizgi, teoremdeki mertebe olan $\sqrt{p}$'dir.
:::

::: check chk:sgv-sums
1. $g_1, \ldots, g_n$ bağımsız standart Gauss değişkenleri olsun. $\lVert \sum_i g_i \rVert_{\psi_2}$ normunu @prop:sgv-sum ile verilen sınırla karşılaştırın. Sınır hangi çarpan kadar fazla büyüktür?
2. Ortalaması 0 olan öyle iki bağımlı değişken verin ki $\frac{16}{3}$ yerine 1 yazıldığında eşitsizlik bu değişkenler için yanlış olsun.
:::
