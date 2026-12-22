---
title: Notlar
source: content/G4-manifolds/02-tangent-spaces/notes.md
source_hash: "454ccfd6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Whitney'in 1936 tarihli makalesi, türevlenebilir manifoldu haritalarla tanımladı; onunla birlikte manifoldlar arası pürüzsüz dönüşümleri ve bunların rankını da tanımladı [@whitney1936]. Orada teğet vektörler hâlâ çevreleyen $\mathbb{R}^N$ uzayının vektörleridir, G3'teki gibi. Chevalley'in Lie grupları üzerine 1946 tarihli kitabı onların yerine türetmeleri koydu: $p$ noktasındaki bir teğet vektör, $p$ yakınındaki fonksiyonlar üzerinde tanımlı ve Leibniz kuralına uyan bir doğrusal dönüşümdür [@chevalley1946]. Bu tanım çevreleyen bir uzaya da bir harita seçimine de ihtiyaç duymaz ve @sec:tgt-derivations içindeki tanım budur. Chevalley analitik fonksiyonlarla çalıştı. Pürüzsüz durumda @lem:tgt-bump içindeki tümsek fonksiyonlarına ve türetmeleri yerel yapan Hadamard lemmasına ihtiyaç vardır.

@ex:tgt-height ve @prop:tgt-cube-root içindeki sorunun, yani aynı kümenin difeomorf olmayan pürüzsüz yapılar taşıyıp taşıyamayacağı sorusunun, yüksek boyutlarda şaşırtıcı bir cevabı vardır. Milnor 1956'da $S^7$'ye homeomorf olan ama ona difeomorf olmayan pürüzsüz manifoldlar buldu [@milnor1956] (@exr:tgt-milnor). Kervaire 1960'ta hiçbir pürüzsüz yapıyı kabul etmeyen kapalı bir $10$-manifold kurdu [@kervaire1960] (@exr:tgt-kervaire). Demek ki @def:smf-smooth-manifold içindeki pürüzsüz yapı, topolojik bir manifold üzerine eklenen ek bir veridir ve her zaman tek değildir, her zaman var da değildir.

## Buradan nereye

Bölüm 3, pürüzsüz dönüşümleri diferansiyellerinin rankına göre sınıflandırır: daldırmalar, batırmalar ve gömmeler. Rank teoremini, @sec:tgt-inverse içindeki ters fonksiyon teoreminden ispatlar ve altmanifoldları seviye kümeleri olarak bulur. Bölüm 4 Sard teoremini ispatlar: pürüzsüz bir dönüşümün kritik değerlerinin ölçüsü sıfırdır. Bölüm 5 her noktada bir teğet vektör alır, yani teğet demetin bir kesitini alır ve onu integral alarak bir akışa dönüştürür. Bölüm 6 vektör demetlerini genel olarak tanımlar ve ilk örnekler olarak $TM$ ile $T^*M$'yi verir. Bölüm 7 ve 8 tensörleri ve diferansiyel formları kotanjant uzaydan kurar ve $df$ kovektörü ilk diferansiyel form olur. Bölüm 10, çember üzerindeki $d\theta$ formunun hiçbir pürüzsüz $f$ fonksiyonu için $df$ olmadığını gösterir.

## Başka kitaplar

[@lee2013, Bölüm 2 ve Bölüm 3] bu bölüme en yakın kaynaktır: teğet vektörler olarak türetmeleri ve harita lemmasıyla teğet demeti verir. [@lee2013, Bölüm 11] kovektörleri ve kotanjant demeti ele alır. [@tu2011, Bölüm 3] aynı fikirleri haritalarda daha çok hesapla işler ve global fonksiyonlar yerine fonksiyon tohumlarından başlar. Bu kitabın Kısım 17'si kovektörleri diferansiyel $1$-formlar olarak ele alır.

Mathlib, manifoldlar arasındaki bir dönüşümün pürüzsüzlüğünü `ContMDiff I I' n f` ile ifade eder; bu, `I` ve `I'` köşeli modelleriyle verilen haritalarda pürüzsüz olmak demektir. Noktasal biçimi `ContMDiffAt` ile gösterilir [@mathlib2026]. Bir difeomorfizma `Diffeomorph I I' M M' n` ile gösterilir. Teğet uzay `TangentSpace I x`, modelin vektör uzayının kendisi olarak tanımlanır ve diferansiyel, teğet uzaylar arasındaki sürekli bir doğrusal dönüşüm olan `mfderiv I I' f x` ile gösterilir. Zincir kuralı `mfderiv_comp`, teğet demet `TangentBundle I M`, global diferansiyel ise `tangentMap I I' f` ile gösterilir. Bir noktadaki türetmeler `PointDerivation` olarak yer alır ama teğet uzayın ana tanımı değildir. Yerel difeomorfizma `IsLocalDiffeomorph` ile gösterilir.
