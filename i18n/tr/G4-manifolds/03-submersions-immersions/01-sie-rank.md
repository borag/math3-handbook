---
title: Pürüzsüz dönüşümün rankı
source: content/G4-manifolds/03-submersions-immersions/01-sie-rank.md
source_hash: "07c7ce62"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pürüzsüz bir dönüşümün $dF_p$ diferansiyeli, teğet uzaylar arasında bir doğrusal dönüşümdür. Bu diferansiyelin rankı, yani görüntüsünün boyutu, $F$ hakkında $p$ yakınında bilinmesi gereken ilk sayıdır. Bu kısım rankı tanımlar, örneklerde hesaplar ve rankı olabildiğince büyük olan dönüşümlere ad verir.

## Rank, daldırmalar ve batırmalar

::: definition def:sie-rank (Pürüzsüz dönüşümün rankı)
$F \colon M \to N$, manifoldlar arasında pürüzsüz bir dönüşüm ve $p \in M$ olsun. $dF_p \colon T_pM \to T_{F(p)}N$ doğrusal dönüşümünün [[rank-of-map|rankına]] $F$'nin $p$ noktasındaki **pürüzsüz dönüşümün rankı** (rank of a smooth map) denir ve bu sayı $\operatorname{rank}_p F$ diye yazılır. $M$'nin her $p$ noktasında $\operatorname{rank}_p F = r$ ise $F$ dönüşümünün **sabit rank**ı (constant rank) $r$'dir.
:::

::: lean def:sie-rank
:::

@prop:tgt-jacobian gereğince, $dF_p$ diferansiyelinin koordinat teğet vektörlerindeki matrisi, $\hat{F} = \psi \circ F \circ \varphi^{-1}$ yerel temsilcisinin $\varphi(p)$ noktasındaki Jacobi matrisidir. Bu yüzden $\operatorname{rank}_p F$ bu matrisin rankıdır ve onu herhangi bir harita çiftinde hesaplayabiliriz. Başka bir harita çifti, matrisi her iki yandan geçiş dönüşümlerinin tersinir Jacobi matrisleriyle çarpar. Bu da rankını değiştirmez.

$M$'nin boyutu $m$, $N$'nin boyutu $n$ olsun. $dF_p$, boyutu $m$ olan bir uzaydan boyutu $n$ olan bir uzaya gittiği için rankı en çok $\min(m, n)$'dir. En büyük rankın iki durumunun adları vardır.

::: definition def:sie-immersion (Daldırma)
Pürüzsüz bir $F \colon M \to N$ dönüşümü, her $p \in M$ noktasında $dF_p$ birebir ise, yani her $p$ için $\operatorname{rank}_p F = \dim M$ ise bu dönüşüme **daldırma** (immersion) denir.
:::

::: lean def:sie-immersion
:::

::: definition def:sie-submersion (Batırma)
Pürüzsüz bir $F \colon M \to N$ dönüşümü, her $p \in M$ noktasında $dF_p$ örten ise, yani her $p$ için $\operatorname{rank}_p F = \dim N$ ise bu dönüşüme **batırma** (submersion) denir.
:::

::: lean def:sie-submersion
:::

Koşul yalnızca $p$ noktasında sağlandığında da $F$, $p$ noktasında daldırmadır ya da $p$ noktasında batırmadır deriz. Daldırma için $m \le n$, batırma için $m \ge n$ gerekir. Her ikisi birden olan dönüşüm, ters fonksiyon teoremi (@thm:tgt-inverse-function) gereğince bir yerel difeomorfizmadır.

Standart örnekler şunlardır.

- $m \le n$ için $\mathbb{R}^m \to \mathbb{R}^n$, $\mathbf{x} \mapsto (\mathbf{x}, \mathbf{0})$ içerme dönüşümü bir daldırmadır. Jacobi matrisi, bir sıfır bloğunun üstündeki $I_m$'dir.
- $m \ge n$ için $\mathbb{R}^m \to \mathbb{R}^n$, $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$ izdüşümü bir batırmadır. Jacobi matrisi, bir sıfır bloğunun yanındaki $I_n$'dir.
- $\iota \colon S^n \to \mathbb{R}^{n+1}$ içerme dönüşümü bir daldırmadır: @prop:tgt-level-set gereğince $d\iota_p$, $T_pS^n$'den $p^\perp$ düzlemine bir izomorfizmadır.
- Bir çarpımın $M \times N \to M$ izdüşümü bir batırmadır. Çarpım haritalarında bu, $\mathbb{R}^{m+n}$'nin $\mathbb{R}^m$ üzerine izdüşümüdür.
- $S^2 \to \mathbb{R}P^2$ bölüm dönüşümü bir yerel difeomorfizmadır (@prop:tgt-double-cover), dolayısıyla hem daldırma hem batırmadır.
- $\mathbb{R}^2$ içindeki $c(t) = (t^2, t^3)$ eğrisi pürüzsüzdür ama $c'(0) = (0, 0)$'dır. Bu yüzden $0$ noktasında daldırma değildir ve görüntüsünün orada bir sivri noktası vardır.

Açık bir aralık üzerindeki pürüzsüz bir $\gamma \colon J \to M$ eğrisi ancak ve ancak $\gamma'(t)$ hızı hiçbir yerde sıfır olmuyorsa daldırmadır, çünkü $d\gamma_t$, $d/dt$'yi $\gamma'(t)$'ye gönderir (@def:tgt-velocity). Pürüzsüz bir $f \colon M \to \mathbb{R}$ fonksiyonu $p$ noktasında ancak ve ancak $df_p \ne 0$ ise batırmadır.

## Bir simidin yüksekliği

::: example ex:sie-torus-height (Dik duran bir simidin yükseklik fonksiyonu)
@eq:smf-torus simidini, $a = 2$ ve $b = 1$ yarıçaplarıyla kenarı üzerine dik koyun. $y$ ile $z$ koordinatlarının yerlerini değiştiririz. Bu, $\mathbb{R}^3$'ün doğrusal bir izomorfizmasıdır. Böylece $T$ simidi
$$ X(u, v) = \big( (2 + \cos v)\cos u, \ \sin v, \ (2 + \cos v)\sin u \big) , $$ {#eq:sie-upright-torus}
dönüşümünün görüntüsü olur ve ekseni $y$ eksenidir. @ex:smf-torus gereğince $X$'in kenarı $2\pi$ olan açık karelere kısıtlamaları, açı haritaları denen haritaların tersleridir. $h(x, y, z) = z$ yüksekliğinin $T$'ye kısıtlamasının bir açı haritasındaki yerel temsilcisi ve onun gradyanı şudur:
$$ \hat{h}(u, v) = (2 + \cos v) \sin u , \qquad \nabla \hat{h} = \big( (2 + \cos v)\cos u, \ -\sin v \sin u \big) . $$
$2 + \cos v \ge 1$ olduğundan birinci bileşen yalnızca $\cos u = 0$ olan yerde, yani $\sin u = \pm 1$ iken sıfır olur. O zaman ikinci bileşen yalnızca $\sin v = 0$ olan yerde sıfır olur. Böylece $dh_p = 0$ olan noktalar, yükseklikleri sırasıyla $3$, $1$, $-1$ ve $-3$ olan şu dört noktadır: $(u, v) = (\pi/2, 0)$, $(\pi/2, \pi)$, $(-\pi/2, \pi)$ ve $(-\pi/2, 0)$. Diğer bütün noktalarda $\operatorname{rank}_p h = 1$'dir ve $h$ orada bir batırmadır.
:::

Bu dört nokta, @fig:sie-torus-height içindeki gibi simidin tepesi ve dibi ile deliğinin tepesi ve dibidir. Bu yüksekliklerden ikisi arasındaki bir $h = c$ seviye eğrisi bir çember ya da iki çemberdir ve $c$, $\pm 1$ ya da $\pm 3$'ü geçerken biçimini değiştirir. $\pm 1$ yüksekliklerinde bu eğri bir sekiz şeklidir ve rankın düştüğü noktada kendini keser. @thm:sie-regular-level-set gereğince bir seviye eğrisi kendini yalnızca rankın düştüğü bir noktada kesebilir.

::: figure fig:sie-torus-height {fig=g4-sie-torus-height width=1.0}
Dik duran @eq:sie-upright-torus simidi üzerinde yükseklik. (a) Yüksekliğin seviye eğrileriyle birlikte simit ve yukarıdan başlayarak $3$, $1$, $-1$ ve $-3$ yüksekliklerindeki dört kritik noktası. (b) Aynı seviye eğrileri, $(u, v)$ açılarının karesinde, kritik noktalardaki değerleriyle. $\pm 1$ yüksekliklerindeki seviye eğrileri kritik noktalarda kendilerini keser. Karenin üst ve alt kenarı yapıştırılmıştır.
:::

## Sekiz şekli

::: example ex:sie-figure-eight (Sekiz şekli bir daldırmadır)
$-\pi < t < \pi$ için $\beta(t) = (\sin 2t, \sin t)$ olsun. Bu, @fig:sie-opening (a) eğrisidir. Hızı $\beta'(t) = (2\cos 2t, \cos t)$'dir. $\cos t = 0$ ise $\cos 2t = 2\cos^2 t - 1 = -1$ olur, yani hız hiçbir yerde sıfır olmaz ve $\beta$ bir daldırmadır. $s = \cos^2 t$ ile hızın büyüklüğünün karesi $4(2s - 1)^2 + s$'dir. Bu, $s = 15/32$ iken en küçüktür ve değeri $31/64$'tür. Yani hızın büyüklüğü en az $\sqrt{31}/8 \approx 0.696$'dır.

Dönüşüm aynı zamanda birebirdir. $\sin t_1 = \sin t_2$ ve $\sin 2t_1 = \sin 2t_2$ ise $\sin t_1 \cos t_1 = \sin t_2 \cos t_2$ olur. $\sin t_1 \ne 0$ iken bu, $\cos t_1 = \cos t_2$ verir, dolayısıyla $t_1 = t_2$ olur. $\sin t_1 = 0$ iken her iki $t_i$ de $\{ 0 \}$ kümesindedir, çünkü $(-\pi, \pi)$ içinde $\sin$'in tek sıfırı budur.
:::

Aralığın uçları $\beta(0) = (0, 0)$ noktasına yaklaşır, çünkü $t \to \pm\pi$ iken $\beta(t) \to (0, 0)$'dır. Böylece $\beta$ birebir olduğu hâlde görüntü, kendini kesen kapalı bir eğridir. @sec:sie-embeddings kısmında bunun $\beta$'yı görüntüsünün kötü bir modeli yaptığı gösterilecek.

## Bir nokta yakınında rank

Rank, simidin dört noktasında olduğu gibi bir noktada düşebilir ama bir noktanın yakınında düşemez.

::: proposition prop:sie-rank-semicontinuous (Rank yakında yalnızca artabilir) {lean="none: this library has not stated it yet"}
$F \colon M \to N$ pürüzsüz olsun ve $\operatorname{rank}_p F = r$ olsun. O zaman $p$'nin, her $q \in U$ için $\operatorname{rank}_q F \ge r$ olan bir $U$ komşuluğu vardır. Özellikle $F$, $p$ noktasında daldırma ya da batırma ise $p$'nin bir komşuluğunda da öyledir.
:::

::: proof
$p$ ve $F(p)$ noktalarındaki haritalarda $dF_q$'nun rankı, $D\hat{F}$ Jacobi matrisinin $\varphi(q)$ noktasındaki rankıdır. Bir matrisin rankı ancak ve ancak bir $r \times r$ minörü sıfırdan farklıysa en az $r$'dir. $p$ noktasında böyle bir minör sıfırdan farklıdır. Bu minör $D\hat{F}$'nin elemanlarının bir polinomudur, dolayısıyla $q$'nun sürekli bir fonksiyonudur ve $p$'nin bir komşuluğunda sıfırdan farklı kalır. $r = \dim M$ ya da $r = \dim N$ ise rank $r$'nin üstüne çıkamaz, bu yüzden bu komşulukta $r$'ye eşittir.
:::

Demek ki $F$'nin batırma olduğu noktalar açık bir küme oluşturur, daldırma olduğu noktalar da öyle. Rankın en büyük değerinden küçük olduğu küme kapalıdır. Sonraki kısmın rank teoremi sabit rank ister; bu önerme bunu daldırmalar ile batırmalar için sağlar.

::: check chk:sie-rank
1. $F(x, y) = (x^2, y)$ dönüşümünün $\mathbb{R}^2$'nin her noktasındaki rankını bulun. $F$ nerede bir batırmadır?
2. $\mathbb{R}^3$ içindeki $t \mapsto (\cos t, \sin t, t)$ eğrisi bir daldırma mıdır? $\mathbb{R}^3$'ten $\mathbb{R}$'ye $(x, y, z) \mapsto x^2 + y^2$ dönüşümü bir batırma mıdır?
3. $S^3$'ten $\mathbb{R}^2$'ye neden hiçbir daldırma yoktur?
:::
