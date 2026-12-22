---
title: "sl2'nin Verma modülleri"
source: content/A9-lie-algebras/11-highest-weight-modules/05-hwm-sl2.md
source_hash: "586bba71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{g} = \mathfrak{sl}_2$ için $H = \mathbb{C}h$'dir ve bir $\lambda$ ağırlığı $\lambda(h)$ sayısından bilinir. Bu kısımda bu sayı için $\lambda$ yazarız. Pozitif kök $\alpha = 2$'dir ve $\mathfrak{n}^+ = \mathbb{C}e$, $\mathfrak{n}^- = \mathbb{C}f$'dir. Yalnız bir pozitif kök vardır, dolayısıyla her $i \geq 0$ tam sayısı için $p(i\alpha) = 1$'dir. $M(\lambda)$'nın ağırlıkları $\lambda, \lambda - 2, \lambda - 4, \dots$'tür ve hepsinin katlılığı $1$'dir.

## Bütün alt modüller

::: proposition prop:hwm-sl2-verma ($\mathfrak{sl}_2$'nin Verma modülleri) {lean="none: Mathlib has no Verma modules"}
$\lambda \in \mathbb{C}$ olsun. $i \geq 0$ için $v_i = f^iv_\lambda/i!$ ve $v_{-1} = 0$ koyalım.

1. $v_0, v_1, v_2, \dots$ vektörleri $M(\lambda)$'nın bir tabanıdır ve
$$ hv_i = (\lambda - 2i)v_i, \qquad fv_i = (i + 1)v_{i+1}, \qquad ev_i = (\lambda - i + 1)v_{i-1} . $$ {#eq:hwm-sl2-action}
2. $\lambda$, $\geq 0$ olan bir tam sayı değilse $M(\lambda)$ indirgenemezdir ve $L(\lambda) = M(\lambda)$'dır.
3. $\lambda = m$, $\geq 0$ olan bir tam sayı olsun. $v_{m+1}, v_{m+2}, \dots$'nin $N$ germesi, $M(-m - 2)$'ye izomorf bir alt modüldür. $M(m)/N = L(m)$ bölüm modülü $V(m)$'ye izomorftur. $M(m)$'nin alt modülleri $0$, $N$ ve $M(m)$'dir.
:::

::: proof
1. @prop:hwm-verma-free gereğince $f^iv_\lambda$ vektörleri bir tabandır; $v_i$'ler de öyledir. $v_0 = v_\lambda$ vektörü, ağırlığı $\lambda$ olan bir ilkel vektördür. Demek ki formüller, @thm:sltw-classification teoreminin @eq:sltw-action formülleridir.

2. 1\. maddeye göre $M(\lambda)$, @prop:sltw-infinite önermesindeki modüldür ve bu $\lambda$'lar için indirgenemezdir.

3. $ev_i$ formülündeki $m - i + 1$ çarpanı ancak ve ancak $i = m + 1$ ise $0$'dır. Demek ki $ev_{m+1} = 0$'dır ve $v_{m+1}$'in ağırlığı $m - 2(m + 1) = -m - 2$'dir. @prop:hwm-verma-universal gereğince şu homomorfizma vardır:
$$ \varphi : M(-m - 2) \to M(m), \qquad v_{-m-2} \mapsto v_{m+1} . $$
Bu homomorfizma $f^iv_{-m-2}$'yi $f^iv_{m+1}$'e götürür; bu da $v_{m+1+i}$'nin sıfırdan farklı bir katıdır. Demek ki $\varphi$ bir tabanı, farklı taban vektörlerinin sıfırdan farklı katlarına götürür. Birebirdir ve görüntüsü $N$'dir.

$M(m)/N$ bölüm modülünün boyutu $m + 1$'dir. Tabanı $v_0, \dots, v_m$'nin sınıflarının kümesidir ve $v_0$'ın sınıfı, ağırlığı $m$ olan bir ilkel vektördür. @thm:sltw-classification gereğince bölüm modülü indirgenemezdir ve $V(m)$'ye izomorftur. Demek ki $N$ bir maksimal alt modüldür ve @thm:hwm-structure gereğince her $W \neq M(m)$ alt modülünü içerir. $-m - 2$ sayısı negatiftir, dolayısıyla $N \cong M(-m - 2)$, 2. maddeye göre indirgenemezdir. Demek ki $W$ ya $0$'dır ya da $N$'dir.
:::

$N$ alt modülünü $v_{m+1}$ üretir; bu vektör, $M(m)$'nin, $M(m)$'yi üretmeyen bir en yüksek ağırlık vektörüdür. @fig:hwm-verma-sl2 içindeki resim $m = 3$ durumunu gösterir.

::: figure fig:hwm-verma-sl2 {fig=a9-hwm-verma-sl2 width=0.95}
$\mathfrak{sl}_2$'nin $M(3)$ Verma modülü; ağırlıklar taban vektörlerinin altındadır. $e$ operatörü $v_4$'ü $0$'a götürür, bu yüzden gölgeli parçadan sola giden bir ok yoktur. Gölgeli parça $M(-3 - 2) = M(-5)$ alt modülüdür, bölüm modülü ise $V(3)$'tür.
:::

::: example ex:hwm-sl2-zero (0 ağırlığı)
$M(0)$ modülünün $N \cong M(-2)$ alt modülü vardır ve $M(0)/N$, $V(0)$ aşikâr modülüdür. Bu, @ex:ssla-infinite örneğindeki modüldür. $N$ alt modülünün tümleyeni yoktur, çünkü önerme bütün alt modülleri listeler. Demek ki Weyl teoremi $M(0)$ için geçersizdir.
:::

## Ortak bir skaleri olan ağırlıklar

$c = ef + fe + \tfrac12h^2$ operatörü etkiyle değişmelidir ($V(m)$ üzerindeki değerini @prop:sltw-c-scalar verir). $M(\lambda)$ üzerinde $v_0$'ı $(h + 2fe + \tfrac12h^2)v_0 = \tfrac12\lambda(\lambda + 2)v_0$'a götürür. Demek ki bütün $M(\lambda)$ üzerinde bu sayıdır. $\tfrac12\lambda(\lambda + 2)$ ve $\tfrac12\mu(\mu + 2)$ sayıları ancak ve ancak $(\lambda - \mu)(\lambda + \mu + 2) = 0$ ise eşittir. Demek ki sıfırdan farklı bir $M(\mu) \to M(\lambda)$ homomorfizması yalnızca $\mu = \lambda$ ya da $\mu = -\lambda - 2$ için var olabilir. $\lambda \mapsto -\lambda - 2$ dönüşümü, doğrunun $-1$ noktasına göre yansımasıdır.

## Daha büyük bir cebirin bir basit kökü

$v_0$'dan $v_{m+1}$'e giden adım, $\mathfrak{g}$'nin bir Verma modülünün içinde de iş görür.

::: lemma lem:hwm-simple-step (Bir basit kökten elde edilen en yüksek ağırlık vektörleri) {lean="none: needs Verma modules and the triangular decomposition, which Mathlib does not have"}
$V$, ağırlığı $\lambda$ olan bir $v$ en yüksek ağırlık vektörü bulunan bir $\mathfrak{g}$-modülü olsun. $\alpha$, @eq:rtsp-triple ile verilen $e_\alpha, h_\alpha, f_\alpha$ üçlüsüyle birlikte bir basit kök olsun. $m = \lambda(h_\alpha)$'nın $\geq 0$ olan bir tam sayı olduğunu varsayalım. O zaman $f_\alpha^{m+1}v$ ya $0$'dır ya da ağırlığı $\lambda - (m + 1)\alpha$ olan bir en yüksek ağırlık vektörüdür. $M(\lambda)$'da $f_\alpha^{m+1}v_\lambda$ vektörü $0$ değildir.
:::

::: proof
$w = f_\alpha^{m+1}v$ olsun. Ağırlığı $\lambda - (m + 1)\alpha$'dır. @eq:sltw-commutation gereğince $e_\alpha w = (m + 1)f_\alpha^m(h_\alpha - m)v + f_\alpha^{m+1}e_\alpha v = 0$'dır.

$\beta \neq \alpha$ başka bir pozitif kök ve $x \in L_\beta$ olsun. $\beta$, $\alpha$'nın bir katı olmadığından (@thm:rtsp-dim-one), $\alpha$ dışındaki bir basit kökteki katsayısı pozitiftir. $xw$ vektörü $U(\mathfrak{g})v$ modülündedir ve ağırlığı $\mu = \lambda - (m + 1)\alpha + \beta$'dır. Bu ağırlık $\leq \lambda$ değildir, çünkü $\lambda - \mu$'nün o basit kökteki katsayısı negatiftir. @thm:hwm-structure gereğince $xw = 0$'dır. Demek ki $\mathfrak{n}^+w = 0$'dır.

$M(\lambda)$'da $f_\alpha$'yı $y_j$'lerden biri olarak seçin. O zaman $f_\alpha^{m+1}v_\lambda$, @prop:hwm-verma-free önermesindeki tabanın bir vektörüdür.
:::

Demek ki $\lambda(h_\alpha)$, bir $\alpha$ basit kökü için $\geq 0$ olan bir tam sayı ise $M(\lambda)$ indirgenemez değildir.

::: check chk:hwm-sl2
1. Hangi $\lambda$'lar için $M(\lambda)$, $\mathfrak{sl}_2$'nin daha büyük bir Verma modülünün bir alt modülüdür?
2. Her $\lambda$ için $e$'nin $M(\lambda)$ üzerindeki çekirdeğinin boyutunu bulun.
3. $\mathfrak{g} = \mathfrak{sl}_3$ ve $\lambda = 2\varepsilon_1$ olsun. $M(\lambda)$'nın, @lem:hwm-simple-step lemmasının verdiği iki en yüksek ağırlık vektörünü ve ağırlıklarını bulun.
:::
