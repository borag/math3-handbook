---
title: "Curry-Howard eşlemesi"
source: content/F7-type-theory/03-curry-howard/index.md
source_hash: "ef8b9fa7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, her λ-terimine bir tip verdi ve tipleme kuralları mantık kurallarına benziyordu: bir uygulama için ${\to}\mathrm{E}$ kuralı modus ponens'tir, bir soyutlama için ${\to}\mathrm{I}$ kuralı ise F2'deki, bir varsayım altındaki türetimden koşullu bir önerme ispatlayan kuraldır. Bu bölüm, benzerliğin tam olduğunu gösterir. Bir tip bir formüldür, o tipteki bir terim formülün sezgici doğal çıkarımdaki bir türetimidir ve terimin bir indirgeme adımı türetimden bir dolambacı kaldırır. @fig:cuho-opening bir türetimi ve terimini yan yana gösteriyor.

::: figure fig:cuho-opening {fig=f7-cuho-opening width=1.0}
İki biçimde tek bir ispat. Solda, $(p \to q) \to (q \to r) \to p \to r$ formülünün doğal çıkarımdaki türetimi; varsayımlarda ve onları kapatan kurallarda $1$, $2$, $3$ etiketleri var. Sağda, ispat terimi $\lambda x_1{:}p \to q.\lambda x_2{:}q \to r.\lambda x_3{:}p.x_2(x_1 x_3)$ bir ağaç olarak gösterilmiştir. $n$ etiketli her ${\to}\mathrm{I}$ kuralı bir $\lambda x_n$'dir, her ${\to}\mathrm{E}$ kuralı bir uygulamadır ve $n$ etiketli her varsayım $x_n$ değişkenidir.
:::

Bölüm, Brouwer, Heyting ve Kolmogorov'un okumasından başlar. Bu okumada ispat bir inşadır ve koşullu bir önermenin ispatı bir yöntemdir. Curry ve Howard'ın eşlemesi bu okumayı kesinleştirir: türetimleri terimlere, terimleri türetimlere dönüştürür, her seferinde bir bağlacı ele alarak. Bölüm 2'deki güçlü normalleşme böylece ispatlar hakkında bir teorem olur: her türetim normal biçime getirilebilir, normal türetimler alt formül özelliğine sahiptir ve bu yüzden mantık tutarlıdır ve disjonksiyon özelliğine sahiptir. Sezgici mantığın neyi ispatladığını üç araç belirler. Terimler için yapılan bir arama, bir ispat bulur ya da ispatın olmadığını gösterir. Kripke modelleri, mantığın sağlam ve tam olduğu bir semantik verir; böylece ispatı olmayan bir formülün sonlu bir karşı modeli vardır. Gödel ve Gentzen'in çevirisi de klasik mantığı sezgici mantığa gömer. Go paketi `examples/F7/cuho`, F2'deki denetleyicinin türetimlerini terimlere ve terimleri türetimlere çevirir, dolambaçları bir izle kaldırır, terimleri ve karşı modelleri arar ve tamlık ispatının kanonik modelini kurar; böylece metindeki bir formülle ilgili her iddia bir bilgisayarda kontrol edilebilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sezgici mantığın bir formülünü bir tip olarak, bir türetimi bir terim olarak, her iki yönde okumak;
- bir türetimdeki dolambaçları bulmak, onları kaldırmak ve normal türetimleri tutarlılığı, alt formül özelliğini ve disjonksiyon özelliğini ispatlamak için kullanmak;
- $\to$, $\wedge$ ve $\bot$ ile kurulmuş bir formülün sezgici olarak türetilebilir olup olmadığına terimler için yapılan bir aramayla karar vermek;
- türetilebilir olmayan bir formül için bir Kripke karşı modeli kurmak ve sezgici mantığın sonlu Kripke modelleri için sağlamlığını ve tamlığını ispatlamak;
- klasik bir türetimi çift değilleme yoluyla sezgici bir türetime çevirmek ve Lean'in klasik mantıkla ne yaptığını söylemek.

## Ön koşullar

Bölüm 2'yi bilmeniz gerekir: tipleme yargıları (@def:stlc-typing), @sec:stlc-rules içindeki çarpımlar ve toplamlar, özne indirgemesi (@thm:stlc-subject-reduction) ve Tait yöntemi (@sec:stlc-tait). F2'den doğal çıkarımı (@def:pnd-rule, @def:pnd-derivation), [[intuitionistic-logic|sezgici mantığı]] (@def:pnd-intuitionistic) ve bu bölümün programlarının türetimler için metin biçimini okuduğu @alg:pnd-check denetleyicisini bilmeniz gerekir. F4'ten Lean'deki tip olarak önermeler okumasını (@def:typ-propositions-as-types) bilmeniz gerekir.
