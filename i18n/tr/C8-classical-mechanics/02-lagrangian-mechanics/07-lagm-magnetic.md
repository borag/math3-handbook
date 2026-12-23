---
title: "Hıza bağlı kuvvetler"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/07-lagm-magnetic.md
source_hash: "a227fb95"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Coriolis kuvveti, $L$'nin $\mathbf{v}$'ye göre doğrusal olan bir teriminden geldi. Bir manyetik alanın kuvveti de hız vektörüne bağlıdır ve iş yapmaz. O da doğrusal bir terimden gelir.

## Bir yükün Lagranjiyeni

Yükü $e$ olan bir nokta, bir $\mathbf{E}(\mathbf{x}, t)$ elektrik alanında ve bir $\mathbf{B}(\mathbf{x}, t)$ manyetik alanında $e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$ Lorentz kuvvetini hisseder. Alan için kalın $\mathbf{E}$, enerji için $E$ yazarız. Alanlar bir $\phi(\mathbf{x}, t)$ elektrik potansiyelinden ve bir $\mathbf{A}(\mathbf{x}, t)$ [[vector-potential|vektör potansiyelinden]] gelir:
$$ \mathbf{E} = -\nabla\phi - \frac{\partial\mathbf{A}}{\partial t} , \qquad \mathbf{B} = \operatorname{curl}\mathbf{A} . $$ {#eq:lagm-potentials}

::: proposition prop:lagm-lorentz (Lorentz kuvveti)
Lagranjiyeni
$$ L(\mathbf{x}, \mathbf{v}, t) = \tfrac12 m\lvert\mathbf{v}\rvert^2 + e\,\mathbf{A}(\mathbf{x}, t) \cdot \mathbf{v} - e\,\phi(\mathbf{x}, t) $$ {#eq:lagm-charge-l}
olan sistemin Lagrange denklemleri $m\mathbf{x}'' = e(\mathbf{E} + \mathbf{x}' \times \mathbf{B})$'dir. Enerji fonksiyonu $E = \frac12 m\lvert\mathbf{v}\rvert^2 + e\phi$'dir.
:::

::: lean prop:lagm-lorentz
:::

Birinci ifadeyi @exr:lagm-lorentz alıştırmasında ispatlarsınız. İkincisi için $\mathbf{v} \cdot \partial L/\partial\mathbf{v} = m\lvert\mathbf{v}\rvert^2 + e\,\mathbf{A} \cdot \mathbf{v}$'dir ve $L$'yi çıkarmak geriye $\frac12 m\lvert\mathbf{v}\rvert^2 + e\phi$ bırakır. Manyetik kuvvet iş yapmadığından vektör potansiyeli burada yoktur. Demek ki $\mathbf{A}$ ve $\phi$, $t$'ye bağlı değilse @thm:lagm-energy gereğince enerji sabittir.

@eq:lagm-charge-l eşitliğini @eq:lagm-frame-l ile karşılaştırın. $m(\boldsymbol{\Omega} \times \mathbf{y}) \cdot \mathbf{v}$ doğrusal terimi, $e\mathbf{B} = 2m\boldsymbol{\Omega}$ olan sabit bir alanınkidir. Demek ki Coriolis kuvveti bir manyetik kuvvet gibi etki eder.

::: pitfall pit:lagm-canonical-momentum ($v$'ye göre türev $mv$ değildir)
Burada $\partial L/\partial\mathbf{v}$, $m\mathbf{v}$ değil, $m\mathbf{v} + e\mathbf{A}$'dır. $p_i = \partial L/\partial v^i$ türevleri Bölüm 7'nin koordinatları olur. Bunlar $\mathbf{A}$'nın seçimine bağlıdır, $m\mathbf{v}$ ise bağlı değildir.
:::

## Farklı fonksiyonlar, aynı hareketler

Bir alanın vektör potansiyeli biricik değildir: her pürüzsüz $\chi$ için $\mathbf{A} + \nabla\chi$'nin rotasyoneli aynıdır (@prop:curl-grad-zero). Bir sonraki önerme, böyle bir seçimin hareketleri değiştirmediğini gösterir.

::: proposition prop:lagm-gauge (Bir zaman türevi eklemek)
$f$, $Q \times J$ üzerinde pürüzsüz bir fonksiyon olsun ve şunu koyun:
$$ \tilde{L}(q, v, t) = L(q, v, t) + \frac{\partial f}{\partial t}(q, t) + \sum_{i=1}^n\frac{\partial f}{\partial q^i}(q, t)\,v^i . $$ {#eq:lagm-gauge}
O zaman $L$ ile $\tilde{L}$'nin Lagrange denklemleri aynıdır.
:::

::: lean prop:lagm-gauge
:::

Eklenen terim bir eğri boyunca $\frac{d}{dt}f(q(t), t)$'dir. İspat @exr:lagm-gauge alıştırmasıdır. $f = e\chi(\mathbf{x}, t)$ ile bu değişiklik, @eq:lagm-charge-l içindeki $(\mathbf{A}, \phi)$ potansiyellerini $(\mathbf{A} + \nabla\chi, \phi - \partial\chi/\partial t)$'ye dönüştürür ve @eq:lagm-potentials gereğince alanlar aynı kalır. @pit:lagm-partial içindeki $L = q^2v$ örneği, $L = 0$'a eklenen $f = q^3/3$ durumudur.

## Sabit alanlar

::: example ex:lagm-magnetic (Bir manyetik alanda çemberler)
$\mathbf{B} = (0, 0, B)$, $eB > 0$ ile sabit ve $\mathbf{E} = \mathbf{0}$ olsun. $\mathbf{A} = \frac12\mathbf{B} \times \mathbf{x} = \frac{B}{2}(-y, x, 0)$ ve $\phi = 0$ alın. O zaman $\operatorname{curl}\mathbf{A} = (0, 0, B)$ ve
$$ L = \tfrac12 m(x'^2 + y'^2 + z'^2) + \tfrac12 eB(xy' - yx') . $$
$x$ için Lagrange denklemi $\frac{d}{dt}(mx' - \frac12 eBy) = \frac12 eBy'$'dür. $y$ ve $z$ için olanlarla birlikte
$$ x'' = \frac{eB}{m}y' , \qquad y'' = -\frac{eB}{m}x' , \qquad z'' = 0 . $$ {#eq:lagm-magnetic}
$c = eB/m$ ve $w = x' + iy'$ olsun. O zaman $w' = -icw$'dir, dolayısıyla $w(t) = w(0)e^{-ict}$'dir. Düzlemdeki hız vektörü sabit $c$ açısal hızıyla saat yönünde döner ve uzunluğu $s$ sabittir. Demek ki nokta, yarıçapı $s/c = ms/(eB)$ olan bir çember üzerinde
$$ c = \frac{eB}{m} , $$ {#eq:lagm-cyclotron}
frekansıyla dolanır ve $z$ boyunca sabit hızla hareket eder. Frekans hıza bağlı değildir: daha hızlı bir yük, aynı sürede daha büyük bir çember üzerinde dolanır.
:::

::: example ex:lagm-drift (Çapraz alanlarda sürüklenme)
$\phi = -E_0y$ ile $\mathbf{E} = (0, E_0, 0)$ sabit elektrik alanını ekleyin. Denklemler $x'' = cy'$ ve $y'' = cE_0/B - cx'$'dür. $u = E_0/B$ olsun. $\xi = x - ut$ koordinatında $\xi'' = cy'$ ve $y'' = -c\xi'$ olurlar; bunlar elektrik alanı olmayan denklemlerdir. Demek ki hareket, bir çember ile $x$ boyunca, her iki alana dik, $u$ hızlı bir sürüklenmenin toplamıdır. Orijinde durgun hâlden başlayarak
$$ x = u\Bigl( t - \frac{\sin ct}{c} \Bigr) , \qquad y = \frac{u}{c}(1 - \cos ct) , $$ {#eq:lagm-drift}
elde ederiz; bu, yarıçapı $u/c$ olan bir tekerleğin [[cycloid|sikloididir]] (@thm:pmc-cycloid). Yük $\mathbf{E}$ boyunca kaçıp gitmez. @fig:lagm-magnetic iki durumu da gösteriyor. Go testleri $c$ frekansını ve $u$ sürüklenmesini $10^{-9}$ duyarlıkla bulur.
:::

::: figure fig:lagm-magnetic {fig=c8-lagm-magnetic width=1.0}
$eB/m = 1$ olan bir yük; manyetik alan sayfadan dışarı yönelir. (a) Orijinden $0.5$, $1$ ve $1.5$ hızlarıyla sağa doğru üç başlangıç. Üç çember de $2\pi$ süre alır. (b) Sağa doğru $E_0/B = 0.3$ sürüklenmesiyle çapraz alanlar. Yük durgun hâlden (alttaki eğri) ve $(0.9, 0)$ hız vektörüyle (yukarı kaydırılmış üstteki eğri) başlar.
:::

::: check chk:lagm-magnetic
1. $eB/m = 2$ olan bir yük $(3, 0, 1)$ hız vektörüyle başlıyor. Yolunu betimleyin.
2. $\mathbf{A}_1 = (-By, 0, 0)$'ın rotasyonelinin @ex:lagm-magnetic örneğindeki $\mathbf{A}$'nınkiyle aynı olduğunu gösterin ve $\mathbf{A}_1 = \mathbf{A} + \nabla\chi$ olan bir $\chi$ bulun.
3. @ex:lagm-drift örneğindeki yük hangi başlangıç hız vektörü için bir doğru üzerinde hareket eder?
:::
