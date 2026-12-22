---
title: Bağlantılı çizgeler ve bileşenler
source: content/D1-discrete-mathematics/10-connectivity/02-connected-components.md
source_hash: "66b471d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yol haritasında adalar olabilir: hiçbir yolun geri kalanına bağlamadığı kasabalar. Bu kısım fikri kesin hâle getirir. İki köşe, onları bir yürüyüş birleştiriyorsa aynı parçadadır. Bu bağıntı köşeleri çizgenin parçalarına ayırır.

## Erişilebilirlik

::: definition def:connected (Bağlantılı)
$G$ bir çizge olsun. $G$ içinde $u$ köşesinden $v$ köşesine bir yürüyüş varsa $v$ köşesine $u$ köşesinden [erişilebilir]{.idx} denir. $G$ çizgesinin en az bir köşesi varsa ve her köşe her diğer köşeden erişilebiliyorsa $G$ çizgesine **bağlantılı** (connected) denir.
:::

::: lean def:connected
:::

@prop:walk-contains-path gereğince, $v$ köşesi $u$ köşesinden ancak ve ancak $u$'dan $v$'ye bir yol varsa erişilebilirdir. $K_n$, $P_n$, $C_n$ ve $p, q \ge 1$ için $K_{p,q}$ çizgeleri bağlantılıdır. İki ya da daha fazla köşeli boş çizge bağlantılı değildir.

::: proposition prop:conn-reachability (Erişilebilirlik bir denklik bağıntısıdır)
Her $G = (V, E)$ çizgesinde “$v$, $u$ köşesinden erişilebilirdir” bağıntısı $V$ üzerinde bir [[equivalence-relation|denklik bağıntısı]]dır.
:::

::: proof
Bağıntı yansıyandır: uzunluğu 0 olan $(u)$ yürüyüşü $u$ köşesinden $u$ köşesine gider. Simetriktir: $(v_0, \dots, v_k)$, $u$ köşesinden $v$ köşesine bir yürüyüşse, $(v_k, \dots, v_0)$ da $v$ köşesinden $u$ köşesine bir yürüyüştür, çünkü her $v_{i-1} v_i$ ayrıtı aynı zamanda $v_i v_{i-1}$ ayrıtıdır. Geçişkendir: bir $(u, \dots, v)$ yürüyüşü ile bir $(v, \dots, w)$ yürüyüşü birlikte, $v$ bir kez yazılarak, $(u, \dots, v, \dots, w)$ yürüyüşünü verir.
:::

::: lean prop:conn-reachability
:::

Geçişkenliğin ispatı, yürüyüşlerle çalışmanın nedenidir. Uç uca eklenen iki yol, ortak köşeleri olabileceği için bir yol olmayabilir, ama uç uca eklenen iki yürüyüş her zaman bir yürüyüştür.

## Bileşenler

::: definition def:connected-component (Bağlantılı bileşen)
Erişilebilirliğin [[equivalence-class|denklik sınıfları]], $G$ çizgesinin bileşenlerinin köşe kümeleridir. Böyle bir $S$ sınıfı için üretilmiş $G[S]$ alt çizgesine $G$ çizgesinin bir **bağlantılı bileşen**i (connected component) ya da kısaca **bileşen**i (component) denir.
:::

::: lean def:connected-component
:::

Her bileşen bağlantılıdır ve $G$ çizgesinin her ayrıtı tek bir bileşende bulunur, çünkü iki ucu birbirine erişir. Yani $G$, bileşenlerinin birleşimidir ve iki bileşen arasında hiçbir ayrıt yoktur. Bir çizge ancak ve ancak tek bir bileşeni varsa bağlantılıdır. @fig:components içindeki resim üç bileşenli bir çizgeyi gösterir. Derecesi 0 olan bir köşe [yalıtılmış köşe]{.idx}dir ve tek başına bir bileşen oluşturur.

::: figure fig:components {fig=d1-components width=0.8}
On köşeli ve üç bileşenli bir çizge. Her bileşen kesikli bir çerçevenin içindedir. Hiçbir ayrıt bir çerçeveden ötekine gitmez. Sağdaki köşe yalıtılmıştır.
:::

Bir bileşen, maksimal bir bağlantılı alt çizgedir. $G$ çizgesinin bağlantılı bir $H$ alt çizgesi, $G[S]$ bileşeninin bir köşesini içeriyorsa $H$ çizgesinin bütün köşeleri $S$ içindedir ve $H$, $G[S]$ çizgesinin bir alt çizgesidir. Bileşen sayısı bir değişmezdir: izomorf çizgelerin bileşen sayısı aynıdır, çünkü bir izomorfizma yürüyüşleri yürüyüşlere götürür.

## Ayrıtlar ve bileşenler

Her yeni ayrıt en çok iki bileşeni tek bir bileşende birleştirir. Bu olgu, bağlantılı bir çizgenin ayrıt sayısı için bir alt sınır verir.

::: proposition prop:conn-edges-components (Ayrıtlar ve bileşenler)
$G$, $n$ köşeli, $m$ ayrıtlı ve $c$ bileşenli bir çizge olsun. O zaman $c \ge n - m$ olur. Özel olarak, $n$ köşeli bağlantılı bir çizgenin en az $n - 1$ ayrıtı vardır.
:::

::: proof
$V$ üzerinde hiç ayrıtı olmayan, $n$ bileşenli çizgeyle başlayın ve $G$ çizgesinin ayrıtlarını teker teker ekleyin. Bir $uv$ ayrıtının bir $H$ çizgesine eklendiğini varsayın. $u$ ve $v$, $H$ çizgesinin aynı bileşenindeyse bileşenler aynı kalır. Değilse $u$ ve $v$ köşelerinin bileşenleri $H + uv$ çizgesinde tek bir bileşen olur ve ötekiler aynı kalır. Gerçekten, $H + uv$ çizgesinde yeni ayrıtı kullanan bir yürüyüş, $u$ köşesinin bileşeninden $v$ köşesinin bileşenine geçer. Yeni ayrıtı kullanmayan yürüyüşler $H$ çizgesinin yürüyüşleridir. Böylece her ayrıt bileşen sayısını en çok 1 azaltır ve $m$ ayrıttan sonra en az $n - m$ bileşen kalır. Bağlantılı bir çizge için $1 \ge n - m$ olur.
:::

::: lean prop:conn-edges-components
:::

$n - 1$ ayrıtlı bir çizge, $P_n$ gibi, bağlantılı olabilir. Bu çizgeler Bölüm 11'in ağaçlarıdır. Çok ayrıtlı bir çizge ise başka bir nedenle bağlantılıdır: büyük dereceli iki köşenin ortak bir komşusu olmak zorundadır.

::: example ex:conn-large-degree (Büyük dereceler bağlantılılığı zorunlu kılar)
$G$ çizgesinin $n$ köşesi olsun ve $\delta(G) \ge (n - 1)/2$ olsun. Komşu olmayan iki köşe $u$ ve $v$ alın. İkisinin birlikte en az $n - 1$ komşusu vardır ve bunların hepsi geri kalan $n - 2$ köşe arasındadır. [[pigeonhole-principle|Güvercin yuvası ilkesi]] gereğince bir $w$ köşesi ikisinin de komşusudur ve $(u, w, v)$ bir yoldur. Yani $G$ bağlantılıdır. Bu sınır türünün en iyisidir: $K_k$ çizgesinin iki ayrık kopyası, $n = 2k$ ve $\delta = k - 1 = n/2 - 1$ olan, bağlantılı olmayan bir çizge oluşturur.
:::

::: check chk:conn-components
1. Bir çizgenin köşeleri $1, \dots, 8$ ve ayrıtları $12$, $23$, $31$, $45$, $67$'dir. Bileşenlerini listeleyin. Kaç tane var?
2. Bir çizgenin 20 köşesi ve 15 ayrıtı var. En az kaç bileşeni olabilir?
3. Bağlantılı olmayan bir çizgenin tümleyeninin bağlantılı olduğunu gösterin.
:::
