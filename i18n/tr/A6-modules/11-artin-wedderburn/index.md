---
title: Artin halkaları ve Artin-Wedderburn teoremi
source: content/A6-modules/11-artin-wedderburn/index.md
source_hash: "799ff144"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{C}[S_3]$ grup cebirinin boyutu $6$'dır. Her $x$ elemanı, $\mathbb{C}[S_3]$ üzerinde soldan çarpma ile etki eder. Uygun bir tabanda bu etkinin matrisi, boyutları $1$, $1$, $2$ ve $2$ olan bloklara ayrılır (@fig:artw-opening). Boyutu $2$ olan iki blok birbirine eşittir. Yani iki sayıyı ve bir $2 \times 2$ matrisi bilirseniz $x$'i bilirsiniz ve $\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$ olur. Boyutlar $6 = 1^2 + 1^2 + 2^2$ olarak toplanır. Bu bölüm, her yarı basit halkanın bu biçimde olduğunu ispatlar: yarı basit halka, bölme halkaları üzerindeki matris halkalarının sonlu bir çarpımıdır. Bu, Artin-Wedderburn teoremidir. Teorem, Bölüm 10'daki yarı basit halkaları matrisler kadar somut hâle getirir.

::: figure fig:artw-opening {fig=a6-artw-opening width=0.9}
$x \in \mathbb{C}[S_3]$ ile soldan çarpmanın matrisi, üç merkezî idempotent eleman için uyarlanmış bir tabanda. Bloklar $\varepsilon(x)$, $\operatorname{sgn}(x)$ ve $2 \times 2$ matrisi $\rho(x)$'in iki kopyasıdır. Diğer bütün elemanlar $0$'dır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir matris halkasının sol ve iki yanlı ideallerini bulmak ve bir halkanın basit olup olmadığına karar vermek;
- basit bir sol Artin halkasının bir bölme halkası üzerinde matris halkası olduğunu iki yolla ispatlamak;
- bir yarı basit halkayı matris halkalarının çarpımı olarak yazmak ve basit modüllerini okumak;
- bir sol Artin halkasının yarı basit olup olmadığına, nilpotent sol ideallerinden karar vermek;
- $\mathbb{Q}[C_n]$, $\mathbb{R}[C_n]$, $\mathbb{C}[S_3]$ ve $\mathbb{R}[Q_8]$ halkalarını elle ayrıştırmak ve $|G| = \sum n_i^2$ eşitliğini kullanmak;
- $k[x]/(f)$ gibi değişmeli bir yarı basit halkayı cisimlerin çarpımı olarak yazmak.

## Ön koşullar

Bölüm 10'daki yarı basit modülleri ve halkaları bilmeniz gerekir: [[simple-module|basit modüller]] ve Schur lemması (@def:ssm-simple-module, @thm:ssm-schur), yarı basit bir modülün endomorfizmaları (@thm:ssm-end-isotypic) ve [[semisimple-ring|yarı basit halkalar]] (@def:ssm-semisimple-ring, @cor:ssm-ring-finite). Ayrıca Bölüm 9'daki [[artinian-module|Artin modüllerini]] ve Artin halkalarını (@def:flen-artinian-module, @def:flen-left-artinian), Bölüm 1'deki [[opposite-ring|karşıt halkayı]] ve @thm:lmod-end-of-r teoremini bilmeniz gerekir. Örneklerde [[group-algebra|grup cebirleri]] (@def:lmod-group-algebra), [[weyl-algebra|Weyl cebiri]] (@def:lmod-weyl-algebra), [[quaternion-group|kuaterniyon grubu]] (@def:cos-quaternion), [[conjugacy-class|eşlenik sınıfları]] (@def:act-conjugacy-class) ve Çin kalan teoremi (@thm:rcrt-crt) kullanılır.
