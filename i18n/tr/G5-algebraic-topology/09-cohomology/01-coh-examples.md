---
title: "Zincirler üzerindeki fonksiyonlar"
source: content/G5-algebraic-topology/09-cohomology/01-coh-examples.md
source_hash: "bdac137a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümün açılışındaki problemi çözer ve çözümü kozincirlere ve kosınıra dönüştürür.

## Bir çizge üzerinde bir problem

$\mathcal{K}$, köşeleri $0, 1, \ldots, 5$ olan ve altı üçgeni
$$ \{0, 1, 3\}, \quad \{1, 3, 4\}, \quad \{1, 2, 4\}, \quad \{2, 4, 5\}, \quad \{0, 2, 5\}, \quad \{0, 3, 5\} , $$ {#eq:coh-annulus}
olan, bunların bütün ayrıtlarını ve köşelerini içeren simpleksel kompleks olsun (@fig:coh-opening). Dıştaki $0, 1, 2$ üçgeni ve içteki $3, 4, 5$ üçgeni dolu değildir, dolayısıyla $|\mathcal{K}|$ uzayı bir dairesel halkadır. Her ayrıtı küçük köşesinden büyük köşesine yönlendiriyoruz ve $u < v$ olan ayrıt için $[u, v]$ yazıyoruz.

Her ayrıta bir $f([u, v])$ sayısı koyun. Ayrıtlardan oluşan kapalı bir yol boyunca yürüyün, yürüyüşün oku yönünde geçtiği her ayrıtın $f$ değerini ekleyin ve okuna ters yönde geçtiği her ayrıtın $f$ değerini çıkarın. Sonuca $f$'nin yol boyunca toplamı deyin. @fig:coh-opening içindeki değerler, sınırın iki üçgeni üzerinde
$$ f([0,1]) = 2, \ f([1,2]) = -1, \ f([0,2]) = 2, \ f([3,4]) = 2, \ f([4,5]) = -3, \ f([3,5]) = 0 , $$
ve bunların arasındaki altı ayrıt üzerinde şöyledir:
$$ f([0,3]) = 1, \ f([1,3]) = -1, \ f([1,4]) = 1, \ f([2,4]) = 2, \ f([2,5]) = -1, \ f([0,5]) = 1 . $$
$\{0, 1, 3\}$ üçgeninin çevresindeki toplam $f([0,1]) + f([1,3]) - f([0,3]) = 2 - 1 - 1 = 0$'dır ve öteki beş üçgen de $0$ verir.

$f$, köşelerdeki değerlerin bir farkı mıdır? Yani köşeler üzerinde, her ayrıt için $f([u, v]) = g(v) - g(u)$ olan bir $g$ fonksiyonu var mıdır? $g$'nin değerleri ikişer ikişer birbirini götürdüğünden, böyle bir $f$'nin her kapalı yol boyunca toplamı $0$'dır. Ama içteki üçgenin çevresinde şu olur:
$$ f([3,4]) + f([4,5]) - f([3,5]) = 2 - 3 - 0 = -1 \ne 0 . $$
Demek ki böyle bir $g$ yoktur. Nedeni deliktir: içteki üçgen, hiçbir üçgen zincirinin sınırı olmayan bir çevrimdir.

## Kozincirler ve kosınır

$\mathcal{K}$'nin simpleksel zincirleri, Bölüm 6'nın $\partial$ sınırıyla (@def:shom-chain-complex), $n$-simpleksler üzerindeki $C_n$ serbest Abel gruplarıdır. Ayrıtlar üzerindeki bir $f$ fonksiyonu doğrusal olarak bir $f \colon C_1 \to \mathbb{Z}$ homomorfizmasına genişler. $f$'nin kapalı bir yol boyunca toplamı, yolun $z$ $1$-çevrimi için $f(z)$'dir. Üçgenler üzerindeki koşul, her $\sigma$ üçgeni için $f(\partial \sigma) = 0$ olduğunu söyler.

Genel olarak, bir $C$ zincir kompleksinin, değerleri bir $G$ değişmeli grubunda olan bir *$n$-kozinciri*, bir $\varphi \colon C_n \to G$ homomorfizmasıdır. Simplekslerden oluşan bir tabanı olan bir kompleks üzerinde bu, $n$-simplekslerden $G$'ye giden bir fonksiyonla aynı şeydir. $\varphi$'nin *kosınırı* şu $(n + 1)$-kozincirdir:
$$ \delta \varphi = \varphi \circ \partial_{n+1} , \qquad (\delta \varphi)(\sigma) = \varphi(\partial \sigma) . $$ {#eq:coh-coboundary}
Bir $g$ $0$-kozinciri, yani köşeler üzerinde bir fonksiyon için bu, $(\delta g)([u, v]) = g(v) - g(u)$ verir. Bir $f$ $1$-kozinciri ve $u < v < w$ olan bir $[u, v, w]$ üçgeni için
$$ (\delta f)([u, v, w]) = f([v, w]) - f([u, w]) + f([u, v]) , $$
yani $f$'nin üçgenin çevresindeki toplamını verir. @fig:coh-coboundary iki adımı da bir üçgen üzerinde gösterir.

::: figure fig:coh-coboundary {fig=g5-coh-coboundary width=0.85}
Bir üçgen üzerinde kosınır. (a) Köşeler üzerinde bir $g$ fonksiyonu. (b) Ayrıtlar üzerinde onun $\delta g$ kosınırı, yani okun ucundaki değer eksi başlangıcındaki değer. (c) $\delta \delta g$'nin üçgen üzerindeki değeri, yani $\delta g$'nin üçgenin çevresindeki toplamı; bu $0$'dır.
:::

$\partial \partial = 0$ olduğundan $\delta \delta \varphi = \varphi \circ \partial \circ \partial = 0$ elde ederiz. $\delta \varphi = 0$ olan bir $\varphi$ kozinciri bir *koçevrim*dir ve $\delta \psi$ biçimindeki bir kozincir bir *kosınır*dır. Bu dilde açılıştaki problem şöyle okunur: $f$, $\mathcal{K}$'nin bir $1$-koçevrimidir ve bir kosınır değildir. Kısım 9.4 bölüm grubunu, yani kohomoloji grubunu tanımlar.

Bir koçevrimin bir çevrim üzerindeki değeri yalnızca ikisinin sınıflarına bağlıdır. $z = z' + \partial c$ ise $f(z) = f(z') + (\delta f)(c) = f(z')$'dür. $f = f' + \delta g$ ise $f(z) = f'(z) + g(\partial z) = f'(z)$'dir.

## Kirchhoff'un gerilim yasası

Bir elektrik ağı, her $e$ ayrıtı üzerinde, oku yönünde ölçülen bir $v(e)$ gerilim düşümü olan bir çizgedir. Kirchhoff'un gerilim yasası, düşümlerin toplamının her kapalı yol boyunca $0$ olduğunu söyler. O zaman sabit bir köşeden $x$'e giden bir yol boyunca düşümlerin $g(x)$ toplamı yola bağlı değildir, dolayısıyla $v = \delta g$, $g$ potansiyelinin kosınırıdır.

$\delta v = 0$ koçevrim koşulu daha zayıftır: @eq:coh-annulus ile verilen kompleks üzerinde bu, yalnızca üçgenler için yasadır. Ona uyan bir gerilim, deliğin çevresinde yine de $-1$ düşümünü verebilir.

::: check chk:coh-examples
1. $g$, $\mathcal{K}$'nin köşeleri üzerinde $g(0) = 0$, $g(1) = 2$, $g(2) = g(3) = 1$, $g(4) = 3$ ve $g(5) = 0$ olan fonksiyon olsun. $\delta g$'yi iki sınır üçgeninin altı ayrıtı üzerinde hesaplayın.
2. $f$, üçgeni olmayan bir çizgenin bir $1$-koçevrimi olsun. $\delta f = 0$ koşulu ne söyler?
3. Bir dörtyüzlünün, dört üçgeniyle birlikte sınırının her $1$-koçevriminin bir kosınır olduğunu gösterin.
:::
