---
title: "Ohsawa-Takegoshi genişletme teoremi"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/index.md
source_hash: "5eae4f5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sözde dışbükey bir $\Omega \subseteq \mathbb{C}^{n-1} \times D(0, R)$ kümesi ve @fig:otex-problem içindeki gibi, $z_n = 0$ olan $\Omega'$ dilimi üzerinde holomorf bir $f$ fonksiyonu alın. Bölüm 6, $f$'yi $\Omega$'ya genişletir. Genişleme ne kadar büyük olmak zorundadır? Cevap, sabiti keskin olan bir teoremdir: en az bir $F$ genişlemesi şunu sağlar:
$$ \int_\Omega \lvert F \rvert^2 e^{-\varphi} \, d\lambda \le \pi R^2 \int_{\Omega'} \lvert f \rvert^2 e^{-\varphi} \, d\lambda . $$ {#eq:otex-goal}
Bu sayı ne $\Omega$'nın biçimine ne de $\varphi$ ağırlığına bağlıdır; $\varphi$ herhangi bir çoklu alt harmonik fonksiyon olabilir.

::: figure fig:otex-problem {fig=n15-otex-problem width=0.8}
Bir $\Omega$ kümesi, onun $\Omega'$ dilimi ve aradığımız değerler. $f$ fonksiyonu yalnızca dilim üzerinde verilmiştir.
:::

İspat için iki ağırlıklı Hörmander teoremini ve birbirine uyan, tek değişkenli iki fonksiyonu kullanıyoruz. Sonra özel $\varphi$'ler seçiyor ve Bergman çekirdekleri, çoklu alt harmonik fonksiyonların kutupları ve $e^{-\varphi}$'nin integralleri üzerine teoremler elde ediyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- genişletme teoremini ifade etmek ve sabitini diskler ve dairesel halkalar için hesaplamak;
- iki ağırlığın ve dilim üzerindeki kutbun ispattaki rolünü açıklamak;
- bir Bergman çekirdeğine alttan bir sınır vermek;
- çoklu alt harmonik bir fonksiyona holomorf fonksiyonların logaritmalarıyla yaklaşmak ve Siu teoremini ispatlamak;
- örneklerde Lelong sayılarını ve çarpan ideallerini bulmak;
- sözde dışbükey bir kümenin dilimlerinin Bergman çekirdeklerinin çoklu alt harmonik biçimde değiştiğini göstermek.

## Ön koşullar

Önceki bölümlerden şunları kullanıyoruz:

- Bölüm 1: @prop:hsev-mean, @eq:hsev-l2-mean, @eq:hsev-l2-bound ve @thm:hsev-montel;
- Bölüm 4: @eq:plsh-derivative ve @eq:plsh-regular ile birlikte @prop:plsh-subharmonic, @prop:plsh-calculus, @eq:plsh-levi-chi, @prop:plsh-operations, @thm:plsh-exhaustion;
- Bölüm 5: @lem:dbar-levi-norm, @def:dbar-minimal, @thm:dbar-hormander, @thm:dbar-singular, @thm:dbar-smooth, @lem:dbar-vanish;
- Bölüm 11: @thm:berg-kernel, @thm:berg-transform, @prop:berg-weight, @eq:berg-annulus.

Kısım 12.7 ve 12.8 ayrıca @def:aset-analytic, @cor:wprp-families, @thm:wprp-noetherian, @cor:ochr-calculus, @lem:lvpb-jet ve @cor:acmp-embeds sonuçlarını kullanır.

N6'dan @thm:mct-monotone, @thm:mct-fatou ve @prop:lsp-mollify sonuçlarını kullanıyoruz. N5'ten @thm:harm-dirichlet-disc, @thm:harm-harnack, @thm:harm-harnack-principle ve @thm:rmt-riemann-mapping sonuçlarını kullanıyoruz.

Önceki gibi, $D(a, r)$ bir disk, $\Delta = D(0, 1)$, $B(a, r)$ bir yuvar ve $\lambda$ Lebesgue ölçüsüdür. Programlar `examples/N15/extension/` klasöründedir.
