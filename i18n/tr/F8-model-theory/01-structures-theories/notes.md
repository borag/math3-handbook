---
title: Notlar
source: content/F8-model-theory/01-structures-theories/notes.md
source_hash: "084df922"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leopold Löwenheim 1915'te, sonsuz bir modeli olan bir cümlenin sayılabilir bir modeli olduğunu ispatladı [@lowenheim1915]. Thoralf Skolem 1934'te doğal sayılarla aynı cümleleri sağlayan ve onlara izomorf olmayan bir yapı kurdu [@skolem1934]. Alfred Tarski ve Robert L. Vaught elemanter genişlemeleri 1957 tarihli bir makalede tanıttı; orada bunlara *aritmetik genişlemeler* (arithmetical extensions) denir [@tarski1957]. Makalede bunlar için test, yönlü aileler için de olmak üzere birleşimler üzerine teorem ve verilen büyüklükler için aşağı ve yukarı doğru teoremler vardır. Bir dipnot, Tarski'nin 1928'de büyüklükler üzerine genel bir teoremi bildiğini söyler.

Jerzy Łoś 1954'te, sonlu modeli olmayan bir teorinin, bir sonsuz büyüklükte kategorikse tam olduğunu yayımladı [@los1954]. Robert L. Vaught aynı yıl tam teoriler üzerine yazdı [@vaught1954]. Łoś ayrıca sayılamaz büyüklüklerin birbiriyle nasıl ilişkili olduğunu sordu; Michael Morley 1965'te cevap verdi [@morley1965]. $\mathbb{Z} + \mathbb{Z}$ üzerine alıştırmanın oyunları Andrzej Ehrenfeucht'a dayanır [@ehrenfeucht1961].

Bir teorinin başka bir teoride yorumlanması, Alfred Tarski, Andrzej Mostowski ve Raphael M. Robinson'ın 1953 tarihli kitabında bir araçtı [@tarski1953]. Bruno Poizat, sanal elemanların elenmesi üzerine 1983 tarihli bir makalede $\mathfrak{M}^{\mathrm{eq}}$ yapısını Saharon Shelah'a atfeder [@poizat1983]. Shelah'ın sınıflandırma üzerine kitabı [@shelah1990] ilk kez 1978'de yayımlandı.

## Buradan nereye

Bölüm 2, Kısım 1.4'ün dört adımıyla modeller kurar ve zincir birleşimlerinin koruduğu cümleleri bulur. Bölüm 4, niceleyicileri elemek için diyagramları kullanır. Bölüm 7'de kısmi elemanter dönüşümler hedef yapı değişmeden genişler. Bölüm 8 sayılabilir modelleri sayar, Bölüm 11 ise kilometre taşını ispatlar. Bölüm 10'da cebirsel kapanış bir boyut kazanır. F9, kümeler teorisinde sayılabilir elemanter alt yapıları kullanır.

## Başka kitaplar

[@marker2002, Bölüm 1 ve 2] ve [@tentziegler2012, Bölüm 1 ve 2] daha hızlı ilerleyen lisansüstü kitaplardır; [@tentziegler2012, Kısım 8.4] sanal elemanları ele alır. [@hodges1993, Bölüm 1-3] çok daha fazla örnek içerir. [@kirby2019] daha yavaştır.

Mathlib'de sabitler eklenmiş dil `FirstOrder.Language.withConstants`, elemanter diyagram `FirstOrder.Language.elementaryDiagram`, aşağı doğru teorem `FirstOrder.Language.exists_elementarySubstructure_card_eq`, Vaught testi de `Cardinal.Categorical.isComplete` adıyla bulunur [@mathlib2026].
