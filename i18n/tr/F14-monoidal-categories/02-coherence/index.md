---
title: Mac Lane'in tutarlılık teoremi
source: content/F14-monoidal-categories/02-coherence/index.md
source_hash: "e09e0da7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Beş çarpan 14 yolla parantezlenebilir ve birleştiriciler bir yoldan ötekine götürür. @fig:mlch-associahedron bunların hepsini gösteriyor. Soldaki $(((ab)c)d)e$ sözcüğünden sağdaki $a(b(c(de)))$ sözcüğüne dokuz rota vardır. Bunların hepsi aynı izomorfizmayı mı verir?

::: figure fig:mlch-associahedron {fig=f14-mlch-associahedron width=0.95}
Beş çarpanın 14 parantezlenişi ve aralarındaki 21 adım, düzleme çizilmiş olarak. Sekiz yüz içeride kalır, dokuzuncusu ise dıştaki karedir. $(((ab)c)d)e$ sözcüğünden $a(b(c(de)))$ sözcüğüne giden iki rota işaretlenmiştir: düz çizgili olanın üç adımı, kesikli çizgili olanın altı adımı vardır. p harfli yüz bir beşgendir, s harfli yüz bir karedir.
:::

Dört çarpan için iki rota vardır ve beşgen aksiyomu bunların aynı sonucu verdiğini söyler. Hiçbir aksiyom beş çarpandan söz etmez. Mac Lane'in teoremi, iki aksiyomun bu durumların hepsi için yeterli olduğunu söyler. $\alpha$, $\lambda$ ve $\rho$ ile kurulan iki izomorfizma, aynı sözcükte başlıyor ve aynı sözcükte bitiyorsa eşittir. $A \otimes B \otimes C$ ifadesinin parantezsiz yazılabilmesinin nedeni budur ve bütün cilt bunu kullanır.

F6 teoremi ifade eder ve yalnızca bir kısmını ispatlar (@thm:mcc-coherence). Burada teoremi ispatlıyoruz. İspat, resimdeki rotaları izlemez. @sec:mlch-cayley ve @sec:mlch-strictification, her monoidal kategori için, $\alpha$, $\lambda$ ve $\rho$'nun birim morfizma olduğu denk bir kategori kurar. Fikir, gruplar için Cayley teoremidir: bir $A$ nesnesinin yerine “soldan $A$ ile çarpma” işlemi konur ve işlemlerin bileşkesi parantezsiz alınır. @sec:mlch-coherence sonucu geri taşır.

@sec:mlch-limits, teoremin özel durumları gibi görünen ama değişmeli olmayan diyagramlar içerir. Son iki kısım monoidal funktörleri, resim boyunca ilerleyen ispatı ve Lean'in kullandığı ispatı ele alır. Bir Go programı parantezlenişleri ve rotaları listeler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- parantezli bir sözcüğün yalın sözcüğünü ve normal biçimini yazmak ve bir diyagramın formel olup olmadığına karar vermek;
- verilen bir monoidal kategoriye denk olan bir katı monoidal kategori kurmak;
- tutarlılık teoremini ispatlamak ve formel morfizmalar arasındaki bir eşitliği onunla tek satırda ispatlamak;
- değişmeli olmayan birleştirici diyagramları vermek ve teoremin neden uygulanamadığını söylemek;
- bir monoidal kategorinin hem katı hem iskeletsel olan bir kategoriye denk olmasının gerekmediğini göstermek;
- bir $F$ monoidal funktörü için $F(A) \otimes F(B) \otimes F(C)$'den $F(A \otimes B \otimes C)$'ye giden dönüşümleri karşılaştırmak;
- iki parantezleniş arasındaki en kısa ve en uzun rotayı bulmak.

## Ön koşullar

F6'dan [[monoidal-category|monoidal kategori]] aksiyomlarını (@def:mcc-monoidal) ve [[monoidal-functor|monoidal funktörleri]] (@def:mcc-monoidal-functor), ayrıca [[natural-transformation|doğal dönüşümleri]] ve [[equivalence-of-categories|denklikleri]] (@thm:eqv-criterion) bilmeniz gerekir. Bölüm 1'den @thm:mnct-kelly içindeki üç eşitliği, monoidal dönüşümleri (@def:mnct-monoidal-transformation) ve @prop:mnct-z2 içindeki, bir koçevrimle verilen dereceli uzayları bilmeniz gerekir.
