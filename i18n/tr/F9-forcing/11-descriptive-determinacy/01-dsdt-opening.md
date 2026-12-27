---
title: Kim kazanır?
source: content/F9-forcing/11-descriptive-determinacy/01-dsdt-opening.md
source_hash: "bbe3f581"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Beş bit

Oyuncu I ve oyuncu II sırayla bit yazar ve I başlar. Beş bitten sonra oyun biter. Yani I birinci, üçüncü ve beşinci biti, II ise öbür iki biti yazar. Birlerin sayısı $3$ ile bölünebiliyorsa oyuncu I kazanır.

Oyuncu I'in iyi bir planı vardır. $1$ yazar. Ondan sonra II'nin her bitine karşıt bitle cevap verir. O zaman her “II'nin biti, I'in cevabı” ikilisi tek bir $1$ içerir. II ne yaparsa yapsın, birlerin sayısı $1 + 1 + 1 = 3$ olur. @fig:dsdt-opening olası dört oynanışı gösterir.

Şimdi oyun dört bitlik olsun. O zaman son biti II yazar ve plan II'nindir: I'in her bitine karşıt bitle cevap verir. Birlerin sayısı $2$ olur. Bu sayı $3$ ile bölünemez, dolayısıyla II kazanır.

::: example ex:dsdt-table (En çok sekiz hamle)
$n$ hamleyle oynuyoruz ve birlerin sayısının $3$ ile bölümünden kalan $r$ ise I kazanır. Tablo, oyuncu I'in hangi $r$ için kazanmayı garantileyebildiğini gösterir. Diğer bütün kalanlar için II kazanmayı garantileyebilir.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| I'in kazandığı $r$ değerleri | $\{0, 1\}$ | $\emptyset$ | $\{1, 2\}$ | $\emptyset$ | $\{0, 2\}$ | $\emptyset$ | $\{0, 1\}$ | $\emptyset$ |

$n = 2k + 1$ olsun. I önce bir $b$ biti yazar, sonra da karşıt bitlerle cevap verirse $k + b$ tane bir olur. Dolayısıyla I, $k$ ve $k + 1$ sayılarının kalanları için kazanır. II karşıt bitlerle cevap verirse son bitten önce $k$ tane bir vardır, dolayısıyla birlerin sayısı $k$ ya da $k + 1$ olur. Dolayısıyla I başka hiçbir kalan için kazanmaz.

$n = 2k$ olsun. II'nin karşıt cevapları tam olarak $k$ tane bir verir, dolayısıyla I yalnızca $k$ sayısının kalanı için umutlanabilir. Ama orada II'nin başka bir planı vardır. Son ikiliye kadar karşıt bitlerle cevap verir, son ikilide ise I'in bitini kopyalar. O zaman $k - 1$ ya da $k + 1$ tane bir olur. Dolayısıyla II her $r$ için kazanır.
:::

## Her konum için bir plan

Sonlu bir oyunda kazananı özel bir fikir olmadan da bulabiliriz. Sondan geriye doğru gideriz. Bitmiş bir oynanış ya I için iyidir ya da II için iyidir. Hamle sırasının I'de olduğu bir konum, en az bir hamle I için iyi olan bir konuma götürüyorsa I için iyidir. Aksi hâlde bütün hamleler II için iyi olan konumlara götürür ve konum II için iyidir. Hamle sırasının II'de olduğu konumları da aynı şekilde ele alırız.

Böylece her konum iki oyuncudan yalnız biri için iyidir. Bu, baştaki boş konum için de geçerlidir. *Dolayısıyla sonlu bir oyunda oyunculardan birinin bir kazanma planı vardır.* Ernst Zermelo 1913'te, satrançta bir konumun kazanılmış olmasının ne anlama geldiğini sordu [@zermelo1913].

## Son hamle yok

Şimdi oyuncular durmuyor. Şunu yazıyorlar:

$$ x_0, \ x_1, \ x_2, \ x_3, \ \dots $$

Burada çift indisli terimleri I, tek indisli terimleri II yazar. Sonuç sonsuz bir $x$ dizisidir. Oyundan önce sonsuz dizilerden oluşan bir $A$ kümesini sabit tutarız. $x \in A$ ise oyuncu I, $x \notin A$ ise II kazanır.

::: example ex:dsdt-first-games (Bitlerle üç sonsuz oyun)
1. $A$, sonsuz sayıda bir içeren dizilerin kümesi olsun. O zaman I kazanır: her zaman $1$ yazar.
2. $A$, sonlu sayıda bir içeren dizilerin kümesi olsun. O zaman II aynı planla kazanır.
3. $A$ sayılabilir bir $\{a_0, a_1, a_2, \dots\}$ kümesi olsun. O zaman II kazanır. $n$ numaralı hamlesinde, $a_n$ dizisinin bu yerdeki bitinden farklı bir bit yazar. Dolayısıyla her $n$ için $x \ne a_n$ olur.
:::

Geriye doğru giden akıl yürütme artık işlemez, çünkü başlayabileceğimiz bir son yoktur. Bu yüzden şunu sorarız:

> $A$, sonsuz dizilerden oluşan bir küme olsun. İki oyuncudan birinin her zaman bir kazanma planı var mıdır?

Cevap $A$ kümesine bağlıdır. Şunu göreceğiz: *basit* $A$ kümeleri için cevap evettir. *Bütün* $A$ kümeleri için ise, seçim aksiyomu varsa, cevap hayırdır (Kısım 11.7). Bunların arasında ZFC'nin cevabı bilmediği kümeler vardır ve orada cevabı büyük kardinaller belirler. Bu yüzden önce basit bir kümenin ne olduğunu söylemeliyiz.

::: check chk:dsdt-opening
1. Üç bitlik oyunda I, birlerin sayısının çift olmasını istiyor. Hangi oyuncu kazanır?
2. Beş bitlik oyunda I, birlerin sayısının $4$ ile bölünebilmesini istiyor. Hangi oyuncu kazanır?
3. Bitlerden oluşan sonsuz $x$ dizisi bir yerinde $1, 1$ bloğunu içeriyorsa oyuncu I kazanıyor. II için bir plan verin.
4. @ex:dsdt-first-games içindeki üçüncü oyunda, $a_0, a_1, a_2, \dots$ listesinin oyundan önce sabitlenmiş olması önemli midir?
:::
