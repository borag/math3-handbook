---
title: Değişmeyen şey
source: content/D11-olympiad-combinatorics/02-invariants/01-ivt-what-stays.md
source_hash: "d9d479f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tahtaya $1, 2, \dots, 10$ sayılarını yazın. Bir hamlede iki sayı silinir, diyelim $a$ ve $b$, ve yerlerine $\lvert a - b \rvert$ yazılır. Her hamle tahtadaki sayıları bir azaltır, bu yüzden dokuz hamleden sonra tek bir sayı kalır. Bu sayı 8 olabilir mi?

Okumaya devam etmeden önce @fig:ivt-board içindeki gibi birkaç oyun deneyin. Son sayı oyundan oyuna değişir ve hangi değerlerin mümkün olduğunu henüz bilmiyoruz. Ama bir şey değişmez. Tahtadaki sayıların toplamı her hamlede azalır ve çift bir sayı kadar azalır: hamle $a + b$ toplamını çıkarır, $\lvert a - b \rvert$ ekler ve şu eşitlik geçerlidir:
$$ a + b - \lvert a - b \rvert = 2 \min(a, b) . $$
Yani toplamın paritesi hiç değişmez. Başlangıçta toplam $1 + 2 + \dots + 10 = 55$'tir; bu, tek sayıdır. Sonda toplam son sayıdır, bu yüzden son sayı da tek sayıdır ve 8 olamaz.

::: figure fig:ivt-board {fig=d11-ivt-board}
1'den 10'a kadar olan sayılarla bir oyun. Her satır, bir hamle daha yapıldıktan sonraki tahtadır ve gölgeli iki sayı bir sonraki hamlede silinir. Toplam 55'ten 35'e düşer ve hep tek sayı olarak kalır.
:::

Bu argüman belirli bir oyunu izlemedi. Hiçbir hamlenin değiştirmediği bir nicelik buldu ve bu niceliğin başlangıçtaki değerini hedefteki değeriyle karşılaştırdı. Bu bölüm böyle niceliklerle ilgilidir.

## Durumlar, hamleler ve durum çizgesi

Tek oyunculu bir bulmacada ya da oyunda konumlar ve bir konumdan başka bir konuma geçme kuralları vardır. Bunu tek tip bir biçimde anlatırız.

::: definition def:ivt-state-graph (Durum çizgesi)
Bir süreç, bir $S$ durumlar kümesinden ve bir hamleler kümesinden oluşur: her hamle bir $s$ durumunu bir $t$ durumuna götürür. Sürecin **durum çizgesi** (state graph), köşe kümesi $S$ olan ve $s$'den $t$'ye her hamle için $s$'den $t$'ye bir ayrıt içeren yönlü çizgedir. Sonlu (boş da olabilen) bir hamle dizisi $s$'yi $t$'ye götürüyorsa, yani durum çizgesinde $s$'den $t$'ye yönlü bir [[walk|yürüyüş]] varsa, $t$ durumuna $s$'den erişilebilir denir.
:::

::: lean def:ivt-state-graph
:::

Tahta oyununda durumlar, tahtada herhangi bir sırayla durabilen sayı listeleridir ve bir hamle bir silme işlemidir. On beş bulmacasında durumlar, taşların ve boş karenin dizilişleridir.

Çoğu zaman her hamle başka bir hamleyle geri alınabilir. On beş bulmacasında taşı geri kaydırırız. O zaman durum çizgesinin her ayrıtının ters yönlü bir ayrıtı vardır ve çizgeyi yönsüz bir çizge olarak okuyabiliriz. $s$'den erişilebilen durumlar, o zaman $s$'nin [[connected-component|bağlantılı bileşeni]] olur ve erişilebilir olmak bir [[equivalence-relation|denklik bağıntısıdır]]. Tahta oyunu geri alınamaz, çünkü her hamle tahtayı kısaltır.

::: definition def:ivt-invariant (Sürecin değişmezi)
Bir sürecin durumlar kümesi üzerinde tanımlı bir $f$ fonksiyonu, bir $s$ durumundan bir $t$ durumuna giden her hamle için $f(t) = f(s)$ sağlıyorsa $f$'ye o **sürecin değişmezi** (invariant of a process) denir.
:::

::: lean def:ivt-invariant
:::

$f$'nin değerleri sayılar, kalanlar, kalan ikilileri ya da başka herhangi bir şey olabilir. Tanım yalnızca bir şey ister: tek bir hamle bile $f$'yi değiştirmez.

::: proposition prop:ivt-unreachable (Değişmez testi)
$f$ bir sürecin değişmezi olsun. $t$, $s$'den erişilebilirse $f(t) = f(s)$ olur. Yani $f(t) \ne f(s)$ ise $t$'ye $s$'den ulaşılamaz.
:::

::: proof
$s = s_0, s_1, \dots, s_k = t$, $s$'den $t$'ye giden bir hamle dizisi boyunca durumlar olsun. $f(s_i) = f(s)$ eşitliğini $i$ üzerinden [[proof-by-induction|tümevarımla]] gösteririz. $i = 0$ için $s_0 = s$ olduğundan eşitlik geçerlidir. $f(s_i) = f(s)$ ise, bir hamle $s_i$'yi $s_{i+1}$'e götürdüğünden $f(s_{i+1}) = f(s_i) = f(s)$ olur. $i = k$ için $f(t) = f(s)$ buluruz.
:::

::: lean prop:ivt-unreachable
:::

Bu ispat, D1 Bölüm 16'daki gibi, bir [[loop-invariant|döngü değişmezinin]] döngü durduğunda geçerli olduğunun ispatıdır: her turda bir hamle yapan bir döngüsü olan bir program düşünün.

Küçük bir süreç için durum çizgesinin tamamını çizebiliriz. Bir masaya üç madenî para koyun ve bir hamlede herhangi ikisini çevirin. Sekiz durum, T (tura) ve Y (yazı) harflerinden oluşan dizgilerdir ve @fig:ivt-state-graph çizgeyi gösteriyor. Bir hamle tura sayısını $-2$, $0$ ya da $+2$ kadar değiştirir, bu yüzden tura sayısının paritesi bir değişmezdir. Bu parite durumları dörder durumluk iki gruba ayırır ve resim, her grubun içinde her durumdan öbür her duruma ulaşılabildiğini gösterir.

::: figure fig:ivt-state-graph {fig=d11-ivt-state-graph}
Bir hamlede ikisi çevrilen üç madenî paranın durum çizgesi. Her durumun üç komşusu vardır. Çizge iki bileşene ayrılır: tura sayısı çift olan durumlar (solda) ve tek olan durumlar (sağda).
:::

## Değişmez nasıl aranır

Bir değişmez üreten bir kural yoktur, ama bakmak için iyi yerler vardır. Bir hamlenin duruma ne yaptığını sembollerle yazın ve neyi değiştirmediğini sorun. Bu bölümün adayları şunlardır.

- 2 modülünde alınan bir toplam ya da bir sayım: Kısım 2.
- Bir $n$ modülünde alınan bir toplam, bir sayım ya da bir ağırlıklı toplam: Kısım 3.
- Kareler toplamı, bir çarpım ya da durumdaki sayılar üzerinde başka bir simetrik ifade: Kısım 4.
- Bir permütasyonun paritesi: Kısım 5.

Çoğu zaman ilk aday başarısız olur ve başarısız oluş biçimi bir sonrakini gösterir. Tahtada toplamın kendisi değişir ama yalnızca çift miktarlarda değişir ve bu, 2 modülünde toplama götürdü.

Bir değişmez yalnızca bir şeyin olamayacağını ispatlayabilir. Bir şeyin olabileceğini asla ispatlamaz: aynı değeri alan iki durum yine de farklı bileşenlerde olabilir. Kısım 6 buna geri döner.

::: check chk:ivt-what-stays
1. $1, 2, \dots, 10$ tahtasında bir hamle $a$ ve $b$'yi silsin ve yerlerine $a + b$ yazsın. Son sayı kaçtır ve neden?
2. Bir hamlede bir madenî para çevrildiğinde iki madenî paranın durum çizgesini çizin. Sonra bir hamlede iki para da çevrildiğinde çizin. Her çizgenin kaç bileşeni var?
3. $a, b \mapsto \lvert a - b \rvert$ hamlelerine dönün. Tahtadaki en büyük sayının hiçbir zaman büyümediğini gösterin. Bu, son sayı hakkında ne söylüyor?
:::
