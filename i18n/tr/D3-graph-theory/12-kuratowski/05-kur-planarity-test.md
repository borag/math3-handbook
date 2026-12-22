---
title: Bir düzlemsellik testi
source: content/D3-graph-theory/12-kuratowski/05-kur-planarity-test.md
source_hash: "54e5ed31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çizgenin düzlemsel olup olmadığına karar veren algoritmaya **düzlemsellik testi** (planarity test) denir. İyi bir test cevabının ispatını da verir: çizge düzlemselse bir çizim, değilse bir Kuratowski alt çizgesi. Bu kısım G. Demoucron, Y. Malgrange ve R. Pertuiset'in testini verir [@demoucron1964]. Test çizgeyi her seferinde bir yol çizerek çizer ve hiçbir adımı geri almaz.

## Parçacıklar

::: definition def:kur-fragment (Parçacık)
$H$, $G$'nin bir alt çizgesi olsun. $G$'nin $H$'ye göre bir **parçacık**ı (fragment) iki türden biridir. Ya $G$'nin $H$'de olmayan ama iki ucu da $H$'de olan bir ayrıtıdır, ya da $G - V(H)$'nin bir $D$ bileşeni ile $D$'den $H$'ye giden ayrıtların ve bu ayrıtların uçlarının birleşimidir. Bir parçacığın $H$'de bulunan her köşesine onun bir **bağlanma noktası** (attachment) denir. $H$ çizilmişse, parçacığın bütün bağlanma noktaları $H$'nin bir yüzünün sınırı üzerindeyse, bu yüze o parçacık için [kabul edilebilir]{.idx} yüz denir.
:::

::: lean def:kur-fragment
:::

$G$'nin $H$ dışındaki her ayrıtı tek bir parçacıkta bulunur. $G$'nin, $H$'nin çizimini genişleten bir çiziminde, bir $B$ parçacığı $H$ ile yalnızca kendi bağlanma noktalarında buluşur. Bu yüzden $B$, $H$'nin tek bir yüzünde yer alır ve bu yüz $B$ için kabul edilebilirdir. Aynı yüzdeki iki parçacık birbirinin yoluna çıkmamalıdır. $C$ bir döngü olsun. $C$'ye göre iki parçacık, üç ortak bağlanma noktası varsa ya da dönüşümlü bağlanma noktaları varsa [çakışır]{.idx}. İkinci durum şunu söyler: birincinin $a_1, b_1$, ikincinin $a_2, b_2$ bağlanma noktaları dört farklı köşedir ve $C$ boyunca $a_1, a_2, b_1, b_2$ sırasıyla gelir.

::: proposition prop:kur-fragments-conflict (Çakışan parçacıklar) {lean="none: needs plane drawings and the Jordan curve theorem"}
$C$, bir düzlem çizgesinde bir döngü olsun. $C$'ye göre, ikisi de $C$'nin içinde bulunan iki parçacık çakışmaz.
:::

::: proof
Önce bağlanma noktalarının $a_1, a_2, b_1, b_2$ biçiminde dönüşümlü olduğunu varsayalım. $B_1$ parçacığında $a_1$'den $b_1$'e giden bir $P_1$ yolu vardır. @thm:kur-plane-facts teoreminin 2. maddesi gereğince $P_1$, $C \cup P_1$ çiziminde $C$'nin içini iki yüze böler. Bu yüzlerden birinin sınırında $a_2$, ötekinin sınırında $b_2$ bulunur. $B_2$ içinde $a_2$'den $b_2$'ye giden bir yol $P_1$'den kaçınır, bu yüzden bu yüzlerden birinde kalır ve iki uca birden ulaşamaz. Bu bir çelişkidir.

Şimdi $B_1$ ve $B_2$'nin $a, b, c$ gibi üç ortak bağlanma noktası olduğunu varsayalım. İkisi de bir ayrıt değildir, bu yüzden @lem:kur-tripod, $B_i$ içinde $C$ üzerinde olmayan bir $z_i$ köşesi verir. Bu köşeden $a$, $b$ ve $c$'ye giden, yalnızca $z_i$'de buluşan üç yol $B_i$ içindedir. Çizimden yalnızca $C$, $B_1$ ve $B_2$'yi tutun ve $C$'nin dışına, $a$, $b$ ve $c$'ye bağlı yeni bir $z$ köşesi koyun. Sonuç, $\{a, b, c\}$ ve $\{z_1, z_2, z\}$ parçalarıyla $K_{3,3}$'ün bir altbölüntüsünü içeren bir düzlem çizgesidir. Bu, @cor:col-k5-k33 ile çelişir.
:::

Demek ki $G$'nin bir çiziminde, bir $C$ döngüsüne göre parçacıklar iki tarafa gider ve çakışan parçacıklar farklı taraflara gider. @fig:kur-fragments içindeki resim iki durumu gösteriyor. (b) durumunda üç parçacık ikişer ikişer çakışır ve iki taraf yetmez.

::: figure fig:kur-fragments {fig=d3-kur-fragments width=0.8}
Bir altıgen $C$'ye göre parçacıklar. (a) $B_1$ ve $B_2$ kirişleri çakışır; bir iç köşesi olan $B_3$ parçacığı ikisiyle de çakışmaz. Bir çizim $B_2$'yi $C$'nin dışına, $B_1$ ve $B_3$'ü içine koyar. (b) Üç uzun köşegen ikişer ikişer çakışır, bu yüzden hiçbir çizim yoktur. Bu çizge $K_{3,3}$'tür.
:::

## Algoritma

Önce 2-bağlantılı çizgeleri test ederiz. Döngü olmayan 2-bağlantılı bir çizgenin bir döngüsü ve bazı parçacıkları vardır ve her parçacığın en az iki bağlanma noktası vardır.

::: algorithm alg:kur-dmp (Demoucron, Malgrange ve Pertuiset testi)
Girdi: $n \ge 3$ köşeli 2-bağlantılı bir $G$ çizgesi.

1. $G$'nin $3n - 6$'dan fazla ayrıtı varsa “düzlemsel değil” çıktısını verin
2. $H$, $G$'nin iki yüzlü çizilmiş bir döngüsü olsun
3. $H \ne G$ olduğu sürece:
4. $G$'nin $H$'ye göre parçacıklarını ve her birinin kabul edilebilir yüzlerini bulun
5. bir parçacığın kabul edilebilir yüzü yoksa “düzlemsel değil” çıktısını verin
6. bir parçacığın yalnızca bir kabul edilebilir yüzü varsa onu ve o yüzü seçin; aksi hâlde herhangi bir $B$ parçacığını ve herhangi bir kabul edilebilir $F$ yüzünü seçin
7. $B$ içinde iki bağlanma noktası arasında bir $P$ yolu seçin, $P$'yi $F$ içine çizin ve $H := H \cup P$ yapın
8. $H$'nin çizimini çıktı olarak verin
:::

Algoritmanın 7. adımındaki $P$ yolu $F$'yi iki yüze böler ve bu yüzlerin sınırlarını @thm:kur-plane-facts teoreminin 2. maddesinden biliriz. Bu yüzden program hiç çizim yapmaz: her biri köşelerden oluşan bir döngü olan yüzlerin bir listesini tutar ve $F$'yi iki daha kısa listeyle değiştirir. @fig:kur-dmp içindeki resim, algoritmanın küp üzerinde çalışmasını gösteriyor.

::: figure fig:kur-dmp {fig=d3-kur-dmp width=1.0}
Küp üzerinde @alg:kur-dmp. $H$ çizgesi kalın çizilmiştir, küpün geri kalanı kesik çizgilidir. (a) $H$ bir 4-döngüdür. Tek parçacığın kabul edilebilir yüzleri iç ve dıştır ve algoritma içi seçer. (b) Bir yoldan sonra kalan parçacığın tek bir kabul edilebilir yüzü vardır; bu yüz gölgelidir. (c) Son çizim.
:::

Programın kalbi, 3. adımdan 7. adıma kadar olan döngüdür. Burada `faces`, $H$'nin yüzlerini köşe listeleri olarak tutar ve `split` fonksiyonu bir yüzü bir yol boyunca keser:

```go file=examples/D3/planarity/planarity.go region=dmp
for len(edgeH) < m {
    frags := fragments(adj, inH, edgeH)
    best, bestFaces := -1, []int(nil)
    for i, fr := range frags {
        var ok []int // the admissible faces of fr
        for j, f := range faces {
            if containsAll(f, fr.att) {
                ok = append(ok, j)
            }
        }
        if len(ok) == 0 {
            return nil, false // a fragment with no admissible face: G is not planar
        }
        if best == -1 || len(ok) == 1 && len(bestFaces) > 1 {
            best, bestFaces = i, ok
        }
    }
    fr, j := frags[best], bestFaces[0]
    p := fragmentPath(adj, inH, fr)
    f1, f2 := split(faces[j], p) // the path cuts face j into two faces
    faces[j] = f1
    faces = append(faces, f2)
    addPath(p)
}
```

::: theorem thm:kur-dmp (Testin doğruluğu) {lean="none: a statement about a planarity test algorithm"}
@alg:kur-dmp, döngünün $m$'den az turundan sonra durur. $G$ düzlemselse $G$'nin bir çizimini, değilse “düzlemsel değil” çıktısını verir.
:::

::: proof
Her tur $H$'ye en az bir ayrıt ekler, bu yüzden döngü biter. Algoritmanın çıktı olarak verdiği çizim $G$'nin bir çizimidir, çünkü sonunda $H = G$ olur. 1. adım @prop:planar-edge-bound gereğince doğrudur. Geriye, düzlemsel bir $G$'nin 5. adımda hiçbir zaman “düzlemsel değil” çıktısına ulaşmadığını göstermek kalır.

$G$'nin bir çiziminde $H$ üzerinde aynı yüzler varsa $H$'nin çizimine iyi deyin. İlk döngü iyidir, çünkü bir çizimdeki her döngünün bir içi ve bir dışı vardır. $H$ iyi olsun ve $G$'nin bir $\tilde G$ çizimi bulunsun. O zaman her parçacık $\tilde G$ içinde kabul edilebilir bir yüzde yer alır, bu yüzden 5. adım durmaz. $B$'nin tek bir kabul edilebilir $F$ yüzü varsa $B$, $\tilde G$ içinde $F$'de yer alır ve $H \cup P$ yine iyidir. Her parçacığın en az iki kabul edilebilir yüzü varsa, bir $B$ parçacığı $\tilde G$ içinde $F' \ne F$ yüzünde yer alabilir. O zaman $\tilde G$'nin $F$ ve $F'$ içindeki, iki yüz de kendisi için kabul edilebilir olan parçacıklarının yerleri karşılıklı değiştirilebilir. Bu, $B$'yi $F$'ye taşır ve $G$'nin bir çizimini verir, böylece $H \cup P$ iyidir. Bu değişimin ayrıntıları [@bondymurty1976, Kısım 9.8] içindedir.
:::

Doğrudan yazılmış bir program, her turda parçacıkları yeniden bulur. $m \le 3n - 6$ olduğundan $O(n)$ tur vardır ve her tur bağlanma noktalarını yüzlerle karşılaştırmak için $O(n^2)$ adım alır, bu yüzden test $O(n^3)$ adımda çalışır. Daha iyi bir kayıt tutma $O(n^2)$ verir. J. Hopcroft ve R. Tarjan, $O(n)$ adımda çalışan bir test buldu [@hopcroft1974].

Bir çizge ancak ve ancak her bloğu düzlemselse düzlemseldir. Gerçekten de yalnız bir $x$ köşesini paylaşan iki çizim, @lem:kur-three-connected-reduction ispatındaki gibi yapıştırılabilir. Bu yüzden `Embed` fonksiyonu çizgeyi bloklara ayırır, testi her blokta çalıştırır ve çizimleri kesim köşelerinde birleştirir.

## “Düzlemsel değil” cevabı için sertifika

Yüzleriyle verilen bir çizimi kontrol etmek kolaydır: yüzleri izleyin ve @def:kur-rotation-system içindeki gibi Euler formülünü test edin. “Düzlemsel değil” cevabı da bir ispat ister ve Kuratowski teoremi her zaman bir ispatın var olduğunu söyler.

::: corollary cor:kur-certificate (Kuratowski alt çizgeleri bulunabilir) {lean="none: rests on Kuratowski's theorem"}
$G$ düzlemsel olmayan bir çizge olsun. $G$'nin ayrıtlarını teker teker çıkarın ve geri kalan düzlemselse çıkardığınız ayrıtı hemen geri koyun. Geriye kalan ayrıtlar $G$'nin bir Kuratowski alt çizgesini oluşturur.
:::

::: proof
Geriye kalan alt çizge $K$ olsun. $K$ düzlemsel değildir, çünkü her adım düzlemsel olmayan bir çizgeyi korur. $K$'nin her $e$ ayrıtı için, $e$ test edildiği andaki çizge $e$ olmadan düzlemsel olmuştur ve $K - e$ o çizgenin bir alt çizgesidir. Yani $K$'nin her $e$ ayrıtı için $K - e$ düzlemseldir. @thm:kur-kuratowski gereğince $K$'nin bir $K'$ Kuratowski alt çizgesi vardır. $K'$, $K$'nin bir $e$ ayrıtından yoksun olsaydı, $K'$ düzlemsel $K - e$ çizgesinin bir alt çizgesi olurdu. Bu yüzden $K'$, $K$'nin bütün ayrıtlarını taşır.
:::

::: algorithm alg:kur-certificate (Bir Kuratowski alt çizgesi)
Girdi: düzlemsel olmayan bir $G$ çizgesi.

1. $G$'nin her $e$ ayrıtı için: $G - e$ düzlemsel değilse $G := G - e$ yapın
2. $G$'nin ayrıtlarını çıktı olarak verin
:::

Bu, testin $m$ kez çalışmasını gerektirir ve döngü `examples/D3/planarity` içinde üç satırdır:

```go file=examples/D3/planarity/planarity.go region=certificate
for _, e := range g.Edges() {
    k := [2]int{min(e[0], e[1]), max(e[0], e[1])}
    delete(keep, k)
    if planar() {
        keep[k] = true // e is needed: without it the rest is planar
    }
}
```

Testler programı en çok 6 köşeli bütün çizgelerde çalıştırır. İzomorfizma farkıyla 6 köşeli 156 çizge vardır ve bunların 142'si düzlemseldir. Her cevap sertifikasıyla gelir ve testler onu kontrol eder: her çizimin yüzleri Euler formülünü sağlar ve her Kuratowski alt çizgesi $K_5$'in ya da $K_{3,3}$'ün bir altbölüntüsüdür. Petersen çizgesi için program, @fig:kur-subdivision içindeki gibi $K_{3,3}$'ün bir altbölüntüsünü bulur.

::: check chk:kur-planarity-test
1. $K_4$'ün bir 4-döngüye göre hangi parçacıkları vardır ve her birinin kaç kabul edilebilir yüzü vardır?
2. 2-bağlantılı bir çizgenin her parçacığının neden en az iki bağlanma noktası vardır?
3. Bir ayrıtı daha olan $K_{3,3}$ için @alg:kur-certificate testin kaç kez çalışmasını gerektirir?
:::
