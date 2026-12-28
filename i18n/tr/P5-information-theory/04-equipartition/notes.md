---
title: Notlar
source: content/P5-information-theory/04-equipartition/notes.md
source_hash: "7b954bed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Claude Shannon eşbölüşüm özelliğini 1948'de bağımsız harfler ve Markov kaynakları için ifade etti ve onu bir kaynağın ürettiği kelimeleri saymak için kullandı [@shannon1948]. Brockway McMillan 1953'te bütün ergodik kaynaklar için ortalamada yakınsamayı ispatladı [@mcmillan1953]. Leo Breiman 1957'de $1$ olasılıkla yakınsamayı ispatladı [@breiman1957]. John Birch 1962'de bir Markov zincirinin fonksiyonunun entropisine yaklaşımları inceledi [@birch1962].

Volker Strassen, $\sqrt n$ mertebesindeki düzeltmeyi 1962'de bir konferansta verdi. Ioannis Kontoyiannis ve Sergio Verdú onu 2014'te, ispatın bazı adımlarını başka biçimde yaparak yeniden ispatladı [@kontoyiannisverdu2014]. Kanallar için Yury Polyanskiy, Vincent Poor ve Verdú 2010'da, kısa bloklar için sınırlarla birlikte, aynı biçimde bir düzeltme buldu [@polyanskiy2010]. @sec:aepr-ergodic kısmındaki İngilizce sayıları Shannon'ın 1951 tarihli makalesindendir [@shannon1951].

## Buradan nereye

Bölüm 5, tipik kelimeleri ortalama uzunluğu entropiye yakın olan kodlara dönüştürür. Bölüm 6, kaynak hakkında hiçbir tahmin gerektirmeyen kodlar bulur. Bölüm 7 ve 9, gürültülü bir kanaldan mesaj göndermek için tipik kelime çiftlerini kullanır ve orada yine $\sqrt n$ mertebesinde bir düzeltme ortaya çıkar. Bölüm 11'in bir yuvarın büyüklüğüne ihtiyacı vardır. P3, tipleri kendi Bölüm 8'inde Sanov teoremi için kullanır. N16, Shannon, McMillan ve Breiman teoremini ispatlar ve dönüşümlerin entropisini ele alır.

## Başka kitaplar

Thomas Cover ve Joy Thomas eşbölüşüm özelliğini, entropi oranlarını ve tipleri ele alır [@coverthomas2006, Bölüm 3, 4 ve 11]. Imre Csiszár ve János Körner bütün kitaplarını tipler üzerine kurar [@csiszarkorner2011, Bölüm 1 ve 2]. Paul Shields ergodik kaynakları, @def:aepr-ergodic tanımına yakın olarak, blok sayımlarıyla inceler [@shields1996].

## Lean

Mathlib'de `Nat.choose`, `Nat.multinomial` ve nat cinsinden `Real.binEntropy` ikili entropisi vardır [@mathlib2026]. Ayrıca bir güçlü büyük sayılar yasası vardır. Eşbölüşüm özelliği, tipler ve entropi oranları orada bulunamadı.
