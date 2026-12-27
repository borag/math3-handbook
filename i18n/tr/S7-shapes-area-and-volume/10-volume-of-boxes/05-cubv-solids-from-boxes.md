---
title: Kutulardan oluşan cisimler
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/05-cubv-solids-from-boxes.md
source_hash: "69d6df35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok cisim tek bir kutu değildir. Bir basamak, bir ev ya da L harfi iki ya da daha fazla kutudan yapılabilir. Bu kısımda bunların hacmini bulacaksınız ve bir kutu büyüdüğünde hacme ne olduğunu göreceksiniz.

## Kutuları birleştirin

Bölüm 6'da bir [[composite-shape|bileşik şekilin]] alanını, onu dikdörtgenlere ayırarak buldunuz. Aynısını bir cisimle de yapabilirsiniz: cismi kutulara ayırın, her kutunun hacmini bulun ve toplayın.

::: example ex:cubv-two-cuts (Bir cisim, iki kesim)
@fig:cubv-composite içindeki cisim 5 cm uzunluğunda ve 3 cm genişliğindedir. Sol parçası 4 cm yüksekliğinde, sağ parçası 2 cm yüksekliğindedir.

\(a) resminde cismi 2 cm yükseklikte yatay olarak kesiyoruz. Alttaki kutu $5 \times 3 \times 2 = 30\ \text{cm}^3$ eder. Üstteki kutu $2 \times 3 \times 2 = 12\ \text{cm}^3$ eder. Toplam $30 + 12 = 42\ \text{cm}^3$ olur.

\(b) kesimi dikine gider. Soldaki kutu $2 \times 3 \times 4 = 24\ \text{cm}^3$ eder. Sağdaki kutu $3 \times 3 \times 2 = 18\ \text{cm}^3$ eder. Toplam $24 + 18 = 42\ \text{cm}^3$ olur.

İki kesim de aynı hacmi verir, çünkü küpler aynıdır. İki kutu üst üste binmemelidir, yoksa bazı küpler iki kez sayılır.
:::

::: figure fig:cubv-composite {fig=s7-cubv-composite width=0.8}
Bir cisim iki yolla iki kutuya kesilmiş. (a) Enine bir kesim. (b) Dikine bir kesim. Gri kutu iki parçadan biridir.
:::

## Bir parçayı çıkarın

Bazen dolu bir kutunun hacmini bulup eksik parçayı çıkarmak daha kolaydır.

::: example ex:cubv-take-away (Bir basamağı oyulmuş kutu)
@fig:cubv-take-away içindeki cisim 6 cm uzunluğunda, 4 cm genişliğinde ve 3 cm yüksekliğinde bir kutudur. Sağ üst köşesinden bir parça kesilmiştir. Parça 2 cm uzunluğunda, 4 cm genişliğinde ve 1 cm yüksekliğindedir. Dolu kutu $6 \times 4 \times 3 = 72\ \text{cm}^3$ eder. Parça $2 \times 4 \times 1 = 8\ \text{cm}^3$ eder. Böylece cismin hacmi $72 - 8 = 64\ \text{cm}^3$ olur.
:::

::: figure fig:cubv-take-away {fig=s7-cubv-take-away width=0.75}
(a) Bir parçası kesilmiş bir kutudan yapılan cisim. (b) Dolu kutu; eksik parça gri renkte.
:::

## Aynı hacim, farklı kutular

Kim'in 1 cm'lik 24 küpü var. Kutular yapıyor ve her seferinde 24 küpün hepsini kullanıyor. Her kutunun hacmi $24\ \text{cm}^3$'tür ama kutular farklı görünür. Altı kutu yapabilir: $1 \times 1 \times 24$, $1 \times 2 \times 12$, $1 \times 3 \times 8$, $1 \times 4 \times 6$, $2 \times 2 \times 6$ ve $2 \times 3 \times 4$.

$1 \times 1 \times 24$ kutusu uzun ve ince bir çubuktur. $2 \times 3 \times 4$ kutusu küpe en yakın olandır. Bölüm 11'de, hacimleri aynı olsa da bu kutuları sarmak için farklı miktarda karton gerektiğini göreceksiniz.

## Her ayrıtı iki katına çıkarın

Bir kutu büyürse hacme ne olur? @fig:cubv-double içindeki resme bakın. Ayrıtları 1 cm olan bir küpün hacmi $1\ \text{cm}^3$'tür. Her ayrıtı 2 cm'ye çıkarırsanız küp $2 \times 2 \times 2 = 8$ küçük küp alır. Ayrıtlar 3 cm olunca 27 küp alır.

::: figure fig:cubv-double {fig=s7-cubv-double width=0.7}
Ayrıtları 1 cm, 2 cm ve 3 cm olan küpler. Sırasıyla 1 cm'lik 1, 8 ve 27 küp alırlar.
:::

::: proposition prop:cubv-double (Her ayrıtı iki katına çıkarın)
Bir kutunun uzunluğunu, genişliğini ve yüksekliğini iki katına çıkarırsanız hacmi 8 katına çıkar.
:::

::: proof (Neden işe yarar)
Yeni kutunun boyutları $2l$, $2w$ ve $2h$'dir. Hacmi $2l \times 2w \times 2h = (2 \times 2 \times 2) \times (l \times w \times h) = 8 \times l \times w \times h$ olur. Her iki katına çıkarma bir 2 çarpanı verir ve üç boyut vardır.
:::

@fig:cubv-base-height içindeki kutu $5 \times 4 \times 3 = 60\ \text{cm}^3$ eder. Ayrıtları iki katına çıkarılmış bir kutu $10 \times 8 \times 6 = 480\ \text{cm}^3$ eder ve $480 = 8 \times 60$'tır. Yalnızca yüksekliği iki katına çıkarırsanız hacim $5 \times 4 \times 6 = 120\ \text{cm}^3$ olur, yani yalnızca 2 katına çıkar.

::: pitfall pit:cubv-double-twice (Ayrıtlar iki katı, hacim iki katı değil)
Canan, ayrıtları iki katına çıkarılmış bir kutunun iki katı kadar şey aldığını düşünüyor. Oysa 8 katı kadar alır. 2 cm'lik bir küp, 1 cm'lik 2 küp değildir. 1 cm'lik 8 küptür.
:::

::: check chk:cubv-solids
1. Bir cisim, 6 cm × 2 cm × 2 cm'lik bir kutudan ve onun üstündeki 2 cm × 2 cm × 3 cm'lik bir kutudan oluşuyor. Hacmini bulun.
2. 5 cm × 5 cm × 4 cm'lik bir kutunun içinden 1 cm × 1 cm × 4 cm'lik bir delik açılmıştır. Geriye kalan hacmi bulun.
3. 1 cm'lik 12 küple yapabileceğiniz iki farklı kutuyu yazın.
4. Bir küpün ayrıtları 3 cm. Başka bir küpün ayrıtları 6 cm. İkincinin hacmi birincinin kaç katıdır?
:::
