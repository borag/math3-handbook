---
title: "Hücresel yaklaşım"
source: content/G5-algebraic-topology/08-cellular-homology/06-cell-approximation.md
source_hash: "452cf51f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

CW kompleksleri arasındaki bir dönüşüm hücreleri herhangi bir biçimde kesebilir. Bir uzay dolduran eğri, $1$ boyutlu bir kompleks olan $[0, 1]$ aralığını bir kare, yani bir $2$-hücre üzerine gönderir. İskeletlere uyan dönüşümlerle çalışmak daha kolaydır ve her dönüşüm bunlardan birine homotoptur.

::: definition def:cell-cellular-map (Hücresel dönüşüm)
$X$ ve $Y$ CW kompleksleri olsun. Her $n \ge 0$ için $f(X^n) \subseteq Y^n$ olan bir $f \colon X \to Y$ dönüşümüne **hücresel dönüşüm** (cellular map) denir.
:::

::: lean def:cell-cellular-map
:::

$\mathbb{R}P^k \to \mathbb{R}P^n$ içerme dönüşümü hücreseldir, @sec:cell-computations kısmındaki $M_g \to M_h$ sıkıştırma dönüşümü de öyledir. Değeri bir köşe olan sabit bir dönüşüm hücreseldir. $S^1$'in $0$ olmayan bir açıyla dönmesi, tek köşeli yapı için hücresel değildir, çünkü köşeyi açık $1$-hücrenin içine taşır.

Hücresel bir $f$ dönüşümü her $(X^n, X^{n-1})$ çiftini $(Y^n, Y^{n-1})$'in içine gönderir. Demek ki $f_n \colon C^{\mathrm{CW}}_n(X) \to C^{\mathrm{CW}}_n(Y)$ homomorfizmalarını indükler. $\partial_n$ ve $j_{n-1}$ çiftlerin dönüşümleri için doğal olduğundan bunlar hücresel sınırlarla değişmelidir. Demek ki $(f_n)$ bir zincir dönüşümüdür ve $H^{\mathrm{CW}}_n(X) \to H^{\mathrm{CW}}_n(Y)$ dönüşümlerini indükler. @thm:cell-cellular-singular ispatındaki her izomorfizma, çiftlerin bir dönüşümünden ya da bir sınır dönüşümünden gelir. Demek ki bu dönüşümler $f_* \colon H_n(X) \to H_n(Y)$'ye karşılık gelir.

Örneğin $f \colon S^n \to S^n$, bir $v$ köşesi ve bir $n$-hücresi olan yapı için hücresel olsun. O zaman $f_n \colon \mathbb{Z} \to \mathbb{Z}$, $\deg f$ ile çarpmadır. Hücrenin sınırına yakın bütün $x$ için $f(x) = v$ ise $f_n$, açık hücrenin içindeki yerel derecelerle okunabilir.

::: theorem thm:cell-approximation (Hücresel yaklaşım) {lean="none: the proof is long and is left to a later pass"}
$f \colon X \to Y$, CW kompleksleri arasında bir dönüşüm olsun. O zaman $f$ hücresel bir dönüşüme homotoptur. $f$, $X$'in bir $A$ alt kompleksi üzerinde zaten hücresel ise homotopi $A$ üzerinde sabit seçilebilir.
:::

Buna **hücresel yaklaşım teoremi** (cellular approximation theorem) deriz ve onu burada ispatlamayız [@hatcher2002, Teorem 4.8]. İspat $X$'in iskeletlerinde yukarı doğru ilerler. $f$'nin $X^{n-1}$ üzerinde hücresel olduğunu varsayın ve $e$, $X$'in bir $n$-hücresi olsun. Kapalı hücresinin görüntüsü kompakttır, dolayısıyla $Y$'nin sonlu sayıda hücresiyle kesişir (@thm:cw-compact-finite). Bunlardan boyutu en büyük olan birini alın, boyutu $k$ olsun ve $k > n$ olduğunu varsayın. $n$ boyutlu bir yuvar, $k$ boyutlu bir hücreyi denetimli bir biçimde dolduramaz. $f$'nin hücre üzerinde, sınır küresine göre bir homotopisinden sonra, $e^k$'nin bir $y$ noktası görüntüde olmaz. Bu adımın ispatı, Bölüm 12'nin konusu olan simpleksel yaklaşımı kullanır. O zaman $e^k \setminus y$'nin sınırı üzerine radyal deformasyonu görüntüyü $e^k$'nin dışına iter. Sonlu sayıda adımdan sonra $f$, kapalı hücreyi $Y^n$'nin içine gönderir. CW çiftlerinin homotopi genişleme özelliği (@thm:cw-hep) her homotopiyi $X$'in tamamına genişletir.

::: corollary cor:cell-spheres-homotopy (Bir küreden daha büyük bir küreye dönüşümler) {lean="none: the proof needs cellular approximation, which this library has not stated yet"}
$0 \le k < n$ olsun. Her $f \colon S^k \to S^n$ dönüşümü sabit bir dönüşüme homotoptur.
:::

::: proof
$S^k$ ve $S^n$'ye, bir köşesi ve en üst boyutta bir hücresi olan yapıları verin. @thm:cell-approximation gereğince $f$, hücresel bir $g$ dönüşümüne homotoptur. O zaman $g(S^k) = g(X^k)$, $S^n$'nin $k$-iskeletinin içindedir ve bu iskelet köşedir. Demek ki $g$ sabittir.
:::

Bu, yalnızca ifade ettiğimiz @thm:cell-approximation teoremine dayanır. Kısım 12.3, @cor:cell-spheres-homotopy sonucunu doğrudan, simpleksel yaklaşımla ispatlar. $k \ge 1$ için, $f$'nin almadığı bir nokta olsaydı doğrudan bir ispat kolay olurdu, çünkü bir noktası çıkarılmış $S^n$ büzülebilirdir. Güçlük, uzay dolduran eğrilerdeki gibi, $f$'nin örten olabilmesidir. Dereceler açısından sonuç $k < n$ için yeni bir şey söylemez, çünkü zaten $H_k(S^n) = 0$'dır. $k = 1$ için $n \ge 2$ iken $S^n$'nin basit bağlantılı olduğunu söyler; bunu Bölüm 2, @prop:fgrp-sphere önermesinde ispatlamıştı.

Hücresel yaklaşım @thm:cw-two-skeleton teoremini de geri verir. $X$, bir $x_0$ köşesi olan bağlantılı bir CW kompleksi olsun. $x_0$'daki bir ilmek, $S^1$'in köşesi üzerinde hücresel olan bir $S^1 \to X$ dönüşümüdür. Demek ki köşeye göre, $X^1$'deki bir ilmeğe homotoptur ve $\pi_1(X^2, x_0) \to \pi_1(X, x_0)$ örtendir. Birebirlik için $\gamma_0$ ve $\gamma_1$, $X^2$'de, $X$ içinde homotop olan ilmekler olsun. $X^2$ kompleksinin içinde uygulanan aynı adım, her $\gamma_i$'yi $X^2$'de, köşeye göre, $X^1$'deki bir ilmeğe deforme eder. Demek ki $\gamma_0$ ve $\gamma_1$'i $X^1$'de alabiliriz. Kareye dört köşe, dört ayrıt ve bir $2$-hücre verin. O zaman $X$ içinde $\gamma_0$'dan $\gamma_1$'e bir homotopi, karenin, sınırı üzerinde hücresel olan bir dönüşümüdür. @thm:cell-approximation teoreminin ikinci iddiası gereğince, sınıra göre, görüntüsü $X^2$'nin içinde olan hücresel bir dönüşüme homotoptur. Demek ki $\gamma_0$ ve $\gamma_1$, $X^2$'de homotoptur ve $\pi_1$ üzerindeki dönüşüm birebirdir. Aynı biçimde bir $S^k \to X$ dönüşümü, $X^k$'nin içine giden bir dönüşüme homotoptur. Bir taban noktasını bir köşeye gönderen ve $X$'te sıfıra homotop olan bir $S^k \to X^k$ dönüşümü $X^{k+1}$'de sıfıra homotoptur.

::: check chk:cell-approximation
1. $S^1$'e tek köşeli yapıyı verin. Hangi $\theta$ açıları için $\theta$ açılı dönme hücreseldir? Hangi $k$ tam sayıları için $z \mapsto z^k$ hücreseldir?
2. $f \colon \mathbb{R}P^2 \to \mathbb{R}P^2$ hücresel olsun. $C^{\mathrm{CW}}_1 = \mathbb{Z}$ üzerindeki $f_1$ zincir dönüşümünün $H_1$ üzerindeki $f_*$'ı belirlediğini gösterin.
3. @thm:cell-approximation teoremini kullanarak her $S^1 \to S^2$ dönüşümünün sabit bir dönüşüme homotop olduğunu gösterin.
:::
