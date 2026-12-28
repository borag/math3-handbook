---
title: Notlar
source: content/F1-proofs/12-lean-proofs/notes.md
source_hash: "d4f960a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

@ex:lp-euclid içindeki ispat, bu kitaptaki en eski ispata yakındır. Öklid'in MÖ 300 civarında yazılan *Elemanlar* kitabı, IX. kitap 20. önermede “asal sayılar, verilmiş herhangi bir asal sayılar topluluğundan daha çoktur” der ve bunu ispatlar [@joyce1996b]. Öklid sonsuz bir kümeden söz etmez. Üç asal alır, çarpımlarına bir ekler ve bu sayının bir asal böleninin yeni bir asal olduğunu gösterir. $n! + 1$ ile verilen biçim daha sonra gelmiştir.

İspatların nasıl bulunup yazılacağına dair öğütler de eskidir, ama okurun yararlanabileceği kitaplar yirminci yüzyıldandır. George Pólya'nın 1945 tarihli *How to Solve It* kitabı, bir problem üzerindeki çalışmanın her aşaması için bir soru listesi verir: problemi anlayın, bir plan yapın, planı uygulayın, geriye bakın [@polya2014]. @sec:reading-proofs içindeki dört adım aynı düşünceyi okurun tarafından izler. Leslie Lamport 1995'te ispatların numaralı adımlar olarak yazılmasını önerdi. Her adımın kendi kısa ispatı vardır, böylece okur planı görebilir ve her adımı kontrol edebilir [@lamport1995]. Onun yapılandırılmış ispatları, @fig:proof-outline içindeki hedef ağacına ve bir Lean ispatının kurulma biçimine yakındır.

Bir makinenin bir ispat kontrol edebileceği düşüncesi, bir tartışmanın hesapla sonuçlandırılabileceği bir dil düşleyen Gottfried Wilhelm Leibniz'e kadar gider. İlk uygulanabilir sistem, Nicolaas de Bruijn'in 1967'de başlattığı Automath'tı. 1976'da Kenneth Appel ve Wolfgang Haken dört renk teoremini uzun bir bilgisayar taramasıyla ispatladı ve pek çok matematikçi, hiçbir insanın bunu kontrol edememesinden memnun kalmadı. Georges Gonthier ve Benjamin Werner 2005'te tam bir ispatı Coq ispat asistanında kontrol etti [@gonthier2008]. Thomas Hales, kürelerin istiflenmesiyle ilgili Kepler sanısını 1998'de, hakemlerin tam olarak kontrol edemediği uzun hesaplarla ispatladı. Onun Flyspeck projesi, biçimsel bir ispatı 2014'te bitirdi [@hales2017].

Leonardo de Moura Lean'i 2013'te başlattı ve Lean 4'ün tasarımı 2021'de yayımlandı [@demoura2021]. Mathlib 2017'de Lean 3 için bir kütüphane olarak başladı ve 2023'te Lean 4'e geçti [@mathlib2020]. 2020 sonunda Peter Scholze, Lean topluluğundan Dustin Clausen ile ortak çalışmasındaki zor bir teoremi “Liquid Tensor Experiment” adıyla kontrol etmesini istedi. Topluluk ana parçayı yaklaşık altı ayda, ispatın tamamını ise 2022'de kontrol etti. O zamandan beri biçimsel ispatlar yeni araştırmaları kontrol etmek için kullanılıyor ve bazı araştırma grupları artık ispatlarını en baştan Lean ile yazıyor.

## Buradan nereye

Bu el kitabının sonraki ciltlerinin birçoğunda teoremlerin Lean önermeleri vardır ve bu önermelerin birçoğunun Lean ispatları da vardır. F1'in Lean kısımları, bunların kullandığı sözdizimini tanıtır. @sec:paper-to-lean içindeki taktikler, kısa ispatların çoğunu okumak için yeter. Daha uzun ispatlar `linarith`, `positivity`, `field_simp` ve `ext` gibi taktikler ekler ve her cilt yeni bir taktiği ilk kullandığı yerde açıklar.

Bu bölümün ilk yarısındaki yöntemler her ciltteki her ispata uygulanır. @sec:common-faults içindeki hatalar yeni biçimlerde geri gelir. N1'de sıfıra bölme, sıfır olabilen bir fonksiyona bölmeye dönüşür ve yanlış sırada yazılan niceleyiciler, süreklilik ile düzgün süreklilik arasındaki fark olur.

## Başka kitaplar

Pólya'nın kitabı [@polya2014], bir ispat arayışı için hâlâ en iyi kısa kılavuzdur. Velleman'ın *How to Prove It* kitabı [@velleman2019], ispatların yapısı üzerine, pek çok alıştırması olan daha uzun bir kurstur. Hammack'in *Book of Proof* kitabı [@hammack2018] ücretsizdir ve @sec:reading-proofs içindeki yöntemle okunacak ayrıntılı yazılmış pek çok ispat içerir. Lamport'un yazısı [@lamport1995] kısadır ve bu bölümden sonra okunmaya değerdir.

Lean için Heather Macbeth'in *The Mechanics of Proof* kitabı [@macbeth2023], her ispatı sözle yazılmış ispatın yanında Lean ile veren, bu kitabın düzeyinde bir ilk ispat kursudur. Natural Number Game [@buzzard2023], @sec:nat-arithmetic içindeki kuralları bir web tarayıcısında, her seferinde bir seviye olarak Lean ile ispatlar. Mathlib belgeleri [@mathlib2026], adlar ve önermeler için başvuru kaynağıdır.
