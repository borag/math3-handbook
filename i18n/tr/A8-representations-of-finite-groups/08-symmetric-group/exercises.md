---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/08-symmetric-group/exercises.md
source_hash: "737ce032"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:symr-five-classes {level=1}
$5$'in her bölüntüsünü $S_5$'teki bir permütasyonun devir tipi olarak yazın ve @prop:symr-centralizer-order ile her sınıfın büyüklüğünü verin. Hangi sınıflar $A_5$'tedir?
:::

::: exercise exr:symr-z-221 {level=1}
$z_{(2, 2, 1)}$'i hesaplayın. $(1\ 2)(3\ 4)$'ün $S_5$'teki merkezleyeninin elemanlarını listeleyin ve sınıfının büyüklüğünü bulun.
:::

::: exercise exr:symr-dim-m32 {level=1}
$\dim M^{(3, 2)} = 10$ olduğunu gösterin. $\xi^{(3, 2)}$'yi, sabit kalan tabloitleri sayarak, $S_5$'in yedi sınıfında hesaplayın.
:::

::: exercise exr:symr-incomparable {level=1}
$5$'in herhangi iki bölüntüsünün baskınlık sıralamasında karşılaştırılabilir olduğunu gösterin. $6$'nın bölüntülerinin karşılaştırılamayan bütün ikililerini bulun.
:::

::: exercise exr:symr-centralizer-count {level=2}
@prop:symr-centralizer-order önermesini başka bir yoldan ispatlayın. Tipi $\lambda$ olan bir permütasyonun devirlerini, uzunlukları $\lambda_1, \lambda_2, \dots$ olan parantezler olarak yazın ve parantezleri $1, \dots, n$ ile bütün $n!$ yolla doldurun. Tipi $\lambda$ olan her permütasyonun tam olarak $z_\lambda$ doldurmadan geldiğini gösterin.
:::

::: exercise exr:symr-transpose-min {level=2}
@prop:symr-dominance-transpose önermesini başka bir yoldan ispatlayın. $\lambda'_1 + \dots + \lambda'_j = \min_{r \ge 0}\left(rj + \sum_{i > r}\lambda_i\right)$ olduğunu gösterin ve bu formülle $\lambda'$ ile $\mu'$'yü karşılaştırın.
:::

::: exercise exr:symr-hook-character {level=2}
$\pi$, $n$ nokta üzerindeki permütasyon karakteri olmak üzere $\chi^{(2, 1^{n - 2})} = \varepsilon(\pi - 1)$ olduğunu gösterin. Bir transpozisyondaki ve bir $n$-devirdeki değerlerini hesaplayın.
:::

::: exercise exr:symr-rational-powers {level=2}
@cor:symr-rational sonucunu başka bir yoldan ispatlayın. $\sigma \in S_n$'nin mertebesi $m$ olsun. $m$ ile aralarında asal olan her $k$ için $\sigma^k$'nin $\sigma$ ile eşlenik olduğunu gösterin. $\chi(\sigma^k)$'nin bu $k$'ler üzerinden ortalamasını alın ve her $\chi$ karakteri için $\chi(\sigma)$'nın rasyonel olduğunu gösterin.
:::

::: exercise exr:symr-sum-z {level=2}
Toplamlar $n$'nin bölüntüleri üzerinden olmak üzere $\sum_\lambda 1/z_\lambda = 1$ ve $n \ge 2$ için $\sum_\lambda \varepsilon(\lambda)/z_\lambda = 0$ olduğunu gösterin. Burada $\varepsilon(\lambda)$, devir tipi $\lambda$ olan bir permütasyonun işaretidir.
:::

::: exercise exr:symr-s4-matrices {level=2}
$4$'ün bütün $\lambda$ ve $\mu$ bölüntüleri için $\langle \xi^\lambda, \xi^\mu \rangle$'yü matrisleri sayarak hesaplayın (@prop:symr-gram). @prop:symr-triangular ile her $\xi^\lambda$'yı $\chi^\mu$'lerin bir toplamı olarak yazın.
:::

::: exercise exr:symr-lean-inverse {level=2 lean=true}
Mathlib bir $\sigma$ permütasyonunun devir tipini `σ.cycleType` olarak yazar ve `Equiv.Perm.isConj_iff_cycleType_eq`, iki permütasyonun ancak ve ancak devir tipleri aynı ise eşlenik olduğunu söyler. Bunu kullanarak her permütasyonun tersiyle eşlenik olduğunu, dolayısıyla $S_n$'nin karakterlerinin gerçek olduğunu gösterin.

```lean
import Mathlib.GroupTheory.Perm.Cycle.Type

example {n : ℕ} (σ : Equiv.Perm (Fin n)) : IsConj σ σ⁻¹ := by
  sorry
```
:::

::: lean exr:symr-lean-inverse
:::

::: exercise exr:symr-s6-table {level=2 compute=true}
@alg:symr-gram-schmidt ile $S_6$'nın tablosunu $\xi^\lambda$ karakterlerinden hesaplayın. Satırların ortonormal olduğunu, derecelerin $1, 5, 9, 10, 5, 16, 10, 5, 9, 5, 1$ olduğunu ve yalnızca $\chi^{(3, 2, 1)}$'in bütün tek permütasyonlarda sıfır olduğunu kontrol edin.
:::

::: exercise exr:symr-row-column-sort {level=3}
@lem:symr-row-column lemmasının 1. maddesini başka bir yoldan ispatlayın. $s$'nin sayılarını her sütunun içinde, $t$'nin $i = 1, 2, \dots$ satırları için adım adım taşıyın. $i$ adımında, $t$'nin ilk $i$ satırının sayılarını yeni doldurmanın ilk $i$ satırına koyun.
:::

::: exercise exr:symr-unique-orbits {level=3}
@thm:symr-unique-common teoreminin 3. maddesini Mackey formülü olmadan ispatlayın. Karşılıklılıkla $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = \langle \operatorname{Res}_{S_{\lambda'}}\xi^\lambda, \varepsilon \rangle$ yazın. Sonra $\varepsilon$'un, $S_{\lambda'}$'nın tabloitler üzerindeki bir yörüngesinin permütasyon karakterinde ancak ve ancak sabitleyen $1$ ise geçtiğini gösterin ve böyle tek yörüngeyi bulun.
:::

::: exercise exr:symr-split-direct {level=3}
@prop:symr-alternating-split önermesinin 1. ve 2. maddelerini Clifford teorisi olmadan ispatlayın. $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_{A_n} = 1 + \langle \chi, \varepsilon\chi \rangle$ olduğunu gösterin. $\chi = \varepsilon\chi$ olduğunda $\operatorname{Res}\chi = \theta_1 + \theta_2$ yazın ve $(1\ 2)$ ile eşlemenin $\theta_1$ ile $\theta_2$'nin yerlerini değiştirdiğini gösterin.
:::

::: exercise exr:symr-s5-gram-schmidt {level=3}
$S_5$'in tablosunun $\chi^{(2, 2, 1)}$, $\chi^{(2, 1^3)}$ ve $\chi^{(1^5)}$ satırlarını, $\xi^\lambda$ karakterlerinden ve @sec:symr-tables kısmında bulunan satırlardan Gram-Schmidt yöntemiyle hesaplayın. Sonucu @prop:symr-conjugate ile karşılaştırarak kontrol edin.
:::

::: exercise exr:symr-frobenius-formula {level=4 source=frobenius1900}
Toplamı $n$ olan tam sayıların bir $\alpha = (\alpha_1, \dots, \alpha_k)$ listesi için, $\alpha_i \ge 0$'lar sıralandığında $\mu$ bölüntüsünü veriyorsa $\xi^\alpha = \xi^\mu$, en az bir $\alpha_i < 0$ ise $\xi^\alpha = 0$ olsun. $\lambda$'nın $k$ parçası olsun ve $\delta = (k - 1, k - 2, \dots, 0)$ alın.

1. $\xi^\alpha$'nın, devir tipi $\rho$ olan bir permütasyondaki değerinin, $\prod_j (x_1^{\rho_j} + \dots + x_k^{\rho_j})$ çarpımında $x_1^{\alpha_1} \cdots x_k^{\alpha_k}$'nin katsayısı olduğunu gösterin.
2. $w(\delta)_i = \delta_{w(i)}$ olmak üzere $\omega_\lambda = \sum_{w \in S_k}\varepsilon(w)\,\xi^{\lambda + \delta - w(\delta)}$ alın. Her $w \ne 1$'in teriminin bölüntüsünün $\lambda$'ya kesin olarak baskın olduğunu gösterin. Buradan, $c_\mu$ tam sayılarıyla $\omega_\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} c_\mu\chi^\mu$ olduğunu çıkarın.
3. $4$'ün bütün bölüntüleri için $\omega_\lambda = \chi^\lambda$ olduğunu kontrol edin. Frobenius, $\omega_\lambda = \chi^\lambda$ olduğunu genel olarak ispatladı.
:::

::: exercise exr:symr-column-sums {level=4 source=young1901}
$(2, 2)$'nin bir $t$ doldurması için $M^{(2, 2)}$'de $e_t = \sum_q \varepsilon(q)\{qt\}$ olsun; toplam, $t$'nin her sütununu kendi üzerine götüren $q$ permütasyonları üzerinden alınır. $t_1$'in satırları $1, 2$ ve $3, 4$, $t_2$'nin satırları $1, 3$ ve $2, 4$ olsun.

1. $\sigma \in S_4$ için $\sigma e_t = e_{\sigma t}$ olduğunu gösterin.
2. $e_{t_1}$ ve $e_{t_2}$'nin, $M^{(2, 2)}$'nin boyutu $2$ olan bir alt modülünü gerdiğini gösterin ve $(1\ 2)$, $(2\ 3)$ ve $(3\ 4)$'ün bu tabandaki matrislerini bulun.
3. Karakterinin $\chi^{(2, 2)}$ olduğunu gösterin.
:::
