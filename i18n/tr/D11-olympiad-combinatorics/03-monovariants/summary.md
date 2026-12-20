---
title: Özet
source: content/D11-olympiad-combinatorics/03-monovariants/summary.md
source_hash: "7331e436"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir [[monovariant|monovaryant]], her hamlenin tek yönde değiştirdiği bir niceliktir (@def:mono-monovariant). Bir değişmez, bir sürecin nereye gidemeyeceğini söyler. Bir monovaryant ise sürecin sonsuza kadar sürmeyeceğini ve nasıl biteceğini söyler.
- Monovaryantlar çoğu zaman bir değişmezle birlikte çalışır. İşaret sürecinde toplam her hamlede artar ve mutlak değerlerin toplamı süreci durdurur (@prop:mono-signs).
- Değerleri doğal sayılarda olan kesin bir monovaryant, her süreci en çok başlangıç değeri kadar hamlede durdurur (@thm:mono-stops). İspat, iyi sıralama ilkesine dayanır.
- IMO 1986 beşgeninde, komşuların farklarının karelerinin toplamı olan $f$ her adımda tam olarak $2yS$ kadar azalır, bu yüzden süreç durur (@prop:mono-pentagon).
- Bir tahtanın karelerine verilen bir ağırlık, bir hedefi dışarıda bırakabilir. $x^d$ ağırlığı ve $x^2 + x = 1$ ile hiçbir sıçrama Conway'in askerlerinin ağırlığını artırmaz. Yarı düzlemin ağırlığı tam olarak 1'dir, bu yüzden hiçbir sonlu ordu 5. satıra ulaşamaz (@prop:mono-conway).
- Sabit uzunluktaki doğal sayı listelerinde sözlük sırasında sonsuz azalan zincir yoktur (@thm:mono-lex-wellfounded), bu yüzden bir liste monovaryant olabilir. Liste, bir sürecin durduğunu ispatlar ama uzunluğu için bir sınır vermez.
- Bir monovaryantın görüntü kümesi, adım sayısını sınırlar. IMO 2019 madenî paralarında son para $L(C'\mathrm{T}) = L(C')$ ve $L(C'\mathrm{H}) = L(\overline{C'}) + n$ verir ve ortalama adım sayısı $n(n + 1)/4$'tür (@prop:mono-bath).
- Hiç artmayan doğal bir monovaryant, bir hamleden sonra sabittir ve onu sabit tutan hamleler sürecin nasıl bittiğini gösterir. IMO 2022 madenî paralarında blok sayısı $n \le k \le \lceil 3n/2 \rceil$ cevabını verir (@prop:mono-oslo).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\overline{C}$ | $C$ madenî para satırının sağdan sola okunmuş ve her parası çevrilmiş hâli | @sec:mono-how-long |
