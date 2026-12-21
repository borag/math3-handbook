---
title: Jacobson radikali ve Nakayama lemması
source: content/A6-modules/12-jacobson-radical/index.md
source_hash: "82240127"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $k$ cismi üzerindeki üst üçgensel $3 \times 3$ matrislerin $T_3(k)$ halkası Artin halkasıdır ve yarı basit değildir. Bu halkanın kesin üst üçgensel matrisleri, $J^3 = 0$ olan iki yanlı bir $J$ idealini oluşturur. $J$'yi çıkarırsak geriye köşegen kalır: $T_3(k)/J \cong k \times k \times k$, yani yarı basit bir halka (@fig:jrad-opening). Demek ki $T_3(k)$, üstünde nilpotent bir katman bulunan yarı basit bir halkadır. Bu bölüm, her $R$ halkasının böyle bir ideali olduğunu gösterir: Jacobson radikali $J(R)$. Bu, $R$'nin her basit modülün görmezden geldiği kısmıdır. Sol Artin halkası için $J(R)$ nilpotenttir ve $R/J(R)$ yarı basittir, bu yüzden bölüm halkasını Bölüm 11 anlatır.

::: figure fig:jrad-opening {fig=a6-jrad-opening width=0.85}
Solda: $T_3(k)$'nin bir matrisi. Köşegenin üstündeki, vurgu renginde gösterilen üç eleman radikal $J$'yi oluşturur. Sağda: $T_3(k)/J$ bölümü üç köşegen elemanı korur ve $k \times k \times k$ çarpımıdır.
:::

Radikal, Nakayama lemmasını da verir: $J(R) M = M$ olan sonlu üreteçli bir $M$ modülü $0$'dır. Bu kısa bir ifadedir ve pek çok kullanımı vardır. $M/J(R)M$'nin üreteçleri $M$'nin üreteçlerine kaldırılır ve yerel bir halka üzerinde minimal üreteç kümelerinin hepsi aynı büyüklüktedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Z}/n$'nin, yerel halkaların, $T_n(k)$'nin ve $\mathbb{F}_p[C_n]$ grup cebirlerinin Jacobson radikalini hesaplamak;
- $1 - rx$'in tersinir olduğu testiyle bir elemanın $J(R)$ içinde olup olmadığına karar vermek;
- Nakayama lemmasını ispatlamak ve kullanmak, yerel bir halka üzerinde minimal üreteç kümeleri bulmak;
- sol Artin halkasının radikalinin nilpotent olduğunu ve bölümünün yarı basit olduğunu, ayrıca sol Artin halkasının sol Noether halkası olduğunu göstermek;
- $a \mapsto 3a^2 - 2a^3$ adımıyla idempotentleri nilpotent bir ideal modülünde kaldırmak ve küçük bir cebirin esas ayrışmaz modüllerini bulmak.

## Ön koşullar

Bölüm 10'dan [[simple-module|basit modüller]] (@def:ssm-simple-module, @prop:ssm-simple-cyclic, @cor:ssm-simple-quotient) ve [[semisimple-ring|yarı basit halkalar]] (@def:ssm-semisimple-ring, @thm:ssm-ring-modules) ile Bölüm 11'den @thm:artw-no-nilpotent ölçütü gerekir. Bölüm 9'dan [[artinian-module|Artin modülleri]] ve halkaları (@def:flen-artinian-module, @def:flen-left-artinian), uzunluk (@def:flen-length, @thm:flen-finite-length) ve [[local-ring|yerel halkalar]] (@def:flen-local-ring, @prop:flen-local-ideal) gerekir. Kısım 12.3, [[projective-module|projektif modülleri]] (@def:proj-projective, @thm:proj-equivalent) kullanır. A4'ten [[maximal-ideal|maksimal idealler]] (@def:rquo-maximal-ideal), [[nilpotent-element|nilpotent elemanlar]] ve [[idempotent-element|idempotentler]] (@def:rng-nilpotent, @def:rng-idempotent) ile Çin kalan teoremi (@thm:rcrt-crt) gerekir.
