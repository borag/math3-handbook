---
title: Asimptotik eşbölüşüm özelliği
source: content/P5-information-theory/04-equipartition/index.md
source_hash: "550d3b5b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir madenî para $0.1$ olasılıkla $1$ gösterir. Onu $1000$ kez atıyor ve $1000$ bitlik kelimeyi yazıyoruz. Böyle $2^{1000}$ kelime vardır. Bunların kaçını ciddiye almamız gerekir?

@fig:aepr-histogram birlerin sayısının dağılımını gösteriyor. Ağırlığının neredeyse tamamı $100$'ün yakınındadır. $0.898$ olasılıkla kelimedeki birlerin sayısı $85$ ile $115$ arasındadır ve yalnızca yaklaşık $2^{510}$ kelime bu türdendir. Diğer bütün kelimelerin toplam olasılığı $0.102$'dir, oysa $2^{1000}$ kelimenin neredeyse hepsi bunların arasındadır.

::: figure fig:aepr-histogram {fig=p5-aepr-histogram width=1.0}
$1$ gösterme olasılığı $0.1$ olan bir madenî paranın $1000$ atışında birlerin sayısının dağılımı. Boyalı bantta bulunan, $85$ ile $115$ arasında bir içeren kelimelerin toplam olasılığı $0.898$'dir.
:::

Bu, madenî paralara özgü değildir. Dağılımı $p$ olan bağımsız harflerin bir kaynağından gelen uzun bir kelimenin olasılığı neredeyse her zaman $2^{-nH(p)}$'ye yakındır. Demek ki yaklaşık $2^{nH(p)}$ kelime olasılığın neredeyse tamamını paylaşır ve üsler ölçeğinde neredeyse eşit paylaşır. Bu, asimptotik eşbölüşüm özelliğidir ve bir olasılığın logaritması için büyük sayılar yasasıdır.

Bölüm bu özelliği ispatlar ve ilk sonucu çıkarır: $n$ harfli bir kelime yaklaşık $nH(p)$ bitle yazılabilir, daha azıyla yazılamaz. Sonra bunun ne kadar hızlı gerçekleştiğini ve $p$ dağılımı bilinmiyorsa ne yapılacağını sorar. İkinci yarı bağımsız harflerden ayrılır. Bir metnin ya da bir makinenin belleği vardır ve o zaman bir harfin entropisinin yerini kaynağın entropi oranı alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- asimptotik eşbölüşüm özelliğini, her sonlu $n$ için sınırlarla birlikte ifade etmek ve ispatlamak;
- tipik kümeyi betimlemek, kelimelerini saymak ve onun neden en olası kelimelerin kümesi olmadığını açıklamak;
- bloklar için $nH$ bitin yeterli ve gerekli olduğunu ispatlamak ve $\sqrt n$ mertebesindeki düzeltmeyi hesaplamak;
- kelimeleri tiplerine göre saymak ve entropisi verilen bir değerin altında olan bütün kaynaklara hizmet eden tek bir kelime kümesi kurmak;
- durağan bir kaynağın entropi oranını tanımlamak ve onu bir Markov zinciri için hesaplamak;
- bir zincirin bir fonksiyonunun entropi oranını iki sınır dizisi arasına almak;
- ergodik kaynağın ne olduğunu söylemek ve iki madenî paranın bir karışımıyla, bu koşul olmayınca neyin ters gittiğini göstermek.

## Ön koşullar

Bölüm 1: @def:entr-entropy, @lem:entr-gibbs, @thm:entr-bounds, @def:entr-conditional, @thm:entr-chain-rule, @thm:entr-conditioning, @cor:entr-subadditivity, @prop:entr-functions. Bölüm 2: @def:mutu-divergence ve @thm:mutu-nonnegative. P1: @thm:chebyshev-inequality, @thm:weak-law, @thm:strong-law-fourth-moment, hız için @thm:clt-mgf ve belleği olan kaynaklar için @def:markov-chain, @def:irreducible-chain, @thm:stationary-exists-unique, @thm:markov-ergodic. N3: birer kez @thm:cpt-heine-borel ve @thm:mcont-extreme-value.

Önceki gibi $\mathcal{X}$, alfabe olan, boş olmayan sonlu bir kümedir ve $\log$, $2$ tabanında logaritmadır. $x_1 x_2 \ldots x_n$ kelimesi $x^n$, $x_i \ldots x_j$ kelimesi $x_i^j$ ile gösterilir. $X_1, \ldots, X_n$ bağımsızsa ve dağılımları $p$ ise $p(x^n) = p(x_1) \cdots p(x_n)$, $x^n$ kelimesinin olasılığıdır; $p^n(A)$ ise bir $A \subseteq \mathcal{X}^n$ kelimeler kümesinin olasılığıdır. “$1$ olasılıkla” ve “olasılıkta” sözleri @def:almost-sure-convergence ve @def:convergence-in-probability tanımlarındaki anlamdadır.

Programlar `examples/P5/typical/` klasöründedir.
