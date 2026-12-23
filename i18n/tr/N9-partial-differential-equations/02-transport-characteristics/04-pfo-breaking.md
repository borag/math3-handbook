---
title: "Çözümler kırıldığında"
source: content/N9-partial-differential-equations/02-transport-characteristics/04-pfo-breaking.md
source_hash: "06b2dd18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a$ ve $g$, $\mathbb{R}$ üzerinde $C^1$ sınıfından olmak üzere, doğru üzerinde şu denklemi ele alın:
$$ u_t + a(u) \, u_x = 0 , \qquad u(x, 0) = g(x) , $$ {#eq:pfo-conservation}
@ex:pfo-implicit gereğince $g(\xi)$ değeri $x = \xi + a(g(\xi))t$ doğrusu boyunca ilerler. Bir değerin hızı o değere bağlıdır.

$a \circ g$ artıyorsa doğrular birbirinden uzaklaşır. $a \circ g$ bir yerde azalıyorsa, daha hızlı bir değer daha yavaş bir değerin arkasından başlar ve ona yetişir. @fig:pfo-breaking içindeki resim, $a(u) = u$ ve $g(x) = \frac{1}{1 + x^2}$ için doğruları gösteriyor.

::: figure fig:pfo-breaking {fig=n9-pfo-breaking width=0.8}
$g(x) = \frac{1}{1 + x^2}$ ile $u_t + uu_x = 0$'ın karakteristik doğruları. $T = 1.5396$ zamanından önce hiçbir ikisi buluşmaz. Ondan sonra komşu doğrular, $(\sqrt3, T)$ noktasında başlayan boyalı bölgede kesişir.
:::

Komşu doğrular ne zaman buluşur? $\xi$'den çıkan doğrunun $t$ zamanındaki noktası şudur:
$$ \Phi_t(\xi) = \xi + t F(\xi) , \qquad F = a \circ g . $$ {#eq:pfo-phi}
$\Phi_t'(\xi) = 1 + tF'(\xi) > 0$ olduğu sürece $\Phi_t$ dönüşümü noktaların sırasını korur. Bunun bir $\xi$ için bozulduğu ilk zaman, en negatif $F'(\xi)$ ile $-1/F'(\xi)$'dir.

::: theorem thm:pfo-breaking (Kırılma zamanı) {lean="none: Mathlib has no method of characteristics for a quasilinear first-order equation and no time of breaking"}
$a, g \in C^1(\mathbb{R})$, $F = a \circ g$ ve $m = \inf_{\xi \in \mathbb{R}} F'(\xi)$ olsun; $m = -\infty$ olabilir. $m \ge 0$ ise $T = \infty$, $-\infty < m < 0$ ise $T = -\frac1m$, $m = -\infty$ ise $T = 0$ olsun.

1. $T > 0$ ise @eq:pfo-conservation probleminin $\mathbb{R} \times [0, T)$ üzerinde $C^1$ sınıfından tek bir $u$ çözümü vardır. Bu çözüm bütün $\xi \in \mathbb{R}$ ve $0 \le t < T$ için $u(\Phi_t(\xi), t) = g(\xi)$'yi sağlar.
2. $T < \infty$ ve $T' > T$ ise @eq:pfo-conservation probleminin $\mathbb{R} \times [0, T')$ üzerinde $C^1$ sınıfından çözümü yoktur.
3. $0 < T < \infty$ ise, $0 \le t < T$ için 1. maddenin çözümü şunu sağlar:
$$ \inf_{x \in \mathbb{R}} \frac{\partial}{\partial x} a\big( u(x, t) \big) = -\frac{1}{T - t} . $$ {#eq:pfo-slope}
:::

::: proof
Planın üç adımı vardır.

1. Herhangi bir şerit üzerindeki bir $C^1$ çözümün @eq:pfo-lines doğruları boyunca sabit olduğunu gösterin. Bu, tekliği verir.
2. $t < T$ için $\Phi_t$'nin $\mathbb{R}$'nin bir birebir örten dönüşümü olduğunu gösterin ve $u$'yu $u(\Phi_t(\xi), t) = g(\xi)$ ile tanımlayın.
3. Bu özdeşliğin $\xi$'ye göre türevini alın. Bu, hiçbir $C^1$ çözümün $T$'nin ötesine gitmediğini gösterir ve eğimi verir.

Adım 1. $u$, $0 < T_1 \le \infty$ olmak üzere $\mathbb{R} \times [0, T_1)$ üzerinde bir $C^1$ çözüm olsun. $\xi$ sabit olsun, $\ell(t) = \xi + tF(\xi)$, $\xi$'den çıkan doğru ve $w(t) = u(\ell(t), t)$ olsun. Denklem $u_t = -a(u)u_x$ verir, dolayısıyla şu elde edilir:
$$ w' = u_t + F(\xi) u_x = \big( F(\xi) - a(w) \big) \, u_x(\ell(t), t) . $$
Bu, sürekli $q(t) = u_x(\ell(t), t)$ fonksiyonuyla bir $w' = q(t) \big( F(\xi) - a(w) \big)$ adi diferansiyel denklemidir. Sağ tarafı $w$'ye göre $C^1$ sınıfındandır. $F(\xi) = a(g(\xi))$ olduğundan $w = g(\xi)$ sabiti onu çözer ve $t = 0$'daki değeri de aynı $g(\xi)$'dir. Teklik gereğince (@lem:exu-uniqueness) şu elde edilir:
$$ u(\Phi_t(\xi), t) = g(\xi) \qquad (\xi \in \mathbb{R} , \; 0 \le t < T_1) . $$ {#eq:pfo-carried}

Adım 2. $T > 0$ ve $0 \le t < T$ olsun. $m \ge 0$ ise $\Phi_t' = 1 + tF' \ge 1$'dir. $m < 0$ ise $\Phi_t' \ge 1 + tm = 1 - \frac tT > 0$'dır. İki durumda da $\Phi_t'$'nün pozitif bir alt sınırı vardır, dolayısıyla $\Phi_t$ kesin artandır ve iki yönde de sınırsızdır. $\mathbb{R}$'nin bir birebir örten dönüşümüdür. Bu, @eq:pfo-carried ile birlikte, $\mathbb{R} \times [0, T)$ üzerinde en çok bir çözüm bulunduğunu ispatlar.

Varlık için $\Psi(\xi, t) = (\Phi_t(\xi), t)$'yi ele alın. $\mathbb{R}^2$ üzerinde $C^1$ sınıfındandır ve $\mathbb{R} \times [0, T)$'yi birebir olarak kendi üzerine gönderir. Orada türevinin determinantı $1 + tF'(\xi) > 0$'dır. @thm:inverse-function gereğince $\Psi$'nin bu şeridin her noktasının yakınında $C^1$ bir tersi vardır ve bu yerel ters, $t \ge 0$ olan noktaları $t \ge 0$ olan noktalara gönderir. Demek ki şerit üzerinde global tersle çakışır. Global tersi $(x, t) \mapsto (\xi(x, t), t)$ olarak yazarız; o zaman $\xi(x, t)$, $\mathbb{R} \times [0, T)$ üzerinde $C^1$ sınıfındandır. $u(x, t) = g(\xi(x, t))$ olsun. O zaman $u$, $C^1$ sınıfındandır, $u(x, 0) = g(x)$ ve $u(\Phi_t(\xi), t) = g(\xi)$'dir. $\xi$ sabitken bunun $t$'ye göre türevini alın:
$$ u_t + F(\xi) u_x = 0 \quad \text{şu noktada: } (\Phi_t(\xi), t) , \qquad F(\xi) = a(g(\xi)) = a(u) . $$
Demek ki @eq:pfo-conservation şeridin her noktasında sağlanır. Bu, 1. maddeyi ispatlar.

Adım 3. $T < \infty$ olsun ve $u$'nun, $T' > T$ olmak üzere $\mathbb{R} \times [0, T')$ üzerinde bir $C^1$ çözüm olduğunu varsayın. $T$'nin tanımı gereğince $F'(\xi) < 0$ ve $t_1 = -1/F'(\xi) < T'$ olan bir $\xi$ vardır. @eq:pfo-carried eşitliğinin $t = t_1$'de $\xi$'ye göre türevini alın:
$$ u_x(\Phi_{t_1}(\xi), t_1) \, \big( 1 + t_1 F'(\xi) \big) = g'(\xi) . $$ {#eq:pfo-ux}
Parantez $0$'dır, dolayısıyla $g'(\xi) = 0$ olur. Ama o zaman $F'(\xi) = a'(g(\xi)) g'(\xi) = 0$ olur; bu bir çelişkidir. Bu, 2. maddeyi ispatlar.

3\. madde için @eq:pfo-carried eşitliğine $a$'yı uygulayın: $a(u(\Phi_t(\xi), t)) = F(\xi)$. $0 \le t < T$ için $\xi$'ye göre türev alın:
$$ \frac{\partial}{\partial x} a(u) \Big|_{(\Phi_t(\xi), t)} = \frac{F'(\xi)}{1 + tF'(\xi)} . $$ {#eq:pfo-slope-formula}
$1 + tm > 0$ ve türevi $(1 + tp)^{-2}$ olduğundan, $p \mapsto \frac{p}{1 + tp}$ fonksiyonu $[m, \infty)$ üzerinde sürekli ve artandır. Demek ki $\xi$ üzerinden infimum $\frac{m}{1 + tm} = \frac{-1/T}{1 - t/T} = -\frac{1}{T - t}$'dir.
:::

$a(u) = u$ için 3. madde, $u$'nun en negatif eğiminin $-\frac{1}{T - t}$ olduğunu söyler. $0 < T < \infty$ için $u$'nun değerleri $\inf g$ ile $\sup g$ arasında kalır, ama $t \to T$ iken eğimin infimumu $-\infty$'a ıraksar. Demek ki çözüm, $y' = y^2$'nin çözümünün patladığı gibi patlamaz; grafiği sınırsız dikleşir.

::: definition def:pfo-catastrophe (Gradyan patlaması)
$u$, $T < \infty$ olmak üzere $\mathbb{R} \times [0, T)$ üzerinde bir $C^1$ çözüm olsun. $u$ sınırlıysa ve her $t_0 < T$ için $u_x$, $\mathbb{R} \times [t_0, T)$ üzerinde sınırsızsa, $T$ anındaki bu duruma **gradyan patlaması** (gradient catastrophe) denir.
:::

::: lean def:pfo-catastrophe
:::

$T$ sonlu ve pozitifse ve $g$ sınırlıysa, @thm:pfo-breaking teoreminin çözümünün $T$'de bir gradyan patlaması vardır. Gerçekten, $\frac{\partial}{\partial x} a(u) = a'(u)u_x$'tir ve $a'$, $g$'nin sınırlı görüntüsü üzerinde sınırlıdır. Demek ki @eq:pfo-slope gereğince $u_x$ sınırsızdır.

::: example ex:pfo-breaking-bump (Bir tümsek kırılır)
$a(u) = u$ ve $g(x) = \frac{1}{1 + x^2}$ olsun. Burada $F' = g' = -\frac{2x}{(1 + x^2)^2}$ ve
$$ g''(x) = \frac{6x^2 - 2}{(1 + x^2)^3} , $$
olur, dolayısıyla $g'$ minimumunu $\xi_0 = \frac{1}{\sqrt3}$'te alır. Değeri $m = -\frac{2}{\sqrt3} \cdot \frac{9}{16} = -\frac{3\sqrt3}{8}$'dir ve şu elde edilir:
$$ T = \frac{8}{3\sqrt3} = 1.5396 . $$
$g(\xi_0) = \frac34$ değeri $x = \xi_0 + \frac34 T = \frac{1}{\sqrt3} + \frac{2}{\sqrt3} = \sqrt3$ yerinde kırılır. @fig:pfo-steepening içindeki resim, bu zamana kadar beş profil gösteriyor.
:::

::: figure fig:pfo-steepening {fig=n9-pfo-steepening width=0.9}
@ex:pfo-breaking-bump örneğinin çözümü, $0$, $0.4$, $0.8$, $1.2$ ve $T = 1.5396$ zamanlarında. Tümseğin ön yüzü dikleşir ve $T$ anında $x = \sqrt3$'teki teğeti düşeydir. Yükseklik $1$ kalır.
:::

::: example ex:pfo-breaking-sine (Bir sinüs dalgası kırılır)
$a(u) = u$ ve $g(x) = \sin x$ olsun. O zaman $m = \min \cos \xi = -1$ ve $T = 1$'dir. Minimum $\xi_0 = \pi$'de ve $k$ tam sayıları için ondan $2\pi k$ ilerideki noktalarda alınır. $g(\pi) = 0$ olduğundan $x = \pi$ kırılma noktası hareket etmez. @eq:pfo-slope-formula gereğince $x = \pi$'deki eğim $\frac{-1}{1 - t}$'dir; bu, $t = \frac12$'de $-2$, $t = 0.9$'da $-10$'dur.
:::

$T$ anının kendisinde ne olur? $m$ infimumuna bir $\xi_0$'da ulaşılıyorsa, @eq:pfo-slope-formula gereğince $a(u)$'nun $\xi_0$'dan çıkan doğru boyunca eğimi $-\infty$'a ıraksar. Demek ki $u$'nun $\Phi_T(\xi_0)$ noktasında $t = T$'ye $C^1$ bir genişlemesi yoktur. İki örnekte de durum budur. $m$'ye ulaşılmıyorsa eğim yalnızca çok uzaklarda büyür ve çözüm $\mathbb{R} \times [0, T]$ kapalı şeridi üzerinde $C^1$ sınıfından olabilir. 2. madde gereğince yine de orada biter.

::: pitfall pit:pfo-crossing (Profili $T$'nin ötesinde çizmek)
$t > T$ için $(\xi + tg(\xi), g(\xi))$ noktaları $(x, u)$ düzleminde hâlâ pürüzsüz bir eğri oluşturur. Bu eğri, kırılan bir su dalgası gibi öne sarkar ve bazı $x$'lerin üzerinde üç yüksekliği vardır. Bu eğri bir fonksiyonun grafiği değildir, dolayısıyla bir çözüm değildir. Bölüm 10, sarkan parçanın yerine bir sıçrama koyar ve onun hızını bulur.
:::

::: check chk:pfo-breaking
1. $g(x) = \arctan x$ ve $g(x) = -\arctan x$ ile $u_t + uu_x = 0$ için $T$'yi bulun.
2. $x = 0$ yakınında $a(u) = u^2$ ve $g(x) = \frac{1}{1 + x}$ olsun. Değerler hangi yöne ilerler ve profil orada dikleşir mi?
3. $a(u) = u$ ve $g(x) = -x^3$ olsun. Hiçbir $T' > 0$ için $\mathbb{R} \times [0, T')$ üzerinde $C^1$ çözüm bulunmadığını gösterin.
:::
