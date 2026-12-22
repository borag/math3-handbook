---
title: Simetri ve eşleştirme
source: content/D11-olympiad-combinatorics/12-games/02-cgt-pairing.md
source_hash: "b71e3fca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:cgt-zermelo ile yapılan etiketleme, ilke olarak her sonlu oyunu çözer. Ama çok sayıda konumu olan bir oyun elle etiketlenemez. Tek satırda anlatabileceğimiz bir strateji çoğu zaman daha iyidir. Bu türden en eski strateji, diğer oyuncuyu kopyalamaktır.

## Diğer oyuncuyu kopyalamak

Bir masanın üzerinde 5'er taştan oluşan iki yığın var. Bir hamle, bir yığından istenen pozitif sayıda taş almaktır. Son taşı alan oyuncu kazanır. İkinci oyuncu kazanır: birinci oyuncu bir yığından kaç taş alırsa, ikinci oyuncu diğer yığından o kadar taş alır. Her cevaptan sonra iki yığın yine eşittir. Bu yüzden birinci oyuncu hep eşit iki yığınla karşılaşır ve ikinci oyuncunun hep bir hamlesi vardır. Oyun sonlu olduğu için sonunda hamlesiz kalan birinci oyuncu olur.

Bu argümanın üç parçası vardır ve bu bölümdeki her argüman aynı üç parçadan oluşur. İyi konumlardan oluşan bir sınıf vardır, burada eşit iki yığın. İyi bir konumdan yapılan her hamle, iyi olmayan bir konuma gider. Böyle bir konumdan stratejinin iyi bir konuma geri dönen bir hamlesi vardır ve bu hamlenin kurallara uygun olduğunu kontrol etmemiz gerekir. Hep iyi bir konuma dönen oyuncunun hamlesi hiç bitmez, bu yüzden sonlu bir oyunda diğer oyuncu kaybeder.

**Eşleştirme stratejisi** (pairing strategy), her hamleye verilen cevabın, sabit bir eşleştirmedeki karşılığı olduğu bu türden bir stratejidir. Karşılık, öbür taraftaki yığın, tahtada karşıdaki hücre ya da bir ikilinin diğer deliği olabilir. Bir ayna stratejisi, her hamleyi bir simetri altındaki görüntüsüyle eşleştirir.

::: proposition prop:cgt-round-table (Yuvarlak masada madenî paralar)
İki oyuncu sırayla yuvarlak bir masaya özdeş madenî paralar koyar. Bir para masanın üzerine düz yatmalı, kenarının içinde kalmalı ve masada daha önce bulunan bir parayla çakışmamalıdır. Para koyamayan oyuncu kaybeder. O zaman birinci oyuncunun kazanma stratejisi vardır.
:::

::: proof
Masa, merkezi $O$ olan bir disk olsun ve paraların yarıçapı $r$ olsun. Birinci oyuncu ilk parayı merkezi $O$'da olacak şekilde koyar. Bundan sonra ikinci oyuncu merkezi $C$ olan bir para koyduğunda, birinci oyuncu merkezi $C'$ olan bir para koyar. $C'$, $C$'nin $O$'ya göre karşısındaki noktadır. @fig:cgt-mirror bunu sağ tarafta gösteriyor.

Birinci oyuncunun her hamlesinden sonra paraların $O$ etrafındaki yarım dönüşe göre simetrik olduğunu gösteririz. Bu, ilk paradan sonra doğrudur. Doğru olduğunu varsayalım ve ikinci oyuncu $C$ noktasına bir para koysun. $C'$ noktasındaki cevabın kurallara uygun olduğunu kontrol ederiz.

- $C'$ noktasındaki para masanın üzerindedir, çünkü yarım dönüş masayı kendi üzerine taşır.
- Eski bir parayla çakışmaz. $D$ noktasındaki eski bir parayla çakışsaydı, yarım dönüş $C$ noktasındaki paranın $D'$ noktasındaki parayla çakıştığını gösterirdi. Simetri gereği $D'$ de eski bir paranın merkezidir ve $C$ noktasındaki hamle kurallara uygun olmazdı.
- $C$ noktasındaki yeni parayla çakışmaz. İki para, merkezleri arasındaki uzaklık $2r$'den küçükse çakışır. $C$ ile $C'$ arasındaki uzaklık $2\lvert OC \rvert$ olduğundan çakışma $\lvert OC \rvert < r$ demektir. O zaman $C$ noktasındaki para, $O$ noktasındaki parayla çakışırdı.

Cevaptan sonra paralar yine simetriktir. Yani birinci oyuncunun hep bir hamlesi vardır. Paralar çakışmaz ve disk içinde kalır, bu yüzden para sayısı en çok masanın alanının $\pi r^2$'ye bölümü kadardır ve oyun biter. Hamle yapamayan, ikinci oyuncudur.
:::

İlk hamle önemlidir. Merkezdeki para kendi görüntüsüdür ve ikinci oyuncunun ayna hamlesinin işlemediği tek yeri kullanmasını engeller. Konumu simetrik yapan bir ilk hamle fikri, Kısım 6'da Kayles oyununu da kazandırır (@exr:cgt-kayles-first).

::: figure fig:cgt-mirror {fig=d11-cgt-mirror}
Solda: $(1, 2), (3, 4), \dots, (9, 10)$ ikilileri hâlinde on delik ve dört çivi. Her satırda diskler çivileri gösterir. Üstte: her ikilinin dolu ya da boş olduğu başlangıç. Ortada: birinci oyuncu 2. delikteki çiviyi 7. deliğe taşır. Altta: ikinci oyuncu 1. delikteki çiviyi 8. deliğe taşır ve her ikili yine dolu ya da boştur. Sağda: yuvarlak masadaki paralar. İlk para merkezdedir ve ikinci oyuncunun sonraki numaralı her parasının cevabı, merkeze göre karşısındadır.
:::

## Delik ikilileri

::: proposition prop:cgt-pegs (Putnam 2020, Problem B2)
$k$ ve $n$, $1 \le k < n$ olan tam sayılar olsun. Alice ve Bob, $n$ delikten oluşan bir sırada $k$ çiviyle bir oyun oynar. Oyunun başında çiviler en soldaki $k$ deliği doldurur. Kurallara uygun bir hamle, tek bir çiviyi daha sağdaki boş herhangi bir deliğe taşımaktır. Oyuncular sırayla hamle yapar ve ilk hamleyi Alice yapar. Çiviler en sağdaki $k$ deliğe geldiğinde oyun biter. Sırası gelen oyuncu hamle yapamaz ve kaybeder. $n$ ile $k$'nin hangi değerleri için Alice'in kazanma stratejisi vardır?

Bu, 2020 Putnam yarışmasının B2 problemidir [@putnam2020]. Cevap: Alice ancak ve ancak $n$ ya da $k$ tek sayı ise kazanır.
:::

Önce küçük durumlara bakılır. $n = 4$ ve $k = 2$ için, Alice'in 1. ve 2. deliklerdeki çivilerden başlayarak dört hamlesi vardır ve kısa bir arama bunların her birinin kaybettirdiğini gösterir. examples/D11/grundy programı $n \le 12$ olan bütün oyunları oynar ve cevabı doğrular. Arama, @fig:cgt-mirror içindeki delik ikililerini düşündürür.

::: proof
Delikleri soldan sağa 1'den $n$'ye numaralandırın. Bir hamle, $p$ deliğindeki çiviyi, $q > p$ olan boş bir $q$ deliğine taşır. Oyun sonludur, çünkü çivi tutan deliklerin numaralarının toplamı her hamlede artar.

Delikleri bloklara ayırın. Her blok, komşu iki deliğin $\{h, h + 1\}$ ikilisidir ya da tek bir deliktir. Tek başına blok olabilen delikler yalnızca 1. delik ve $n$. deliktir. Her ikili dolu ya da boşsa, 1. delik (tek başına bloksa) boşsa ve $n$. delikte (tek başına bloksa) çivi varsa konuma dengeli diyelim.

Dengeli bir konumdan hamle yapmak zorunda olan oyuncunun kaybettiğini iddia ediyoruz. Hamle $p$ deliğinden $q$ deliğine gitsin. $n$. delikteki çivi hareket edemez ve hiçbir çivi 1. deliğe ulaşamaz, bu yüzden $p$ ve $q$ ikililerin içindedir. $p$ deliği $A$ ikilisinde, $q$ deliği $B$ ikilisinde olsun. $A$ ikilisinde çivi vardır, yani doludur. $B$ ikilisinde boş $q$ deliği vardır, yani $B$ boştur. Özellikle $B \ne A$ ve $q > p$ olduğundan $B$ ikilisi $A$'nın sağındadır. Cevap, $A$'nın diğer çivisini $B$'nin diğer deliğine taşır. Bu delik boştur ve $A$'nın her deliğinin sağındadır, bu yüzden cevap kurallara uygundur. Cevaptan sonra $A$ boştur, $B$ doludur ve konum yine dengelidir. Yani cevap veren oyuncunun hep bir hamlesi vardır ve dengeli konumlardan hamle yapan oyuncu sonunda kaybeder.

Blokları seçmek kalıyor. Çiviler başlangıçta $1, \dots, k$ deliklerindedir.

- $n$ ve $k$ ikisi de çift sayıysa $\{1, 2\}, \{3, 4\}, \dots, \{n - 1, n\}$ ikililerini alın. Başlangıç ilk $k/2$ ikiliyi doldurur, bu yüzden dengelidir ve Alice ondan hamle yapmak zorundadır. Bob kazanır.
- $n$ ve $k$ ikisi de tek sayıysa $\{1, 2\}, \dots, \{n - 2, n - 1\}$ ikililerini ve tek başına $n$. deliği alın. Alice, $k$. delikteki çiviyi $n$. deliğe taşır. Çiviler bu durumda ilk $(k - 1)/2$ ikiliyi ve $n$. deliği doldurur, bu dengeli bir konumdur.
- $n$ tek sayı, $k$ çift sayıysa tek başına 1. deliği ve $\{2, 3\}, \dots, \{n - 1, n\}$ ikililerini alın. Alice, 1. delikteki çiviyi $k + 1 \le n$ deliğine taşır. Çiviler bu durumda 2'den $k + 1$'e kadar olan delikleri, yani ilk $k/2$ ikiliyi doldurur.
- $n$ çift sayı, $k$ tek sayıysa tek başına 1. ve $n$. delikleri ve $\{2, 3\}, \dots, \{n - 2, n - 1\}$ ikililerini alın. Alice, 1. delikteki çiviyi $n$. deliğe taşır. Çiviler bu durumda 2'den $k$'ye kadar olan delikleri, yani ilk $(k - 1)/2$ ikiliyi ve $n$. deliği doldurur.

Son üç durumda Bob dengeli bir konumdan hamle yapmak zorundadır ve Alice kazanır.
:::

## Aynı anda iki tehdit

Bir eşleştirme, bir tehdide bir hamleyle cevap verir. Tek hamleyle iki tehdit oluşturan oyuncu kazanır, çünkü diğer oyuncu yalnızca birine cevap verebilir. Bir sonraki problem bunu kullanır.

::: proposition prop:cgt-polyhedron (Putnam 2002, Problem B2)
Her köşesinden tam olarak üç ayrıt çıkan ve en az beş yüzü olan bir çokyüzlü düşünün. İki oyuncu şu oyunu oynar: Her oyuncu sırayla, daha önce imzalanmamış bir yüze adını imzalar. Kazanan, ortak bir köşeyi paylaşan üç yüzü ilk imzalamayı başaran oyuncudur. İlk imzalayan oyuncunun, en iyi biçimde oynayarak her zaman kazanacağını gösterin.

Bu, 2002 Putnam yarışmasının B2 problemidir [@putnam2002].
:::

Bir çokyüzlü hakkında iki olgu kullanırız. Köşeler ve ayrıtlar bağlantılı bir düzlem çizgesi oluşturur, bu yüzden @thm:euler-formula içindeki Euler formülü $v - e + f = 2$ geçerlidir. Ayrıca iki yüz en çok bir ayrıtta buluşur, bu yüzden bir yüzün ayrıtları boyunca karşısındaki yüzler birbirinden farklıdır.

::: proof
Önce en az dört ayrıtlı bir yüz buluruz. Her yüzün üçgen olduğunu varsayın. Her ayrıt iki yüzde bulunur, bu yüzden $3f = 2e$ olur. Her ayrıtın iki ucu vardır ve her köşe üç ayrıt üzerindedir, bu yüzden $3v = 2e$ olur. Euler formülü $\frac{2e}{3} - e + \frac{2e}{3} = 2$ verir, yani $e = 6$ ve $f = 4$. Bu, $f \ge 5$ ile çelişir.

Demek ki bir $A$ yüzünün $m \ge 4$ ayrıtı vardır. Bu ayrıtların karşısındaki yüzler, $A$ çevresinde sırayla $B_1, \dots, B_m$ olsun ve indisler $m$ modülünde alınsın. Bunlar farklı yüzlerdir. $A$'nın $B_i$ ve $B_{i+1}$ yanındaki ayrıtları, $A$'nın bir köşesinde buluşur ve bu köşedeki üç yüz $A$, $B_i$ ve $B_{i+1}$'dir.

Birinci oyuncu $A$'yı imzalar. İkinci oyuncu bir yüz imzalar. $i$'yi, $B_{i-1}$, $B_i$ ve $B_{i+1}$ yüzlerinin üçü de imzasız olacak şekilde seçin. Bu mümkündür: ikinci oyuncu $B_j$'yi imzaladıysa $i = j + 2$ alın. O zaman $B_{i-1}$, $B_i$, $B_{i+1}$ yüzleri $B_{j+1}$, $B_{j+2}$, $B_{j+3}$'tür ve $m \ge 4$ olduğundan hepsi $B_j$'den farklıdır. Birinci oyuncu $B_i$'yi imzalar.

Şimdi birinci oyuncu iki tehdit oluşturur: $B_{i-1}$'i imzalayarak $A$, $B_{i-1}$ ve $B_i$ köşesini tamamlamak ve $B_{i+1}$'i imzalayarak $A$, $B_i$ ve $B_{i+1}$ köşesini tamamlamak. İkinci oyuncu bir yüz imzalamıştır, bu yüzden bir sonraki hamle ikinci oyuncuya yalnızca iki yüz verir ve kazandırmaz. Bu hamle iki tehditten en çok birini engelleyebilir. Birinci oyuncu diğer yüzü imzalar ve kazanır.
:::

Beş yüz koşulu gereklidir. Bir dörtyüzlüde oyun kazananı olmadan biter (@exr:cgt-tetrahedron).

::: check chk:cgt-pairing
1. İki yığın oyununda yığınlarda 5 ve 8 taş var. Kim kazanır ve ilk hamle nedir?
2. @prop:cgt-round-table ispatında birinci oyuncu ilk parayı neden merkeze koyar?
3. @prop:cgt-pegs içinde $n = 7$ ve $k = 3$ için Alice'in ilk hamlesi nedir ve bloklar nelerdir?
4. @prop:cgt-polyhedron ispatında $A$ yüzünün neden üç değil en az dört ayrıtı olmalıdır?
:::
