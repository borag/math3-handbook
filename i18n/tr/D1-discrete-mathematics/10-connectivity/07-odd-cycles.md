---
title: İki parçalı çizgeler ve tek uzunlukta döngüler
source: content/D1-discrete-mathematics/10-connectivity/07-odd-cycles.md
source_hash: "e1170422"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 9, köşeleri iki tarafa ayrılan ve her ayrıtı iki taraf arasında olan bir çizgeye iki parçalı çizge dedi. Bir çizgenin iki parçalı olduğunu göstermek için iki tarafı vermek yeterlidir. Olmadığını göstermek için bir engele ihtiyacınız vardır. Bu kısım, verilecek kısa bir engelin her zaman bulunduğunu gösterir: uzunluğu tek sayı olan bir döngü.

## Teorem

Bir iki parçalı çizgenin iki tarafını beyaz ve siyaha boyayın. Bir yürüyüş her adımda rengi değiştirir, bu yüzden kapalı bir yürüyüşün adım sayısı çifttir. Özel olarak, iki parçalı bir çizgede, uzunluğu tek sayı olan döngü yoktur. Bunun karşıtı bu kısmın teoremidir.

::: theorem thm:bipartite-odd-cycle (İki parçalı çizgeler ve uzunluğu tek sayı olan döngüler)
Bir çizge ancak ve ancak uzunluğu tek sayı olan bir döngüsü yoksa iki parçalıdır.
:::

::: proof
“Gerek” kısmını yukarıda gösterdik. “Yeter” kısmı için $G$'nin, uzunluğu tek sayı olan döngüsü olmadığını varsayalım. Her bileşeni ayrı ayrı iki tarafa ayırmak yeterlidir, çünkü bileşenlerin tarafları bir araya gelince $G$ için tarafları verir. O hâlde $G$ bağlantılı olsun ve bir $s$ köşesi seçin. $d(s, v)$ çift olan $v$ köşelerini bir tarafa, $d(s, v)$ tek olan köşeleri öbür tarafa koyun.

Bir $uv$ ayrıtının iki ucu da aynı tarafta olsun. Bu durumda $d(s, u)$ ile $d(s, v)$ ya ikisi de çift ya da ikisi de tektir. $s$'den $u$'ya bir en kısa yol, $uv$ ayrıtı ve $v$'den $s$'ye dönen bir en kısa yol alın. Bu, uzunluğu $d(s, u) + 1 + d(s, v)$ olan kapalı bir yürüyüştür ve bu uzunluk tek sayıdır. @prop:conn-odd-closed-walk gereğince yürüyüş, uzunluğu tek sayı olan bir döngü içerir. Bu bir çelişkidir. Demek ki her ayrıt iki tarafı birleştirir ve $G$ iki parçalıdır.
:::

::: lean thm:bipartite-odd-cycle
:::

İspat bir algoritmadır. Her bileşenin bir köşesinden genişlik öncelikli arama yapın ve her köşeye, uzaklığının tek ya da çift oluşunu renk olarak verin. Sonra her ayrıtı kontrol edin. Hiçbir ayrıt aynı renkli iki köşeyi birleştirmiyorsa boyama, $G$'nin iki parçalı olduğunu gösterir. Bir $uv$ ayrıtı birleştiriyorsa $d(s, u) = d(s, v)$ olur, çünkü bir ayrıtın uçlarının uzaklıkları en çok 1 farklıdır. $u$'dan ve $v$'den arama ağacında yukarı çıkın ve iki yol bir $w$ köşesinde buluşana kadar sürdürün. İki ağaç yolu ve $uv$ ayrıtı, uzunluğu $2(d(s, u) - d(s, w)) + 1$ olan bir döngü oluşturur ve bu uzunluk tek sayıdır. @fig:odd-cycle-bipartite içindeki resim iki durumu da gösterir.

::: figure fig:odd-cycle-bipartite {fig=d1-odd-cycle-bipartite width=0.75}
Üstteki 0 köşesine olan uzaklığın tek ya da çift oluşuna göre iki renk; uzaklık her köşenin yanında yazılıdır. Uzaklığı tek sayı olan köşeler içi boş çizilmiştir. Solda: her ayrıt içi boş bir köşeyi içi dolu bir köşeyle birleştirir, bu yüzden çizge iki parçalıdır. Sağda: kiriş, 1 uzaklıktaki iki köşeyi birleştirir ve 0'a giden ağaç yollarıyla birlikte renkli çizilmiş, uzunluğu tek sayı olan döngüyü kapatır.
:::

`examples/D1/bfs` içindeki `TwoColour` fonksiyonu bunu yapar. İki renkle bir boyama ya da uzunluğu tek sayı olan bir döngü döndürür ve çalışma süresi $n + m$ ile orantılıdır. Her iki cevap da elle kontrol edilebilir. Bu, bir algoritmanın iyi bir özelliğidir: cevap kendi ispatını taşır.

::: example ex:conn-bipartite-tests (Üç çizge)
$Q_d$ hiperküpü iki parçalıdır: çift sayıda 1 içeren kelimeler bir tarafı oluşturur. Petersen çizgesi iki parçalı değildir: dıştaki beş köşe uzunluğu 5 olan bir döngü oluşturur. $C_n$ döngüsü ancak ve ancak $n$ çiftse iki parçalıdır. Genel olarak, içinde uzunluğu tek sayı olan döngü bulunan bir çizge, başka ne içerirse içersin, iki parçalı değildir; çünkü iki parçalı bir çizgenin her alt çizgesi iki parçalıdır.
:::

::: pitfall pit:conn-odd-closed-walk (Uzunluğu tek sayı olan bir kapalı yürüyüş yeterlidir)
Bir çizgenin iki parçalı olmadığını göstermek için, @prop:conn-odd-closed-walk gereğince, uzunluğu tek sayı olan herhangi bir kapalı yürüyüşü verebilirsiniz. Ama bir çizgenin iki parçalı olduğuna kanıt olarak çift uzunluklu bir kapalı yürüyüş veremezsiniz: $K_3$ çizgesinde uzunluğu 2 olan $(1, 2, 1)$ kapalı yürüyüşü vardır ve $K_3$ iki parçalı değildir.
:::

::: check chk:conn-bipartite
1. @fig:walk-trail-path içindeki çizge iki parçalı mı? İki tarafı ya da uzunluğu tek sayı olan bir döngü verin.
2. Bir ayrıtı çıkarılmış $K_4$ iki parçalı mı?
3. Bağlantılı bir çizge iki parçalıdır. Köşeleri kaç farklı biçimde iki tarafa ayrılabilir?
:::
