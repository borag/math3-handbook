---
title: Küme aileleri
source: content/D7-extremal-combinatorics/06-set-systems/01-sset-opening.md
source_hash: "4edd6e4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elemanları küme olan bir kümeye *aile* denir. $[n] = \{1, 2, \dots, n\}$ yazarız ve $\mathcal{P}([n])$, $[n]$'nin bütün $2^n$ alt kümesinin ailesidir. *$k$-küme*, $k$ elemanlı bir kümedir ve $\binom{[n]}{k}$, $[n]$ içindeki bütün $k$-kümelerin ailesidir. Bu ailenin $\binom{n}{k}$ elemanı vardır ve ona $\mathcal{P}([n])$'nin bir *düzeyi* deriz. Bu bölümdeki bütün aileler sonludur, elemanları da öyledir.

## Küçük sayılarla üç soru

*Hiçbir küme bir başkasını içermez.* $[4]$'ün alt kümelerini alın. Altı ikili, kapsama içermeyen bir ailenin 6 elemanı olabileceğini gösterir. 7'nin fazla olduğunu görmek için $[4]$ kümesini her seferinde bir eleman ekleyerek kurun. Bunu yapmanın $4! = 24$ sırası vardır. Her sıra, $\emptyset$'den $[4]$'e kadar beş kümeden geçer ve bunların her biri kendinden öncekini içerir.

Verilen bir kümeden kaç sıra geçer? Bir ikili $2! \cdot 2! = 4$ sırada, bir ya da üç elemanlı bir küme $1! \cdot 3! = 6$ sırada, $\emptyset$ ve $[4]$ kümeleri ise 24 sıranın hepsinde bulunur. Demek ki her küme en az 4 sıra kullanır. Ailenin hiçbir kümesi bir başkasını içermiyorsa, hiçbir sıra bunların ikisinden birden geçmez. Öyleyse en çok $24/4 = 6$ küme vardır.

*Herhangi iki küme kesişir.* Şimdi $[4]$'ten, seçilen herhangi iki ikilinin ortak bir elemanı olacak şekilde ikililer alın. Altı ikili, ayrık ikililerden oluşan üç çift oluşturur: $12$ ile $34$, $13$ ile $24$, $14$ ile $23$. Her çiftten en çok bir ikili, dolayısıyla en çok 3 ikili alabiliriz. İki farklı aile 3'e ulaşır: ortak elemanı 1 olan $12, 13, 14$ ikilileri ve $12, 13, 23$ üçgeni. $n \ge 5$ olmak üzere $[n]$'den alınan ikililer için birinci aile $n - 1$ ikiliye büyür, üçgen ise 3'te kalır.

*Küçük bir gölge.* Pozitif tam sayılardan oluşan $m$ üçlü alın ve bunların en az birinde bulunan bütün ikilileri işaretleyin. İşaretlenen ikililer, üçlülerin *gölgesidir*. Dört üçlünün gölgesinde en az 6 ikili vardır ve $[4]$'ün dört üçlüsünün gölgesinde bu 6 ikiliden fazlası yoktur. Beşinci bir üçlü yeni bir eleman, onunla birlikte de iki yeni ikili içermek zorundadır. Demek ki bu beş üçlünün gölgesinde 8 ikili vardır. Gölgesinde daha az ikili olan beş üçlü var mıdır?

::: example ex:sset-five-triples (Beş üçlünün en az sekiz ikilisi vardır)
Beş üçlünün gölgesinde en çok 7 ikili olduğunu varsayalım. İşaretlenen ikililer en çok 7 ayrıtlı bir çizge oluşturur ve her üçlü bu çizgede bir üçgendir. Dört köşenin yalnızca 4 üçlüsü vardır, bu yüzden üçlüler en az 5 köşe kullanır. Bu köşelerin her biri bir üçgende bulunur, bu yüzden derecesi en az 2'dir. Derecelerin toplamı en çok 14'tür ve $14 < 5 \cdot 3$ olur. Demek ki bir $v$ köşesinin derecesi tam olarak 2'dir.

$v$ köşesi yalnızca bir üçgende bulunur. Onu çıkarın. Geriye en çok $7 - 2 = 5$ ayrıt ve en az 4 üçgen kalır. Ama toplam en çok 5 ayrıtı olan iki üçgen bir ayrıtı paylaşır, dolayısıyla bunlar bir köşegeni çizilmiş bir 4-döngünün iki yarısıdır. Bu çizgenin 5 ayrıtı vardır ve üçüncü bir üçgeni yoktur. Demek ki 5 ayrıt en çok 2 üçgen oluşturur, bu bir çelişkidir. Beş üçlünün en küçük gölgesinde 8 ikili vardır.
:::

Bu türden bir argüman her yeni sayıyla uzar. @sec:sset-kruskal-katona her üçlü sayısı için cevabı bir kerede verir ve bu cevap beş üçlü için 8'dir.

## Bu bölümde neler yapılıyor

@sec:sset-sperner, 24 sıranın sayımını bütün $n$ değerleri için bir eşitsizliğe dönüştürür. @sec:sset-symmetric-chains zincirlere bir bölüntü verir; bu, daha güçlü bir araçtır. Bu araç, vektör toplamlarıyla ilgili bir problemi çözer. @sec:sset-intersecting ve @sec:sset-hilton-milner, herhangi iki kümenin kesiştiği aileleri ele alır. @sec:sset-shadows ve @sec:sset-kruskal-katona en küçük gölgeleri bulur. @sec:sset-traces, bir ailenin daha küçük kümeler üzerindeki izlerine ve küpün köşelerinden oluşan kümelere bakar. @sec:sset-computing kümeleri bilgisayarla listeler.

::: check chk:sset-opening
1. $[5]$'in kaç alt kümesi vardır ve her düzeyde bunlardan kaç tane vardır?
2. $[5]$ içinde $j$ elemanlı verilen bir kümeden geçen sıraları, $5!$ sıra arasından sayın. Bu sayı hangi $j$ için en küçüktür ve bu, kapsama içermeyen aileler için ne verir?
3. $n = 4$ için, herhangi iki ikilinin kesiştiği 3 ikilili ailelerin türleri yalnızca $12, 13, 14$ ailesi ve $12, 13, 23$ üçgeni midir?
:::
