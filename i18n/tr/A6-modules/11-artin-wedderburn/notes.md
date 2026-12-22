---
title: Notlar
source: content/A6-modules/11-artin-wedderburn/notes.md
source_hash: "69193d6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Molien 1893'te $\mathbb{C}$ üzerinde sonlu boyutlu hiperkarmaşık sayı sistemlerini inceledi [@molien1893]. Basit bir sistemin, yani has homomorf görüntüsü olmayan bir sistemin, tam matris cebiri olduğunu gösterdi. Cartan 1898'de aynı sonuçlara başka yöntemlerle ulaştı ve gerçek durumu da ele aldı [@cartan1898]. $\mathbb{C}$ üzerinde bu, @cor:artw-closed sonucudur.

Wedderburn 1908'de, herhangi bir cisim üzerinde sonlu boyutlu bir cebirin en büyük bir nilpotent ideale sahip olduğunu ispatladı. Bu, @exr:artw-wedderburn1908 alıştırmasındaki durumdur. Bölüm cebiri basit cebirlerin çarpımıdır ve her basit cebir, bir bölme cebiri üzerinde bir matris cebiridir [@wedderburn1908]. Artin 1927'de sonlu boyut koşulunun yerine sol idealler üzerindeki iki zincir koşulunu koydu [@artin1927]. Bu adım, halkalar için @thm:artw-wedderburn ve @thm:artw-artin-wedderburn sonuçlarını verdi. Hopkins 1939'da azalan zincir koşulunun artan zincir koşulunu gerektirdiğini gösterdi [@hopkins1939]. Bu yüzden minimum koşulu yeterlidir. @lem:artw-brauer içindeki idempotent eleman kullanan ispat Brauer'i izler. Rieffel 1965'te @prop:artw-rieffel için kısa ispatı verdi [@rieffel1965].

## Buradan nereye

Bölüm 12, Jacobson radikali $J(R)$'yi tanıtır. Sol Artin halkası için bu, en büyük nilpotent idealdir ve $R/J(R)$ yarı basit halkadır. Bu, @exr:artw-wedderburn1908 alıştırmasını genişletir. A8, her sonlu grup için Maschke teoremini ispatlar ve $\mathbb{C}[G]$'nin $M_{n_i}(\mathbb{C})$ çarpanlarını karakterlerle inceler. Orada @thm:artw-sum-of-squares sonucu $|G| = \sum \chi_i(1)^2$ olur.

Mathlib'de [@mathlib2026] `IsSimpleRing`, @def:artw-simple-ring tanımıdır. `IsSimpleRing.matrix` örneği ile `DivisionRing.isSimpleRing`, @thm:artw-matrix-simple teoreminin ilk iddiasını verir. `TwoSidedIdeal.orderIsoMatrix`, @prop:artw-matrix-ideals önermesidir. `IsSimpleRing.tfae` ve `IsSimpleRing.isSemisimpleRing_iff_isArtinianRing`, bir basit halkanın ancak ve ancak Artin halkası ise yarı basit olduğunu gösterir. `IsSimpleRing.exists_ringEquiv_matrix_divisionRing` ve `IsSimpleRing.exists_ringEquiv_matrix_end_mulOpposite`, @thm:artw-wedderburn teoremidir. `IsSemisimpleRing.exists_ringEquiv_pi_matrix_divisionRing`, `IsSemisimpleRing.exists_algEquiv_pi_matrix_divisionRing` ve `isSemisimpleRing_iff_pi_matrix_divisionRing`, @thm:artw-artin-wedderburn teoremidir. `IsSemisimpleRing.exists_algEquiv_pi_matrix_of_isAlgClosed` ise @cor:artw-closed sonucudur. `IsArtinianRing.isSemisimpleRing_of_isReduced`, @thm:artw-commutative teoreminin 2. maddesini verir. `IsArtinianRing.equivPi`, indirgenmiş değişmeli bir Artin halkasını $R/\mathfrak{m}$ kalan cisimlerinin çarpımı olarak yazar. `IsArtinianRing.isSemisimpleRing_iff_jacobson`, @thm:artw-no-nilpotent teoreminin radikalli bir biçimidir. Rieffel teoremi, Brauer lemması, Weyl cebiri, @thm:artw-sum-of-squares ve nilpotent sol idealler biçimindeki @thm:artw-no-nilpotent Mathlib'de yoktur.

## Başka kitaplar

[@lam2001], Wedderburn ve Artin-Wedderburn teoremlerini Kısım 3'te, Brauer lemması ve birçok örnekle birlikte ispatlar. [@andersonfuller1992], teoremi modül yöntemleriyle, kaide ve yarı basit modüllerin endomorfizma halkalarıyla ele alır.
