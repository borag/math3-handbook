---
title: "Kübik yüzeyler ve üzerlerindeki 27 doğru"
source: content/G7-algebraic-varieties/11-cubic-surfaces/index.md
source_hash: "1abb2147"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eğri bir yüzey üzerinde kaç doğru bulunabilir? Bir küre hiç doğru içermez, bir koni ise sonsuz çoklukta doğru içerir. 1849'da Cayley ve Salmon, derecesi üç olan denklemler için yanıtın sabit bir sayı olduğunu buldu: karmaşık sayılar üzerindeki her pürüzsüz kübik yüzey tam 27 doğru içerir (@fig:cubs-clebsch).

::: figure fig:cubs-clebsch {fig=g7-cubs-clebsch width=0.72}
Bir kübik yüzeyin, Clebsch'in köşegen yüzeyinin, 27 doğrusuyla birlikte bir parçası. Bu yüzey üzerinde 27 doğrunun hepsi gerçektir. Yüzey yuvarın dışında devam eder, doğrular da öyle. Denklemi @sec:cubs-real kısmındadır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir kübik yüzey üzerindeki bütün doğruları, bunlardan biriyle başlayarak bulmak ve pürüzsüz bir kübik yüzeyin neden tam 27 doğrusu olduğunu söylemek;
- bir noktadan geçen doğruları ve pürüzsüz bir kübik yüzeyi üç doğruda kesen düzlemleri betimlemek;
- pürüzsüz bir kübik yüzeyi, üzerindeki iki aykırı doğruyla parametrelemek;
- pürüzsüz bir kübik yüzey ile düzlemin altı noktası arasında iki yönde de geçiş yapmak;
- 27 doğrudan hangilerinin kesiştiğine Schläfli'nin gösterimiyle karar vermek ve üç teğetli düzlemleri, çift altılıları ve simetrileri saymak;
- Fermat, Clebsch ve Cayley yüzeylerinin gerçek doğrularını ve özel noktalarını bulmak ve sonlu bir cisim üzerindeki noktaları saymak.

## Ön koşullar

Bu kitaptan şunlar gerekir:

- Bölüm 2: projektif dönüşümler, düzlemdeki doğrular ve konikler, beş noktadan geçen konik.
- Bölüm 3: morfizmalar, projektif uzayların çarpımları ve [[birational-equivalence|birasyonel]] dönüşümler.
- Bölüm 4: bir morfizmanın liflerinin boyutu (@thm:vdim-fibres), yalnızca @exr:cubs-four-parameters için.
- Bölüm 5: projektif teğet uzay ve pürüzsüz formlar (@prop:tspc-smooth-form).
- Bölüm 6: katlı çarpanı olmayan bir düzlem eğrisinin yalnızca sonlu sayıda tekil noktası vardır (@prop:pcrv-finite-singular), yalnızca @chk:cubs-points için.
- Bölüm 7: konikler için Bézout teoremi (yalnızca @sec:cubs-six-points).
- Bölüm 9: bir noktanın [[blow-up-at-point|patlatılması]] ve noktalarda patlatılmış düzlem üzerindeki eğrilerin sınıfları (yalnızca @sec:cubs-six-points ve @sec:cubs-configuration).
- Bölüm 10: her kübik yüzey bir doğru içerir (@thm:grsm-lines-surfaces).

A3'ten bir grubun sonlu bir küme üzerindeki etkisi gerekir.
