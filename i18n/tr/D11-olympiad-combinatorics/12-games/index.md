---
title: Oyunlar, strateji çalma ve Sprague-Grundy teoremi
source: content/D11-olympiad-combinatorics/12-games/index.md
source_hash: "47e62c3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yığında 4 taş var. İki oyuncu sırayla oynuyor ve her hamlede bir ya da iki taş alınıyor. Son taşı alan kazanıyor. Kim kazanır ve nasıl? @fig:cgt-opening bu soruyu iki yolla yanıtlıyor. Solda, 4'ten başlayan bütün oyunların ağacı yapraklardan yukarı doğru etiketlenmiştir. 0 taşlı yığın, hamle sırası kendisinde olan oyuncu için kayıptır. Kayıp bir yığına götüren bir hamlesi olan yığın kazançlıdır. Sağda aynı etiketler bir yığın sırasının üzerinde durur ve kayıp yığınlar 0, 3 ve 6'dır. İlk oyuncu 4'ten bir taş alıp 3 bırakarak kazanır.

::: figure fig:cgt-opening {fig=d11-cgt-opening}
Solda: bir hamlede bir ya da iki taş alınırken 4 taşlı bir yığından başlayan bütün oyunların ağacı. Her düğüm bir yığındır ve çocukları, bir hamle sonraki yığınlardır. 0 yaprağı P ile işaretlenir, P işaretli bir çocuğu olan düğüm N ile işaretlenir ve bütün çocukları N işaretli olan düğüm P ile işaretlenir. Sağda: her hamle için bir okla gösterilen 0'dan 7'ye kadar yığınlar. P işaretli yığınlar 3'ün katlarıdır.
:::

Olimpiyatlar bu türden oyunları sık sorar. İki oyuncu sırayla oynar, ikisi de her şeyi görür ve şans yoktur. Böyle bir oyunda talih bulunmadığı için oyunculardan biri sonucu zorlayabilir. Sorular, hangi oyuncunun ve hangi stratejiyle zorlayacağıdır. Bazen stratejiyi buluruz, bazen de yalnızca var olduğunu ispatlarız.

Kısım 1 bir oyunun konumlarını kurar ve bunları hamle sırası kendisinde olan oyuncu için kazanç ve kayıp olarak etiketler. Kısım 2 oyunları simetriyle kazanır: ikinci oyuncu birincinin hamlelerini kopyalar ya da her hamleyi eşiyle yanıtlar. Kısım 3, Chomp ve Hex dahil bazı oyunları ilk oyuncunun kazandığını, kazandıran hamleyi hiç bilmeden ispatlar. Kısım 4, birkaç yığınlı oyun olan Nim'i, yığınları ikili tabanda yazarak çözer. Kısım 5, geniş bir sınıftaki her oyunu bir Nim yığınına çeviren ve bu tür oyunların toplamlarını çözen Sprague-Grundy teoremini ispatlar. Kısım 6 bu yığınları bilinen bazı oyunlar için hesaplar ve Wythoff oyununda altın oranı bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir oyunun konumlarını P-konumu ve N-konumu olarak etiketlemek ve bir N-konumundan kazandıran bir hamle bulmak;
- bir oyunu simetriyle ya da hamlelerin eşleştirilmesiyle kazanmak ve yanıt hamlesinin her zaman geçerli olduğunu kontrol etmek;
- strateji çalma ile ilk oyuncunun Chomp ve Hex'i kazandığını ya da XOX gibi bir oyunu kaybetmediğini ispatlamak;
- Nim'i Nim toplamı ile çözmek ve yığınların ikili basamaklarından kazandıran bir hamle bulmak;
- Grundy değerlerini mex kuralıyla hesaplamak ve oyunların toplamını Sprague-Grundy teoremiyle çözmek;
- bir çıkarma oyununun periyodunu bulmak ve Kayles oyununun değerlerini ve Wythoff oyununun P-konumlarını kullanmak.

## Ön koşullar

[[proof-by-induction|Tümevarım]] ve [[strong-induction|güçlü tümevarım]], [[proof-by-contradiction|çelişkiyle ispat]], [[well-ordering-principle|iyi sıralama ilkesi]] ve bir doğal sayının [[base-representation|ikili biçimi]] gerekir. Bölüm 2'den, @def:ivt-state-graph içindeki [[state-graph|durum çizgesi]] gerekir. Kısım 2 düzlem çizgeleri için Euler formülünü (@thm:euler-formula) kullanır ve Kısım 6, @def:golden-ratio içindeki [[golden-ratio|altın oran]] $\phi$ sayısını kullanır.
