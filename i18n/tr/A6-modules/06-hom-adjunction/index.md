---
title: Hom ve tensör-Hom eşlenikliği
source: content/A6-modules/06-hom-adjunction/index.md
source_hash: "96afc53b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5, $M \otimes_R N$ modülünü kurdu. Bu modülde dengeli dönüşümler doğrusal olur. Bu bölümde iki modülden bir modül elde etmenin diğer temel yolunu inceleriz: $\operatorname{Hom}_R(M, N)$ homomorfizma grubunu. Bu grubu hesaplamak çoğu zaman kolaydır: $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/4, \mathbb{Z}/6)$ grubunun iki elemanı vardır, $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z})$ grubunun ise tek bir elemanı vardır. İki yapıyı tek bir kural birbirine bağlar: $M \otimes_R N$ modülünden çıkan bir dönüşüm, $N$'den $\operatorname{Hom}(M, P)$ içine giden bir dönüşümle aynı şeydir. Bu kural, indüklenmiş modüller için Frobenius karşılıklılığını ve tensör çarpımının sağdan tam olduğunun ikinci bir ispatını verir. Devirli modüller arasındaki dönüşüm grupları, $XA = BX$ koşulunu sağlayan $X$ matrislerinin uzayının boyutu için bir formül verir. @fig:hadj-opening kuralı genel olarak ve $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ için gösteriyor.

::: figure fig:hadj-opening {fig=a6-hadj-opening width=0.95}
Tensör-Hom eşlenikliği. (a) $M \otimes_R N$ modülünden çıkan bir $f$ homomorfizması ile $N$'den $\operatorname{Hom}_S(M, P)$ içine giden $\Phi(f)$ dönüşümü birbirini belirler: $\Phi(f)(n)$, $m \mapsto f(m \otimes n)$ dönüşümüdür. (b) $\mathbb{Z}$ üzerinde $M = \mathbb{Z}/4$, $N = \mathbb{Z}/6$ ve $P = \mathbb{Q}/\mathbb{Z}$ durumu. İki dönüşüm grubu da $\mathbb{Z}/2$'dir ve sıfırdan farklı $a \otimes b \mapsto ab/2$ dönüşümü $b \mapsto (a \mapsto ab/2)$ dönüşümüne gider.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\operatorname{Hom}_R(R/I, N)$ grubunu, sonlu üreteçli değişmeli gruplar arasındaki homomorfizma gruplarını ve toplamlardan çıkan ve çarpımlara giren dönüşümleri hesaplamak;
- $\operatorname{Hom}(M, -)$ ve $\operatorname{Hom}(-, N)$ funktörlerini bir tam diziye uygulamak, tamlığın nerede bozulabileceğini söylemek ve projektifliği $\operatorname{Hom}$ ile test etmek;
- dual modülleri hesaplamak, $M \to M^{**}$ dönüşümünü bulmak ve sonlu üreteçli projektif bir $M$ için $M^* \otimes N$ modülünü $\operatorname{Hom}(M, N)$ ile özdeşleştirmek;
- tensör-Hom eşlenikliğini ve skalerlerin genişletilmesi durumunu ifade etmek, ispatlamak ve kullanmak;
- bir indüklenmiş modül kurmak ve Frobenius karşılıklılığını kullanmak;
- $XA = BX$ koşulunu sağlayan $X$ matrislerinin uzayının boyutunu değişmez çarpanlardan, elle ve bölümün programıyla bulmak.

## Ön koşullar

Bölüm 5'ten [[tensor-product-modules|modüllerin tensör çarpımı]]na, evrensel özelliğine ve kurallarına (@def:tnsm-tensor-product, @thm:tnsm-universal, @prop:tnsm-bimodule, @prop:tnsm-unit, @prop:tnsm-direct-sums, @thm:tnsm-right-exact) ve [[extension-of-scalars|skalerlerin genişletilmesi]]ne (@def:tnsm-extension-of-scalars) ihtiyacınız var. Bölüm 3'ten [[projective-module|projektif modüller]] (@def:proj-projective, @thm:proj-equivalent), Bölüm 1 ve 2'den [[bimodule|çift modüller]], grup cebirleri ve tam diziler (@def:lmod-bimodule, @def:lmod-group-algebra, @ex:exsq-two) gerekir. A4'ten $\operatorname{Hom}_R(M, N)$ modülünü (@prop:modh-hom-module, @prop:modh-hom-from-r, @prop:modh-hom-cyclic), direkt toplamları (@def:modh-direct-sum) ve değişmez çarpanlarıyla birlikte [[module-of-operator|operatörün modülü]]nü (@def:canf-module-of-operator, @thm:canf-rational) bilmeniz gerekir. A2'den [[dual-space|dual uzay]]ı ve ikinci duali (@def:dual-space, @def:dual-basis, @thm:dual-double-dual) ile @thm:tp-hom ve @cor:tp-sylvester sonuçlarını bilmeniz gerekir.
