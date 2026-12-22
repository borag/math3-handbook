---
title: "Notlar"
source: content/G5-algebraic-topology/10-cup-products/notes.md
source_hash: "b2b4db36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Künneth, manifoldların bir çarpımının Betti sayılarını 1923'te [@kunneth1923], burulmasını 1924'te [@kunneth1924] hesapladı; bu, @thm:cup-kunneth teoreminin homoloji biçimidir. Kohomoloji üzerindeki çarpım ancak kohomolojinin kendisinden sonra geldi. Alexander kohomolojiyi 1936'da [@alexander1936], bağlantılılık halkası dediği bir kozincir çarpımıyla birlikte tanımladı. Whitney'nin 1938 tarihli makalesi [@whitney1938b] ön yüzler ve arka yüzlerle @eq:cup-cup formülünü, kap çarpımını ve kup çarpımı adını verdi.

Hopf, $S^3 \to S^2$ dönüşümlerinin değişmezini 1931'de [@hopf1931], iki noktanın ters görüntülerinin bağlanma sayısı olarak tanımladı. Kendi dönüşümünün değişmezinin $1$ olduğunu gösterdi; bu, farklı boyutlu küreler arasında sıfıra homotop olmayan ilk dönüşümdür. $C_f$'deki kup karesiyle verilen tanım, kup çarpımlarından sonra geldi. Borsuk antipodal noktalar hakkındaki teoremi 1933'te [@borsuk1933], onu Ulam'ın tahmin ettiğine dair bir açıklamayla ispatladı. Stone ve Tukey, jambonlu sandviç teoremini bütün boyutlarda ölçüler için 1942'de ispatladı [@stonetukey1942].

## Buradan nereye

Bölüm 11 kup çarpımını @exr:cup-whitney1938b alıştırmasındaki kap çarpımıyla eşleştirir ve Poincaré dualitesini ispatlar. Orada, kapalı ve yönlendirilebilir bir manifoldun $H^k \times H^{n-k} \to H^n$ çarpımı, @prop:cup-surfaces önermesinin $M_g$ için gösterdiği gibi, mükemmel bir eşleşmedir ve kup çarpımı @fig:cup-intersection içindeki çevrimlerin kesişimi olur. Pürüzsüz bir manifold üzerinde, diferansiyel formların kama çarpımı gerçek katsayılı kup çarpımını indükler [@bott1982].

Mathlib'de [@mathlib2026] @prop:cup-tn önermesindeki dış cebir `ExteriorAlgebra`'dır ve $\alpha_i^2 = 0$ kuralı, @exr:cup-lean-square alıştırmasının kullandığı `ExteriorAlgebra.ι_sq_zero`'dur. $H^*(X; R)$'nin derecelendirmesi, bir halkanın bir iç direkt toplam ayrışımı olan `GradedAlgebra`'ya uyar. Bu sınıf hiçbir işaret kuralı taşımaz, dolayısıyla dereceli değişmelilik ayrıca ifade edilmelidir. Tekil kohomoloji ve kup çarpımı, Künneth formülü ve projektif uzaylar, antipodal dönüşümler ve Hopf değişmezi hakkındaki teoremler henüz Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 3.2] kup çarpımını bu bölümün yaptığı gibi ele alır ve Künneth formülünü ve onun Tor'lu biçimini Kısım 3.B'sinde ispatlar. Kısım 4.B'si Hopf değişmezini ele alır. Massey [@massey1991] çarpımları hücresel zincirlerle tanımlar; kitabında yüzeyler ve projektif uzaylar üzerinde birçok hesap vardır. Bott ve Tu [@bott1982] halkayı diferansiyel formlardan kurar; orada çarpımlar A2'nin kama çarpımlarıdır.
