---
title: Lusin teoremi
source: content/N6-measure/04-measurable-functions/06-mfn-lusin.md
source_hash: "6c295d9b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ölçülebilir bir fonksiyon her noktada süreksiz olabilir. Lusin teoremi, böyle bir fonksiyonun yine de tümleyeni küçük ölçülü olan kapalı bir küme üzerinde sürekli olduğunu söyler. Bu, Egorov teoreminden sonra, ölçülebilir fonksiyonların neredeyse iyi davrandığını söyleyen ikinci iddiadır.

## Çözümlü bir örnek

Dirichlet fonksiyonu $\mathbf{1}_{\mathbb{Q}}$, $\mathbb{R}$'nin her noktasında süreksizdir. Rasyonel sayıları $q_1, q_2, \dots$ diye sıralayın, $\varepsilon > 0$ seçin ve $U = \bigcup_k (q_k - \varepsilon 2^{-k-1}, q_k + \varepsilon 2^{-k-1})$ olsun. Bu açık küme $\mathbb{Q}$'yu içerir ve $m(U) \le \sum_k \varepsilon 2^{-k} = \varepsilon$ olur. $F = \mathbb{R} \setminus U$ kümesi kapalıdır ve hiçbir rasyonel sayı içermez, dolayısıyla $F$ üzerinde $\mathbf{1}_{\mathbb{Q}} = 0$ olur. $\mathbf{1}_{\mathbb{Q}}$'nun $F$ üzerindeki kısıtlaması sabit $0$ fonksiyonudur, yani $F$ üzerinde sürekli bir fonksiyondur.

Kısıtlama, $F$ üzerinde bir fonksiyon olarak süreklidir. Bu, $\mathbf{1}_{\mathbb{Q}}$'yu $F$'nin noktalarında sürekli yapmaz, çünkü $F$'nin her noktasının yakınında $U$ içinde rasyonel sayılar vardır.

@fig:mfn-lusin, iki sıçraması olan bir fonksiyon için teoremi gösteriyor. Sıçramaların çevresindeki küçük açık aralıkları çıkarın. Geriye kalan kapalı kümede fonksiyon süreklidir ve $[0, 1]$ üzerinde tanımlı sürekli bir fonksiyon orada onunla çakışır.

::: figure fig:mfn-lusin {fig=n6-mfn-lusin width=0.8}
$[0, 1]$ üzerinde $f = \frac12 \mathbf{1}_{[1/3, 2/3)} + \mathbf{1}_{[2/3, 1]}$ basamak fonksiyonu ve sıçramalarının çevresinde uzunluğu $0.06$ olan, gölgeli küçük açık aralıklar. Geriye kalan $F$ kapalı kümesi üzerinde $f$ süreklidir ve kalın çizilmiştir. Kesikli çizgili $g$ fonksiyonu $[0, 1]$ üzerinde süreklidir, $F$ üzerinde $f$'ye eşittir ve iki boşluk boyunca doğrusaldır.
:::

## Teorem

::: theorem thm:mfn-lusin (Lusin)
$f : \mathbb{R} \to \mathbb{R}$ Lebesgue ölçülebilir olsun ve $\varepsilon > 0$ verilsin. $m(\mathbb{R} \setminus F) < \varepsilon$ olacak biçimde kapalı bir $F \subseteq \mathbb{R}$ kümesi vardır ve $f$'nin $F$ üzerindeki kısıtlaması süreklidir. Ayrıca $F$ üzerinde $g = f$ olan sürekli bir $g : \mathbb{R} \to \mathbb{R}$ fonksiyonu da vardır.
:::

::: proof
Adım 1: basit fonksiyonlar. $f = \sum_{i=1}^k a_i \mathbf{1}_{A_i}$ standart biçimde olsun. @thm:omeas-regularity teoreminin 4. ifadesi gereğince $m(A_i \setminus F_i) < \varepsilon / k$ olacak biçimde kapalı $F_i \subseteq A_i$ kümeleri vardır. $F = F_1 \cup \dots \cup F_k$ olsun, bu kapalı bir kümedir. Tümleyeni $A_i \setminus F_i$ kümelerinin birleşimidir, dolayısıyla $m(\mathbb{R} \setminus F) < \varepsilon$ olur. $F_i$ kümeleri ayrık ve kapalıdır. Bu yüzden her $F_i$, $F$ içinde açıktır, çünkü onun $F$ içindeki tümleyeni $\bigcup_{j \ne i} F_j$ kapalı kümesidir. $f$ her $F_i$ üzerinde sabittir, dolayısıyla $f$, $F$ üzerinde süreklidir.

Adım 2: kısıtlama. $h = \arctan \circ f$ olsun. Bu, değerleri $(-\frac{\pi}{2}, \frac{\pi}{2})$ içinde olan ölçülebilir bir fonksiyondur. @thm:mfn-simple-approx teoremini, $\pi$ ile sınırlı olan $h + \frac{\pi}{2}$ fonksiyonuna uygulayın. Bu, $\mathbb{R}$ üzerinde $\psi_n \to h$ düzgün olacak biçimde basit $\psi_n$ fonksiyonları verir. Adım 1 gereğince, üzerinde $\psi_n$'nin sürekli olduğu ve $m(\mathbb{R} \setminus G_n) < \varepsilon 2^{-n}$ olan kapalı $G_n$ kümeleri vardır. $F = \bigcap_n G_n$ olsun. Bu, $m(\mathbb{R} \setminus F) < \sum_n \varepsilon 2^{-n} = \varepsilon$ olan kapalı bir kümedir. $F$ üzerinde her $\psi_n$ süreklidir ve $\psi_n \to h$ düzgündür. Sürekli fonksiyonların düzgün limiti süreklidir, dolayısıyla $h$ ve $f = \tan \circ h$ de $F$ üzerinde süreklidir.

Adım 3: genişletme. Gerçek doğru bir metrik uzaydır, dolayısıyla normaldir ve $F$ kapalıdır. @thm:ury-tietze-unbounded gereğince sürekli $f|_F$ fonksiyonunun sürekli bir $g : \mathbb{R} \to \mathbb{R}$ genişlemesi vardır.
:::

$\mathbb{R}$ üzerinde 3. adım genel bir teorem gerektirmez. $F$'nin tümleyeni sayılabilir çoklukta ayrık açık aralığın birleşimidir ve sınırlı her aralığın uçlarındaki $f$ değerlerini, @fig:mfn-lusin içindeki gibi bir doğruyla birleştirebiliriz. Sınırsız bir aralıkta sabit bir fonksiyon kullanırız. Aynı ispat $\mathbb{R}^n$ üzerinde de işler, yeter ki oradaki Lebesgue ölçüsü @thm:omeas-regularity teoremindeki düzenliliğe sahip olsun.

Lusin teoremi Egorov teoremiyle birlikte J. E. Littlewood'un ifade ettiği üç ilkeyi verir: her ölçülebilir küme neredeyse sonlu sayıda aralığın birleşimidir (Bölüm 3), her ölçülebilir fonksiyon neredeyse süreklidir ve ölçülebilir fonksiyonların her yakınsak dizisi neredeyse düzgün yakınsaktır.

::: check chk:mfn-lusin
1. $\mathbb{R}$ üzerinde $f = \mathbf{1}_{[0, 1]}$ olsun. Üzerinde $f$'nin sürekli olduğu ve $m(\mathbb{R} \setminus F) < 0.01$ olan kapalı bir $F$ kümesi ile $F$ üzerinde $g = f$ olan sürekli bir $g$ bulun.
2. Teoremde $m(\mathbb{R} \setminus F) = 0$ isteyebilir miyiz? $f = \mathbf{1}_{[0, \infty)}$ fonksiyonuna bakın.
:::
