---
title: Notlar
source: content/A6-modules/12-jacobson-radical/notes.md
source_hash: "6f1ca4e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Jacobson, radikali 1945'te, $1$ içeren ya da içermeyen keyfî bir halka için, yarı düzenli elemanlar yoluyla tanımladı [@jacobson1945]. Tanım @exr:jrad-jacobson1945 alıştırmasındaki gibidir. $1$ içeren bir halka için bu radikal, maksimal sağ ideallerin kesişimidir ve makale sol ve sağ biçimlerin aynı olduğunu gösterir. Bu, @thm:jrad-characterizations teoreminin son kısmıdır. Daha önceki radikaller, @exr:artw-wedderburn1908 alıştırmasındaki gibi, cebirlerin ya da Artin halkalarının nilpotent idealleriydi.

Hopkins 1939'da [@hopkins1939] ve Levitzki 1940'ta [@levitzki1940], birbirinden bağımsız olarak, halka $1$ içeriyorsa tek yanlı ideallerdeki minimum koşulun maksimum koşulu gerektirdiğini gösterdi. Bu, @thm:jrad-hopkins-levitzki teoremidir. @exr:jrad-hopkins1939, $1$'in neden gerekli olduğunu gösterir.

Nakayama'nın 1951 tarihli notu [@nakayama1951], @thm:jrad-nakayama teoremini değişmeli olması gerekmeyen halkalar için ifade eder. Not, daha önceki biçimleri Krull ve Azumaya'ya atfeder. Azumaya'nın aynı yıldaki makalesi [@azumaya1951] lemmayı bu genellikte kullanır. Bazı kitaplar sonuca Krull, Azumaya ve Nakayama lemması der.

## Buradan nereye

A7, Nakayama lemmasını değişmeli yerel halkalar üzerinde sürekli kullanır. Lemma üreteç sayılarını sınırlar, yerel bir halka üzerinde sonlu üreteçli projektif modüllerin serbest olduğunu gösterir (@prop:jrad-local-free) ve yerel bir halkanın $\dim_k \mathfrak{m}/\mathfrak{m}^2$ boyutuna götürür. A8, $\operatorname{char} k$ değeri $|G|$'yi bölen $k[G]$ grup cebirlerini inceler. Orada radikal $0$ değildir ve @def:jrad-principal-indecomposable içindeki esas ayrışmaz modüller, modüler temsil teorisinin projektif modülleridir.

Mathlib'de [@mathlib2026] `Ring.jacobson R`, @def:jrad-jacobson-radical tanımıdır. Bu, maksimal sol ideallerin kesişimi olan `Module.jacobson R R` olarak tanımlanmıştır. `Ideal.jacobson I`, herhangi bir halka için $I$'yı içeren maksimal sol ideallerin kesişimidir. `Ideal.mem_jacobson_iff`, ancak ve ancak her $y$ için $zyx + z - 1 \in I$ olacak bir $z$ varsa $x \in \operatorname{jacobson}(I)$ olduğunu söyler. Bu, @thm:jrad-characterizations teoreminin 3. koşulunun bir biçimidir. `IsNilpotent.isUnit_one_sub`, herhangi bir halka için @prop:jrad-unit-criterion önermesinin 1. maddesidir. Değişmeli bir halka için `Ideal.isUnit_of_sub_one_mem_jacobson`, $r - 1 \in J(R)$ ise $r$'nin tersinir olduğunu söyler. Bu, madde 2'nin bir özel durumudur. `IsLocalRing.ringJacobson_eq_maximalIdeal`, değişmeli bir yerel halkanın `Ring.jacobson R` ideali ile maksimal ideali aynı olduğunu söyler. `IsLocalRing.jacobson_eq_maximalIdeal` aynısını, $I$ öz ideal olmak üzere `Ideal.jacobson I` için verir.

`Submodule.FG.eq_bot_of_le_jacobson_smul`, herhangi bir halka için @thm:jrad-nakayama teoreminin 1. maddesidir. `Submodule.eq_bot_of_le_smul_of_le_jacobson` ise değişmeli bir biçimdir.

`IsArtinianRing.isNilpotent_jacobson`, @thm:jrad-artinian-nilpotent teoremidir. `IsSemiprimaryRing` sınıfı, $R/J(R)$'nin yarı basit ve $J(R)$'nin nilpotent olmasını ister. `IsSemiprimaryRing.isNoetherian_iff_isArtinian`, böyle bir halka üzerindeki bir modülün ancak ve ancak Artin ise Noether olduğunu söyler. `IsArtinianRing.tfae` ise sol Artin bir halka üzerinde bunun, modülün sonlu üreteçli olmasıyla ya da sonlu uzunluklu olmasıyla aynı olduğunu ekler. Bu, @thm:jrad-hopkins-levitzki teoremidir ve bir örnek son kısmı, yani $R$'nin sol Noether olduğunu çıkarır. `IsArtinianRing.isSemisimpleRing_iff_jacobson`, sol Artin bir halkanın ancak ve ancak $J(R) = 0$ ise yarı basit olduğunu söyler. Bu, @thm:jrad-semisimple-quotient ile uyuşur.

Çekirdeği nilpotent elemanlardan oluşan bir $f$ halka dönüşümü için `exists_isIdempotentElem_eq_of_ker_isNilpotent`, görüntünün bir idempotentini kaldırır. Bu, @thm:jrad-lifting-idempotents teoremindeki gibidir. `OrthogonalIdempotents.lift_of_isNilpotent_ker`, ortogonal idempotentlerin sonlu bir ailesini kaldırır. `CompleteOrthogonalIdempotents.lift_of_isNilpotent_ker`, @prop:jrad-lift-orthogonal önermesidir ve `existsUnique_isIdempotentElem_eq_of_ker_isNilpotent`, @exr:jrad-lift-conjugate alıştırmasının 1. maddesidir. Mathlib'de bulunmayanlar şunlardır: değişmeli olması gerekmeyen halkalar üzerinde @prop:jrad-minimal-generators, @prop:jrad-finite-dimensional içindeki iz testi, $a \mapsto 3a^2 - 2a^3$ adımının kendisi ve @prop:jrad-pim-simple.

## Başka kitaplar

[@lam2001], radikali Bölüm 2'de birçok örnekle ele alır ve idempotentlerin kaldırılmasını Bölüm 7'de işler. [@andersonfuller1992], halkaların ve modüllerin radikalini işler ve idempotentlerin kaldırılabildiği halkalar üzerinde esas ayrışmaz modüllerin teorisini kurar.
