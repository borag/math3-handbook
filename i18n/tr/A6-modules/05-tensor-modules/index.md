---
title: Modüllerin tensör çarpımı
source: content/A6-modules/05-tensor-modules/index.md
source_hash: "1e628ab1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, iki vektör uzayının tensör çarpımını kurdu. Bu, çift doğrusal dönüşümlerin doğrusal olduğu uzaydır. Bu bölüm tensör çarpımını bir halka üzerindeki modüller için kurar. Burada sonuç, A2'nin akla getirdiğinden çok daha küçük olabilir: $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ iki elemanlıdır ve $\mathbb{Q} \otimes \mathbb{Z}/n$ tek elemanlıdır. Bölüm önce üzerinden çarpanlara ayrılacak dönüşümleri, yani dengeli dönüşümleri bulur. Sonra $M \otimes_R N$ modülünü bir serbest Abel grubunun bölüm grubu olarak kurar ve evrensel özelliğini ispatlar. $\mathbb{Z}$ üzerindeki tensör çarpımlarını hesaplar, tensörlemenin tamlığı yalnızca sağ uçta koruduğunu gösterir, halkayı skalerlerin genişletilmesiyle değiştirir ve cebirleri çarpar. Son kısımlar iki cismin tensör çarpımını, tek bir polinomun çarpanlarından yola çıkarak halkaların çarpımı olarak yazar. Go paketi bu tensör çarpımlarını hesaplar ve testleri bölümün ana sayılarını kontrol eder. @fig:tnsm-opening evrensel özelliği genel olarak ve $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ için gösteriyor.

::: figure fig:tnsm-opening {fig=a6-tnsm-opening width=0.95}
Tensör çarpımının evrensel özelliği. (a) $M \times N$ kümesinden bir $A$ değişmeli grubuna giden dengeli bir $\beta$ dönüşümü, $\otimes$ dönüşümü üzerinden tek bir $\tilde\beta$ homomorfizmasıyla (kesikli ok) çarpanlarına ayrılır. (b) $\mathbb{Z}$ üzerinde $\mathbb{Z}/4 \times \mathbb{Z}/6$ durumu: $(a, b) \mapsto ab \bmod 2$ dönüşümü en genel olandır ve $\tilde\beta$, $\mathbb{Z}/4 \otimes \mathbb{Z}/6$'dan $\mathbb{Z}/2$ üzerine bir izomorfizmadır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün dengeli olup olmadığına karar vermek ve bir tensörün $0$ olmadığını göstermek için dengeli dönüşümleri kullanmak;
- $M \otimes_R N$ modülünü üreteçlerden ve bağıntılardan kurmak, evrensel özelliğini ifade etmek ve kullanmak;
- $\mathbb{Z}/m \otimes \mathbb{Z}/n$, $\mathbb{Q} \otimes A$, $R/I \otimes_R M$ ve sonlu üreteçli iki değişmeli grubun tensör çarpımını hesaplamak;
- bir tam diziyi tensörlemek ve tamlığın nerede bozulabileceğini söylemek;
- bir modülün ya da bir matrisin halkasını skalerlerin genişletilmesiyle değiştirmek;
- iki cebirin tensör çarpımında çarpma yapmak ve $M_m(k) \otimes M_n(k)$ ile $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ çarpımlarını bulmak;
- $k[x]/(f)$ biçimindeki iki cismin tensör çarpımını, elle ve bölümün programıyla, halkaların çarpımı olarak yazmak.

## Ön koşullar

A2, Bölüm 11'den vektör uzaylarının [[tensor-product|tensör çarpımı]]nı ve evrensel özelliğini (@def:tp-tensor-product, @thm:tp-universal, @thm:tp-basis), [[kronecker-product|Kronecker çarpımı]]nı ve kurallarını (@def:tp-kronecker, @prop:tp-kronecker-rules, @prop:tp-kronecker-eigen) ve karmaşıklaştırmayı (@def:tp-complexification) bilmeniz gerekir. A2, Bölüm 7'den [[companion-matrix|eşlik matrisi]]ni (@def:rcf-companion, @thm:rcf-cyclic-companion) bilmeniz gerekir. A4'ten [[quotient-ring|bölüm halkaları]]nı ve eklenen kökleri (@prop:rquo-irreducible-maximal), halkalar için Çin kalan teoremini (@thm:rcrt-crt, @prop:rcrt-idempotent-split) ve Gauss lemmasını (@thm:pring-gauss-lemma) bilmeniz gerekir. Ayrıca [[free-module|serbest modül]]leri, direkt toplamları ve sunumları (@def:modh-free, @thm:modh-free-universal, @def:modh-direct-sum, @def:modh-presentation) ve sonlu değişmeli grupların yapısıyla birlikte [[smith-normal-form|Smith normal biçimi]]ni (@cor:snf-abelian-groups, @thm:snf-elementary) bilmeniz gerekir. Bölüm 1'den [[right-module|sağ modül]]leri ve [[bimodule|çift modül]]leri (@def:lmod-right-module, @def:lmod-bimodule), Bölüm 2'den modüllerin tam dizilerini (@ex:exsq-two) bilmeniz gerekir.
