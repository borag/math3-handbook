---
title: Serbest ve projektif modüller
source: content/A6-modules/03-projective-modules/index.md
source_hash: "f2cc349b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Serbest bir modülden çıkan bir dönüşüm, tabanı istediği yere gönderebilir. Bu yüzden $p: M \to N$ örten ise ve $f: F \to N$ serbest bir modülden çıkan bir dönüşüm ise, $F$'nin her taban vektörünün $p$ altında bir ön görüntüsü vardır. Her biri için birini seçmek, $pg = f$ olan bir $g: F \to M$ dönüşümü verir. Bu kaldırma özelliğine sahip bir modüle projektif denir. Serbest modüller projektiftir ve @fig:proj-opening projektif olmayan bir modülü gösterir: $\mathbb{Z}/2$ modülünün birim dönüşümü, $\mathbb{Z} \to \mathbb{Z}/2$ üzerinden kaldırılamaz.

::: figure fig:proj-opening {fig=a6-proj-opening width=0.95}
Solda: $P$ modülü, her $f: P \to N$ dönüşümü her $p: M \to N$ örten dönüşümü üzerinden kaldırılabiliyorsa projektiftir. Yani $pg = f$ olan bir $g: P \to M$ vardır. Sağda: $\mathbb{Z}/2$, $\mathbb{Z}$ üzerinde projektif değildir. $\mathbb{Z}/2$ modülünün birim dönüşümünün $\mathbb{Z} \to \mathbb{Z}/2$ indirgemesi üzerinden bir kaldırması yoktur, çünkü her $\mathbb{Z}/2 \to \mathbb{Z}$ homomorfizması $0$'dır.
:::

Projektif modüller, serbest modüllerin toplam terimleridir. Bir esas ideal bölgesi üzerinde sonlu üreteçli olanlar serbesttir, bu yüzden A4 onlara ihtiyaç duymadı. Başka halkalar üzerinde çok daha fazlası vardır. Bu bölüm onları dört yerde bulur. İlk ikisi, $\mathbb{Z}/6$ gibi bir halka çarpımı ve $M_2(k)$ matris halkasıdır. Üçüncüsü, esas olmayan bir idealin projektif olduğu $\mathbb{Z}[\sqrt{-5}]$ halkasıdır. Dördüncüsü, küre üzerindeki polinom fonksiyonlarının halkasıdır. Bu son halkada teğet vektör alanları, serbest olmayan ama halkanın bir kopyası eklenince serbest olan bir modül verir. İdempotent matrisler hepsini tanımlar. Son kısım bir modülü çözmek için serbest modülleri kullanır ve bu, homolojik cebirin başlangıcıdır. Bölümün Go paketi $\mathbb{Z}$, $\mathbb{Q}$ ve $\mathbb{Z}[\sqrt{-5}]$ üzerinde idempotent matrisleri test eder, $\mathbb{Z}$ ve $k[x]$ üzerinde serbest çözülümleri hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülün sunumunu yazmak ve serbest bir modülden çıkan bir dönüşümü bir örten dönüşüm üzerinden kaldırmak;
- projektif modül tanımının dört biçiminin denk olduğunu ispatlamak ve probleme uyan biçimi kullanmak;
- $\mathbb{Z}/6$, $M_2(k)$ ve $\mathbb{Z}[\sqrt{-5}]$ üzerinde serbest olmayan projektif modüller vermek ve bir esas ideal bölgesi üzerinde sonlu üreteçli projektif modüllerin serbest olduğunu ispatlamak;
- sonlu üreteçli bir projektif modülü bir idempotent matrisle tanımlamak, onun izini ve rankını hesaplamak;
- küre üzerindeki teğet vektör alanlarının modülünün kararlı serbest olduğunu ispatlamak ve neden serbest olmadığını söylemek;
- $\mathbb{Z}$ üzerinde $\mathbb{Z}/n$ için, $k[x, y]$ üzerinde $k$ için ve $k[x]/(x^2)$ üzerinde $k$ için serbest çözülümler yazmak.

## Ön koşullar

A4, Bölüm 8'den [[free-module|serbest modülleri]], taban için evrensel özelliği (@thm:modh-free-universal), [[short-exact-sequence|kısa tam dizileri]] ve parçalanma lemmasını (@thm:modh-split) bilmeniz gerekir. A4, Bölüm 9'dan bir esas ideal bölgesi üzerinde serbest modüllerin alt modüllerini (@thm:snf-submodule-free) ve Smith normal biçimini bilmeniz gerekir. A4, Bölüm 3, Bölüm 4 ve Bölüm 7'den $\mathbb{Z}[\sqrt{-5}]$ halkasının normunu (@def:idom-norm), @sec:ufd-failure içindeki $(2, 1 + \sqrt{-5})$ idealini ve [[ring-chinese-remainder|Çin kalan teoremini]] bilmeniz gerekir. Bölüm 1'den idempotent elemanları ve toplam terimlerini (@thm:lmod-summands-idempotents) ve değişmez taban sayısını, Bölüm 2'den herhangi bir halka üzerinde parçalanma lemmasını ve [[chain-complex|zincir komplekslerini]] bilmeniz gerekir. A4, Bölüm 5 ve Bölüm 11'den $k[x, y]$ halkasının bir tek türlü çarpanlama bölgesi olduğunu (@thm:pring-ufd) ve Noether halkalarını (@def:noeth-noetherian-ring), A2'den dış kuvvetleri (@thm:wedge-basis) bilmeniz gerekir.
