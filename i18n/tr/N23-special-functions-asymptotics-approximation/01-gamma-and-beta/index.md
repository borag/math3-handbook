---
title: Gama ve beta fonksiyonları
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/index.md
source_hash: "a986a049"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gama fonksiyonu faktöriyelleri devam ettirir: $n = 0, 1, 2, \dots$ için $\Gamma(n + 1) = n!$ ve her $x > 0$ için $\Gamma(x + 1) = x \Gamma(x)$'tir. Başka birçok fonksiyon da aynısını yapar. @fig:gmfn-impostor bunlardan birini gösterir. Bu fonksiyonun 1'deki değeri 1'dir, aynı kuralı sağlar ve aynı faktöriyellerden geçer. Soldaki resimde hangi eğrinin doğru eğri olduğunu söylemek zordur.

::: figure fig:gmfn-impostor {fig=n23-gmfn-impostor width=1}
Solda: $0.15 \le x \le 4.4$ için $\Gamma(x)$ fonksiyonu (düz çizgi) ve $G(x) = \Gamma(x) (1 + 0.1 \sin 2\pi x)$ fonksiyonu (kesikli). Noktalar, $x = 1, 2, 3, 4$'teki $0!, 1!, 2!, 3!$ değerleridir. Sağda: $0.2 \le x \le 5$ için $\ln \Gamma(x)$ (düz çizgi) ve $\ln G(x)$ (kesikli). Birinci grafik dışbükeydir. İkincisi değildir.
:::

Sağdaki resim bir ipucu verir. $\Gamma$'nın logaritması yalnızca yukarı doğru bükülür, ikinci fonksiyonun logaritması ise böyle değildir. H. Bohr ile J. Mollerup'un bir teoremine göre bu özellik, aynı kuralı sağlayan bütün fonksiyonlar arasından $\Gamma$'yı seçer. Karmaşık düzlemde aynı işi gören ikinci bir özellik vardır. Bu özellik H. Wielandt'a aittir ve fonksiyonun bir şeritteki büyüklüğüyle ilgilidir.

“Bu özellikler yalnızca bir fonksiyonda vardır” diyen bir teorem aynı zamanda bir araçtır. $\Gamma$ için bir formülü ispatlamak istersek öteki tarafın bu özellikleri taşıdığını gösteririz. Bu bölüm bu aracı Gauss'un çarpma formülü için kullanır. Sonra $\Gamma$'nın logaritmik türevini kurar; bu türev birçok serinin kesin toplamını verir. Bölüm integrallerle biter: bir simpleks üzerinde, karmaşık düzlemdeki bir kontur üzerinde ve yarı doğrunun bir parçası üzerinde. Kontur integrali $\Gamma$'yı hesaplamak için hızlı bir yol da verir.

$\Gamma$'nın karmaşık düzleme devamı, çarpımları, yansıma formülü ve [[beta-function]] N5 cildindedir. Onları burada kullanırız ve yeniden ispatlamayız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun $\Gamma$ olduğunu, logaritmasının dışbükeyliğiyle veya bir şeritteki bir sınırla ispatlamak;
- digama fonksiyonu ve türevleriyle hesap yapmak ve terimleri rasyonel olan yakınsak bir serinin kesin toplamını bulmak;
- Gauss'un çarpma formülünü kullanmak ve çarpanları rasyonel olan yakınsak bir sonsuz çarpımı gama fonksiyonlarıyla yazmak;
- bir simpleks üzerindeki integralleri ve $\sum |x_i|^p \le 1$ kümelerinin hacimlerini hesaplamak;
- $1/\Gamma$'yı, her karmaşık argüman için, karmaşık düzlemdeki bir kontur üzerinde bir integral olarak yazmak ve hangi konturların aynı değeri verdiğini söylemek;
- tam olmayan gama fonksiyonlarını ve hata fonksiyonunu sınırlarıyla birlikte kullanmak;
- $\Gamma$'yı ve logaritmasını karmaşık düzlemde hesaplamak ve üç yöntemin hatalarını karşılaştırmak.

## Ön koşullar

N1'den $x > 0$ için [[gamma-function]] (@def:gamma-function, @prop:gamma-factorial) ve $\gamma$ [[euler-constant|Euler sabiti]] (@cor:euler-constant) gerekir. Kirişlerin eğimleri için eşitsizliklerle birlikte [[convex-function|dışbükey fonksiyonlar]] da gerekir (@def:convex-function, @lem:mvt-three-chords).

N5'ten esas logaritma ile esas kuvvet (@def:cps-principal-log, @def:cps-power) ve Cauchy teoremi ile sonuçları (@thm:cint-simply-connected, @thm:cif-identity, @thm:cif-liouville, @thm:cif-weierstrass, @thm:cif-morera) gerekir. Karmaşık düzlemde $\Gamma$ hakkındaki olgular da gerekir: devamı (@thm:gz-gamma-continuation), iki çarpım (@thm:gz-gamma-product), yansıma formülü (@thm:gz-reflection) ve beta fonksiyonu (@prop:gz-beta-gamma).

N6'dan baskın yakınsaklık ile Tonelli ve Fubini teoremleri gerekir (@thm:mct-dominated, @thm:fub-tonelli, @thm:fub-fubini). Onları karmaşık değerli fonksiyonlar için, gerçek kısma ve sanal kısma bakarak kullanırız.

$x > 0$ için $\ln x$ doğal logaritmadır. Karmaşık $z \ne 0$ için $\operatorname{Log} z = \ln |z| + i \operatorname{Arg} z$, $-\pi < \operatorname{Arg} z \le \pi$ ile, esas logaritmadır. Metin başka bir dal belirtmedikçe $z^s$ kuvveti $e^{s \operatorname{Log} z}$'dir. *Yarıklı düzlem* $\mathbb{C} \setminus (-\infty, 0]$'dır; $\operatorname{Log}$ orada holomorftur.
