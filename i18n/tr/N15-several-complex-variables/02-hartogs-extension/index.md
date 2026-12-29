---
title: "Hartogs genişletme olayı"
source: content/N15-several-complex-variables/02-hartogs-extension/index.md
source_hash: "1a9af92e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde, bir kötü noktası olan holomorf bir fonksiyon kurmak kolaydır. $\frac1z$ fonksiyonu 0 dışında her yerde holomorftur ve 0'da seçilecek hiçbir değer onu onarmaz.

Aynısını $z$ ve $w$ olmak üzere iki değişkenle deneyin. $\mathbb{C}^2$ üzerinde orijin dışında holomorf olan bir fonksiyon istiyorsunuz. $\frac1z$ formülü bütün $z = 0$ doğrusu üzerinde kötüdür. $\frac{1}{z^2 + w^2}$ formülü iki doğru üzerinde, $\frac{1}{z - w^2}$ ise bir eğri üzerinde kötüdür. @fig:hart-poles içinde küçük yuvara giren her kötü eğri ondan yeniden çıkar ve resmin kenarına kadar gider.

::: figure fig:hart-poles {fig=n15-hart-poles width=0.95 panels=2}
Solda: düzlemde bir kutup bir deliğe sığar. Sağda: $\mathbb{C}^2$'nin gerçek kısmı ve $\frac1z$, $\frac{1}{z - w^2}$ ve $\frac{1}{z - w}$'nin kutupları. Bu eğrilerin her biri delikten geçer ve onu terk eder.
:::

Belki doğru formülü henüz bulmadık. Ya da belki öyle bir formül yoktur. Bu bölüm, olmadığını ispatlar. İki ya da daha çok değişkenli bir fonksiyon bir deliğin çevresinde holomorfsa deliğin içinde de holomorftur: çevredeki değerler genişlemeyi tek türlü belirler. Hurwitz bunu 1897'de $\mathbb{C}^2 \setminus \{0\}$ için gösterdi, Hartogs ise 1906'da genelleştirdi.

İlk ispat, deliğin çevresinden dolaşan çemberler üzerinde Cauchy formülünü kullanır. İkincisi $\bar\partial u = f$ denklemini kullanır. Düzlemde kompakt destekli bir çözüm enderdir. İki ya da daha çok değişkende, $f$ kompakt destekli olduğunda ve $\bar\partial f = 0$ koşulunu sağladığında böyle bir çözüm vardır. Bu fark deliği kapatır.

Sonda delik geri gelir. Orijini çıkarılmış $\mathbb{C}^2$ üzerinde, $\bar\partial f = 0$ olan ama çözümü olmayan bir $\bar\partial u = f$ denklemi vardır. Demek ki delik holomorf fonksiyonlarda görünmez, ama denklemde görünür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonu bir Hartogs şeklinden bir çember üzerindeki bir integralle genişletmek ve genişlemeyi hesaplamak;
- bir Reinhardt bölgesi üzerindeki bir fonksiyonu Laurent serisine açmak ve serinin yakınsadığı daha büyük bölgeyi bulmak;
- düzlemde $\bar\partial u = f$'yi çözmek ve çözümün ne zaman kompakt destekli olduğunu söylemek;
- $n \ge 2$ için $\bar\partial u = f$'yi kompakt destekle çözmek ve kompakt delikler üzerine teoremi bununla ispatlamak;
- bir kümenin kaldırılıp kaldırılamayacağına karar vermek: bir nokta, kompakt bir küme, bir fonksiyonun sıfırları, iki denklem;
- bir polidisk üzerindeki formlar için $\bar\partial u = f$'yi çözmek;
- $\mathbb{C}^2 \setminus \{0\}$ üzerinde kapalı olan ama tam (exact) olmayan bir form vermek.

## Ön koşullar

Bölüm 1'den şunları kullanırız:

- @thm:hsev-equivalent, @thm:hsev-taylor, @eq:hsev-geometric geometrik serisi ve @eq:hsev-volume hacim formülü;
- @thm:hsev-identity, @thm:hsev-maximum, @thm:hsev-weierstrass ve bir alıştırma için @exr:hsev-hurwitz;
- $(p, q)$ tipinde formlar, @prop:hsev-dbar ve @eq:hsev-compatible ile birlikte, ve altmanifoldlar, @def:hsev-submanifold.

N5 tek değişkenli teoriyi verir:

- Cauchy'nin formülleri: @prop:cint-green, @thm:cif-integral-formula, @prop:cif-integral-holomorphic, @prop:cif-mean-value, @prop:cif-trapezoid-error;
- sıfırlar ve tekil noktalar: @prop:cif-zeros-isolated, @thm:cif-identity, @thm:laur-laurent, @prop:laur-uniqueness, @thm:laur-riemann-removable, @thm:argp-argument-principle.

N2'den bir sınırın yönlendirmesini kullanırız, @thm:green-general. G4'ten pürüzsüz kesme fonksiyonlarını kullanırız, @prop:pou-cutoff. N3'ten @cor:mcont-nearest-point ve @thm:baire-category kullanırız. N6'dan @thm:mct-dominated, @thm:mct-parameter-continuity, @thm:mct-parameter-derivative, @thm:fub-fubini, @thm:cvar-polar ve @prop:cvar-power-integrable kullanırız.

Önceki gibi *bölge*, bağlantılı olan ve boş olmayan bir açık kümedir; $D(a, r)$ ve $C(a, r)$ düzlemdeki disk ve çemberdir. $n \ge 2$ ile $z \in \mathbb{C}^n$ için çoğu zaman, $z' \in \mathbb{C}^{n-1}$ olmak üzere, $z = (z', w)$ yazarız. Programlar `examples/N15/hartogs/` içindedir.
