---
title: Oyunu adil yapmak
source: content/S13-data-and-chance/10-fair-games/03-fair-price.md
source_hash: "b4ea8efd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınıf, çark tezgâhındaki bir oyun için 3 almak istiyor. Leo fiyatın adil olduğunu söylüyor, çünkü bir oyuncu fiyatın iki katı olan 6 kazanabilir. Uzun vadede hangi taraf kazanır, oyuncular mı sınıf mı?

## Adil fiyat

::: definition def:fair-price (Adil fiyat) {lean="none: the school name for the price of a game equal to the expectation of its win"}
Bir oyunun kazancının beklenen değerine, oyunun **adil fiyat**ı denir. Fiyatı adil fiyata eşit olan oyun adildir.
:::

Her oyunda oyuncu fiyatı öder ve kazancını alır. Kazanç fiyattan fazlaysa oyuncu farkı kazanır, azsa farkı kaybeder. @fig:fair-level içindeki şekil, çarkın dört parçasının kazançlarını ve kayıplarını iki fiyat için gösteriyor.

::: figure fig:fair-level {fig=s13-fair-level width=0.95}
Çarkın dört eşit parçası 6, 2, 0 ve 0 kazandırır ve bir çizgi fiyatı gösterir. Çizginin üstünde bir sütun, oyuncunun fiyatın üzerinde kazandığını gösterir. Çizginin altında bir boşluk, oyuncunun kaybettiğini gösterir. (a) 3 fiyatında kazançlar 3, kayıplar 7 eder. (b) 2 fiyatında ikisi de 4 eder.
:::

::: proposition prop:fair-balance (Adil fiyatta kazançlar ve kayıplar dengelenir)
Bir oyun $p_1, \ldots, p_k$ olasılıklarıyla $w_1, \ldots, w_k$ kazançlarını verir ve fiyatı $c$'dir. $G$, $c$'nin üstündeki kazançlar üzerinden $p_i \times (w_i - c)$ toplamı, $L$ ise $c$'nin altındaki kazançlar üzerinden $p_i \times (c - w_i)$ toplamı olsun. O zaman $E = c + G - L$ olur. Buna göre $G = L$ olması, ancak ve ancak $c$'nin adil fiyat olmasıyla eşdeğerdir.
:::

::: proof
Her kazancı fiyatla yazın. $c$'nin üstündeki bir kazanç $w_i = c + (w_i - c)$, $c$'nin altındaki bir kazanç $w_i = c - (c - w_i)$ ve $c$'ye eşit bir kazanç $c$'dir. Bunların her birini kendi $p_i$ olasılığıyla çarpın ve hepsini toplayın. $c$ içeren kısımlar $c \times (p_1 + \ldots + p_k) = c \times 1 = c$ verir. Diğer kısımlar, $c$'nin üstündeki kazançlar için $G$ verir ve $c$'nin altındaki kazançlar için $L$ çıkarır. Böylece $E = c + G - L$ olur. Bu da ancak $G = L$ olduğunda $c$'ye eşittir.
:::

$G$ ve $L$, oyuncunun beklenen kazancı ve beklenen kaybıdır. Çarkın her parçasının olasılığı $\tfrac{1}{4}$'dir. 3 fiyatında $G = \tfrac{1}{4} \times 3$ ve $L = \tfrac{1}{4} \times 7$ olur, bu yüzden oyuncu oyun başına ortalama $\tfrac{1}{4} \times 4 = 1$ kaybeder. 400 oyunda sınıf 1200 alır ve yaklaşık 800 öder. 2 fiyatında kazançlar ve kayıplar dengelenir ve oyun adil olur.

::: example ex:fair-raffle-price (Bir örnek: çekilişin fiyatı)
@ex:fair-raffle ile verilen çekilişin adil fiyatı 0.9'dur. Okul biletleri tanesi 2'ye satıyor. 100 bilet 200 getirir, ödüller 90'a mal olur ve okul 110 kazanır. Çekiliş alıcılar için adil değildir ve amacı da budur: para bir okul gezisinin masraflarını karşılar.
:::

::: example ex:fair-top-prize (Örnek olmayan bir durum: fiyat ve büyük ödül)
Leo, 3 fiyatını 6 olan büyük ödülle karşılaştırdı. Bu karşılaştırma adillik hakkında bize hiçbir şey söylemez. $\tfrac{1}{1\,000\,000}$ olasılıkla 1000 ödeyen ve aksi hâlde hiçbir şey ödemeyen bir oyunun büyük ödülü, 1 olan fiyatın çok üstündedir. Ama adil fiyatı yalnızca $\tfrac{1000}{1\,000\,000} = 0.001$'dir.
:::

## Adil olmayan bir oyun için puanlar

İki oyunculu bir oyunu puanlarla da adil yapabiliriz. Oyuncuların oyun başına puanlarının beklenen değerleri eşitse, puanlı oyuna adil diyoruz. Her kazanç 1 puan veriyorsa bu, @sec:fair-game içindeki adil oyundur.

::: proposition prop:fair-points (Oyunu adil yapan puanlar)
İki oyunculu bir oyunda Mai $p$ olasılıkla, Leo $q$ olasılıkla kazanır. Mai bir kazanç için $a$ puan, Leo $b$ puan alır. $a : b$ oranı $q : p$ oranına denkse puanlı oyun adildir.
:::

::: proof
Mai'nin oyun başına puanı $p$ olasılıkla $a$, aksi hâlde 0'dır, bu yüzden beklenen değeri $p \times a$'dır. Aynı biçimde Leo'nun puanlarının beklenen değeri $q \times b$'dir. $a : b$ ve $q : p$ oranları [[equivalent-ratios|denk oranlar]] olduğundan, $a = q \times t$ ve $b = p \times t$ olacak şekilde bir $t$ sayısı vardır. O zaman $p \times a = p \times q \times t = q \times b$ olur.
:::

::: example ex:fair-make-product (Çarpım oyununu adil yapmak)
@ex:fair-product içindeki çarpım oyununda her oyuncu bir kazanç için kaç puan almalı?

Adım 1. Mai $p = \tfrac{3}{4}$ ile, Leo $q = \tfrac{1}{4}$ ile kazanır.

Adım 2. $q : p$ oranı $\tfrac{1}{4} : \tfrac{3}{4}$'tür ve bu $1 : 3$'e denktir. Yani Mai bir kazanç için 1 puan, Leo 3 puan alır.

Adım 3. Her biri bir kez olmak üzere 36 ikiliyle kontrol edin. Mai 27 oyun kazanır ve 27 puan alır, Leo 9 oyun kazanır ve $9 \times 3 = 27$ puan alır. İki beklenen değer de $\tfrac{3}{4} \times 1 = \tfrac{1}{4} \times 3 = \tfrac{3}{4}$'tür.
:::

::: pitfall pit:fair-scores (Adil olmak, eşit skor demek değildir)
@sec:fair-game başındaki yazı tura oyunu adildir, ama 20 oyundan sonra Mai'nin 13, Leo'nun 7 puanı olabilir. Leo birkaç oyuna bakarak oyunun adil olmadığına karar vermemelidir. Adillik olasılıklarla ve beklenen değerlerle ilgilidir ve birkaç oyun bunları göstermez.
:::

::: check chk:fair-price
1. Bir oyun $\tfrac{1}{4}$ olasılıkla 10 öder, aksi hâlde hiçbir şey ödemez. Adil fiyatını bulun.
2. Bir tezgâh, @ex:fair-die ile verilen zar oyunu için 2 alıyor. Uzun vadede hangi taraf kazanır ve oyun başına ortalama ne kadar?
3. Mai bir oyunu $\tfrac{2}{3}$ olasılıkla, Leo $\tfrac{1}{3}$ olasılıkla kazanır. Mai bir kazanç için 1 puan alıyor. Leo kaç puan almalı?
4. Sınıf çark oyunu için 3 alıyor. 400 oyundan sonra sınıf yaklaşık ne kadar kazanır?
:::
