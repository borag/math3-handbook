---
title: "Değişen çekirdekler"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/09-otex-variation.md
source_hash: "9201829a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölge karmaşık bir $t$ parametresiyle değişirse Bergman çekirdeği nasıl değişir? $\Omega \subseteq \mathbb{C}^n \times \mathbb{C}$ sözde dışbükey ve $\varphi \in \operatorname{PSH}(\Omega)$ olsun. $t \in \mathbb{C}$ için şunları alalım:
$$ \Omega_t = \{ z \in \mathbb{C}^n : (z, t) \in \Omega \} , \qquad \varphi_t(z) = \varphi(z, t) , $$
ve $K_t$, $\Omega_t$ boş değilse, $A^2(\Omega_t, \varphi_t)$'nin yeniden üreten çekirdeği olsun.

::: theorem thm:otex-berndtsson (Bergman çekirdeklerinin değişimi) {lean="none: not in Mathlib"}
$\log 0 = -\infty$ olmak üzere $k(z, t) = \log K_t(z, z)$ fonksiyonu $\Omega$ üzerinde çoklu alt harmoniktir.
:::

@prop:berg-weight önermesinin 4. maddesi, sabit bir $t$ durumudur. Berndtsson teoremi 2006'da genişletme teoremi olmadan ispatladı [@berndtsson2006]. Guan ve Zhou, bunun keskin $\pi r^2$ sabitinden de çıktığını gördü [@guanzhou2015] ve biz bu yolu izliyoruz. Kestirimlerimiz diskler üzerinde ortalamalar verir, dolayısıyla böyle ortalamalarla bir ölçüte ihtiyacımız var.

::: lemma lem:otex-area-means (Diskler üzerinde ortalamalar) {lean="none: not in Mathlib"}
$U \subseteq \mathbb{C}$ açık ve $v \colon U \to [-\infty, \infty)$ üstten yarı sürekli olsun. Her $b \in U$ için şunu sağlayan bir $r_b > 0$ sayısı olduğunu varsayalım:
$$ v(b) \le \frac{1}{\pi r^2} \int_{D(b, r)} v \, d\lambda \qquad \text{şunlar için: } 0 < r < r_b . $$
O zaman $v$ alt harmoniktir.
:::

::: proof
$\overline{D}(a, R) \subset U$ olsun ve $h$, bu disk üzerinde sürekli, içeride harmonik ve çember üzerinde $h \ge v$ olan bir fonksiyon olsun. $v \le h$ olduğunu iddia ediyoruz. Aksi hâlde üstten yarı sürekli $v - h$ fonksiyonunun kapalı disk üzerinde bir $m > 0$ maksimumu vardır. Bu değeri, açık diskin içindeki kompakt bir $E$ kümesi üzerinde alır. $b \in E$, $a$'ya uzaklığı en büyük olan bir nokta olsun. Küçük $r$ için $v - h$'nin $D(b, r)$ üzerindeki ortalaması en az $m$'dir, dolayısıyla $D(b, r)$ üzerinde hemen her yerde $v - h = m$'dir. Üstten yarı süreklilik gereğince $D(b, r) \subseteq E$'dir. Bu diskte $a$'ya $b$'den daha uzak olan noktalar vardır ve bu bir çelişkidir.

@eq:plsh-regular ve @thm:harm-dirichlet-disc gereğince, çember üzerindeki değerleri $v$'ye azalan böyle $h_k$ fonksiyonları vardır. Demek ki $v(a) \le h_k(a) = M_{h_k}(a, R) \to M_v(a, R)$'dir.
:::

::: proof thm:otex-berndtsson
**Adım 1: üstten yarı süreklilik.** $\Omega$'da $(z_j, t_j) \to (z_0, t_0)$ ve $K_{t_j}(z_j, z_j) \to L > 0$ olsun; şimdilik $L = \infty$'a da izin veriyoruz. @thm:berg-kernel teoreminin 4. maddesi gereğince, $A^2(\Omega_{t_j}, \varphi_{t_j})$'de normu en çok 1 olan ve $\lvert f_j(z_j) \rvert^2 = K_{t_j}(z_j, z_j)$'yi sağlayan $f_j$'ler vardır. $\Omega_{t_0}$'ın kompakt bir alt kümesinin, büyük $j$ için $W \times \{t_j\} \subset \Omega$ olan ve orada $\varphi \le C$ olan bir $W$ komşuluğu vardır. @eq:hsev-l2-bound gereğince $f_j$'ler kompakt kümenin yakınında ortak bir sayıyla sınırlıdır. Demek ki $L < \infty$'dur. @thm:hsev-montel gereğince $f_j$'nin bir $f \in \mathcal{O}(\Omega_{t_0})$'a yerel düzgün yakınsadığını varsayabiliriz. $\varphi$ üstten yarı sürekli olduğundan $\limsup_j \varphi(z, t_j) \le \varphi(z, t_0)$'dır. Demek ki @thm:mct-fatou şunu verir:
$$ \int_{\Omega_{t_0}} \lvert f \rvert^2 e^{-\varphi_{t_0}} \, d\lambda \le \liminf_{j \to \infty} \int_{\Omega_{t_j}} \lvert f_j \rvert^2 e^{-\varphi_{t_j}} \, d\lambda \le 1 . $$
O hâlde $K_{t_0}(z_0, z_0) \ge \lvert f(z_0) \rvert^2 = L$'dir.

**Adım 2: yönler.** Üzerinde $t$'nin sabit olduğu karmaşık doğrularda iddia, @prop:berg-weight önermesinin 4. maddesidir. $(z_0, t_0)$'dan geçen başka her doğru, bir $b \in \mathbb{C}^n$ ile, $(z_0 + (t - t_0) b, t)$ noktalarından oluşur. $(z, t) \mapsto (z + (t - t_0) b, t)$ dönüşümü $\mathbb{C}^{n+1}$ üzerinde biholomorftur ve her dilimi bir ötelemeyle hareket ettirir. Demek ki $\Omega$ ve $\varphi$'nin yerine ters görüntülerini koyabilir ve $b = 0$ olduğunu varsayabiliriz. $t_0 = 0$ olduğunu da varsayabiliriz. @lem:otex-area-means gereğince bütün küçük $r$'ler için şunu göstermek yeterlidir:
$$ k(z_0, 0) \le \frac{1}{\pi r^2} \int_{D(0, r)} k(z_0, t) \, d\lambda(t) $$ {#eq:otex-area}
$\{z_0\} \times \overline{D}(0, r) \subset \Omega$ ve $K_0(z_0, z_0) > 0$ olsun.

**Adım 3: genişletme.** $f \in A^2(\Omega_0, \varphi_0)$'ın normu 1 olsun ve $\lvert f(z_0) \rvert^2 = K_0(z_0, z_0)$ olsun. @thm:otex-extension teoremini, son koordinat $t$ olmak üzere, $\Omega \cap (\mathbb{C}^n \times D(0, r))$'ye uyguluyoruz. @ex:otex-disc gereğince $F(z, 0) = f(z)$ olan ve şunu sağlayan holomorf bir $F$ vardır:
$$ \int_{D(0, r)} N(t) \, d\lambda(t) \le \pi r^2 , \qquad N(t) = \int_{\Omega_t} \lvert F(z, t) \rvert^2 e^{-\varphi_t(z)} \, d\lambda(z) . $$ {#eq:otex-mean-norm}

**Adım 4: logaritmalar.** $\{z_0\} \times \overline{D}(0, r)$ kümesi kompakttır. Demek ki merkezi $z_0$ olan öyle bir $P$ polidiski ve öyle bir $C$ sayısı vardır ki $P \times \overline{D}(0, r) \subset \Omega$'dır ve bu küme üzerinde $\varphi \le C$'dir. $P$ üzerinde @eq:hsev-l2-mean gereğince şu geçerlidir:
$$ \lvert F(z_0, t) \rvert^2 \le C' \, N(t) \quad \text{şunlar için: } \lvert t \rvert < r , \qquad C' = \frac{e^C}{\lambda(P)} . $$ {#eq:otex-point-norm}
$u(t) = \log \lvert F(z_0, t) \rvert^2$ olsun. Bu fonksiyon $D(0, r)$ üzerinde alt harmoniktir ve $u(0) = k(z_0, 0)$ sonludur. @eq:plsh-area-mean gereğince $0 < \varrho < r$ için $\pi \varrho^2 u(0) \le \int_{D(0, \varrho)} u \, d\lambda$'dır. $u$'nun pozitif kısmı en çok $\lvert F(z_0, t) \rvert^2$'dir ve bu, @eq:otex-point-norm ve @eq:otex-mean-norm gereğince integrallenebilirdir. Demek ki $\lvert u \rvert$'nun $D(0, \varrho)$ üzerindeki integralleri sınırlıdır. O hâlde $u$, $D(0, r)$ üzerinde integrallenebilirdir ve $\varrho \to r$, $u$'nun $D(0, r)$ üzerindeki ortalamasının en az $u(0)$ olduğunu gösterir.

$\log N$ fonksiyonu da integrallenebilirdir, çünkü $u - \log C' \le \log N \le N$'dir. Hemen her $t$ için $0 < N(t) < \infty$'dur ve o zaman şu geçerlidir:
$$ k(z_0, t) \ge u(t) - \log N(t) . $$
$D(0, r)$ üzerinde ortalama alıyoruz. $u$'nun ortalaması en az $k(z_0, 0)$'dır. Jensen eşitsizliği gereğince $\log N$'nin ortalaması en çok $N$'nin ortalamasının logaritmasıdır ve bu en çok $\log 1 = 0$'dır. Bu, @eq:otex-area eşitsizliğini ispatlar.
:::

::: example ex:otex-slices (Bir yuvarın dilimleri)
$\Omega = B_2$ ve $\varphi = 0$ olsun. $\Omega_t$ dilimi, yarıçapı $\sqrt{1 - \lvert t \rvert^2}$ olan disktir. Demek ki şu geçerlidir:
$$ \log K_{\Omega_t}(0, 0) = - \log \bigl( \pi (1 - \lvert t \rvert^2) \bigr) , $$
ve bu, $\lvert t \rvert < 1$ için alt harmoniktir. @fig:otex-slices, dilimleri $\lvert z \rvert^2 < e^{-\lvert t \rvert^2}$ olan bir bölge gösteriyor; burada $\log K_{\Omega_t}(0, 0) = \lvert t \rvert^2 - \log \pi$'dir.
:::

::: figure fig:otex-slices {fig=n15-otex-slices width=0.95 panels=2}
Solda: $\lvert t \rvert$ ve $\lvert z \rvert$ düzleminde $\lvert z \rvert^2 < e^{-\lvert t \rvert^2}$ bölgesi, üç dilimle. Sağda: bu bölge için (düz) ve yuvar için (kesikli) $\lvert t \rvert$'ye karşı $\log K_{\Omega_t}(0, 0)$.
:::

## Bir vektör demeti

$\Omega_0 \subset \mathbb{C}^n$ sınırlı ve sözde dışbükey, $U \subseteq \mathbb{C}^m$ açık olmak üzere $\Omega = \Omega_0 \times U$ olsun ve $\varphi$ çoklu alt harmonik ve sınıra kadar pürüzsüz olsun. O zaman $A^2(\Omega_0, \varphi_t)$ uzayları küme olarak eşittir ve yalnızca norm $t$'ye bağlıdır. Berndtsson, $U$ üzerindeki bu Hilbert uzayları demetinin eğriliğinin Nakano anlamında en az 0 olduğunu, $\varphi$ kesin çoklu alt harmonikse pozitif olduğunu ispatladı [@berndtsson2009]. Bir sonuç eğrilik gerektirmez: $A^2(\Omega_0, \varphi_t)$ üzerindeki $\xi_t$ fonksiyonelleri $t$'ye holomorf olarak bağlıysa $\log \lVert \xi_t \rVert$ çoklu alt harmoniktir. $f \mapsto f(z)$ için bu, bizim teoremimizdir, çünkü normun karesi $K_t(z, z)$'dir.

Geri giden bir yol da vardır. Berndtsson ve Lempert, en iyi sabitle genişletme teoremini, çekirdeğin değişimi üzerine sonuçlardan ispatladı [@berndtssonlempert2016]. @exr:otex-sublevel onların fikrini bir eşitsizlik için kullanır.

::: check chk:otex-variation
1. @thm:otex-berndtsson teoreminin ispatı neden yalnızca bir $C r^2$'ye değil, $\pi r^2$ sabitine gerek duyar?
2. $\Omega = \{ (z, t) \in \mathbb{C}^2 : \lvert z \rvert < \lvert e^{t} \rvert \}$ olsun. $\log K_{\Omega_t}(0, 0)$'ı hesaplayın. Harmonik midir?
3. $\Omega = \{ (z, t) \in \mathbb{C}^2 : \lvert z \rvert^2 < 1 + \lvert t \rvert^2 \}$ olsun. $\log K_{\Omega_t}(0, 0)$ alt harmonik midir? Bu, $\Omega$ hakkında ne söyler?
:::
