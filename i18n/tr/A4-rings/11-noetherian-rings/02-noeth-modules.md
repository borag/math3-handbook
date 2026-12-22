---
title: Noether modülleri
source: content/A4-rings/11-noetherian-rings/02-noeth-modules.md
source_hash: "74147113"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Alt modüller, bölüm modülleri ve genişlemeler

Zincir koşulu alt modüllere ve bölüm modüllerine geçer, onlardan geri de gelir.

::: proposition prop:noeth-module-extension (Alt modüller, bölüm modülleri ve genişlemeler)
$N$, bir $R$-modülü $M$'nin alt modülü olsun. O zaman $M$ ancak ve ancak $N$ ile $M/N$ Noether modülü ise Noether modülüdür.
:::

::: proof
$M$'nin Noether modülü olduğunu varsayın. $N$'nin alt modüllerinden oluşan bir zincir, $M$'nin alt modüllerinden oluşan bir zincirdir, bu yüzden durur. Karşılık teoremine (@thm:modh-isomorphism-theorems) göre $M/N$'nin alt modülleri, $M$'nin $L \supseteq N$ koşulunu sağlayan alt modülleri $L$ için $L/N$ bölüm modülleridir ve bu karşılık kapsamaları korur. Böylece $M/N$'nin alt modüllerinden oluşan bir zincir, $M$'nin alt modüllerinden oluşan bir zincirden gelir ve durur.

$N$ ile $M/N$'nin Noether modülü olduğunu varsayın ve $L_1 \subseteq L_2 \subseteq \cdots$, $M$'nin alt modüllerinden oluşan bir zincir olsun. $N$ içindeki $L_k \cap N$ zinciri ile $M/N$ içindeki $(L_k + N)/N$ zinciri durur. Bu yüzden öyle bir $n$ vardır ki $m \geq n$ için
$$ L_m \cap N = L_n \cap N \quad \text{ve} \quad L_m + N = L_n + N . $$
$L_m = L_n$ olduğunu gösterelim. $x \in L_m$ olsun. $x \in L_m + N = L_n + N$ olduğundan $x = y + z$ yazabiliriz, burada $y \in L_n$ ve $z \in N$ olur. $L_n \subseteq L_m$ olduğundan $z = x - y$ elemanı $L_m$ içindedir. Böylece $z \in L_m \cap N = L_n \cap N$ olur ve $x = y + z \in L_n$ bulunur. Yani $m \geq n$ için $L_m = L_n$ olur.
:::

::: lean prop:noeth-module-extension
:::

Son adım, yeniden kullanacağımız küçük bir olguyu ispatlar: $L \subseteq L'$ alt modüllerinin $N$ ile kesişimleri aynıysa ve $N$ ile toplamları aynıysa, $L = L'$ olur.

::: corollary cor:noeth-direct-sum (Sonlu direkt toplamlar)
Noether modüllerinin $M_1 \oplus \dots \oplus M_n$ direkt toplamı bir Noether modülüdür. $R$ bir Noether halkasıysa $R^n$ bir Noether modülüdür.
:::

::: proof
$n = 2$ için $M_1$, $M_1 \oplus M_2$ modülünün bir alt modülüdür ve bölüm modülü $M_2$'dir; @prop:noeth-module-extension uygulanır. Gerisi $n$ üzerinden tümevarımla gelir.
:::

::: lean cor:noeth-direct-sum
:::

::: proposition prop:noeth-fg-module (Bir Noether halkası üzerinde sonlu üreteçli modüller)
$R$ bir Noether halkası olsun. Her sonlu üreteçli $R$-modülü bir Noether modülüdür. Dolayısıyla sonlu üreteçli bir $R$-modülünün her alt modülü sonlu üreteçlidir.
:::

::: proof
$M$, $n$ elemanla üretiliyorsa $M$, $R^n$'nin bir bölüm modülüdür (@prop:modh-quotient-of-free). $R^n$ modülü @cor:noeth-direct-sum gereğince Noether modülüdür ve onun bölüm modülü $M$ de @prop:noeth-module-extension gereğince Noether modülüdür.
:::

::: lean prop:noeth-fg-module
:::

Böylece bir Noether halkası üzerinde her sonlu üreteçli modülün, @def:modh-presentation anlamında, sütun sayısı sonlu bir matrisle sunumu vardır. Bağıntılar modülü $R^n$'nin bir alt modülüdür ve sonlu üreteçlidir. $\mathbb{Z}$ üzerinde bu, Bölüm 9'un kullandığı olgudur. Bölüm 8'deki @exr:modh-not-finitely-generated alıştırması, bu olgunun geçerli olmadığı bir halkayı gösterir.

::: example ex:noeth-q-not-noetherian (Noether modülü olmayan modüller)
$\mathbb{Z}$-modülü $\mathbb{Q}$ bir Noether modülü değildir. Şu zincir
$$ \mathbb{Z} \subsetneq \tfrac12 \mathbb{Z} \subsetneq \tfrac14 \mathbb{Z} \subsetneq \tfrac18 \mathbb{Z} \subsetneq \cdots $$
hiç durmaz. Demek ki bir Noether halkası üzerindeki bir modülün Noether modülü olması gerekmez; @prop:noeth-fg-module sonlu üreteçliliği gerektirir. $\mathbb{Z}$ bir Noether alt modülüdür ve $\mathbb{Q}/\mathbb{Z}$ bölüm modülü görüntülerden oluşan zinciri içerir, bu yüzden $\mathbb{Q}/\mathbb{Z}$ de bir Noether modülü değildir.
:::

## Bölüm halkaları

::: proposition prop:noeth-quotient (Bir Noether halkasının bölüm halkaları)
$R$ bir Noether halkası ve $I$ bir ideal olsun. O zaman $R/I$ bir Noether halkasıdır. $\varphi: R \to S$ örten bir halka homomorfizmasıysa $S$ bir Noether halkasıdır.
:::

::: proof
Halkalar için karşılık teoremine (@thm:rquo-correspondence) göre $R/I$'nın idealleri, $R$'nin $J \supseteq I$ koşulunu sağlayan idealleri $J$ için $J/I$ idealleridir ve bu karşılık kapsamaları korur. $R/I$'nın ideallerinden oluşan bir zincir, $R$'nin ideallerinden oluşan ve duran bir zincirden gelir. İkinci iddia için birinci izomorfizma teoremine (@thm:rquo-first-isomorphism) göre $S \cong R/\ker\varphi$ olur.
:::

::: lean prop:noeth-quotient
:::

$R/I$'nın idealleri, $R/I$'nın $R$-alt modülleridir. Bu yüzden önerme, aynı zamanda @prop:noeth-module-extension önermesinin $M = R$, $N = I$ durumudur.

Bir Noether alt halkası üzerinde sonlu üreteçli modül olan bir halka Noether halkasıdır. Gerçekten, $R \subseteq S$ halkalar olsun; $R$ Noether halkası olsun ve $S$ bir $R$-modülü olarak sonlu üreteçli olsun. $S$'nin her ideali, $S$'nin bir $R$-alt modülüdür. @prop:noeth-fg-module gereğince bu ideal bir $R$-modülü olarak sonlu üreteçlidir, dolayısıyla $S$'nin bir ideali olarak da sonlu üreteçlidir.

::: example ex:noeth-quadratic (Kuadratik tam sayılar halkaları)
$\mathbb{Z}[\sqrt{-5}] = \{ a + b\sqrt{-5} : a, b \in \mathbb{Z} \}$ halkası, bir $\mathbb{Z}$-modülü olarak $1$ ve $\sqrt{-5}$ ile üretilir. Bu yüzden bir Noether halkasıdır ve her ideal en çok iki elemanla üretilir: bir ideal, $\mathbb{Z}^2$'nin bir alt grubudur ve böyle bir alt grup, rankı en çok $2$ olan serbest bir gruptur (A3, @thm:fab-subgroup-free). Aynı argüman, Bölüm 3'teki her kuadratik tam sayılar halkası için işler. Örneğin $(2, 1 + \sqrt{-5})$ ideali esas değildir, ama iki üreteci vardır.
:::

::: check chk:noeth-modules
1. $\mathbb{Z}/4 \oplus \mathbb{Z}$ modülünün bir Noether $\mathbb{Z}$-modülü olduğunu gösterin.
2. $\mathbb{Z}[\tfrac12] = \{ a/2^k : a \in \mathbb{Z},\ k \geq 0 \}$ bir $\mathbb{Z}$-modülü olarak Noether modülü müdür? $\mathbb{Z}[\tfrac12]$ halkası Noether halkası mıdır? Halka için ipucu: $\mathbb{Z}[\tfrac12]$'nin bir $J$ ideali, $J \cap \mathbb{Z}$ ile üretilir.
3. $R$ Noether halkası olsun. Hilbert teoremini kullanmadan açıklayın: $R[x]/(x^3)$ neden bir Noether halkasıdır?
:::
