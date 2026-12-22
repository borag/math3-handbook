---
title: Düzlem çizgelerine yeniden bakış
source: content/D3-graph-theory/12-kuratowski/01-kur-plane-graphs.md
source_hash: "fa6b4de6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, ayrıtları çokgensel yaylar olan çizgeler çizmişti (@def:plane-graph) ve bir çizim, düzlemin geri kalanını yüzlere böler (@def:face). Düzlem çizgesi, böyle bir çizimi olan bir çizgedir. Bu kısım, bir düzlem çizgesinin dualini ve düzlem üçgenlemelerini ekler.

## Düzlemin topolojisinden bilgiler

Bu bölümün ispatları Jordan eğri teoremini (@thm:col-jordan) ve çizimlerle ilgili üç bilgiyi daha kullanır. Bunları ispatsız veriyoruz, çünkü ispatları uzundur; bkz. [@diestel2017, Bölüm 4].

::: theorem thm:kur-plane-facts (Çizimlerle ilgili bilgiler) {lean="none: needs the topology of plane drawings, such as the Jordan curve theorem, which Mathlib does not have"}
$G$ bir düzlem çizgesi olsun.

1. $G$'nin bir döngü üzerinde bulunan bir ayrıtının iki yanında iki farklı yüz vardır. Bir köprünün iki yanında aynı yüz vardır.
2. $F$, sınırı bir $C$ döngüsü olan bir yüz olsun. $P$ de $a, b \in C$ olmak üzere $a$'dan $b$'ye giden ve uçları dışında $F$ içinde çizilen bir yol olsun. O zaman $P$, $F$'yi iki yüze böler. Bu yüzlerin sınırları, $P$'nin $C$'nin $a$'dan $b$'ye giden iki yoluyla oluşturduğu iki döngüdür.
3. $G$'nin her $F$ yüzü için, dış yüzünün sınırı $F$'nin sınırıyla aynı olan bir $G$ çizimi vardır.
:::

Bu bilgilerden 1. madde D1'de vardır. 2. madde Jordan eğri teoreminden çıkar. 3. madde için düzlemi bir küreye şöyle yerleştirin: düzlemin her noktası, kürenin kuzey kutbu dışındaki bir noktaya gitsin. Küreyi, $F$'nin bir noktası kuzey kutbunda olana kadar döndürün ve küreyi yeniden düzleme yerleştirin. $F$ yüzü artık orijinden uzak bütün noktaları içerir, yani dış yüzdür. Bu dönüşümde doğrular çembere dönüşür, bu yüzden ayrıtlar artık çember yaylarından oluşur ve her bir yayı ona yakın çokgensel bir yayla değiştiririz.

::: proposition prop:kur-face-cycles (2-bağlantılı çizgelerin yüzleri) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
2-bağlantılı bir düzlem çizgesinde her yüzün sınırı bir döngüdür.
:::

::: proof
@thm:kcon-whitney-two-connected gereğince $G$ çizgesinin bir kulak ayrışımı vardır: $G_0 \subseteq G_1 \subseteq \dots \subseteq G_k = G$. Burada $G_0$ bir döngüdür ve her $G_{i+1}$, uçları $G_i$ içinde olan bir $P$ yolu ekler. Her $G_i$'yi $G$'nin çiziminin bir parçası olarak çizeriz ve $i$ üzerinden tümevarım kullanırız. $G_0$ döngüsünün çiziminin, Jordan eğri teoremi gereğince, ikisi de $G_0$ ile sınırlanan iki yüzü vardır. $P$'nin iç noktaları $G_i$ ile kesişmez, bu yüzden $G_i$'nin bir $F$ yüzünde bulunurlar ve tümevarım gereğince $F$'nin sınırı bir $C$ döngüsüdür. 2. madde gereğince $P$, $F$'yi döngülerle sınırlanan iki yüze böler. $G_i$'nin diğer yüzleri $G_{i+1}$'in yüzü olarak kalır.
:::

## Bir düzlem çizgesinin duali

Bir haritadaki ülkeleri, sınır paylaşan ülkeler farklı renkte olacak biçimde boyayın. Bu, bir düzlem çizgesinin yüzlerinin boyanmasıdır ve duale geçtiğimizde köşelerin boyanmasına dönüşür. Duallerde ilmekler ve çoklu ayrıtlar olabilir, bu yüzden birer [[multigraph|çoklu çizge]]dir.

::: definition def:kur-dual (Dual çizge) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
$G$ bağlantılı bir düzlem çizgesi olsun. Onun **dual çizge**si (dual graph) $G^{*}$, $G$'nin her $f$ yüzünde bir $f^{*}$ köşesi bulunan düzlem çoklu çizgesidir. $G$'nin her $e$ ayrıtı için, $e$'nin iki yanındaki iki yüzün köşelerini birleştiren bir $e^{*}$ ayrıtı vardır. $e^{*}$ ayrıtının yayı, $e$'nin yayını bir kez keser ve $G$ çiziminin başka hiçbir parçasıyla kesişmez.
:::

$e$ bir köprüyse, 1. madde gereğince $e$'nin iki yanı da aynı yüzdedir ve $e^{*}$ bir ilmektir. İki yüz iki ayrıtı paylaşırsa, dualde bu yüzlerin köşeleri arasında iki ayrıt vardır. @fig:kur-dual içindeki resim bir düzlem çizgesini ve dualini gösteriyor.

::: figure fig:kur-dual {fig=d3-kur-dual width=0.55}
5 köşeli, 6 ayrıtlı ve 3 yüzlü bir $G$ düzlem çizgesi (noktalar, düz ayrıtlar) ve duali $G^{*}$ (halkalar, kesikli ayrıtlar). $G$'nin derecesi 1 olan köşedeki köprüsü, $G^{*}$'ın bir ilmeğini verir. Dış yüz iki üçgenin her biriyle iki ayrıt paylaşır, bu yüzden $G^{*}$'da dış köşeden diğer her köşeye iki ayrıt gider.
:::

::: proposition prop:kur-dual-faces (Dual için sayılar) {lean="none: needs the faces of plane drawings and Euler's formula"}
$G$, $n$ köşeli, $m$ ayrıtlı ve $f$ yüzlü bağlantılı bir düzlem çizgesi olsun. O zaman $G^{*}$ bağlantılıdır ve $f$ köşesi, $m$ ayrıtı ve $n$ yüzü vardır. $G^{*}$ içinde $f^{*}$'ın derecesi, $f$ yüzünün uzunluğudur.
:::

::: proof
Köşe ve ayrıt sayıları yapıdan gelir. $G$'nin iki yüzü, $G$'nin köşelerinden kaçınan ve ayrıtları birer birer kesen bir eğriyle birleştirilir. Bir $e$ ayrıtının her kesilişi $e^{*}$ boyunca atılan bir adımdır, bu yüzden $G^{*}$ bağlantılıdır. Euler formülü düzlem çoklu çizgeleri için @thm:euler-formula ile aynı ispatla geçerlidir, bu yüzden $G^{*}$'ın $2 - f + m$ yüzü vardır ve bu sayı, $G$ için Euler formülü gereğince $n$'dir. $f$ yüzünün üzerinde $\ell$ ayrıt yanı bulunuyorsa yüzün uzunluğu $\ell$'dir; $f$ içindeki bir köprü iki kez sayılır. Her yan, $f^{*}$ köşesinde bir ayrıt ucu verir, bu yüzden $f^{*}$'ın derecesi $\ell$'dir; burada bir ilmek iki kez sayılır.
:::

Gerçekte $G^{*}$'ın her yüzü $G$'nin tek bir köşesini içerir ve $(G^{*})^{*}$ yine $G$'dir; @exr:kur-dual-dual bunu ister. $G$'nin yüzlerinin, ortak ayrıtı olan yüzler farklı renk alacak biçimde boyanması, $G^{*}$'ın köşelerinin boyanmasıdır. Yani haritalar için dört renk teoremi, düzlemsel çizgeler için dört renk teoreminin dual çizgelere uygulanmış hâlidir.

## Üçgenlemeler

Çok ayrıtlı bir düzlem çizgesinin yüzleri kısadır. Uç durumda yalnızca üçgenler vardır.

::: definition def:kur-triangulation (Düzlem üçgenlemesi) {lean="none: needs the faces of plane drawings, which Mathlib does not have"}
En az üç köşesi olan ve her yüzünün sınırı bir üçgen olan düzlem çizgesine **düzlem üçgenlemesi** (plane triangulation) denir. Bir düzlemsel çizgeye herhangi yeni bir ayrıt eklemek düzlemsel olmayan bir çizge veriyorsa, bu çizgeye **maksimal düzlemsel çizge** (maximal planar graph) denir.
:::

İçinde bir köşe bulunan bir üçgen olarak çizilen $K_4$ çizgesi bir düzlem üçgenlemesidir; @fig:platonic-graphs içindeki sekizyüzlü ve yirmiyüzlü de öyledir. Bölüm 7, dış yüzün daha uzun olabildiği yakın üçgenlemeleri (@def:lcol-near-triangulation) kullandı.

::: proposition prop:kur-triangulation-edges (Üçgenlemeler) {lean="none: needs the faces of plane drawings and Euler's formula"}
$n \ge 3$ olsun.

1. $n$ köşeli bir düzlem üçgenlemesinin $3n - 6$ ayrıtı ve $2n - 4$ yüzü vardır.
2. $n$ köşeli bir düzlemsel çizge ancak ve ancak $3n - 6$ ayrıtı varsa maksimal düzlemseldir. O zaman çizimlerinin her biri bir düzlem üçgenlemesidir.
3. $n$ köşeli her düzlemsel çizge, bir maksimal düzlemsel çizgenin kapsayan alt çizgesidir.
4. $n \ge 4$ köşeli bir düzlem üçgenlemesi 3-bağlantılıdır.
:::

::: proof
1. Sınırı bir üçgen olan yüz tek bir bileşene değer, bu yüzden bir düzlem üçgenlemesi bağlantılıdır. Her yüzün uzunluğu 3'tür, bu yüzden $3f = 2m$. Euler formülü $n - m + f = 2$ ise $m = 3n - 6$ ve $f = 2n - 4$ verir.

2. $3n - 6$ ayrıtlı bir çizge maksimal düzlemseldir, çünkü bir ayrıt daha @eq:col-planar-edges eşitsizliğini bozar. Tersine, $G$ maksimal düzlemsel olsun ve onu çizin. Bir yüzün sınırı üçgen değilse, içine yeni bir ayrıt sığar [@diestel2017, Kısım 4.2]. Bu, maksimallikle çelişir. Demek ki çizim bir üçgenlemedir ve 1. madde gereğince $3n - 6$ ayrıtı vardır.

3. Düzlemsel çizgeye, düzlemsel kaldığı sürece ayrıt ekleyin. Süreç durur ve bir maksimal düzlemsel çizgeyle biter.

4. $T$ bir düzlem üçgenlemesi ve $x$ bir köşesi olsun. $x$'teki yüzler $x u_1 u_2, x u_2 u_3, \dots, x u_d u_1$ üçgenleridir; burada $u_1, \dots, u_d$, $x$'in komşularıdır ve $x$ çevresindeki sırayla yazılmıştır. Yani $x$'in komşuları, $T - x$ çizgesinin bir $L_x$ döngüsü üzerindedir. Bu döngüye $x$'in [bağ döngüsü]{.idx} denir. $d = 2$ ise $x$'teki iki yüz de $x u_1 u_2$ üçgeniyle sınırlanır, bu yüzden bu üçgen $T$'nin tamamıdır ve bu, $n \ge 4$ ile çelişir. Dolayısıyla $d \ge 3$.

Önce, $T - x$ bağlantılıdır. $T - x$'in her bileşeni $x$'in bir komşusunu içerir ve $x$'in bütün komşuları bağlantılı $L_x$ çizgesi üzerindedir. Yani $T$ 2-bağlantılıdır. Sonra $y \ne x$ olsun. $T - \{x, y\}$'nin her bileşeni $x$'in bir komşusunu içerir; yoksa $\{y\}$ onu $x$'ten ayırırdı ve bu, 2-bağlantılılıkla çelişirdi. $x$'in $y$ dışındaki komşuları $L_x - y$ üzerindedir. Bu bir yol ya da döngüdür, dolayısıyla bağlantılıdır. Bu yüzden $T - \{x, y\}$ bağlantılıdır ve $T$ 3-bağlantılıdır.
:::

Önermenin 3. ve 4. maddeleri gereğince Bölüm 7 ve Bölüm 6, bir düzlem çizgesine üçgenleme olana kadar ayrıt ekleyebilmişti. $n \ge 4$ köşeli bir üçgenlemenin duali kübiktir, çünkü her yüzün uzunluğu 3'tür. Köprüsü de yoktur, çünkü $T$'nin ilmeği yoktur (@exr:kur-dual-loops).

::: check chk:kur-plane-graphs
1. Bir düzlem üçgenlemesinin 12 köşesi var. Kaç ayrıtı ve kaç yüzü vardır?
2. $C_5$ düzlem çizgesinin dualini çizin. Bu hangi çoklu çizgedir?
3. $Q_3$ küpünün 8 köşesi ve 12 ayrıtı var. Maksimal düzlemsel midir?
:::
