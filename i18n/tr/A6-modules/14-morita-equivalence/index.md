---
title: Morita denkliği
source: content/A6-modules/14-morita-equivalence/index.md
source_hash: "e687b640"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$M_2(k)$ üzerindeki bir modül, matrislerle hareket ettirilen $k$ üzerindeki bir vektör çiftidir. $k$ üzerindeki bir modül ise bir vektör uzayıdır. İki modül kategorisi birbirine benzer görünür: alt modüller, basit modüller ve projektif modüller birbirine karşılık gelir, serbest modüller ise karşılık gelmez (@fig:mrt-opening). Modül kategorileri aynı olan halkalara Morita denk halkalar denir. Morita teoremi bunların hepsini tek bir modülden, bir proüreteçten bulur.

::: figure fig:mrt-opening {fig=a6-mrt-opening width=0.85}
$k$ üzerindeki modüller ile $M_2(k)$ üzerindeki modüller arasındaki denklik. Bir $M$ vektör uzayı $M^2$ sütun modülüne gider, bir $N$ modülü ise $E_{11}N$'ye geri döner. Satırlar $k$, $k^2$ ve $k^3$'ü, görüntülerinin boyutlarıyla birlikte, yani $2$, $4$ ve $6$ ile gösterir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $M_n(R)$ üzerindeki her modülü bir $R$-modülü $M$ için $M^n$ olarak yazmak ve alt modüllerini eşleştirmek;
- bir denkliğin modüllerin hangi özelliklerini koruduğuna karar vermek ve serbestliğin bunlardan biri olmadığını göstermek;
- proüreteçleri, tam idempotentleri ve $eRe$ köşe halkalarını bulmak;
- bir proüreteç için Morita teoremini ispatlamak ve bir yarı basit halkaya Morita denk olan halkaları listelemek;
- merkezin ve ideallerin Morita değişmezi olduğunu göstermek ve sol Artin halkasının temel halkasını bulmak.

## Ön koşullar

Bölüm 1'den idempotentleri, çift modülleri ve endomorfizma halkalarını (@thm:lmod-end-of-r, @thm:lmod-end-free, @def:lmod-bimodule), Bölüm 2'den beş lemmasını (@thm:exsq-five) bilmeniz gerekir. Bölüm 3'ten [[projective-module|projektif modülleri]] (@prop:proj-columns), Bölüm 5 ve 6'dan [[tensor-product-modules|tensör çarpımlarını]] ve [[tensor-hom-adjunction|tensör-Hom eşlenikliğini]] (@thm:tnsm-right-exact, @thm:hadj-adjunction) bilmeniz gerekir. Bölüm 9'dan 13'e kadar olan bölümlerden @thm:flen-krull-schmidt, @thm:ssm-end-isotypic, @thm:artw-matrix-simple, @def:jrad-principal-indecomposable ve @def:csa-brauer-equivalence gerekir. F6'dan funktörleri ve doğal izomorfizmaları (@def:eqv-equivalence) bilmeniz gerekir.
