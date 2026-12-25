---
title: Polinom hiyerarşisi ve kâhinler
source: content/D14-computational-complexity/04-polynomial-hierarchy/index.md
source_hash: "055c80de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

5-döngünün $2$ köşeli bir bağımsız kümesi vardır ve $\{1, 3\}$ kümesi bunu ispatlar. $3$ köşeli bir bağımsız kümesi yoktur ve bunun bir ispatı $3$ köşeli bütün kümelerden söz etmek zorundadır. Demek ki “5-döngünün en büyük bağımsız kümesinin köşe sayısı tam olarak $2$'dir” cümlesi, “vardır” içeren bir önerme ile “her ... için” içeren bir önermeyi birleştirir (@fig:phie-exact). Bu bölüm problemleri, gerektirdikleri niceleyicilere göre sınıflandırır.

::: figure fig:phie-exact {fig=d14-phie-exact width=0.8}
$\{1, 3\}$ bağımsız kümesiyle ve iki komşu köşe içeren $\{1, 3, 4\}$ kümesiyle 5-döngü.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir problemin polinom hiyerarşisindeki düzeyini niceleyicilerinden okumak;
- $k$ niceleyici bloklu sağlanabilirliğin kendi düzeyi için tam olduğunu ispatlamak;
- düzeyleri, bir kâhine soru soran makinelerle betimlemek;
- kesin sayılar içeren problemlere $\mathrm{NP}$'ye sorulan birkaç soruyla karar vermek;
- almaşık makineleri deterministik makinelerle karşılaştırmak;
- hiçbir makinenin sağlanabilirliğe hem $n^{1.2}$ zamanda hem de $n^{0.2}$ alanda karar vermediğini ispatlamak;
- $\mathrm{P}^A = \mathrm{NP}^A$ ve $\mathrm{P}^B \neq \mathrm{NP}^B$ olacak şekilde $A$ ve $B$ kâhinleri kurmak.

## Ön koşullar

Makineleri (@sec:tihi-machines), saatleri (@sec:tihi-clocks), nondeterministik zamanı (@sec:tihi-ntime) ve kısa formülü (@sec:npcr-short) bilmeniz gerekir. Bölüm 3'ten alanı, Savitch teoremini ve $\mathrm{TQBF}$ kümesini (@sec:spcx-classes, @sec:spcx-savitch, @sec:spcx-tqbf) bilmeniz gerekir. Ayrıca F5'in Kısım 10.1-10.5 ile Kısım 14.6'sına ve D12'nin Bölüm 11 ve 12'sine ihtiyacınız vardır.
