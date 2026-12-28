---
title: Turing makineleri, zaman ve hiyerarşi teoremleri
source: content/D14-computational-complexity/01-time-hierarchy/index.md
source_hash: "d90de585"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir palindrom her iki yönde de aynı okunur. @fig:tihi-palindromes on harfli bir palindromu denetleyen iki makineyi gösteriyor. Tek şeritli makine her harfi kelimenin geri kalanının üzerinden taşır. İki şeritli makine kelimeyi kopyalar ve sonra onu kopyayla tek geçişte karşılaştırır.

::: figure fig:tihi-palindromes {fig=d14-tihi-palindromes width=0.95}
$0110110110$ palindromu üzerinde kafaların zamana göre konumları. Solda, F5'teki tek şeritli Pal makinesinin kafası; bu makine $67$ adım atar. Sağda, iki şeritli bir makinenin iki kafası; bu makine $34$ adım atar. Düz çizgi birinci şeridin kafasıdır, kesikli çizgi ikinci şeridin kafasıdır.
:::

On harf için ikinci makine iki kat hızlıdır. Bir milyon harf için yüz bin kattan daha fazla hızlıdır. Demek ki bir problemin zamanı, izin verdiğimiz makineye bağlıdır. Ne kadar? Peki makineleri sabitlersek, daha çok zaman aldıklarında daha çok problem çözebilirler mi?

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathrm{DTIME}(T)$ sınıfını tanımlamak ve bu sınıfta sabit çarpanların önemli olmadığını ispatlamak;
- bir makineye saat eklemek;
- çok sayıda şeridi, bir logaritma bedeliyle ve girdiye bağlı olmayan kafa hareketleriyle iki şerit üzerinde simüle etmek;
- zaman hiyerarşisi teoremini ispatlamak ve ondan $\mathrm{P} \neq \mathrm{EXP}$ olduğunu çıkarmak;
- nondeterministik zaman için hiyerarşi teoremini ispatlamak;
- bu teoremlerin neden bir makinenin hesaplayabileceği bir sınıra ihtiyaç duyduğunu açıklamak;
- iki sınıfın eşitliğini daha büyük zaman sınırlarına taşımak.

## Ön koşullar

F5'ten tek şeritli ve çok şeritli Turing makineleri (Bölüm 2), durma problemi (Bölüm 6) ve $\mathrm{TIME}(t)$ sınıfı (Bölüm 14) gerekir. D12'den $\mathrm{P}$ ve $\mathrm{NP}$ sınıfları, doğrulayıcılar ve polinom zamanda indirgemeler (Bölüm 11) gerekir. Bir sayımda D12, Kısım 1.4'teki ikili sayaç kullanılır.
