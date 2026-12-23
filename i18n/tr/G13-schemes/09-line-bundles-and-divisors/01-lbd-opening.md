---
title: "Doğru demeti olarak bir ideal"
source: content/G13-schemes/09-line-bundles-and-divisors/01-lbd-opening.md
source_hash: "a10f960f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki üreteç, her seferinde biri

$A = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ ve $\bar{w} = 1 - \sqrt{-5}$ olsun. O zaman $w\bar{w} = 6$'dır. $P = (2, w)$ idealine ve onun $X = \operatorname{Spec} A$ üzerindeki $\widetilde{P}$ demetine bakıyoruz. $3 - 2 = 1$ olduğundan $D(2)$ ve $D(3)$ açık kümeleri $X$'i örter.

$D(2)$ üzerinde $2$ sayısı bir tersinir elemandır. Demek ki $P_2 = A_2$'dir ve onu $2$ üretir. $D(3)$ üzerinde şu vardır:
$$ 2 = \frac{\bar{w}}{3} \cdot w , $$ {#eq:lbd-opening-relation}
dolayısıyla $P_3 = wA_3$'tür. $A$ halkası bir tamlık bölgesidir. Demek ki sıfırdan farklı bir elemanla çarpma birebirdir ve şu izomorfizmaları elde ederiz:
$$ \mathcal{O}_{D(2)} \xrightarrow{\ \cdot 2\ } \widetilde{P}|_{D(2)} , \qquad \mathcal{O}_{D(3)} \xrightarrow{\ \cdot w\ } \widetilde{P}|_{D(3)} . $$ {#eq:lbd-opening-trivial}
Bu yüzden $\widetilde{P}$, rankı $1$ olan yerel serbest demettir.

Serbest değildir. Rankı $1$ olan, $A$'nın içindeki serbest bir $A$-modülü bir esas idealdir. $a = c + d\sqrt{-5}$ ile $P = (a)$ ise $a$'nın $c^2 + 5d^2$ normu, $2$'nin $4$ normunu ve $w$'nin $6$ normunu böler. Demek ki $1$ ya da $2$'dir. $2$ değildir, çünkü $c^2 + 5d^2 = 2$'nin tam sayılarda çözümü yoktur. $1$ ise $a$ bir tersinir elemandır ve $P = A$'dır. Ama $P$, $c + d$'si çift sayı olan $c + d\sqrt{-5}$'lerden oluşur, dolayısıyla $1 \notin P$'dir.

## Ortak kısım üzerindeki tersinir eleman

$D(2) \cap D(3) = D(6)$ üzerinde $2$ ve $w$ elemanlarının ikisi de demeti üretir. Oranları
$$ g = \frac{w}{2} = \frac{1 + \sqrt{-5}}{2} $$ {#eq:lbd-opening-unit}
$A_6$'nın bir tersinir elemanıdır ve tersi $\bar{w}/3$'tür. $\widetilde{P}$'nin $D(6)$ üzerindeki bir kesiti, $a = gb$ olmak üzere $a \cdot 2 = b \cdot w$'dir. Demek ki $\widetilde{P}$, yapı demetinin, biri $D(2)$ üzerinde, biri $D(3)$ üzerinde olan ve $g$ ile çarpmayla yapıştırılan iki kopyasıdır (@fig:lbd-transition). $\mathbb{P}^1$ üzerindeki $\mathcal{O}(1)$ demeti aynı biçimdedir: orada tabanlar $x_0$ ve $x_1$, tersinir eleman ise $x_1/x_0$'dır.

::: figure fig:lbd-transition {fig=g13-lbd-transition width=0.95}
Aşikâr iki parçadan bir doğru demeti. Her kutunun alt kenarı $0$ değeridir. Demet $U_1$ üzerinde ve $U_2$ üzerinde, $e_1$ ve $e_2$ tabanlarıyla, serbesttir. Ortak kısım üzerinde bir $g$ tersinir elemanıyla $e_2 = g e_1$'dir, dolayısıyla $U_2$ üzerinde koordinatı $b$ olan bir kesitin $U_1$ üzerindeki koordinatı $a = gb$'dir. $P$ ideali için parçalar $D(2)$ ve $D(3)$, tabanlar $2$ ve $w$'dir ve $g = w/2$'dir.
:::

$A_2$'nin bir $u_1$ tersinir elemanı ve $A_3$'ün bir $u_2$ tersinir elemanıyla $g = u_2/u_1$ yazabilseydik, $D(6)$ üzerinde $2u_2 = wu_1$ olurdu. $D(3)$ üzerindeki $w/u_2$ ve $D(2)$ üzerindeki $2/u_1$ elemanları orada uyuşur ve $P$'nin tek bir üretecini verirdi. Böyle bir üreteç olmadığını gördük. Demek ki $g$ tersinir elemanı böyle bir oran değildir ve tersinir elemanlar hakkındaki bu ifade, $A$'nın sınıf grubu hakkında bir ifadedir.

## Örneğin gösterdiği

Bölüm boyunca üç soru yol gösterir ve $P$ ideali bunların her birini gösterir.

*Hangi doğru demetleri vardır?* Burada, @exr:lbd-square alıştırmasında hesapladığınız gibi, $P^2 = (2)$'dir. Demek ki $\widetilde{P} \otimes \widetilde{P}$ serbesttir. $X$ üzerinde, izomorfizma farkıyla, iki doğru demeti olduğunu göreceğiz.

*Bir kesitin sıfırları nedir?* $2 \in P$ elemanı $\widetilde{P}$'nin bir kesitidir. $D(2)$ üzerinde demeti üretir. $D(3)$ üzerinde üretecin $\bar{w}/3$ katıdır. Demek ki tam olarak, $\bar{w}$'yi içeren ve $3$'ü içermeyen asallarda sıfırı vardır. $A/(\bar{w})$ halkası $\mathbb{Z}/6$'dır, dolayısıyla böyle yalnız bir asal vardır ve o $P$'nin kendisidir.

*Hangi dönüşümleri verir?* @exr:schm-class-group alıştırmasında, $\operatorname{Spec} A$'dan $\mathbb{P}^1_{\mathbb{Z}}$'ye giden ve hiçbir $(a_0, a_1) \in A^2$ vektörünün vermediği bir morfizma buldunuz. Onu $2$ ve $w$ kesitleriyle birlikte $\widetilde{P}$ demeti verir. @sec:lbd-maps kısmında, projektif uzaya giden bütün morfizmaların bu yolla ortaya çıktığını göstereceğiz.

::: check chk:lbd-opening
1. $\mathbb{Z}[\sqrt{-5}]$'in $(3, w)$ idealinin $D(2)$ üzerinde tek bir elemanla ve $D(3)$ üzerinde tek bir elemanla üretildiğini gösterin. Ortak kısım üzerindeki tersinir elemanı bulun.
2. $A$ bir tamlık bölgesi ve $a, b \neq 0$ olmak üzere $I = (a, b)$ olsun. $s + t = 1$ ile $sa \in (b)$ ve $tb \in (a)$ olduğunu varsayın. $\widetilde{I}$'nın, rankı $1$ olan yerel serbest demet olduğunu gösterin.
3. $k[x, y]$'nin $(x, y)$ ideali $D(x)$ üzerinde $x$ ile, $D(y)$ üzerinde $y$ ile üretilir. Bu kısımdaki akıl yürütme neden uygulanamaz?
4. $\widetilde{P}$'nin $w$ kesitinin $D(3)$ üzerinde sıfırı var mıdır? $A$'nın, $w$'nin $\widetilde{P}$'yi üretmediği asallarını bulun.
:::
