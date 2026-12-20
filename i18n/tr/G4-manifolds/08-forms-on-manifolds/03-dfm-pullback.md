---
title: Geri çekme
source: content/G4-manifolds/08-forms-on-manifolds/03-dfm-pullback.md
source_hash: "0fccbda3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pürüzsüz bir dönüşüm noktaları ileri taşır, bu yüzden formları geri taşır: yeni formu $p$ noktasındaki vektörler üzerinde hesaplamak için vektörleri ileri itin ve eski formu $F(p)$ noktasında hesaplayın. Bölüm 7 bunu kovektör alanları ve bütün kovaryant tensör alanları için yaptı (@eq:tlie-pullback-tensor). Formlarda geri çekme kama çarpımını korur ve üst formlarda bir Jacobi determinantıyla çarpar.

## İlk örnek

$\eta$, $x \, dy$ formunun birim çember $S^1$ üzerindeki kısıtlaması olsun ve $c(t) = (\cos t, \sin t)$, $\mathbb{R}$'yi $S^1$ üzerine gönderen dönüşüm olsun. $t$ anında $\partial_t$ vektörü $c'(t) = (-\sin t, \cos t)$ vektörüne gider ve $\eta$ bunun üzerinde $x \, dy(c'(t)) = \cos t \cdot \cos t$ değerini alır. Böylece $\eta$'nın $\mathbb{R}$ üzerinde geri verdiği form şudur:
$$ c^* \eta = \cos^2 t \, dt . $$
@fig:dfm-pullback, $\eta$'yı çemberin çevresinde değişken genişlikte bir şerit olarak, $c^*\eta$'yı ise katsayısının grafiği olarak çiziyor. $\cos^2 t$ fonksiyonunun bir periyot üzerindeki integrali $\pi$'dir. Bölüm 9 bu sayıya $\eta$'nın çember üzerindeki integrali der.

::: figure fig:dfm-pullback {fig=g4-dfm-pullback width=1.0}
$S^1$ üzerinde bir $1$-form ve onun $\mathbb{R}$'ye geri çekmesi. (a) $x \, dy$ formunun birim çemberdeki kısıtlaması $\eta$, çemberin dışında bir şerit olarak çizilmiştir. Şeridin $\theta$ açısındaki genişliği, $\eta$'nın birim teğet üzerindeki değeri olan $\cos^2\theta$'nın $0.5$ katıdır. Şerit $(\pm 1, 0)$ noktalarında en geniştir ve $(0, \pm 1)$ noktalarında genişliği $0$'dır. (b) $c(t) = (\cos t, \sin t)$ ile geri çekme $c^* \eta = \cos^2 t \, dt$, katsayısının $[-\pi/2, 5\pi/2]$ üzerindeki grafiği olarak. Bir periyot $[0, 2\pi]$ üzerindeki taralı kısmın alanı $\pi$'dir.
:::

## Geri çekme ve kuralları

::: definition def:dfm-pullback (Bir formun geri çekmesi)
$F \colon M \to N$ pürüzsüz bir dönüşüm ve $\omega \in \Omega^k(N)$ olsun. $M$ üzerinde şu eşitliği sağlayan $F^*\omega$ $k$-formuna, $\omega$ için $F$ ile alınan **formun geri çekmesi** (pullback of a form) denir:
$$ (F^*\omega)_p(v_1, \dots, v_k) = \omega_{F(p)}\big( dF_p(v_1), \dots, dF_p(v_k) \big) , \qquad v_1, \dots, v_k \in T_pM . $$ {#eq:dfm-pullback}
Bir fonksiyon için $F^* f = f \circ F$ olur.
:::

Bu, @eq:tlie-pullback-tensor içindeki tensör alanı geri çekmesinin alterne bir tensör alanına uygulanmasıdır. $v_i$ ile $v_j$'nin yer değiştirmesi $dF_p(v_i)$ ile $dF_p(v_j)$'nin yer değiştirmesine yol açar, bu yüzden $F^*\omega$ alternedir. Bölüm 7, bunun pürüzsüz olduğunu gösterdi. $F$'nin difeomorfizma olması ya da aynı boyutlu manifoldlar arasında olması gerekmez: formlar her pürüzsüz dönüşümle geri çekilir. Vektör alanları ise geri çekilmez.

Geri çekme şu kurallara uyar. Burada $\alpha$, $\beta$ formlar, $f$ de $N$ üzerinde bir fonksiyondur ve $G \colon N \to P$ pürüzsüzdür.

1. $F^*$ doğrusaldır ve $F^*(f \alpha) = (f \circ F) \, F^*\alpha$.
2. $F^*(\alpha \wedge \beta) = F^*\alpha \wedge F^*\beta$.
3. $(G \circ F)^* = F^* \circ G^*$ ve $\mathrm{id}^* = \mathrm{id}$.
4. $F^*(df) = d(f \circ F)$.

Kural 2 geçerlidir, çünkü @eq:dfm-wedge, $\alpha$ ve $\beta$'nın aynı vektörler üzerindeki değerlerinden kurulur ve $F^*$ yalnızca vektörleri değiştirir. Kural 3, $d(G \circ F)_p = dG_{F(p)} \circ dF_p$ zincir kuralıdır. Kural 4, @eq:tlie-pullback-rules eşitliğidir. Bu kurallar birlikte, geri çekmeleri koordinatlarda hesaplar. $F$'nin haritalarda $y^i = F^i(x)$ bileşenleri varsa, kural 1, 2 ve 4 şunu verir:
$$ F^*\Big( \sum_I \omega_I \, dy^{i_1} \wedge \dots \wedge dy^{i_k} \Big) = \sum_I (\omega_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k} , \qquad dF^i = \sum_j \frac{\partial F^i}{\partial x^j} \, dx^j . $$ {#eq:dfm-pullback-coordinates}
Geri çekmek için $y = F(x)$ yerine koyun ve açın. Bu, N2'deki geri çekmedir (@def:pullback-form). Yukarıdaki $c$ eğrisi için $c^*(x \, dy) = \cos t \, d(\sin t) = \cos^2 t \, dt$ olur, bulduğumuz gibi. $F(r, t) = (r \cos t, r \sin t)$ kutupsal koordinatları için şu bulunur:
$$ F^*(dx \wedge dy) = (\cos t \, dr - r \sin t \, dt) \wedge (\sin t \, dr + r \cos t \, dt) = r \, dr \wedge dt , $$
çünkü $dr \wedge dr = dt \wedge dt = 0$ ve $dt \wedge dr = -dr \wedge dt$.

Bir formun bir altmanifold üzerindeki kısıtlaması bir geri çekmedir. $\iota \colon S \to M$ gömülü bir altmanifoldun içerme dönüşümüyse, $\iota^*\omega$, $\omega$'nın $S$'ye teğet vektörler üzerinde hesaplanmış hâlidir. $S^2$'nin alan formu, @eq:dfm-area-form-r3 içindeki $\Phi$ formu için $\iota^*\Phi$'dir. Yukarıdaki $\eta$ ise $\iota^*(x \, dy)$'dir.

## Üst formlar ve determinantlar

Kutupsal örnekte $r$ çarpanı, $F$'nin Jacobi determinantıdır. Bu, her üst form için geçerlidir.

::: proposition prop:dfm-top-pullback (Bir üst formun geri çekmesi)
$F \colon M \to N$, $n$ boyutlu manifoldlar arasında pürüzsüz bir dönüşüm olsun; $M$ üzerinde $(x^j)$, $N$ üzerinde $(y^i)$ haritaları verilsin. O zaman
$$ F^*\big( g \, dy^1 \wedge \dots \wedge dy^n \big) = (g \circ F) \, \det\Big( \frac{\partial F^i}{\partial x^j} \Big) \, dx^1 \wedge \dots \wedge dx^n . $$ {#eq:dfm-top-pullback}
:::

::: proof
Kural 1 gereğince $g = 1$ almak yeterlidir. @prop:dfm-wedge-basis gereğince $F^*(dy^1 \wedge \dots \wedge dy^n)$ üst formu $h \, dx^1 \wedge \dots \wedge dx^n$ biçimindedir; burada $h$, onun $(\partial_1, \dots, \partial_n)$ üzerindeki değeridir. @eq:dfm-pullback ve @eq:dfm-wedge-det gereğince bu değer $\det\big( dy^i(dF(\partial_j)) \big) = \det\big( \partial F^i / \partial x^j \big)$ olur.
:::

Bu, N2'deki @eq:df-pullback-det eşitliğidir; şimdi manifoldların haritaları arasındadır. $F$ yerine $M$'nin birim dönüşümünü ve iki harita alırsak, üst taban formunun değişimini verir:
$$ d\tilde{x}^1 \wedge \dots \wedge d\tilde{x}^n = \det\Big( \frac{\partial \tilde{x}^i}{\partial x^j} \Big) \, dx^1 \wedge \dots \wedge dx^n , $$ {#eq:dfm-top-change}
yani @eq:dfm-basis-change eşitliğinin $k = n$ durumu. Haritalar değişince bir üst formun bileşeni bir Jacobi determinantıyla çarpılır. Bir integralde değişken değiştirmek, integrali alınan fonksiyonu onun mutlak değeriyle çarpar. Bölüm 9'un formların integralini almak için yönlendirmelere ihtiyaç duyması bu yüzdendir.

::: example ex:dfm-stereo-pullback (Stereografik haritada alan formu)
$\sigma = \varphi_N^{-1} \colon \mathbb{R}^2 \to S^2$, stereografik haritanın tersi olsun, @eq:smf-stereo-inverse. @eq:dfm-area-stereo eşitliğini, yani $\sigma^*\omega = -4 (1 + u^2 + v^2)^{-2} \, du \wedge dv$ olduğunu ispatlıyoruz. @prop:dfm-wedge-basis gereğince $\sigma^*\omega = h \, du \wedge dv$ olur, burada
$$ h = \omega(\sigma_u, \sigma_v) = \det(\sigma, \sigma_u, \sigma_v) , $$
ve $\sigma_u$ ile $\sigma_v$, $\sigma$'nın kısmi türevleridir. Bölüm 7 bu haritada yuvarlak metriği buldu: $D = 1 + u^2 + v^2$ olmak üzere $4(du^2 + dv^2)/D^2$ (@prop:tlie-round-metric). Yani $\sigma_u$ ve $\sigma_v$ ortogonaldir ve her birinin uzunluğu $2/D$'dir. Vektörel çarpımları $\sigma$ noktasında küreye normaldir ve uzunluğu $4/D^2$'dir, bu yüzden $h = \pm 4/D^2$ olur. $h$ fonksiyonu bağlantılı düzlemde sürekli ve hiçbir yerde $0$ değildir, bu yüzden işareti sabittir. Orijinde $\sigma = (0, 0, -1)$, $\sigma_u = (2, 0, 0)$ ve $\sigma_v = (0, 2, 0)$ olur, dolayısıyla $h = \det(-e_3, 2e_1, 2e_2) = -4$. Böylece her yerde $h = -4/D^2$ olur.

Şimdi @ex:dfm-area-spherical içindeki küresel koordinatlarla karşılaştıralım. $(\varphi, \theta)$ koordinatlı bir noktanın stereografik koordinatları $u = \rho \cos\theta$, $v = \rho \sin\theta$ ve $\rho = \sin\varphi / (1 - \cos\varphi) = \cot(\varphi/2)$'dir. Böylece $\rho$, $\varphi = \pi/3$ iken $\sqrt{3}$'ten $\varphi = \pi/2$ iken $1$'e kadar değişir ve @fig:dfm-area-form içindeki hücre, (c) panelindeki daire dilimidir. Kutupsal örneğe göre $du \wedge dv = \rho \, d\rho \wedge d\theta = \rho \rho'(\varphi) \, d\varphi \wedge d\theta$ olur, burada $\rho' = -1/(2\sin^2(\varphi/2))$. $1 + \rho^2 = 1/\sin^2(\varphi/2)$ olduğundan şu bulunur:
$$ -\frac{4}{(1 + \rho^2)^2} \, \rho \rho' = 4 \sin^4\frac{\varphi}{2} \cdot \frac{\cot(\varphi/2)}{2\sin^2(\varphi/2)} = 2 \sin\frac{\varphi}{2} \cos\frac{\varphi}{2} = \sin\varphi . $$
Böylece @eq:dfm-area-stereo, @eq:dfm-top-change eşitliğinin söylediği gibi @eq:dfm-area-spherical eşitliğine dönüşür.
:::

## Hopf dönüşümü

Bir geri çekme, bir formu daha yüksek boyutlu bir manifolda taşıyabilir. $h \colon S^3 \to S^2$, @eq:sie-hopf içindeki Hopf dönüşümü olsun. Burada $h$ yazıyoruz, çünkü @sec:dfm-symplectic kısmında $H$ bir Hamilton fonksiyonu olacak. $z_1 = x_1 + i y_1$ ve $z_2 = x_2 + i y_2$ ile $h$, şu polinom dönüşümün kısıtlamasıdır:
$$ h(x_1, y_1, x_2, y_2) = \big( 2(x_1 x_2 + y_1 y_2), \ 2(y_1 x_2 - x_1 y_2), \ x_1^2 + y_1^2 - x_2^2 - y_2^2 \big) . $$
Lifleri, @prop:sie-hopf-map içindeki $\{ (\lambda z_1, \lambda z_2) : \lvert \lambda \rvert = 1 \}$ çemberleridir ve @fig:sie-hopf içinde çizilmiştir.

::: example ex:dfm-hopf-pullback (Alan formunun Hopf geri çekmesi)
$S^3$'ün teğet uzaylarında şunu öne sürüyoruz:
$$ h^*\omega = -4 \, (dx_1 \wedge dy_1 + dx_2 \wedge dy_2) . $$ {#eq:dfm-hopf-pullback}
Önce $q = (1, 0, 0, 0)$ noktasını alın. O zaman $h(q) = (0, 0, 1)$ olur ve burada $T_{h(q)}S^2$ üzerinde, yani $(x, y)$-düzleminde $\omega = dx \wedge dy$ olur. $T_qS^3$ teğet uzayını $\partial_{y_1}$, $\partial_{x_2}$ ve $\partial_{y_2}$ gerer. Bu uzayda $h$'nin ilk iki bileşeninin diferansiyelleri $2 \, dx_2$ ve $-2 \, dy_2$'dir. Kural 2 gereğince $q$ noktasında $h^*\omega = (2 \, dx_2) \wedge (-2 \, dy_2) = -4 \, dx_2 \wedge dy_2$ olur. @eq:dfm-hopf-pullback eşitliğinin sağ tarafı bununla uyuşur, çünkü $T_qS^3$ üzerinde $dx_1 = 0$'dır.

Diğer noktalar için simetriyi kullanın. Determinantı $1$ olan üniter bir $2 \times 2$ matris $A$, $S^3 \subseteq \mathbb{C}^2$ üzerinde etki eder ve $dx_1 \wedge dy_1 + dx_2 \wedge dy_2$ formunu korur. $h(Az) = R_A \, h(z)$ olacak şekilde $\mathbb{R}^3$'ün bir dönmesi $R_A$ vardır ve bir dönme $\omega$'yı korur, çünkü $\det(Rp, Rv, Rw) = \det(p, v, w)$. Bu matrisler $q$'yu $S^3$'ün her noktasına taşır, bu yüzden kural 3 gereğince @eq:dfm-hopf-pullback her yerde geçerlidir. Paket, bu iddiayı $S^3$'ün $20$ rastgele noktasında, rastgele teğet vektörlerle $10^{-9}$ doğrulukla kontrol eder.
:::

$V = (-y_1, x_1, -y_2, x_2)$ lif alanı, lifteki $\lambda = e^{it}$ çemberinin hız vektörüdür. $dh(V) = 0$ olduğundan $i_V(h^*\omega) = 0$ sağlanır. Yani $h^*\omega$, 3 boyutlu bir manifold üzerinde lifler boyunca $0$ olan bir $2$-formdur ve $S^3$'ün her noktasında çekirdeği $V$'nin gerdiği doğrudur. @sec:dfm-closed-exact kısmı onu $\omega$ ile karşılaştırır: $h^*\omega$ formu $S^3$ üzerinde bir $1$-formun türevidir, oysa $\omega$ formu $S^2$ üzerinde böyle değildir.

::: check chk:dfm-pullback
1. $c(t) = (\cos t, \sin t)$ için $c^*(x \, dx + y \, dy)$ ifadesini hesaplayın ve sonucu kural 4 ile açıklayın.
2. $F(u, v) = (u + v, uv)$ olsun. $F^*(dx \wedge dy)$ ifadesini @eq:dfm-top-pullback ile hesaplayın. Nerede $0$ olur?
3. $S^2$ üzerinde $a(p) = -p$ olsun. @eq:dfm-pullback kullanarak $a^*\omega = -\omega$ olduğunu gösterin.
:::
