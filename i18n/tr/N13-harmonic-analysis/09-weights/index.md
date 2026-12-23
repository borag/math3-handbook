---
title: "Ağırlıklı eşitsizlikler ve $A_p$ ağırlıkları"
source: content/N13-harmonic-analysis/09-weights/index.md
source_hash: "e2478942"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2(\mathbb{R})$ üzerinde maksimal fonksiyon $\int (Mf)^2 \, dx \le C \int |f|^2 \, dx$'i sağlar. Hangi $w \ge 0$ yoğunlukları için $\int (Mf)^2 \, w \, dx \le C \int |f|^2 \, w \, dx$ yine geçerlidir?

Doğru üzerinde $w = |x|^a$ için bu, ancak ve ancak $-1 < a < 1$ ise geçerlidir. $2$ yerine $4$ üssüyle, ancak ve ancak $-1 < a < 3$ ise geçerlidir (@fig:hwt-opening).

::: figure fig:hwt-opening {fig=n13-hwt-opening width=0.8}
Doğru üzerindeki maksimal fonksiyonun, $|x|^a \, dx$ ölçüsüyle $L^p$ üzerinde sınırlı olduğu $(p, a)$ çiftleri. $a = -1$ ve $a = p - 1$ sınırları kümeye ait değildir. Noktalar $p = 2$ için $a = \frac12$ ve $a = 1$'i işaretler: birincisi kümededir, ikincisi değildir.
:::

Muckenhoupt, bunu bütün ağırlıklar için belirleyen tek bir koşul buldu. $p = 2$ için bu koşul, $w$'nin ortalaması ile $\frac1w$'nin ortalamasının çarpımının bütün küpler için ortak bir sınırı olduğunu söyler. $w = |x|^{1/2}$ için en büyük çarpım $\frac32$'dir. Aynı koşul bütün Calderón-Zygmund operatörleri için sınırlar verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- basit ağırlıkların $A_p$ koşulunu sağlayıp sağlamadığına karar vermek ve karakteristiği hesaplamak;
- maksimal fonksiyon için ağırlıklı zayıf ve güçlü sınırları ispatlamak;
- $p$ üssünü değiştirmek için ters Hölder özelliğini kullanmak;
- bir ağırlığı Rubio de Francia algoritmasıyla çarpanlarına ayırmak;
- tekil integralleri, maksimal fonksiyonla karşılaştırarak, $L^p(w)$ üzerinde sınırlamak;
- tek bir üs için olan bir sınırı bütün üslere ve fonksiyon dizilerine genişletmek;
- bir operatörün normunun karakteristikle birlikte nasıl büyüdüğünü söylemek.

## Ön koşullar

Bölüm 1'in dyadik maksimal teoremi ve durma küpleri (@thm:hmx-dyadic, @eq:hmx-stopping), @thm:hmx-radon, @prop:hmx-kolmogorov, @thm:hip-marcinkiewicz ve @lem:hip-converse gerekir. Kısım 9.6 Calderón-Zygmund operatörlerini (@def:hcz-operator) ve onların maksimal kesilmelerini (@thm:hcz-cotlar) kullanır. Kısım 9.5, sonunda BMO'yu kullanır.

$Mf$, $x$ merkezli yuvarlar üzerindeki maksimal fonksiyondur. Metin gerçek demedikçe fonksiyonlar karmaşık değerlidir. Bir $Q$ küpünün kenarları eksenlere paralel, kenar uzunluğu $\ell(Q)$'dur. $f$'nin $Q$ üzerindeki ortalaması $f_Q = \frac{1}{|Q|} \int_Q f \, dx$'tir ve $rQ$, merkezi aynı ve kenarı $r$ katı olan küptür. Bir küpün sınırı sıfır ölçülü bir kümedir, dolayısıyla küp açık ya da kapalı olabilir. $\omega_n$ sayısı birim yuvarın ölçüsüdür ve $p' = \frac{p}{p - 1}$'dir. $C$ harfi satırdan satıra değişebilen bir sabittir.
