---
title: Bir oranda paylaştırmak
source: content/S9-ratio-and-rate/01-ratio/04-sharing-in-a-ratio.md
source_hash: "78cbe310"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai ile Leo birlikte çıkartma biriktiriyor. 35 çıkartmalık bir paket için Mai 3 madenî para, Leo 4 madenî para ödedi. Çıkartmaları her birinin ödediği paranın oranında, yani $3 : 4$ oranında paylaşmaya karar veriyorlar. Her biri kaç çıkartma alır? Yarı yarıya paylaşmak adil değildir, çünkü Leo daha fazla ödedi. 3 ve 4 çıkartmalık bir pay ise 35 çıkartmanın yalnızca 7'sini kullanır. 35 çıkartmanın hepsini kullanan ve $3 : 4$ oranını koruyan paylara ihtiyacımız var.

## Eşit kutular yöntemi

Mai'nin payını 3 kutu, Leo'nun payını aynı büyüklükte 4 kutu olarak çizin. @fig:rat-share içindeki gibi iki şerit birlikte 7 eşit kutudur ve 35 çıkartmanın hepsini tutar. Demek ki her kutuda $35 \div 7 = 5$ çıkartma vardır. Mai 3 kutu alır, bu $3 \times 5 = 15$ çıkartma eder. Leo 4 kutu alır, bu $4 \times 5 = 20$ çıkartma eder.

::: figure fig:rat-share {fig=s9-rat-share width=0.85}
35 çıkartmayı $3 : 4$ oranında paylaşmak. İki şeritte toplam 7 eşit kutu var, bu yüzden her kutu $35 \div 7 = 5$ eder. Mai'nin 3 kutusu 15, Leo'nun 4 kutusu 20 eder.
:::

Cevabı iki yolla kontrol edin. Paylar bütün çıkartmaları kullanır: $15 + 20 = 35$. Paylar $3 : 4$ oranındadır: 15, 3'lük 5 gruptur; 20, 4'lük 5 gruptur. Yani Leo'ya her 4 çıkartma düşerken Mai'ye 3 çıkartma düşer.

::: definition def:rat-share (Oranda paylaştırmak) {lean="none: the name of a method; the proposition below states what the method gives"}
Bir miktarı $a : b$ gibi bir **oranda paylaştırmak**, miktarı iki parçaya bölmek demektir. Bu parçalar $a : b$ oranındadır ve birlikte bütün miktarı oluşturur.
:::

Aynı sözler üç ya da daha fazla parça için de geçerlidir. $a : b : c$ oranında paylaştırmak, miktarı bu oranda üç parçaya bölmek demektir.

::: proposition prop:rat-share (Bir oranda paylaştırmak)
Bir $T$ miktarı $a : b$ oranında paylaştırılıyor. $u = T \div (a + b)$ olsun. O zaman paylar $a \times u$ ve $b \times u$ olur. Bu iki pay $a : b$ oranındadır ve toplamları $T$'dir.
:::

::: proof
İlk payı $a$ kutu, ikinci payı $b$ kutu olarak çizin ve her kutuya $u$ koyun. O zaman ilk pay $a \times u$, ikinci pay $b \times u$ olur. Bütün kutular aynı miktarı tutar ve ikinci paydaki her $b$ kutuya karşılık ilk payda $a$ kutu vardır. Yani paylar $a : b$ oranındadır. Toplamları $u$'luk $a$ kutu ile $u$'luk $b$ kutudur, yani $u$'luk $a + b$ kutudur. Her kutu $T \div (a + b)$ olduğundan $a + b$ kutu bütün $T$ miktarını verir.
:::

$u$ sayısı bir kutunun büyüklüğüdür. Çıkartmalarda $u = 35 \div 7 = 5$ idi. İspat, yöntemin neden her miktar için işe yaradığını da söyler: kutular her zaman bütünü verir, çünkü $a + b$ tanedir ve her biri bütünün $\tfrac{1}{a + b}$ kadarıdır. Bu, yine @prop:rat-part-to-whole ile aynı şeydir.

::: example ex:rat-share-money (Ödülü paylaşmak)
Üç arkadaş bir yarışmada 120 madenî paralık ödül kazanıyor. Ödülü, her birinin verdiği cevap sayısına göre $1 : 2 : 3$ oranında paylaşıyorlar. Her arkadaş ne kadar alır?

Adım 1. Kutuları sayın. Oranda toplam $1 + 2 + 3 = 6$ kutu vardır.

Adım 2. Bir kutunun büyüklüğünü bulun. $120 \div 6 = 20$, yani bir kutu 20 madenî paradır.

Adım 3. Her terimi bir kutunun büyüklüğü ile çarpın. Paylar $1 \times 20 = 20$, $2 \times 20 = 40$ ve $3 \times 20 = 60$ madenî paradır.

Adım 4. Kontrol edin. $20 + 40 + 60 = 120$ ve $20 : 40 : 60$, $1 : 2 : 3$'ün 20 katıdır.
:::

@fig:rat-concrete içindeki beton da aynı türden bir problemdir: 12 kova $1 : 2 : 3$ oranında paylaştırılıyor. Bir kutu $12 \div 6 = 2$ kovadır.

::: pitfall pit:rat-divide-by-terms (Her terime ayrı ayrı bölmeyin)
35'i $3 : 4$ oranında paylaştırmak için Leo, 35'i 3'e ve 35'i 4'e böler. Yaklaşık 11.7 ve 8.75 bulur. Bu iki sayının toplamı 35 etmez. Ayrıca Leo'nun payı Mai'nin payından küçük çıkar, oysa Leo daha fazla ödedi, bu yüzden payı daha büyük olmalıdır. Miktarı toplam kutu sayısına, yani $3 + 4 = 7$'ye bölün, sonra her terimle çarpın.
:::

## Bir fark bilindiğinde

Bazen problem toplamı değil, payların farkını verir. Mai ile Leo deniz kabuklarını $5 : 3$ oranında topluyor ve Mai'nin Leo'dan 12 kabuğu fazla. Her birinin kaç kabuğu var? @fig:rat-share-known (a) içindeki şeritleri çizin. Mai'nin şeridi Leo'nunkinden 2 kutu fazladır ve bu 2 kutu, fazla olan 12 kabuktur.

::: figure fig:rat-share-known {fig=s9-rat-share-known width=1}
Toplamı verilmeyen problemler. (a) Kabuklar $5 : 3$ oranında ve Mai'nin 12 fazlası var: fazla 2 kutu 12 eder, yani bir kutu 6'dır. (b) Para $2 : 5$ oranında ve Leo'nun 14'ü var: Leo'nun 2 kutusu 14 eder, yani bir kutu 7'dir.
:::

::: example ex:rat-share-difference (Deniz kabukları)
Adım 1. Bilinen miktarın doldurduğu kutuları bulun. Mai'nin 5 kutusu, Leo'nun 3 kutusu var. Mai'nin $5 - 3 = 2$ kutusu fazladır. Bu 2 kutu 12 kabuktur.

Adım 2. Bir kutunun büyüklüğünü bulun. $12 \div 2 = 6$ kabuk.

Adım 3. Her terimi bir kutunun büyüklüğü ile çarpın. Mai'nin $5 \times 6 = 30$, Leo'nun $3 \times 6 = 18$ kabuğu var.

Adım 4. Kontrol edin. $30 - 18 = 12$ ve 30 ile 18, sırasıyla 5'lik 6 grup ve 3'lük 6 gruptur.
:::

## Bir pay bilindiğinde

Bazen problem bir payı verir. Leo'nun parasının Mai'nin parasına oranı $2 : 5$ ve Leo'nun 14 madenî parası var. Mai'nin ne kadar parası var, ikisinin birlikte ne kadar parası var? @fig:rat-share-known (b) içinde Leo'nun 2 kutusu 14 madenî para tutar, yani bir kutu $14 \div 2 = 7$ madenî paradır. Mai'nin 5 kutusu var, bu $5 \times 7 = 35$ madenî para eder. Birlikte 7 kutuları var, bu $7 \times 7 = 49$ madenî para eder.

Bu kısımdaki üç problemin tek bir yöntemi var. Bilinen sayının hangi kutuları doldurduğunu bulun: bütün kutuları mı, fazla kutuları mı, yoksa bir payın kutularını mı. Bir kutuyu bulmak için bölün. Sonra sorunun istediğini bulmak için çarpın.

::: example ex:rat-share-recipe (Yine kreplere dönelim)
Mai'nin tarifi her 2 yumurta için 3 su bardağı un kullanıyor ve Mai'nin 10 yumurtası var. @fig:rat-bars içindeki gibi unu 3 kutu, yumurtayı 2 kutu olarak çizin. Bilinen sayı, bir niceliğin kutularını doldurur: yumurtanın 2 kutusu 10 yumurta tutar. Yani bir kutu $10 \div 2 = 5$ eder ve un $3 \times 5 = 15$ su bardağıdır. Bu, @ex:rat-scale-batches örneğindeki cevabın başka bir yolla bulunmuş hâlidir.
:::

::: check chk:rat-share
1. 45 madenî parayı $4 : 5$ oranında paylaştırın.
2. 60 m ipi $1 : 2 : 3$ oranında paylaştırın.
3. Bir bahçedeki kırmızı ve beyaz güller $3 : 1$ oranındadır. Kırmızı güller beyaz güllerden 24 fazladır. Her renkten kaç gül vardır?
4. Mai'nin yaşı ile büyükannesinin yaşı $1 : 6$ oranındadır. Mai 11 yaşındadır. Büyükannesi kaç yaşındadır?
:::
