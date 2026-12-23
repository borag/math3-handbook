---
title: "Sarkaçlar, zincirler ve bir molekül"
source: content/C8-classical-mechanics/04-small-oscillations/04-sosc-examples.md
source_hash: "99ad1050"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dört sistemin her birinde $T_0$ ve $U_0$'ı yazar, $U_0s = \lambda T_0s$'yi çözer ve hareketi okuruz.

## Çift sarkaç

::: example ex:sosc-double-pendulum (Çift sarkacın iki modu)
@ex:lagm-double-pendulum örneğinin birimlerinde enerjiler şunlardır:
$$ T = \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) , \qquad U = -2\cos\theta_1 - \cos\theta_2 . $$
$\theta_1 = \theta_2 = 0$'da, $T$'de $\cos(\theta_1 - \theta_2) = 1$ koyar ve $U$'nun ikinci türevlerini alırız:
$$ T_0 = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix} . $$ {#eq:sosc-double-matrices}
@eq:sosc-secular denklemi $(2 - 2\lambda)(1 - \lambda) - \lambda^2 = \lambda^2 - 4\lambda + 2 = 0$'dır. Demek ki $\lambda = 2 \mp \sqrt2$'dir; bu da $\nu_1 = \sqrt{2 - \sqrt2} = 0.765367$ ve $\nu_2 = \sqrt{2 + \sqrt2} = 1.847759$ verir.

$s = (u, w)$ için $U_0s = \lambda T_0s$'nin ikinci satırı $w = \lambda(u + w)$ der. Bu, $w/u = \lambda/(1 - \lambda)$ verir; oran $\lambda = 2 - \sqrt2$ için $\sqrt2$, $\lambda = 2 + \sqrt2$ için $-\sqrt2$'dir. Bunlar @fig:sosc-opening içindeki desenlerdir.

Frekansların oranı $\nu_2/\nu_1 = 1 + \sqrt2$'dir ve irrasyonel bir sayıdır. Demek ki içinde her iki mod da bulunan doğrusal bir hareket hiçbir zaman kendini yinelemez.
:::

## İki sarkaç ve zayıf bir yay

Parçaları birbirine etki eden sistemlere **bağlaşık osilatörler** (coupled oscillators) denir. Bağlaşım, $T_0$'ın ya da $U_0$'ın köşegen dışındaki elemanları olarak görünür.

::: example ex:sosc-beats (Zayıf bir yayla birleştirilmiş iki sarkaç)
Uzunluğu $\ell$ ve kütlesi $m$ olan iki eş sarkaç bir düzlemde yan yana asılıdır. Sertliği $k$ olan bir yay toplarını birleştirir ve ikisi de aşağı sarktığında yayın boyu doğal uzunluğudur. Küçük $q_1, q_2$ açıları için yay birinci mertebeye kadar $\ell(q_2 - q_1)$ kadar uzar, dolayısıyla $U_2 = \frac12mg\ell(q_1^2 + q_2^2) + \frac12k\ell^2(q_2 - q_1)^2$'dir. $m\ell^2$ ile böler ve $\eta = k/m$ yazarız. O zaman $T_0 = I$'dır ve
$$ U_0 = \begin{pmatrix} g/\ell + \eta & -\eta \\ -\eta & g/\ell + \eta \end{pmatrix} , \qquad \nu_1 = \sqrt{g/\ell} , \qquad \nu_2 = \sqrt{g/\ell + 2\eta} , $$
biçimler ise $(1, 1)$ ve $(1, -1)$'dir.

Şimdi yalnızca birinci sarkacı $A$ açısına çekip bırakın. O zaman $q = \frac{A}{2}(1, 1)\cos\nu_1t + \frac{A}{2}(1, -1)\cos\nu_2t$'dir. Kosinüslerin toplamları çarpımlara dönüşür:
$$ q_1 = A\cos\frac{(\nu_2 - \nu_1)t}{2}\cos\frac{(\nu_1 + \nu_2)t}{2} , \qquad q_2 = A\sin\frac{(\nu_2 - \nu_1)t}{2}\sin\frac{(\nu_1 + \nu_2)t}{2} . $$ {#eq:sosc-beats}
Zayıf bir yay için $\nu_2 - \nu_1$ küçüktür. Demek ki her sarkaç $\frac12(\nu_1 + \nu_2)$ frekansıyla salınır ve genliği yavaşça değişir.
:::

Genliğin bu yavaş değişimlerine **vuru** (beats) denir. $\pi/(\nu_2 - \nu_1)$ anında birinci sarkaç hemen hemen durgundur ve ikincisi onun hareketini devralmıştır. Vurunun periyodu olan $2\pi/(\nu_2 - \nu_1)$ süresinden sonra hareket yeniden birinci sarkaçtadır. $g/\ell = 1$ ve $\eta = 0.1$ için $\nu_2 = \sqrt{1.2} = 1.095445$'tir. Bir salınım yaklaşık $6.00$, bir vuru ise $65.83$ zaman birimi sürer. @fig:sosc-beats enerjinin nasıl yer değiştirdiğini gösterir.

::: figure fig:sosc-beats {fig=c8-sosc-beats width=0.95}
$g/\ell = 1$ ve $\eta = 0.1$ ile, aralarında zayıf bir yay bulunan iki sarkaç. $A = 1$ ile yalnızca birincisi başlar. (a) $q_1$ açısı ve yavaş zarfı. (b) Yayın enerjisi olmadan, iki sarkacın $\frac12(q_i'^2 + q_i^2)$ enerjileri. Vuru periyodu $65.83$'tür.
:::

Enerji sarkaçlar arasında yer değiştirir, ama modlar arasında değiştirmez. Kısım 4.3'ün gösterdiği gibi, her mod kendi enerjisini korur.

## Bir kütle zinciri

İki duvar arasındaki bir doğru üzerine $n$ eşit $m$ kütlesi koyun. Sertliği $k$ olan yaylar komşuları birleştirir, ayrıca ilk ve son kütleyi duvarlara bağlar. $q_j$, $j$ kütlesinin yer değiştirmesi olsun ve $q_0 = q_{n+1} = 0$ koyun. O zaman
$$ U = \tfrac12k\sum_{j=0}^{n}(q_{j+1} - q_j)^2 , \qquad mq_j'' = k(q_{j-1} - 2q_j + q_{j+1}) . $$ {#eq:sosc-chain}

::: proposition prop:sosc-chain (Uçları sabit zincir)
Zincirin normal frekansları şunlardır:
$$ \nu_j = 2\sqrt{\frac{k}{m}}\,\sin\frac{j\pi}{2(n + 1)} , \qquad j = 1, \dots, n , $$ {#eq:sosc-chain-frequencies}
$j$ modunun biçiminin elemanları ise $i = 1, \dots, n$ için $\sin\frac{ij\pi}{n + 1}$'dir.
:::

::: lean prop:sosc-chain
:::

Bunu @exr:sosc-chain alıştırmasında ispatlayacaksınız. Biçimler, kütlelerde örneklenmiş sinüs dalgalarıdır. Bütün frekanslar $2\sqrt{k/m}$'nin altındadır. Sabit tutulan $j$ ve büyük $n$ için, gerilmiş bir telde olduğu gibi, $\sqrt{k/m}\,j\pi/(n + 1)$'e yakındırlar.

::: example ex:sosc-chain-five (Beş kütle)
$n = 5$ ve $k/m = 1$ için açılar $\pi/12$'nin katlarıdır ve $\nu_j = 2\sin(j\pi/12)$'dir:

| $j$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| $\nu_j$ | $0.517638$ | $1$ | $1.414214$ | $1.732051$ | $1.931852$ |

$2$ modunda elemanlar $1, 1, 0, -1, -1$ ile orantılıdır, dolayısıyla ortadaki kütle durgundur. @fig:sosc-chain frekansları $5$ ve $20$ kütle için gösterir.
:::

::: figure fig:sosc-chain {fig=c8-sosc-chain width=0.85}
Uçları sabit zincirin, $k/m = 1$ için, @alg:sosc-normal-modes ile hesaplanan normal frekansları (noktalar), $j/(n + 1)$'e karşı. $n = 5$ ve $n = 20$ için noktalar $2\sin(\pi x/2)$ eğrisinin (çizgi) üzerindedir.
:::

## Bir doğru üzerinde bir molekül

::: example ex:sosc-co2 (Karbondioksit)
Karbondioksit molekülünde üç atom, karbon atomu ortada olmak üzere, bir doğru üzerindedir. Yalnızca doğru boyunca olan hareketlere izin veriyoruz. Oksijen atomlarının kütlesi $m$, karbon atomunun kütlesi $rm$ olsun; kütle numaralarından $r = \frac{12}{16}$'dır. Sertliği $k$ olan iki eş yay bağları temsil eder. $q_1, q_2, q_3$ yer değiştirmelerinde ve $k/m = 1$ ile,
$$ T_0 = \begin{pmatrix} 1 & 0 & 0 \\ 0 & r & 0 \\ 0 & 0 & 1 \end{pmatrix} , \qquad U_0 = \begin{pmatrix} 1 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 1 \end{pmatrix} . $$ {#eq:sosc-co2}
$\det(U_0 - \lambda T_0) = 0$ denklemi $\lambda(1 - \lambda)(r\lambda - r - 2) = 0$'dır. Demek ki $\lambda_1 = 0$, $\lambda_2 = 1$ ve $\lambda_3 = 1 + \frac2r = \frac{11}{3}$'tür. Biçimler $(1, 1, 1)$, $(1, 0, -1)$ ve $(1, -\frac2r, 1) = (1, -\frac83, 1)$'dir. İki frekansın oranı $\nu_3/\nu_2 = \sqrt{1 + 2 \cdot 16/12} = 1.914854$'tür. @fig:sosc-co2 modları gösterir.
:::

::: figure fig:sosc-co2 {fig=c8-sosc-co2 width=0.8}
Bir doğru üzerindeki karbondioksit modelinin üç modu ve $k/m = 1$ için frekansın $\lambda$ karesi. Büyük diskler oksijen atomları, küçük disk karbon atomudur. Oklar biçimleri gösterir; hepsinin enerji ölçeği aynıdır: $s \cdot T_0s = 1$. Birincisi sıfır moddur.
:::

@fig:sosc-co2 içindeki sıfır mod, bütün molekülün doğru boyunca hareketidir. Onu hiçbir şey geri çekmez, çünkü $U$ yalnızca $q_i$'lerin farklarına bağlıdır. Öbür iki modda kütle merkezi durgundur: @eq:sosc-orthogonal gereğince $s \cdot T_0(1, 1, 1) = 0$'dır ve $s = (u_1, u_2, u_3)$ için bu, $u_1 + ru_2 + u_3 = 0$ der. Bölüm 5 böyle hareketleri hareketin sabitleriyle ilişkilendirir.

::: check chk:sosc-examples
1. Çift sarkacın yavaş modunda alt çubuk üst çubuktan daha çok eğilir. $\ell = 1$ m ve $g = 9.81$ m/s$^2$ ise bir periyot kaç saniyedir?
2. @ex:sosc-beats örneğinde her iki sarkacı da aynı $A$ açısında durgun hâlden başlatın. Vuru görür müsünüz?
3. Uçları sabit zincirin neden sıfır modu yoktur?
:::
