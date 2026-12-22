---
title: Alıştırmalar
source: content/D3-graph-theory/01-graph-connectivity/exercises.md
source_hash: "5b564e21"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:kcon-small-values {level=1 compute=true}
Her çizgenin $\kappa$, $\kappa'$ ve $\delta$ değerlerini bulun ve cevaplarınızı `examples/D3/flow` içindeki `Kappa` ve `EdgeKappa` ile kontrol edin.

1. $K_{2,4}$.
2. $Q_3$ küpü.
3. $W_5$ tekerleği.
4. @fig:kcon-opening ile gösterilen ağ.
5. @fig:kcon-fan ile gösterilen çizge.
:::

::: exercise exr:kcon-blocks-example {level=1}
$G$ çizgesinin köşeleri $1, \dots, 10$ ve ayrıtları $12$, $13$, $23$, $34$, $45$, $46$, $56$, $67$, $78$, $79$, $89$ ve $5\,10$'dur. Kesim köşelerini, köprülerini ve bloklarını bulun ve blok-kesim köşesi ağacını çizin. Hangi bloklar yaprak bloklardır?
:::

::: exercise exr:kcon-cube-ears {level=1}
$Q_3$ küpü için bir kulak ayrışımı yazın. Kaç yoldan oluşuyor? $P_0$'dan sonraki her kulağın uzunluğunun 1 ya da 3 olduğu bir ayrışım seçebilir misiniz?
:::

::: exercise exr:kcon-cube {level=2}
Her $d \ge 1$ için $\kappa(Q_d) = d$ olduğunu ispatlayın. $Q_d$'nin, bir mükemmel eşlemeyle birleştirilmiş iki $Q_{d-1}$ kopyası olduğunu kullanın.
:::

::: exercise exr:kcon-leaf-block {level=2}
$G$ bağlantılı olsun, $\delta(G) \ge 2$ olsun ve $G$'nin bir kesim köşesi bulunsun. $G$'nin her yaprak blokunun 2-bağlantılı olduğunu ve böylece $G$'nin en az iki tane 2-bağlantılı bloku bulunduğunu ispatlayın. Başka bir blokun köprü olduğu bir örnek verin.
:::

::: exercise exr:kcon-line-graph {level=2}
Bir $H$ çizgesinin [ayrıt çizgesi]{.idx} $L(H)$'nin köşeleri $H$'nin ayrıtlarıdır; bir uç paylaşan iki ayrıt bu çizgede komşudur. @thm:kcon-menger-edge teoremini @thm:kcon-menger teoreminin 2. maddesinden türetin. $G$'ye $x$ ile komşu yeni bir $x'$ köşesi ve $y$ ile komşu yeni bir $y'$ köşesi ekleyin, sonra Menger teoremini $L(G')$ içinde $x'x$ ve $yy'$ köşelerine uygulayın.
:::

::: exercise exr:kcon-diameter-two {level=2}
Herhangi iki köşesi arasındaki uzaklığın en çok 2 olduğu bir $G$ çizgesi için $\kappa'(G) = \delta(G)$ olduğunu ispatlayın. $\delta(G)$'den az ayrıtı olan en küçük bir ayrıt kesimi $[X, \overline{X}]$ alın, $\lvert X \rvert > \delta(G)$ olduğunu gösterin ve aralarındaki uzaklık en az 3 olan iki köşe bulun.
:::

::: exercise exr:kcon-dirac-sharp {level=2}
$k \ge 2$ olsun. $K_{k, k+1}$ çizgesinin $k$-bağlantılı olduğunu, ama büyük parçasındaki $k + 1$ köşenin hepsinden geçen bir döngü bulunmadığını gösterin. Yani @prop:kcon-dirac-cycle içinde $k$ yerine $k + 1$ yazılamaz.
:::

::: exercise exr:kcon-block-tree {level=3}
@thm:kcon-block-tree ispatını tamamlayın: blok-kesim köşesi çizgesinin döngüsü olmadığını gösterin. Çizgenin $B_1\,c_1\,B_2\,c_2 \dots B_r\,c_r\,B_1$ döngüsüne sahip olduğunu varsayın ve $B_1 \cup \dots \cup B_r$ birleşiminin bağlantılı olduğunu ve kesim köşesi bulunmadığını gösterin.
:::

::: exercise exr:kcon-closed-ears {level=3}
@thm:kcon-closed-ears teoremini ispatlayın. Bir yönde, köprüsüz bir çizgeye bir kulak ya da bir kapalı kulak eklemenin köprüsüz bir çizge verdiğini gösterin. Öbür yönde, @thm:kcon-whitney-two-connected içinde (1)'den (3)'ün çıktığını gösteren ispatı izleyin.
:::

::: exercise exr:kcon-robbins {level=3}
Bir $G$ çizgesinin bir [yönlendirme]{.idx}si, her $uv$ ayrıtına $uv$ ve $vu$ yönlerinden birini verir. Elde edilen yönlü çizgede her köşeden diğer her köşeye yönlü bir yol varsa yönlendirmeye [güçlü]{.idx} denir. Robbins teoremini [@robbins1939] ispatlayın: bağlantılı bir çizgenin ancak ve ancak köprüsü yoksa güçlü bir yönlendirmesi vardır. @thm:kcon-closed-ears teoremini kullanın.
:::

::: exercise exr:kcon-halin-two {level=3}
Her $e$ ayrıtı için $G - e$ 2-bağlantılı değilse, 2-bağlantılı $G$ çizgesine [minimal 2-bağlantılı]{.idx} denir. Minimal 2-bağlantılı bir çizgenin derecesi 2 olan bir köşesi bulunduğunu ispatlayın. Bir kulak ayrışımının son kulağına bakın.
:::

::: exercise exr:kcon-edge-mader {level=3}
$k \ge 1$ olsun. $n \ge 2$ köşeli ve $(k - 1)(n - 1)$'den fazla ayrıtlı her çizgenin $k$-ayrıt-bağlantılı bir alt çizgesi bulunduğunu ispatlayın. $m_H > (k - 1)(n_H - 1)$ koşulunu sağlayan ve köşe sayısı olabildiğince az olan bir $H$ alt çizgesi alın. $k \ge 2$ olduğunda ortalama derecenin en az $2k - 2$ olmasının $k$-ayrıt-bağlantılı bir alt çizgeyi zorunlu kıldığını çıkarın ve sonucu @thm:kcon-mader ile karşılaştırın.
:::

::: exercise exr:kcon-whitney-sharp {level=3}
@thm:kcon-whitney-inequality eşitsizliğinin en iyi olası eşitsizlik olduğunu gösterin: $1 \le a \le b \le c$ olan her $a, b, c$ tam sayısı için $\kappa = a$, $\kappa' = b$ ve $\delta = c$ olan bir çizge vardır. İki ayrık $K_{c+1}$ kopyasıyla başlayın ve aralarına $b$ ayrıt ekleyin.
:::

::: exercise exr:kcon-fewer-pairs {level=3}
$v_1, \dots, v_n$, tam olmayan ve $\kappa(G) = k$ olan bir $G$ çizgesinin köşeleri olsun. $\kappa(G)$ değerinin, $i \le k + 1$, $j > i$ ve $v_iv_j$ ayrıt olmayan çiftler üzerindeki en küçük yerel $\kappa(v_i, v_j)$ sayısı olduğunu ispatlayın. Bunu, $k$'yi önceden bilmeyen ve `Local` işlemini daha az çalıştıran bir `Kappa` değişikliğine dönüştürün.
:::

::: exercise exr:kcon-konig-menger {level=3}
Kőnig teoremini (@thm:konig) @thm:kcon-menger teoreminin 1. maddesinden, Hall teoremini (@thm:hall) de Kőnig teoreminden türetin.
:::

::: exercise exr:kcon-goring-directed {level=4}
Göring'in ispatı [@goring2000] yönsüz çizgeler için işler. $G$ yönlü bir çizge, $e$ bir yay ve $A$-$B$ yolları yönlü olduğunda hangi adımın bozulduğunu açıklayın. Sonra her köşeyi bir yaya bölerek @thm:kcon-menger teoreminin 1. maddesinin yönlü biçimini @thm:kcon-menger-directed teoreminden ispatlayın.
:::
