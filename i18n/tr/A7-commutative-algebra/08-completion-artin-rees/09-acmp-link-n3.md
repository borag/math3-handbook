---
title: "Bağlantı: metrik uzayların tamlaması"
source: content/A7-commutative-algebra/08-completion-artin-rees/09-acmp-link-n3.md
source_hash: "daff35e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3, bir metrik uzayı, Cauchy dizilerinin limitlerini ekleyerek tamlar. N3'ü bilen bir okur, bu bölümün aynı şeyi bir idealden gelen bir uzaklık için yaptığını görebilir. Öteki kısımlar buna bağlı değildir.

## Bir idealin uzaklığı {#sec:acmp-link-n3-distance link=N3}

$M$, $\bigcap_n I^nM = 0$ olan bir $A$-modülü olsun. $x \neq y$ için $x - y \in I^nM$ olan en büyük bir $n \ge 0$ vardır. Şunu koyun:
$$ d(x, y) = 2^{-n} \quad \text{şu koşullarda: } x - y \in I^nM , \; x - y \notin I^{n+1}M , \qquad d(x, x) = 0 . $$ {#eq:acmp-distance}
$x - y \notin IM$ olduğunda, $I^0M = M$ olduğundan, $n = 0$ ve $d(x, y) = 1$ olur. $x - y \in I^mM$ ve $y - z \in I^nM$ ise $x - z \in I^{\min(m, n)}M$ olur. Demek ki $d(x, z) \le \max(d(x, y), d(y, z))$ olur ve $d$ bir ultrametriktir (@def:ms-ultrametric). Kesişim $0$ değilse, $x - y$ onun içinde olduğunda $d(x, y) = 0$ koyun. O zaman farklı noktalar arasındaki uzaklık $0$ olabilir ve $d$ yalnızca bir psödometriktir.

$x$ merkezli, $2^{-n}$ yarıçaplı kapalı yuvar $x + I^nM$ yan kümesidir, dolayısıyla $d$, $I$-adik topolojiyi verir. $\mathbb{Z}$ ve $I = (5)$ için yuvarlar @fig:acmp-metric içindeki ağacı oluşturur. Uzaklık $2^{-n}$'dir, oysa N3'teki 5-adik uzaklık (@def:ms-p-adic) $5^{-n}$'dir. İkisinin yuvarları ve Cauchy dizileri aynıdır. $2$'nin yerine konan, $1$'den büyük herhangi bir taban aynı yuvarları verir.

::: figure fig:acmp-metric {fig=a7-acmp-metric width=0.85}
$\mathbb{Z}$ üzerinde $I = (5)$'ten gelen uzaklık bir ağaç olarak; bazı tam sayılar yapraklardır. İki yaprağın uzaklığı, yollarının buluştuğu kata bağlıdır. $25$ modülünde aynı sınıfta olan iki tam sayının uzaklığı en çok $1/4$'tür.
:::

$M$ içindeki bir $(m_n)$ dizisi, her $n$ için yeterince ilerideki bütün terimler $I^nM$ modülünde uyuştuğunda bir Cauchy dizisidir (@def:cmpl-cauchy). Demek ki her $n$ için bir $x_n \in M/I^nM$ sınıfı vardır ve $(x_n)$, $\hat{M}$'nin bir elemanıdır. Tersine, $\hat{M}$'nin bir $(x_n)$ elemanı için, $x_n$ sınıflarındaki herhangi $m_n \in M$ elemanları bir Cauchy dizisi oluşturur. İki Cauchy dizisinin N3'teki tamlamada (@def:cmpl-completion) limiti, ancak ve ancak aynı $(x_n)$'yi veriyorlarsa aynıdır. Demek ki $M$ metrik uzayının tamlaması $\hat{M}$ modülüdür. Uzaklığı, $I^nM$'nin yerine $\hat{M} \to M/I^nM$'nin çekirdeği konmuş @eq:acmp-distance uzaklığıdır. Bu uzaklıkla $\hat{M}$ her zaman bir tam metrik uzaydır. $I$ sonlu üreteçli olduğunda, @prop:acmp-complete gereğince, bu $\hat{M}$'nin $I$-adik uzaklığıdır.

$\mathbb{Z}$ ve $(p)$ için N3'teki $\mathbb{Z}_p$ halkasını elde ederiz (@def:cmpl-p-adic-numbers). Orada @prop:cmpl-hensel-five, $\mathbb{Z}_5$ içinde $x^2 + 1$'in kökünü @sec:acmp-opening kısmındaki adımlarla buldu. $p^n$ modülünde, her adımda bir basamak olan kaldırma, T1'deki @thm:zn-hensel teoremidir.
