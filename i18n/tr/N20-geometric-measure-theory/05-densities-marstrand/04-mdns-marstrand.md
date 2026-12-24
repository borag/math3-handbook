---
title: Marstrand teoremi
source: content/N20-geometric-measure-theory/05-densities-marstrand/04-mdns-marstrand.md
source_hash: "84753cda"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$s = \log 2/\log 3$ için doğru üzerinde $s$-düzgün bir ölçü bulabilir miyiz? Desteği $S$ bütün doğru değilse, $S$ bir boşluğun bir $y$ uç noktasını içerir. $y$ noktasında bir büyütme, $0$'da başlayan bir yarı doğru üzerinde $s$-düzgün bir ölçü verir. Şimdi $0$, destekteki komşularının hepsi bir tarafta olan bir noktadır. Bunun olanaksız olduğunu göreceğiz. $\mathbb{R}^n$ içinde $0$ noktasının yerini bir hiperdüzlem alır ve her adım bir boyut eksiltir.

## Düzgün ölçülerin büyütmeleri

::: lemma lem:mdns-uniform-blow-up (Büyütmeler düzgün kalır)
$\nu$, $\mathbb{R}^n$ üzerinde $c$ sabitiyle $s$-düzgün olsun ve $s > 0$ olsun; $y \in \operatorname{supp} \nu$ ve $\varrho_j \to 0$ olsun. O zaman $\nu_j = \varrho_j^{-s} \nu_{y,\varrho_j}$ dizisinin bir alt dizisi, aynı $c$ sabitiyle $s$-düzgün olan bir $\tau$ ölçüsüne zayıf yıldız yakınsar ve $0 \in \operatorname{supp} \tau$ olur. Her $w \in \operatorname{supp} \tau$ için öyle $w_j \in \operatorname{supp} \nu$ noktaları vardır ki bu alt dizi boyunca $\frac{w_j - y}{\varrho_j} \to w$ olur.
:::

::: proof
@eq:mdns-blow-up-rules gereğince her $\nu_j$, $c$ sabitiyle $s$-düzgündür ve desteği $0$'ı içerir. Böylece bütün $R$ değerleri için $\nu_j(\overline{B}(0, R)) = c R^s$ olur ve bir alt dizi bir $\tau$ ölçüsüne yakınsar. @prop:hcov-weak-limits gereğince $\tau(\overline{B}(0, R)) \ge c R^s$ olur, dolayısıyla $\tau \ne 0$ ve $0 \in \operatorname{supp} \tau$ olur.

$w \in \operatorname{supp} \tau$ ve $\delta > 0$ olsun. O zaman $\liminf_j \nu_j(B(w, \delta)) \ge \tau(B(w, \delta)) > 0$ olur. Böylece büyük $j$ için $\nu_j$'nin desteği $B(w, \delta)$ ile kesişir ve $z_j \to w$ olan $z_j \in \operatorname{supp} \nu_j$ noktaları vardır. $w_j = y + \varrho_j z_j$ noktaları $\operatorname{supp} \nu$ içindedir. $\delta_j = |z_j - w|$ ve $\varrho > 0$ ile şunu elde ederiz:
$$ \tau(B(w, \varrho)) \le \liminf_j c \, (\varrho + \delta_j)^s = c \varrho^s , \qquad \tau(\overline{B}(w, \varrho)) \ge \limsup_j c \, (\varrho - \delta_j)^s = c \varrho^s . $$
İlk sınır, $\varrho' > \varrho$ yarıçapları için $\tau(\overline{B}(w, \varrho)) \le c \varrho^s$ verir.
:::

## Kütle merkezi

$\nu$, $c$ sabitiyle $s$-düzgün olsun ve $0 \in \operatorname{supp} \nu$ olsun. $\nu$'nün $r$ yarıçaplı yuvardaki *kütle merkezi* şudur:
$$ b(r) = \frac{1}{c r^s} \int_{\overline{B}(0, r)} z \, d\nu(z) . $$ {#eq:mdns-center}
$\nu$, $0$'dan geçen bir hiperdüzlemin bir tarafında yaşıyorsa, @fig:mdns-center içindeki gibi $b(r)$ bu tarafa yönelir. Düzgünlük, desteğin $y$ noktaları için $b(r) \cdot y$ çarpımını sınırlar.

::: figure fig:mdns-center {fig=n20-mdns-center width=0.9}
(a) Bir doğrunun bir tarafındaki bir ölçü ve kütle merkezi $b(r)$. (b) @lem:mdns-half-space ispatındaki iki yuvar. Kabuklar, $r - |y|$ yarıçaplı daha küçük yuvarların dışında kalır.
:::

::: lemma lem:mdns-half-space (Tek taraflı düzgün ölçüler)
$\nu$, $\mathbb{R}^n$ üzerinde $c$ sabitiyle $s$-düzgün olsun, $s > 0$ ve $0 \in \operatorname{supp} \nu$ olsun.

1. Her $y \in \operatorname{supp} \nu$ ve her $r \ge |y|$ için şu geçerlidir:
$$ |2 \, b(r) \cdot y| \le 5 \max(1, s) \, |y|^2 . $$ {#eq:mdns-center-bound}
2. $e$, bütün $z \in \operatorname{supp} \nu$ için $z \cdot e \ge 0$ olan bir birim vektör olsun. O zaman her $\tau \in \operatorname{Tan}(\nu, 0)$ ölçüsünün desteği $e^\perp = \{ z : z \cdot e = 0 \}$ hiperdüzlemi içindedir.
:::

::: proof
*Madde 1.* $h = |y|$ ve $0 < h \le r$ olsun. $x \in \operatorname{supp} \nu$ için katmanlı pasta formülü (@prop:fub-layer-cake) şu sayının
$$ \int_{\overline{B}(x, r)} (r^2 - |z - x|^2) \, d\nu(z) = \int_0^r 2t \, \nu(\overline{B}(x, t)) \, dt $$
bütün $x$ noktaları için aynı olduğunu gösterir. $B = \overline{B}(0, r)$, $B' = \overline{B}(y, r)$ ve $g(z) = r^2 - |z - y|^2 = (r^2 - |z|^2) + 2 z \cdot y - h^2$ olsun. $g$'nin $B$ üzerinde integralini alın. İlk terim, $g$'nin $B'$ üzerindeki integraliyle aynı sayıyı verir. Böylece şu elde edilir:
$$ 2 c r^s \, b(r) \cdot y = h^2 c r^s + \int_{B \setminus B'} g \, d\nu - \int_{B' \setminus B} g \, d\nu . $$
$B \setminus B'$ içinde $g < 0$, $B' \setminus B$ içinde $g \ge 0$ olur. Dolayısıyla sağ taraf en çok $h^2 c r^s$ olur.

Alt sınır için iki integrali kestiririz. $B \setminus B'$ içinde $r < |z - y| \le r + h$ olur, dolayısıyla $|g| \le h(2r + h) \le 3rh$ olur. $B' \setminus B$ içinde $|z - y| \ge |z| - h > r - h$ olur, dolayısıyla $0 \le g \le r^2 - (r - h)^2 \le 2rh$ olur. $B \cap B'$ kümesi, $0$ ve $y$ çevresindeki $r - h$ yarıçaplı yuvarları içerir. Böylece iki kabuğun her birinin kütlesi en çok şu kadardır:
$$ c \, \big( r^s - (r - h)^s \big) \le c \max(1, s) \, r^{s-1} h . $$
Bu, $s \ge 1$ için ortalama değer teoremidir; $s < 1$ için ise $u = h/r$ alınarak $(1 - u)^s \ge 1 - u$ eşitsizliğinden çıkar. İki integral birlikte mutlak değerce en çok $5 c \max(1, s) \, r^s h^2$ olur. $c r^s$ ile bölünce alt sınır $h^2 - 5 \max(1, s) h^2$ olur. Bu, madde 1'i ispatlar. $y = 0$ için her iki taraf $0$'dır.

*Madde 2.* @prop:mdns-tangent-exists ve @lem:mdns-uniform-blow-up gereğince $\tau$, $\nu_j = \varrho_j^{-s} \nu_{0,\varrho_j}$ ölçülerinin $c$ sabitiyle $s$-düzgün olan bir limitinin bir katıdır. Bir çarpan desteği değiştirmez, bu yüzden $\tau$ bu limit olsun. $w \in \operatorname{supp} \tau$ olsun ve $w_j/\varrho_j \to w$ olan $w_j \in \operatorname{supp} \nu$ noktalarını alın. $r > 0$ sayısını sabit tutalım. Büyük $j$ için madde 1, $|2 \, b(r) \cdot w_j| \le 5 \max(1, s) |w_j|^2$ verir. $\varrho_j$ ile bölün ve $j \to \infty$ alın. Sağ taraf $0$'a yakınsar, dolayısıyla şu elde edilir:
$$ b(r) \cdot w = 0 \qquad \text{şu değerler için: } w \in \operatorname{supp} \tau \text{ ve her } r > 0 . $$ {#eq:mdns-center-orthogonal}

$b_\tau(r)$, $\tau$'nun kütle merkezi olsun. $z = \varrho_j w$ değişken değişimi şunu verir:
$$ \frac{b(\varrho_j r)}{\varrho_j} = \frac{1}{c r^s} \int_{\overline{B}(0, r)} w \, d\nu_j(w) \to b_\tau(r) . $$
Limit için, $\tau(\overline{B}(0, t)) = c t^s$ ifadesinin $t$'ye göre sürekli olduğuna, dolayısıyla $0$ çevresindeki kürelerin $\tau$'nun sıfır kümeleri olduğuna dikkat edin. @prop:hcov-weak-limits önermesini $f \, \nu_j$ ölçülerine uygulayın; burada $f$, $w$'nin bir koordinatının pozitif ya da negatif kısmıdır. $r$ yerine $\varrho_j r$ alınan @eq:mdns-center-orthogonal gereğince, bütün $w \in \operatorname{supp} \tau$ için $b_\tau(r) \cdot w = 0$ da olur. Bunun $\overline{B}(0, r)$ üzerinde $\tau$'ya göre integralini alın. Sonuç $|b_\tau(r)|^2 = 0$ olur, dolayısıyla bütün $r > 0$ için $\int_{\overline{B}(0, r)} w \cdot e \, d\tau(w) = 0$ olur. $\tau$'nun desteği $\{ w \cdot e \ge 0 \}$ kapalı yarı uzayı içindedir, çünkü noktaları $w_j/\varrho_j$ noktalarının limitleridir. Böylece $\tau$'ya göre hemen her $w$ için, süreklilikten dolayı da destek üzerinde $w \cdot e = 0$ olur.
:::

## Teorem

::: theorem thm:mdns-marstrand (Marstrand teoremi)
$s > 0$ olsun ve $\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü olsun, $n \ge 1$. Pozitif $\mu$ ölçülü bir kümedeki bütün $x$ noktaları için $\Theta^s(\mu, x)$ yoğunluğunun var olduğunu ve $0 < \Theta^s(\mu, x) < \infty$ olduğunu varsayalım. O zaman $s$ bir doğal sayıdır ve $1 \le s \le n$ olur.
:::

Bu teoreme **Marstrand yoğunluk teoremi** (Marstrand's density theorem) denir.

::: proof
@prop:mdns-uniform gereğince, $\mu$'nün bütün teğet ölçülerinin $s$-düzgün olduğu bir $a$ noktası vardır ve @prop:mdns-tangent-exists gereğince en az bir teğet ölçü vardır. Böylece $\mathbb{R}^n$ üzerinde $s$-düzgün bir ölçü vardır. $n \ge 0$ üzerinde tümevarımla şunu ispatlarız: *$\mathbb{R}^n$ üzerinde $s > 0$ olan $s$-düzgün bir ölçü varsa, $s \in \{1, \dots, n\}$ olur.*

*Başlangıç.* $\mathbb{R}^0$ uzayı bir noktadır ve bütün yuvarların kütlesi aynıdır. Bu, $s > 0$ ile $c r^s$ değildir. Dolayısıyla böyle bir ölçü yoktur ve önerme $n = 0$ için geçerlidir.

*Adım, birinci durum.* $n \ge 1$ olsun ve $\nu$, $\mathbb{R}^n$ üzerinde $\operatorname{supp} \nu = \mathbb{R}^n$ olan $s$-düzgün bir ölçü olsun. $Q$ birim küpünü kenarı $\frac1N$ olan $N^n$ küpe bölün. Küçük bir küpü, merkezi çevresindeki $\frac{\sqrt{n}}{N}$ yarıçaplı bir yuvar örter; merkezi çevresindeki $\frac{1}{4N}$ yarıçaplı yuvar ise bu küpün içinin bir alt kümesidir. Böylece şu elde edilir:
$$ N^n \, c \, \Big( \frac{1}{4N} \Big)^s \le \nu(Q) \le N^n \, c \, \Big( \frac{\sqrt{n}}{N} \Big)^s \qquad \text{her sayı için: } N \ge 1 . $$
$s < n$ ise sol taraf $\infty$'a ıraksar, ama $\nu(Q)$ sonludur. $s > n$ ise sağ taraf $0$'a yakınsar, ama $\nu(Q) > 0$ olur. Dolayısıyla $s = n$ olur.

*Adım, ikinci durum.* $\nu$, $\operatorname{supp} \nu \ne \mathbb{R}^n$ olan $s$-düzgün bir ölçü olsun. Desteğin dışında bir $p$ noktası ve $\operatorname{supp} \nu$ kapalı kümesinin $p$'ye en küçük uzaklıkta bulunan bir $y$ noktasını alın; bu uzaklık $R > 0$ olsun. Bir ötelemeden sonra $y = 0$ olur. $z \in \operatorname{supp} \nu$ için $|z - p|^2 \ge R^2 = |p|^2$ olur, dolayısıyla $2 z \cdot p \le |z|^2$ olur. $\tau$, @lem:mdns-uniform-blow-up içindeki gibi $\nu$'nün $0$ noktasındaki bir büyütmesi olsun. $w \in \operatorname{supp} \tau$ için $w_j/\varrho_j \to w$ olan $w_j \in \operatorname{supp} \nu$ noktaları vardır ve $2 \frac{w_j}{\varrho_j} \cdot p \le \varrho_j |\frac{w_j}{\varrho_j}|^2 \to 0$ olur. Dolayısıyla $w \cdot p \le 0$ olur. $\tau$'nun desteği, $e = -p/R$ ile $\{ w \cdot e \ge 0 \}$ yarı uzayı içindedir ve $0$'ı içerir. @fig:mdns-touching bunu gösterir.

Şimdi $\tau$, $s$-düzgün ve tek taraflıdır. $\tau$'nun $0$ noktasındaki bir $\sigma$ büyütmesini alın. $\sigma$, @lem:mdns-uniform-blow-up gereğince $s$-düzgündür ve @lem:mdns-half-space gereğince desteği $e^\perp$ içindedir. $\mathbb{R}^n$'nin $e^\perp$'in bir noktası çevresindeki bir yuvarı, $e^\perp$ ile $e^\perp$'in aynı yarıçaplı bir yuvarında kesişir. Böylece $\sigma$, $\mathbb{R}^{n-1}$ uzayına izometrik olan bir uzay üzerinde $s$-düzgün bir ölçüdür. Tümevarım hipotezi gereğince $s \in \{1, \dots, n - 1\}$ olur.
:::

::: figure fig:mdns-touching {fig=n20-mdns-touching width=0.9}
(a) $p$ çevresinde, içi desteğin hiçbir noktasını içermeyen ve desteğe $y$ noktasında değen bir yuvar. (b) $y$ noktasındaki bir büyütmeden sonra yuvar, desteğin noktalarını içermeyen bir yarı uzaya dönüşür.
:::

::: corollary cor:mdns-no-density (Kesirli boyutlarda yoğunluk yoktur)
$s > 0$ bir doğal sayı olmasın ve $E \subset \mathbb{R}^n$, $0 < \mathcal{H}^s(E) < \infty$ olan bir Borel kümesi olsun. O zaman $\Theta_*^s(\mathcal{H}^s \llcorner E, x) < \Theta^{*s}(\mathcal{H}^s \llcorner E, x)$ eşitsizliği $\mathcal{H}^s$'ye göre hemen her $x \in E$ için geçerlidir.
:::

::: proof
@cor:hcov-density-bounds gereğince üst yoğunluk, $E$'nin hemen her noktasında $2^{-s}$ ile $1$ arasındadır. İki yoğunluk pozitif ölçülü bir küme üzerinde eşit olsaydı, yoğunluk orada $[2^{-s}, 1]$ içinde bir değerle var olurdu. Bu, @thm:mdns-marstrand ile çelişir.
:::

Demek ki @sec:mdns-opening kısmında aradığımız küme, boşluklarını nasıl düzenlersek düzenleyelim, yoktur.

::: pitfall pit:mdns-zero-density (Yoğunluk pozitif ve sonlu olmalıdır)
Bu koşul olmadan teorem yanlıştır. $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsü için her noktada $s < n$ ise $\Theta^s = 0$, $s > n$ ise $\Theta^s = \infty$ olur. Teorem sıfır kümeleri hakkında da hiçbir şey söylemez: her $s > 0$ için doğru üzerindeki $|x|^{s-1} dx$ ölçüsünün $0$ noktasındaki $s$ boyutlu yoğunluğu $\frac{2}{s \, \omega_s}$ olur.
:::

::: check chk:mdns-marstrand
1. @thm:mdns-marstrand ispatı $s > 0$ koşulunu nerede kullanır?
2. İspat, tümevarımın bir adımında iki büyütme yapar. Bunların her biri ne işe yarar?
3. $b(r) \cdot y$, $|y|$'nin sabit bir katı olsaydı, küçük $|y|$ için @eq:mdns-center-bound içindeki iki terimden hangisi daha büyük olurdu?
:::
