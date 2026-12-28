---
title: "Bağlantı: örnek seçen Markov zincirleri"
source: content/D14-computational-complexity/07-counting-complexity/10-shrp-link-chains.md
source_hash: "48732fd9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım P4 Stokastik Süreçler okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Eşlemeler üzerinde bir zincir {#sec:shrp-link-matchings link=P4}

$\Gamma$, $r \geq 1$ ayrıtlı bir çizge olsun. Boş eşleme ve mükemmel olmayanlar da dahil, bütün eşlemelerinden birini rastgele seçmek istiyoruz. Bir Markov zinciri bütün eşlemelerin kümesinde yürür. $M$ eşlemesinden bir adımda $\frac12$ olasılıkla yerinde kalır. Aksi hâlde düzgün dağılımla bir $uv$ ayrıtı seçer.

1. $uv \in M$ ise $uv$'yi çıkarır.
2. $u$ ve $v$'nin ikisi de serbestse $uv$'yi ekler.
3. $u$ ve $v$'den tam olarak biri örtülmüşse, onu örten ayrıtın yerine $uv$'yi koyar.
4. Öbür bütün durumlarda yerinde kalır.

Her hareket aynı $\frac{1}{2r}$ olasılıkla geri gidebilir. Demek ki geçiş matrisi simetriktir ve düzgün dağılım durağandır. Bütün eşlemeler boş eşlemeye ulaşabilir, dolayısıyla zincir indirgenemezdir. Tembeldir (@def:mixt-lazy) ve düzgün dağılıma yakınsar.

::: proposition prop:shrp-matchings-samples (Örneklerden bir sayıma) {lean="none: a bound for a product of independent means, for an algorithm that draws matchings"}
$e_1, \dots, e_r$ ayrıtlar olsun ve $N_i$, yalnızca $e_1, \dots, e_i$ ayrıtlarını kullanan eşlemelerin sayısı olsun. $e \geq 1$ olsun. Her $i$ için bu $N_i$ eşleme arasından bağımsız ve düzgün dağılımlı $t = 18 r e^2$ eşleme seçin ve $Y_i$, $e_i$'yi içermeyenlerin oranı olsun. O zaman $1 / (Y_1 \cdots Y_r)$, en az $\frac34$ olasılıkla, $N_r$'den en çok $\frac1e N_r$ kadar farklıdır.
:::

::: proof
$Y_i$'nin ortalaması $\rho_i = N_{i-1} / N_i$'dir ve $N_0 = 1$'dir, dolayısıyla ortalamaların çarpımı $1 / N_r$'dir. $e_i$'yi içeren eşlemelerden onu çıkarırsak, $e_i$'yi içermeyen farklı eşlemeler elde ederiz. Demek ki $N_i \leq 2 N_{i-1}$ ve $\rho_i \geq \frac12$ olur. O zaman $\mathbb{E}[Y_i^2] = \rho_i^2 + \frac{\rho_i (1 - \rho_i)}{t} \leq \rho_i^2 (1 + \frac1t)$ olur. Bağımsız $Y_i$'lerin $Y$ çarpımı ve $\delta = \frac{1}{18 e^2}$ için şunu elde ederiz:
$$ \frac{\operatorname{Var}(Y)}{\mathbb{E}[Y]^2} \leq \left( 1 + \tfrac1t \right)^r - 1 \leq \exp(\delta) - 1 \leq \delta + \delta^2 \leq \frac{1}{16 e^2} . $$
@thm:chebyshev-inequality gereğince $Y N_r$, en az $\frac34$ olasılıkla $1 - \frac{1}{2e}$'den $1 + \frac{1}{2e}$'ye kadar olan aralıktadır. O zaman $1/Y$, $N_r$'den en çok $\frac{1}{2e - 1} N_r \leq \frac1e N_r$ kadar farklıdır.
:::

$t_{\mathrm{mix}}(\varepsilon)$ adımdan sonra (@def:mixt-mixing-time) zincirin dağılımı düzgün dağılıma $\varepsilon$ kadar yakındır. Demek ki yöntemin, karışma zamanı için iyi bir sınıra ihtiyacı vardır. @thm:mixt-spectral-bounds ve @thm:mixt-cheeger gereğince, iletkenliğin (@def:mixt-conductance) bir $p$ polinomu için en az $1/p(r)$ olması yeterlidir: eşlemelerin en çok yarısını içeren her kümeden dışarıya yeterince hareket gitmelidir.

::: check chk:shrp-link-chains
1. Dört ayrıtlı yolun kaç eşlemesi vardır? $e_4$ bir uç ayrıtsa son $\rho_4$ oranı nedir?
2. $N_i$ yalnızca, ayrıtları $e_1, \dots, e_i$ olan çizgenin mükemmel eşlemelerini saysın. İspat neden başarısız olur?
:::
