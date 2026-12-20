---
title: Çember üzerinde iki demet
source: content/G4-manifolds/06-vector-bundles/01-vbd-pictures.md
source_hash: "123f736f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanımdan önce @fig:vbd-opening içindeki iki doğru ailesine yakından bakıyoruz. İkisi de boyutu $2$ olan birer manifolddur ve çembere giden bir dönüşümleri vardır. Dönüşümün her lifi, vektör uzayı işlemleri olan bir doğrudur.

## Silindir ve Möbius şeridi

::: example ex:vbd-cylinder (Silindir)
$E_0 = S^1 \times \mathbb{R}$ olsun ve izdüşüm $\pi(p, v) = p$ olsun. $\pi^{-1}(p) = \{ p \} \times \mathbb{R}$ lifi bir doğrudur ve $(p, v) + (p, w) = (p, v + w)$ ile $c(p, v) = (p, cv)$ işlemleriyle bir vektör uzayıdır. $s(p) = (p, 1)$ dönüşümü her lifte bir nokta seçer ve bu nokta hiçbir zaman $0$ değildir.
:::

Möbius şeridi bir bölüm uzayıdır. Noktalarını bir $t$ açısıyla ve bir $v$ yüksekliğiyle tarif ederiz. Açı bir tur döndükten sonra yüksekliği ters çeviririz.

::: example ex:vbd-mobius-band (Möbius şeridi)
$\mathbb{R} \times \mathbb{R}$ üzerinde $(t, v)$ ile $(t + 2\pi, -v)$ noktalarını, dolayısıyla her $m$ tam sayısı için $(t + 2\pi m, (-1)^m v)$ noktalarını özdeş sayın. $E_1$, $[t, v]$ sınıflarının kümesi olsun ve bölüm topolojisiyle donatılsın. $\pi[t, v] = (\cos t, \sin t)$ olsun. Bu iyi tanımlıdır, çünkü $t$ ve $t + 2\pi m$ açıları $S^1$ üzerinde aynı noktayı verir. $p = (\cos t, \sin t)$ üzerindeki lif, $v \in \mathbb{R}$ için $[t, v]$ sınıflarının kümesidir ve bir doğrudur. İşlemleri şunlardır:
$$ [t, v] + [t, w] = [t, v + w] , \qquad c[t, v] = [t, cv] . $$ {#eq:vbd-mobius-operations}
Bu işlemler, $p$ noktasını adlandıran $t$ açısına bağlı değildir: $t + 2\pi$ açısı üç yüksekliğin üçünü de ters çevirir ve $-v - w = -(v + w)$ olur.
:::

$E_1$ açık Möbius şerididir. Bu, G1'in şeridinin (@fig:spq-mobius) yüksekliği sonsuz yapılmış hâlidir: $[0, 2\pi] \times \mathbb{R}$ şeridinin iki ucu bir çevirmeyle yapıştırılmıştır. Aynı zamanda N2'deki [[mobius-band|Möbius şeridi]]nin kenarsız hâlidir.

Her noktanın yakınında $E_1$ bir çarpımdır. Bir $t_0$ açısı sabitleyin ve $J$, $t_0 < t < t_0 + 2\pi$ için $(\cos t, \sin t)$ noktalarının yayı olsun. Bu, bir noktası çıkarılmış çemberdir. $J$ üzerindeki her $[t, v]$ sınıfının, açısı $(t_0, t_0 + 2\pi)$ aralığında olan tek bir temsilcisi vardır. Dolayısıyla
$$ \Phi_J[t, v] = \big( (\cos t, \sin t), \, v \big) , \qquad t_0 < t < t_0 + 2\pi , $$ {#eq:vbd-mobius-chart}
dönüşümü, $\pi^{-1}(J)$ kümesinden $J \times \mathbb{R}$ kümesine bir bire bir örten dönüşümdür. @eq:vbd-mobius-operations gereğince her lifte doğrusaldır. Bir homeomorfizmadır, çünkü bölüm dönüşümü $(t_0, t_0 + 2\pi) \times \mathbb{R}$ şeridi üzerinde açıktır. $J$ üzerinde şerit, silindir gibi, $J \times \mathbb{R}$ çarpımıdır.

## Kesitler

$E_0$ ya da $E_1$ demetinin kesiti, her $p$ için $\pi(s(p)) = p$ olan bir $s \colon S^1 \to E$ dönüşümüdür. Yani her lifte bir nokta seçer. Silindirin $p \mapsto (p, 1)$ kesiti vardır ve bu kesitin sıfırı yoktur. Şeridin böyle bir kesiti yoktur.

::: example ex:vbd-mobius-section (Şeridin her kesiti sıfır olur)
$s \colon S^1 \to E_1$ sürekli bir kesit olsun. Her $t$ için $s(\cos t, \sin t) = [t, f(t)]$ yazın. Burada $f(t)$ yüksekliği $t$ açısında alınır. Her $t$ yakınında $f$ fonksiyonu, bir $J$ yayı için $\Phi_J \circ s$ dönüşümünün ikinci bileşenidir, dolayısıyla $f$ süreklidir. $t + 2\pi$ açısı aynı noktayı adlandırır, bu yüzden $[t + 2\pi, f(t + 2\pi)] = [t, f(t)] = [t + 2\pi, -f(t)]$ olur ve
$$ f(t + 2\pi) = -f(t) . $$
$f(0) = 0$ ise $s$, $(1, 0)$ noktasında sıfır olur. Değilse $f(0)$ ile $f(2\pi)$ zıt işaretlidir ve ara değer teoremi gereğince $f$ fonksiyonunun $(0, 2\pi)$ içinde bir sıfırı vardır. İki durumda da bir $p$ noktasında $s(p) = 0$ olur. @fig:vbd-opening içindeki (b) panelinde $f(t) = 0.8\cos(t/2)$ olur ve bu fonksiyon $t = \pi$ noktasında sıfırdır.
:::

Demek ki silindir ve şerit, her noktanın yakınında aynı olsalar da birbirinden farklıdır. $\pi \circ F = \pi$ olan ve her lifte doğrusal bir izomorfizma olan bir $F \colon E_0 \to E_1$ dönüşümü olsaydı, $(p, 1)$ kesitini $E_1$ üzerinde sıfırı olmayan bir kesite gönderirdi. Dolayısıyla böyle bir dönüşüm, yalnızca sürekli olanı bile, yoktur.

## Çemberin teğet demeti

Bölüm 2'deki $TS^1$ teğet demeti, çember üzerinde bir doğru ailesidir. @ex:tgt-circle-bundle gereğince $(p, c) \mapsto (p, c \, \partial_\theta|_p)$ dönüşümü, $S^1 \times \mathbb{R}$ kümesinden $TS^1$ kümesine bir difeomorfizmadır ve her lifte doğrusaldır. Dolayısıyla $TS^1$ silindirdir, şerit değildir. Düzlemin vektörlerinden oluşan bir küme olarak $T_pS^1$, $p$ noktasından geçen ve $p$'ye ortogonal olan doğrudur. $\partial_\theta|_p$ ise $p = (x, y)$ noktasında $(-y, x)$ vektörüdür.

Bu örnekler genel tanımın özelliklerini gösterir. $M$ üzerinde $k$ ranklı bir vektör demeti, her $p \in M$ için boyutu $k$ olan bir $E_p$ vektör uzayları ailesidir ve bir $E$ manifoldu hâline getirilmiştir. Küçük bir $U$ açık kümesi üzerinde, her lifte doğrusal olan bir dönüşümle $U \times \mathbb{R}^k$ çarpımıdır. Global olarak burulabilir ve her noktada bir taban oluşturan kesitler var olmayabilir.

::: check chk:vbd-pictures
1. $E_1$ içinde $[\pi, 2] = [-\pi, -2]$ midir? $[\pi, 2] = [3\pi, 2]$ midir?
2. $f(t) = \sin(t/2)$ ve $f(t) = \sin t$ fonksiyonlarından hangileri $E_1$ için bir $[t, f(t)]$ kesiti verir? Kesit nerede sıfır olur?
3. $p = (0, 1)$ noktasında, $T_pS^1$ içindeki $(-3, 0)$ vektörünü $c \, \partial_\theta|_p$ olarak veren $c$ sayısı kaçtır?
:::
