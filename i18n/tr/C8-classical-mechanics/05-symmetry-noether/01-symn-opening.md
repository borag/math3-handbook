---
title: "Simetriden gelen integraller"
source: content/C8-classical-mechanics/05-symmetry-noether/01-symn-opening.md
source_hash: "79b8df68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$z$ boyunca kaydırmalar altında değişmeyen bir alan neden momentumun $z$ kısmını korur? Newton'un biçiminde cevap kısadır. $z$ boyunca kuvvet $-\partial U/\partial z = 0$'dır, dolayısıyla $mz'' = 0$'dır. Bu akıl yürütmenin Lagrange biçimi her koordinat için, bir açı için de, işler [@landau1976, §7; @arnold1989, Bölüm 3].

## Döngüsel koordinatlar

$(Q, L)$ bir [[lagrangian-system|Lagranjiyen sistem]], $q = (q^1, \dots, q^n)$ $Q$'nun bir haritası ve $(q, v)$ $TQ$'nun doğal haritası olsun.
$$ p_i = \frac{\partial L}{\partial v^i} $$ {#eq:symn-momentum}
fonksiyonu $q^i$ koordinatının genelleştirilmiş momentumudur. $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$ ve Kartezyen koordinatlarla, kütlesi $m$ olan bir nokta için $p_i = mv^i$, alışılmış momentumun bir bileşenidir.

::: definition def:symn-cyclic (Döngüsel koordinat)
Doğal haritada $\partial L/\partial q^1 = 0$ ise bir haritanın $q^1$ koordinatına $L$'nin bir **döngüsel koordinat**ı (cyclic coordinate) denir. Ona göz ardı edilebilir koordinat da denir. $v^1$ hızı yine de $L$'de bulunabilir.
:::

::: lean def:symn-cyclic
:::

::: proposition prop:symn-cyclic (Bir döngüsel koordinatın momentumu)
$q^1$, $L$'nin bir döngüsel koordinatı olsun. O zaman $p_1$, hareket haritada kaldığı sürece, her hareket boyunca sabittir. Tersine, $L$ $t$'ye bağlı olmasın, $W = (\partial^2L/\partial v^i\partial v^j)$ matrisi $TQ$ üzerinde tersinir olsun ve $p_1$ haritadaki her hareket boyunca sabit olsun. O zaman $q^1$ döngüseldir.
:::

::: proof
Bir hareket boyunca $i = 1$ için @eq:lagm-lagrange Lagrange denklemi şudur:
$$ \frac{dp_1}{dt} = \frac{\partial L}{\partial q^1}(q, q', t) . $$ {#eq:symn-p-rate}
$q^1$ döngüselse sağ taraf $0$'dır. Karşıtı için doğal haritanın herhangi bir $(q_0, v_0)$ noktasını alın. @prop:lagm-second-order-field gereğince orada bir hareket başlar. Onun için @eq:symn-p-rate denkleminin sol tarafı başlangıçta $0$'dır, dolayısıyla $(q_0, v_0)$'da $\partial L/\partial q^1 = 0$'dır.
:::

::: lean prop:symn-cyclic
:::

$W$ tersinir olduğunda hareketler $TQ$ üzerindeki bir $Z$ alanının integral eğrileridir (@prop:lagm-second-order-field). O zaman $TQ$ üzerinde her hareket boyunca sabit olan bir fonksiyon, @def:exu-first-integral anlamında, $Z$'nin bir [[first-integral|ilk integrali]]dir. Çoğu zaman kısaca integral deriz, $t$'ye bağlı fonksiyonlar için de.

## Kaydırmalar ve dönmeler

Kaydırmalar. $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$ olsun ve $U$, $z$ boyunca kaydırmalar altında değişmesin. O zaman $z$ döngüseldir ve $p_z = mz'$ sabittir. $U$, $(y, z)$ düzlemindeki bütün kaydırmalar altında değişmiyorsa iki momentum bileşeni sabittir.

Dönmeler. Düzlemde $x = r\cos\theta$, $y = r\sin\theta$ kutupsal koordinatlarını ve bir $U(r)$ potansiyel enerjisini alın. @eq:nwtn-polar-velocity gereğince
$$ L = \tfrac12m\bigl( r'^2 + r^2\theta'^2 \bigr) - U(r) , \qquad p_\theta = mr^2\theta' . $$ {#eq:symn-polar}
Alan orijin etrafındaki dönmeler altında değişmez, dolayısıyla $\theta$ açısı döngüseldir. Momentumu $p_\theta$, @eq:nwtn-m-polar içindeki $M$ açısal momentumudur. @fig:symn-cyclic bir hareketi her iki haritada da gösterir.

::: figure fig:symn-cyclic {fig=c8-symn-cyclic width=1.0}
$m = 1$ için $U = \frac12r^2$ merkezî alanında bir hareket. (a) Düzlemde; eşit aralıklı anlardaki konumlarından bazılarıyla. (b) Aynı hareket kutupsal haritada. (b)'deki eğrinin düşey bir kaydırması başka bir hareket verir, çünkü $\theta$, $L$'de bulunmaz. Açı, $r$'nin büyük olduğu yerde yavaş büyür ve $r^2\theta'$ sabittir.
:::

Demek ki bir açının momentumu bir açısal momentumdur, bir uzunluğun momentumu ise sıradan bir momentumdur. İki yasa, iki haritada görülen tek bir yasadır. Haritanın seçimi önemlidir: Kartezyen koordinatlarda @eq:symn-polar içinde ne $x$ ne $y$ döngüseldir ve aynı simetriyi görmek zordur.

::: example ex:symn-two-shifts (Bir doğru üzerinde iki cisim)
Bir doğru üzerindeki iki nokta, $L = \frac12m_1v_1^2 + \frac12m_2v_2^2 - U(x_1 - x_2)$ ile birbirini çeksin. Hiçbir koordinat döngüsel değildir. $x = x_1 - x_2$ göreli konumunu ve $X = x_2$'yi kullanın. Hızlar $v_1 = x' + X'$ ve $v_2 = X'$'dür, dolayısıyla $X$, $L$'de bulunmaz ve
$$ p_X = m_1(x' + X') + m_2X' = m_1v_1 + m_2v_2 . $$
Toplam momentum sabittir. Yeni $X$ koordinatı iki noktayı birlikte hareket ettirir ve sistemin simetrisi budur.
:::

::: pitfall pit:symn-momentum (Momentum her zaman $mv$ değildir)
$\mathbf{B} = B\mathbf{e}_3$ manyetik alanındaki bir yük için, @eq:lagm-charge-l içinde $\mathbf{A} = B(0, x, 0)$ alın ve elektrik alanı olmasın. O zaman $L = \frac12m\lvert\mathbf{v}\rvert^2 + eBxv_y$'dir ve $y$ ve $z$ döngüseldir. $y$'ye ait olan sabit $p_y = my' + eBx$'tir, $my'$ ise değişir. Her seferinde $\partial L/\partial v^i$'yi hesaplayın.
:::

Yöntem, simetrinin tek bir koordinatı kaydırdığı bir harita gerektirir. $Q$'nun küçük bir parçası için çoğu zaman böyle bir harita vardır, ama onu bulmak zor olabilir ve nadiren $Q$'nun tamamını örter. Sonraki kısımlar haritayı kaldırır. Koordinatlarla değil, dönüşümlerle başlarlar.

::: check chk:symn-opening
1. $L = \frac12m(x'^2 + y'^2 + z'^2) - U(x^2 + y^2)$ olsun. $(x, y, z)$ haritasında hangi koordinatlar döngüseldir, $(r, \theta, z)$ silindirik koordinatlarında hangileri?
2. $L = \frac12(1 + q_1^2)v_2^2 + \frac12v_1^2$ olsun. Döngüsel koordinatı ve momentumunu bulun. $v_2$ sabit midir?
3. Bir cisim $L = \frac12mz'^2 - mgz$ ile düşüyor. $z$ döngüsel midir? $p_z$ nasıl değişir?
:::
