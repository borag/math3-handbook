---
title: Oktahedron
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/01-esst-opening.md
source_hash: "e13b4b7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K_{r+1}(t)$ ile, D3'teki gibi, her biri $t$ büyüklüğünde olan $r + 1$ parçalı [[complete-multipartite-graph|tam çok parçalı çizge]]yi gösterelim. Oktahedron $K_3(2) = K_{2,2,2}$ çizgesidir. İki köşe, karşılıklı olmadıkça komşudur, bu yüzden $\binom{6}{2} - 3 = 12$ ayrıt vardır. [[chromatic-number|Kromatik sayı]]sı 3'tür: üç karşılıklı ikili renk sınıflarıdır ve çizge üçgen içerir.

## Altı köşe

$n = 6$ için eksik ayrıtlara bakarız. 6 köşeli bir $G$ çizgesi $K_{2,2,2}$ çizgesini ancak ve ancak eksik ayrıtları ayrık üç ikilinin içinde kalıyorsa içerir. Bu, hiçbir iki eksik ayrıtın ortak bir köşesi olmadığını söyler.

::: example ex:esst-six ($\operatorname{ex}(6, K_{2,2,2}) = 13$ sayısı)
$G$'nin 14 ya da 15 ayrıtı varsa en çok bir ayrıt eksiktir ve $G$ oktahedronu içerir. $G$'nin 13 ayrıtı olsun, yani iki ayrıt eksik olsun. Bunlar ayrıksa $G$ oktahedronu içerir. Bir $v$ köşesini paylaşıyorlarsa $v$ iki köşeye komşu değildir. Oktahedronda her köşenin komşu olmadığı yalnızca bir başka köşe vardır, bu yüzden $G$ onu içermez. Bu, @fig:esst-opening (b) ile gösterilen çizgedir ve $\operatorname{ex}(6, K_{2,2,2}) = 13$ olur.
:::

13 sayısı, üçgenin ekstremal sayısı olan $6^2/4 = 9$'dan çok büyüktür. $n = 6$ için oktahedron ayrıtların hemen hemen hepsini gerektirir, bu yüzden küçük durum büyük $n$ hakkında az şey söyler.

## Büyük $n$ için iki sınır

[[turan-graph|Turán çizgesi]] $T_2(n)$ iki parçalıdır ve $\lfloor n^2/4 \rfloor$ ayrıtı vardır. Alt çizgelerinin her biri iki parçalıdır, oktahedron ise değildir. Dolayısıyla şu elde edilir:
$$ \operatorname{ex}(n, K_{2,2,2}) \ge \left\lfloor \frac{n^2}{4} \right\rfloor . $$
$T_2(n)$'ye birkaç ayrıtı bedelsiz ekleyebiliriz. Oktahedronun [[bipartite-graph|iki parçalı]] alt çizgelerinin en çok 8 ayrıtı vardır. Gerçekten de $s$ köşeli bir küme taraflardan biriyse, taraflar arasındaki ayrıtların sayısı en çok $4s$ ve en çok $4(6 - s)$'dir. $s = 3$ için üç köşenin dereceleri toplamı 12'dir ve kendi aralarında en az 2 ayrıt vardır, bu yüzden kümeden en çok $12 - 4 = 8$ ayrıt çıkar. Demek ki bir oktahedronun en az $12 - 8 = 4$ ayrıtı iki tarafın içinde kalır ve 3 ayrıt daha eklenmiş iki parçalı bir çizge oktahedron içermez.

Üstten bakarsak, $n^2/4$'ten fazla ayrıtı olan bir çizgede Mantel teoremi (@thm:tur-mantel) gereğince bir üçgen vardır. Oktahedron, her köşesinin yerine iki köşe konmuş bir üçgendir. Böyle bir çizgeye üçgenin *şişirilmesi* deriz ve tanımı @sec:esst-blowup kısmı verir. Üçgenler seyrek olsaydı, bir şişirme bir üçgenden çok daha pahalıya mal olurdu. @prop:tur-triangle-count, üçgenlerin seyrek olmadığını söyler: $n$ köşe ve $m = (\frac{1}{4} + \varepsilon) n^2$ ayrıt varken üçgenlerin sayısı en az şu kadardır:
$$ \frac{m (4m - n^2)}{3n} \ge \frac{\frac{1}{4} n^2 \cdot 4 \varepsilon n^2}{3n} = \frac{\varepsilon n^3}{3} $$
Bu, bütün $\binom{n}{3}$ üçlünün pozitif bir oranıdır. Yoğun bir üçlüler kümesi, bir hiperçizge olarak görüldüğünde, her sınıfında 2 köşe olan bir tam 3-parçalı hiperçizge içerir. Bunun 8 üçlüsü, bir oktahedronun 8 üçgenidir. Dolayısıyla şu elde edilir:
$$ \operatorname{ex}(n, K_{2,2,2}) = \frac{n^2}{4} + o(n^2) . $$

## Plan

Argümanın üç adımı vardır ve her biri bir kısımdır.

1. $H$ için eşiğin üstünde $H$'nin birçok kopyası vardır: $v(H)$ köşeli bütün kümelerin pozitif bir oranı. Bu, @sec:esst-density kısmıdır.
2. Bütün $k$-kümelerin pozitif bir oranını içeren bir hiperçizge, sabit büyüklükteki her tam $k$-parçalı hiperçizgeyi içerir. Bu, @sec:esst-partite kısmıdır.
3. Dolayısıyla $H$'nin bir şişirilmesinin eşiği, $o(n^2)$ farkıyla, $H$'nin eşiğiyle aynıdır. Bu, @sec:esst-blowup kısmıdır.

@sec:esst-logarithm kısmı şişirmenin ne kadar büyük olabileceğini sorar, @sec:esst-second-term kısmı ise oktahedron için $o(n^2)$ teriminin büyüklüğünü sorar. Son kısımlar hiperçizgelere döner; orada en küçük durum için birinci terim bile bilinmemektedir.

::: check chk:esst-opening
1. $K_3(t)$ çizgesinin kaç köşesi, kaç ayrıtı ve kaç üçgeni vardır?
2. 7 köşeli bir çizgede yalnızca bir 4-döngünün 4 ayrıtı eksiktir. Bu çizge bir oktahedron içerir mi?
3. $\lfloor n^2/4 \rfloor + 1$ ayrıtlı bir çizgede bir oktahedron istersek planın üç adımından hangisi başarısız olur?
:::
