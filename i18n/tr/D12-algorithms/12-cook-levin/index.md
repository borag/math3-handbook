---
title: Cook-Levin teoremi ve Karp indirgemeleri
source: content/D12-algorithms/12-cook-levin/index.md
source_hash: "09875624"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 11, NP içindeki en zor problemler olan NP-tam problemleri tanımladı, ama bunlardan herhangi birinin var olduğunu göstermedi. Bilinen bir NP-tam problemden yapılan bir indirgeme, yeni bir problemin NP-tam olduğunu ispatlar. Bu yüzden yöntemin, tanımdan başlayarak NP-tam olduğu ispatlanan ilk bir probleme ihtiyacı vardır. Bu bölüm, Boole formüllerinin sağlanabilirliğinin böyle bir problem olduğunu ispatlar. Bu, Cook-Levin teoremidir. İspatı, bir doğrulayıcının çalışmasını adım adım bir formül olarak yazar.

Sağlanabilirlikten başlayan indirgemeler, önceki bölümlerin problemlerine ulaşır. @fig:ckl-opening içindeki resim bu bölümün ağacını gösterir. Bağımsız küme, klik ve köşe örtüsü, bir indirgemeden ve Bölüm 11'deki indirgemelerden gelir. Üç renkle boyama, Hamilton döngüsü ve alt küme toplamı ise her biri, düzenek adı verilen küçük parçalardan kurulan yeni bir yapı gerektirir. Sonunda, Bölüm 8'deki gezgin satıcı problemi ve sırt çantası problemi NP-zordur. Bu yüzden, $\mathrm{P} = \mathrm{NP}$ olmadıkça, bunların üstel ve sözde polinom zamanlı tabloları beklenmesi gereken şeydir.

::: figure fig:ckl-opening {fig=d12-ckl-opening width=0.95}
Bu bölümün indirgemeleri. $A$'dan $B$'ye giden bir ok, $A \le_p B$ indirgemesidir. Bu yüzden $A$ NP-zor olduğunda $B$ de NP-zordur. Cook-Levin teoremi ilk oku verir: NP içindeki her problemden CNF-SAT'a giden ok.
:::

`examples/D12/sat` Go paketi, sağlanabilirlik için iki çözücü, küçük bir makine için Cook-Levin teoreminin formülü ve bölümün indirgemelerini içerir. Paketin testleri her indirgemeyi rastgele formüller üzerinde, bütün atamaları deneyen bir çözücüyle karşılaştırarak kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formülü konjonktif normal biçimde yazmak, ona bütün atamaları deneyerek ya da geri izlemeyle karar vermek ve CNF-SAT'ın NP içinde olduğunu ispatlamak;
- Cook-Levin teoremini ispatlamak: bir çalışmanın tablosunu kurmak, formülünü yazmak ve formülün ancak ve ancak doğrulayıcı bir sertifikayı kabul ediyorsa sağlanabilir olduğunu ispatlamak;
- CNF-SAT'ı 3-SAT'a indirgemek ve 2-SAT'a polinom zamanda karar vermek;
- 3-SAT'ı bağımsız kümeye, üç renkle boyamaya, yönlü ve yönsüz Hamilton döngüsüne ve alt küme toplamına indirgemek ve her indirgemeyi iki yönde de ispatlamak;
- klik, köşe örtüsü, gezgin satıcı problemi, sırt çantası problemi ve parçalama probleminin NP-zor olduğunu türetmek;
- bir NP-zor problemle başa çıkmanın başlıca yollarını sıralamak.

## Ön koşullar

Bölüm 11'in tamamına ihtiyacınız var: Turing makineleri (@def:npc-turing-machine), doğrulayıcılar (@def:npc-verifier), indirgemeler (@def:npc-reduction) ve NP-tam problemler (@def:npc-complete). D1'den [[coloring|boyamaları]] (@def:coloring), [[bipartite-graph|iki parçalı çizgeleri]] (@def:bipartite-graph) ve [[hamiltonian-cycle|Hamilton döngülerini]] (@def:hamiltonian-cycle) bilmeniz gerekir. Bu ciltten, @sec:ckl-three-sat için Bölüm 6'daki güçlü bileşenlere, alt küme toplamı (@def:dyp-pseudo-polynomial) ve gezgin satıcı problemi (@thm:dyp-held-karp) için Bölüm 8'deki tablolara ihtiyacınız var.
