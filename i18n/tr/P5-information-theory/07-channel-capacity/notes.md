---
title: Notlar
source: content/P5-information-theory/07-channel-capacity/notes.md
source_hash: "18c5ba86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Claude Shannon bir kanalın kapasitesini 1948'de tanımladı [@shannon1948]. 1956'da hiç hata olmadan kapasitenin ne olduğunu sordu [@shannon1956]. Beşgen için beş kelimelik kodu verdi ve László Lovász 1979'da bunun en iyi olduğunu ispatladı [@lovasz1979a]. Suguru Arimoto [@arimoto1972] ve Richard Blahut [@blahut1972] algoritmayı 1972'de yayımladı.

Neri Merhav ve Meir Feder, bilinmeyen bir kaynağın bedelinin bir kapasite olduğunu ilk olarak Robert Gallager'ın gördüğünü aktarır. L. Davisson ve A. Leon-Garcia, B. Ryabko ve başkaları bunu bağımsız olarak buldu [@merhavfeder1998]. Aynı derleme makalesi @exr:cpty-most-sources alıştırmasının sonucunu da anlatır.

## Buradan nereye

Bölüm 8, hiçbir kodun kapasiteyi aşamayacağını ispatlar ve geri beslemeyi ele alır. Bölüm 9, kodların ona ulaştığını ispatlar. Bölüm 10, sonlu alfabelerin yerine, gücü sınırlanmış gerçek sayıları koyar. D5, Shannon teoremini ikili simetrik kanal için rastgele kodlarla zaten ispatlar ve $1 - h(p)$'ye bu kanalın kapasitesi der. Bu bölüm bu adın nedenini verir. Lovász'ın sınırı optimizasyona aittir, çünkü yarı tanımlı bir programın değeridir.

## Başka kitaplar

Thomas Cover ve Joy Thomas kapasiteyi Bölüm 7'de ele alır [@coverthomas2006]. Yury Polyanskiy ve Yihong Wu onu Bölüm 19'da ele alır. Yarıçap resmi Kısım 5.3'te, algoritma Kısım 5.6'da, fazlalık Bölüm 13'te ve hatasız kodlar Kısım 23.3'tedir [@polyanskiywu2025]. Imre Csiszár ve János Körner sonlu alfabeli kanalları ve tipler yöntemini ele alır [@csiszarkorner2011].

## Lean

Mathlib'de ikili entropi `Real.binEntropy` adıyla vardır; nerede arttığını ve $\ln 2$'ye nerede ulaştığını söyleyen teoremler de vardır [@mathlib2026]. Sonlu girdili kanallar orada Markov çekirdekleri olarak, `ProbabilityTheory.Kernel` adıyla geçer. Bir kanalın kapasitesi, en iyi dağılım için test ve bu bölümün algoritması orada bulunamadı. @exr:cpty-lean-half küçük bir parçayı ispatlar. 7 uzunluğundaki döngü üzerine Temmuz 2026 tarihli ön baskının sınırı için, Mathlib dışında, Lean'de bir ispatı vardır [@buys2026].
