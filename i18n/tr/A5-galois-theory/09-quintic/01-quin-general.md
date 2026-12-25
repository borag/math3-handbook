---
title: Genel polinom
source: content/A5-galois-theory/09-quintic/01-quin-general.md
source_hash: "8f558783"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Cardano formülü gibi bir formül, bir polinomun katsayılarını harf olarak alır. Her kübik için işe yarar, çünkü katsayıları belirsizler olan kübik için işe yarar. Bu kısım, o kübiği ve her dereceden benzerini bir cisim genişlemesine dönüştürür ve Galois grubunu hesaplar.

## Kökler belirsiz olarak

$K$ bir cisim olsun ve $t_1, \dots, t_n$ belirsizler olsun. Bunların rasyonel fonksiyonlarının cismini $F = K(t_1, \dots, t_n)$ ile gösterin. @def:splf-symmetric içindeki temel simetrik polinomları hatırlayın:
$$ e_1 = \sum_i t_i , \quad e_2 = \sum_{i < j} t_it_j , \quad \dots , \quad e_n = t_1t_2 \cdots t_n . $$
$E = K(e_1, \dots, e_n)$ olsun. Bu, $F$'nin bir alt cismidir. Şu polinomun
$$ f = (x - t_1)(x - t_2) \cdots (x - t_n) = x^n - e_1x^{n-1} + e_2x^{n-2} - \dots + (-1)^ne_n $$
katsayıları $E$'dedir, kökleri olan $t_1, \dots, t_n$ ise $F$'dedir. @fig:quin-general, $n = 3$ için iki cismi gösteriyor.

::: figure fig:quin-general {fig=a5-quin-general width=0.9}
Genel kübik. Solda: $E = K(e_1, e_2, e_3)$ üzerinde $F = K(t_1, t_2, t_3)$ cismi, derecesi $3! = 6$. Sağda: $S_3$'ün altı elemanı, üçgenin köşeleri olan $t_1, t_2, t_3$'ü permüte ederek $F$ üzerinde etki eder. Her eleman $e_1 = t_1 + t_2 + t_3$, $e_2 = t_1t_2 + t_1t_3 + t_2t_3$ ve $e_3 = t_1t_2t_3$'ü sabit bırakır.
:::

Her $\pi \in S_n$ belirsizleri permüte eder ve böylece $K[t_1, \dots, t_n]$ halkasının $K$ üzerinde bir halka otomorfizmasını verir. Bu otomorfizma, $\pi(p/q) = \pi(p)/\pi(q)$ kuralıyla kesirler cismine genişletilir. Böylece $S_n$, $F$ üzerinde, $K$'yi sabit bırakan otomorfizmalarla etki eder ve bunların her biri her $e_i$'yi sabit bırakır. $\pi \neq 1$ ise $\pi$'nin otomorfizması bir $t_i$'yi yerinden oynatır, bu yüzden etki sadıktır.

::: theorem thm:quin-general-group (Genel polinomun grubu) {lean="none: Mathlib does not compute the Galois group of the general polynomial over the field of symmetric functions, and the computation is left to a later pass"}
$K$ bir cisim, $F = K(t_1, \dots, t_n)$ ve $E = K(e_1, \dots, e_n)$ olsun. O zaman:

1. $F$, $f = \prod_i (x - t_i)$ polinomunun $E$ üzerindeki bir parçalanma cismidir;
2. $E$, $F^{S_n}$ sabit cismidir, $[F : E] = n!$ ve $\operatorname{Gal}(F/E) = S_n$ olup $t_1, \dots, t_n$ kökleri üzerinde bütün permütasyonlarla etki eder;
3. $e_i$'ler $K$ üzerinde cebirsel olarak bağımsızdır: $q \in K[y_1, \dots, y_n]$ ve $q(e_1, \dots, e_n) = 0$ ise $q = 0$.
:::

::: proof
1. $f$'nin kökleri $t_1, \dots, t_n$'dir ve bunlar $F$'yi $K$ üzerinde, dolayısıyla $E$ üzerinde de üretir. Yani $F$, $f$'nin $E$ üzerindeki bir parçalanma cismidir ve @prop:splf-degree-bound gereğince $[F : E] \leq n!$ olur. 2. madde eşitliğin sağlandığını gösterir.

2. $S_n$ grubu $F$ üzerinde sadık olarak etki eder, bu yüzden $F$'nin otomorfizmalarından oluşan sonlu bir gruptur. Sabit cismi $F^{S_n}$ olsun. Artin teoremine (@thm:ftgt-artin) göre $[F : F^{S_n}] = n!$ ve $\operatorname{Gal}(F/F^{S_n}) = S_n$ olur. Her $e_i$, $S_n$ tarafından sabit bırakılır, bu yüzden $E \subseteq F^{S_n}$ olur. Kule yasasına göre şu bulunur:
$$ n! \geq [F : E] = [F : F^{S_n}]\,[F^{S_n} : E] = n!\,[F^{S_n} : E] . $$
Böylece $[F^{S_n} : E] = 1$ olur, yani $E = F^{S_n}$ ve $[F : E] = n!$ bulunur. O zaman $\operatorname{Gal}(F/E) = S_n$ olur.

3. Bu, @thm:splf-symmetric-fundamental içindeki tekliktir. $0 \in K[t_1, \dots, t_n]$ polinomu simetriktir ve hem $0(e_1, \dots, e_n)$ hem de $q(e_1, \dots, e_n)$'ye eşittir, bu yüzden $q = 0$ olur.
:::

Madde 2, rasyonel fonksiyonlar hakkında bir önerme içerir. Her permütasyon altında değişmeyen, $t_1, \dots, t_n$'nin bir rasyonel fonksiyonu, $e_1, \dots, e_n$'nin bir rasyonel fonksiyonudur. Simetrik polinomlar üzerine temel teorem aynı şeyi polinomlar için söyler ve 3. maddenin kaynağıdır.

## Genel polinom

Madde 3, $f$'nin katsayılarının bağımsız harfler gibi davrandığını söyler. Bu yüzden katsayıları harf olan polinomun Galois grubu da aynıdır.

::: definition def:quin-general-polynomial (Genel polinom)
$K$ bir cisim olsun ve $s_1, \dots, s_n$ belirsizler olsun. $K(s_1, \dots, s_n)[x]$ içindeki
$$ g = x^n - s_1x^{n-1} + s_2x^{n-2} - \dots + (-1)^ns_n $$
polinomuna $K$ üzerinde $n$. dereceden **genel polinom** (general polynomial) denir.
:::

::: lean def:quin-general-polynomial
:::

@thm:quin-general-group içindeki 3. madde gereğince, $s_i \mapsto e_i$ ile verilen $K[s_1, \dots, s_n] \to K[e_1, \dots, e_n]$ halka dönüşümü örtendir ve çekirdeği 0'dır. Bu bir izomorfizmadır, bu yüzden $g$'yi $f$'ye gönderen bir $K(s_1, \dots, s_n) \to E$ cisim izomorfizmasına genişletilir. Parçalanma cisimlerinin tekliğine (@thm:splf-uniqueness) göre, $g$ genel polinomunun $K(s_1, \dots, s_n)$ üzerindeki Galois grubu $S_n$'dir. Kökleri $t_1, \dots, t_n$ gibi $n$ yeni elemandır ve bunların her permütasyonu bir otomorfizmadır.

$n = 2$ için bu, ikinci dereceden denklemin kök formülüdür. $\Delta = (t_1 - t_2)^2 = e_1^2 - 4e_2$ olmak üzere $E(\sqrt{\Delta})$ cismi $F$'nin tamamıdır, çünkü $t_1 = (e_1 + \sqrt\Delta)/2$'dir. $n = 3$ için $S_3$ grubu, $S_3 \supset A_3 \supset 1$ zinciriyle çözülebilirdir ve @thm:kumm-cubic bu zinciri izler.

::: pitfall pit:quin-specialize (Özelleştirmenin grubu daha küçük olabilir)
$s_i$ harflerini sayılarla değiştirmek grubu küçültebilir. Genel ikinci dereceden polinomun grubu $S_2$'dir ama $x^2 - 3x + 2 = (x - 1)(x - 2)$ polinomunun $\mathbb{Q}$ üzerindeki grubu aşikâr gruptur. Genel polinom hakkındaki bir teorem, $s_i$ harfleri cinsinden formüllerden söz eder, sayısal katsayılı her bir polinomdan değil.
:::

::: check chk:quin-general
1. $n = 3$ için $t_1^2 + t_2^2 + t_3^2$ ifadesini $e_1, e_2, e_3$ cinsinden bir polinom olarak yazın.
2. $S_3$'ün hangi alt grubu $\delta = (t_1 - t_2)(t_1 - t_3)(t_2 - t_3)$ elemanını sabit bırakır? $E(\delta)$'nın $E$ üzerindeki derecesi kaçtır?
3. @thm:quin-general-group için verilen ispat neden Galois teorisinin temel teoremi yerine Artin teoremine ihtiyaç duyar?
:::
