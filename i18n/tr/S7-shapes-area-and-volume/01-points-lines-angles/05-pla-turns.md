---
title: Dönüşler ve yönler
source: content/S7-shapes-area-and-volume/01-points-lines-angles/05-pla-turns.md
source_hash: "1a2e5305"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açı, bir dönüş miktarıdır. Bu kısımda vücudunuzu, bir göstergeyi ve bir saatin ibrelerini döndüreceksiniz. Bir şeyin ne kadar ve hangi yöne döndüğünü söylemeyi öğreneceksiniz.

## Ne kadar: çeyrek, yarım ve tam dönüşler

Ayağa kalkın ve pencereye bakın. Olduğunuz yerde tekrar pencereye bakana kadar dönün. Bir **tam dönüş** yaptınız: başladığınız yöne dönene kadar tam bir tur. Tam dönüşün yarısı bir yarım dönüştür ve sizi ters yöne baktırır. Tam dönüşün dörtte biri bir çeyrek dönüştür. @fig:pla-turns, yukarı bakarak başlayan bir göstergenin dört dönüşünü gösteriyor.

::: figure fig:pla-turns {fig=s7-pla-turns width=0.85}
Bir gösterge yukarıyı göstererek başlar (kesik çizgiyle gösterilmiştir) ve bir saatin ibreleri gibi döner.
:::

Dönüşler, Kısım 3'teki açılarla eşleşir.

- Bir çeyrek dönüş, bir dik açıdır.
- Bir yarım dönüş, iki dik açıya eşit olan bir doğru açıdır.
- Dörtte üç dönüş, üç dik açıdır.
- Bir tam dönüş, dört dik açıdır (@prop:pla-four-right).

## Hangi yöne: saat yönü ve saat yönünün tersi

Bir dönüş iki yöne gidebilir. Bir saatin ibreleri bir yöne döner: 12'den 1'e, 2'ye ve böyle devam eder. Saatin ibreleriyle aynı yöne olan bir dönüşün yönü **saat yönü**dür. Öbür yöne olan bir dönüşün yönü **saat yönünün tersi**dir. Bu yüzden bir dönüşü anlatmak için iki şey söyleyin: ne kadar ve hangi yöne. “Saat yönünde bir çeyrek dönüş” tam bir anlatımdır.

## Kuzey, doğu, güney ve batı

Bir harita dört yön kullanır: kuzey, doğu, güney ve batı. Çoğu haritada kuzey yukarıda, doğu sağdadır. @fig:pla-compass, kuzeye bakan Eren'i gösteriyor. Saat yönünde bir çeyrek dönüş onu doğuya baktırır. Saat yönünde iki çeyrek dönüş daha onu önce güneye, sonra batıya baktırır.

::: figure fig:pla-compass {fig=s7-pla-compass width=0.7}
Solda: Eren kuzeye bakar ve doğuya bakmak için saat yönünde bir çeyrek dönüş yapar. Sağda: yelkovan 12'den 3'e bir çeyrek dönüş yapar.
:::

Bir saatin yelkovanı 60 dakikada bir tam dönüş yapar. 15 dakikada bu dönüşün dörtte birini yapar: @fig:pla-compass içindeki gibi 12'den 3'e. 30 dakikada bir yarım dönüş yapar: 12'den 6'ya. “Çeyrek geçiyor” ve “buçuk” dememizin nedeni budur (S2, Bölüm 11).

::: example ex:pla-face-where (Eren nereye bakıyor?)
Eren doğuya bakıyor. Bir yarım dönüş yapıyor. Şimdi batıya bakıyor, çünkü yarım dönüş onu ters yöne baktırır. Sonra saat yönünün tersine bir çeyrek dönüş yapıyor. Batıdan saat yönünün tersine bir çeyrek dönüş onu güneye baktırır.
:::

## Bir yönde dörtte üç, öbür yönde dörtte bir

Canan kuzeye bakıyor ve saat yönünde dörtte üç dönüş yapıyor. Kim kuzeye bakıyor ve saat yönünün tersine bir çeyrek dönüş yapıyor. Canan batıya bakıyor, Kim de batıya bakıyor. Bu bir rastlantı mı?

::: proposition prop:pla-three-quarters (Aynı yöne giden iki yol)
Herhangi bir yönden başlayınca, saat yönünde dörtte üç dönüş ile saat yönünün tersine bir çeyrek dönüş aynı yönde biter.
:::

::: proof (Neden işe yarar)
Herhangi bir yönden başlayın. Saat yönünde dörtte üç dönüş yapın, sonra saat yönünde bir çeyrek dönüş daha yapın. İki dönüş birlikte dört çeyrek yapar, bu da bir tam dönüştür. Yani yine başlangıç yönüne bakarsınız. Bu, saat yönünde bir çeyrek dönüşün, dörtte üç dönüşün bittiği yeri başlangıca geri götürdüğünü söyler. O hâlde bunu geri alan saat yönünün tersineki bir çeyrek dönüş, başlangıcı dörtte üç dönüşün bittiği yere götürür. Yani iki dönüş aynı yönde biter.
:::

Aynı biçimde, saat yönünde bir yarım dönüş ile saat yönünün tersine bir yarım dönüş aynı yönde biter, çünkü iki yarım dönüş bir tam dönüş yapar.

## Oyun: Robot dönüşleri

İki oyunculu bir oyun. Kareli kâğıda, @fig:pla-robot-game içindeki gibi 6'ya 4 karelik bir tahta çizin. Dört kareyi kaya olarak boyayın. Bir köşe kareye bir robot, başka bir kareye bir bayrak koyun. Robot kuzeye bakar.

::: figure fig:pla-robot-game {fig=s7-pla-robot-game width=0.5}
Oyunun tahtası. F F R F F F L F kartları robotu bayrağa götürür.
:::

Robot üç karta uyar. F onu bir kare ileri götürür. R onu bulunduğu karede saat yönünde bir çeyrek dönüş yaptırır. L onu bulunduğu karede saat yönünün tersine bir çeyrek dönüş yaptırır.

1. Bir oyuncu, robotu bayrağa götüren bir kart listesi yazar. Robot tahtada kalmalı ve bir kayanın üstüne çıkmamalıdır.
2. Öbür oyuncu robotu kart kart ilerletir ve listeyi kontrol eder.
3. Liste işe yararsa, ilk oyuncu, kart sayısı 12'den kaç eksikse o kadar puan alır. İşe yaramazsa ikinci oyuncu 3 puan alır.
4. Sonra oyuncular yer değiştirir ve bayrağı ve kayaları yeni karelere taşır.

@fig:pla-robot-game içindeki listede 8 kart var. Aynı tahtada işe yarayan 8 kartlık başka bir liste bulabilir misiniz?

::: check chk:pla-turns
1. Kim güneye bakıyor. Saat yönünde bir çeyrek dönüş yapıyor. Şimdi nereye bakıyor?
2. Yelkovan 5:15'ten 5:45'e kadar ne kadar döner?
3. Eren saat yönünün tersine dörtte üç dönüş yapıyor. Saat yönünde hangi dönüş aynı yönde biter?
:::
