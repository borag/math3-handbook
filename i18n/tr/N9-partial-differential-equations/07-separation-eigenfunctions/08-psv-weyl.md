---
title: "Weyl yasası"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/08-psv-weyl.md
source_hash: "35439c89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U$'nun kaç özdeğeri en çok $\lambda$'dır? $L$ uzunluğundaki bir tel için bunlardan yaklaşık $\frac{L\sqrt\lambda}{\pi}$ tane vardır (@eq:strm-weyl). Daha yüksek boyutlarda genel olarak $\lambda_k$'ler için bir formül yoktur, ama sayımın basit bir limiti vardır. Bu limit $U$'nun hacmini görür, başka hiçbir şeyi görmez. Sayımın kafes noktalarının bir sayımı olduğu bir küple başlıyoruz.

::: lemma lem:psv-cube (Bir küp üzerinde sayma) {lean="none: Mathlib has no comparison of the number of lattice points in a ball with its volume"}
$a, \lambda > 0$ ve $R = \frac{a\sqrt\lambda}{\pi}$ olsun. $N_0$, bütün $m_i \ge 1$ ve $|m| \le R$ olan $m \in \mathbb{Z}^n$'lerin sayısı, $N_1$ ise bütün $m_i \ge 0$ ve $|m| \le R$ olanların sayısı olsun. O zaman $N_0$, kenarı $a$ olan bir açık küpün $N(\lambda)$ fonksiyonudur ve şu geçerlidir:
$$ \frac{\omega_n}{2^n} \max(R - \sqrt n, 0)^n \le N_0 \le \frac{\omega_n}{2^n} R^n \le N_1 \le \frac{\omega_n}{2^n} (R + \sqrt n)^n . $$ {#eq:psv-cube}
:::

::: proof
Küpün özdeğerleri, $m_i \ge 1$ ile $\frac{\pi^2}{a^2} |m|^2$'dir (@eq:psv-box ve @prop:psv-classical önermesinden sonraki açıklama). Bu, birinci iddiadır. $O$, bütün $y_i \ge 0$ olan $y \in \mathbb{R}^n$ noktalarının kümesi olsun. $|y| \le \rho$ yuvarının $O$'daki parçasının hacmi $2^{-n} \omega_n \rho^n$'dir.

$N_0$ için $m$'ye, $0$'a en uzak köşesi $m$ olan birim küpü bağlayın. Bu küpler üst üste binmez; $O$'nun ve $R$ yarıçaplı yuvarın içindedirler. $|y| \le R - \sqrt n$ ve bütün $y_i > 0$ olan her $y \in O$'yu örterler, çünkü yukarı yuvarlama $y$'yi en çok $\sqrt n$ kadar kaydırır. $N_1$ için $m$'ye, $0$'a en yakın köşesi $m$ olan birim küpü bağlayın. Bu küpler, aşağı yuvarlama gereğince, $R$ yarıçaplı yuvarın $O$'daki parçasını örter. $O$'nun ve $R + \sqrt n$ yarıçaplı yuvarın içindedirler.
:::

::: theorem thm:psv-weyl (Weyl yasası) {lean="none: Mathlib has no Weyl law for the Dirichlet eigenvalues"}
$U \subset \mathbb{R}^n$ sınırlı, açık ve boş olmayan bir küme ve $\partial U$ sıfır ölçülü bir küme olsun. O zaman şu geçerlidir:
$$ \lim_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} = \frac{\omega_n |U|}{(2\pi)^n} . $$ {#eq:psv-weyl}
:::

Buna **Weyl yasası** (Weyl's law) denir. İspatın planı: $U$ içindeki küpler, @cor:psv-monotone gereğince $N(\lambda)$'yı alttan sınırlar. $U$'yu örten küpler ise, her küp üzerinde sinüsleri değil kosinüsleri sayarsak, onu üstten sınırlar. @fig:psv-bracketing iki aileyi de gösteriyor.

::: figure fig:psv-bracketing {fig=n9-psv-bracketing width=0.95}
Kenarı $a$ olan karelerin iki ailesi arasında bir düzlem bölgesi. Koyu kareler bölgenin içindedir. Açık renkli kareler de bölgeyle kesişir. (a) $a = \frac14$. (b) $a = \frac18$. $a \to 0$ iken açık renkli karelerin toplam alanı $0$'a yakınsar, çünkü sınır sıfır ölçülü bir kümedir.
:::

::: proof
Bir $a > 0$ alın, sabit kalsın ve $\mathbb{R}^n$'yi, kenarı $a$ ve köşeleri $a\mathbb{Z}^n$'de olan kapalı küplere bölün. $p$, bu küplerden $U$'nun içinde bulunanların sayısı, $q$ ise $U$ ile kesişenlerin sayısı olsun.

*Adım 1, alt sınır.* $p$ iç küpün içleri, $U$'nun ayrık açık alt kümeleridir. @cor:psv-monotone sonucunun 2. maddesi ve lemma gereğince şunlar geçerlidir:
$$ N(\lambda) \ge p N_0 \ge p \, \frac{\omega_n}{2^n} \Big( \frac{a\sqrt\lambda}{\pi} - \sqrt n \Big)^n \quad \text{büyük değerler için: } \lambda , \qquad \liminf_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} \ge \frac{\omega_n}{(2\pi)^n} \, p a^n . $$

*Adım 2, bir dış küp üzerinde bir fonksiyon.* $u \in V(U)$, $0$ ile genişletilmiş olsun ve $Q$, $(0, a)^n$'ye taşınmış açık dış küplerden biri olsun. Bütün $m_i \ge 0$ olan $m$ için $C_m = \prod_i \cos \frac{m_i \pi x_i}{a}$ ve $\lambda_m = \frac{\pi^2}{a^2} |m|^2$ olsun. $m_i \ge 1$ için $C_{m,i}$, $x_i$ değişkeninde kosinüs yerine sinüs konmuş aynı çarpım olsun. O zaman şu geçerlidir:
$$ \int_Q \partial_i u \; C_{m,i} \, dx = -\frac{m_i \pi}{a} \int_Q u \, C_m \, dx . $$ {#eq:psv-by-parts}
Bir $u$ test fonksiyonu için bu, $x_i$'ye göre bir kısmi integrasyondur; sınır terimleri yoktur, çünkü sinüs $x_i = 0$ ve $x_i = a$ için $0$'dır. $u \in V(U)$ için limit alınarak çıkar. @prop:psv-rectangle gereğince $C_m$'ler $Q$ üzerinde tamdır, sabit tutulan her $i$ için $C_{m,i}$'ler de öyledir. $m_i \ge 1$ için normlar $\lVert C_{m,i} \rVert = \lVert C_m \rVert$ eşitliğini sağlar. $u_m = \int_Q u \, C_m \, dx \, / \, \lVert C_m \rVert$ olsun. İki sistem için de Parseval özdeşliği gereğince şunlar geçerlidir:
$$ \int_Q u^2 \, dx = \sum_m u_m^2 , \qquad \int_Q |\nabla u|^2 \, dx = \sum_{i=1}^n \sum_m \Big( \frac{m_i \pi}{a} \Big)^2 u_m^2 = \sum_m \lambda_m u_m^2 . $$
Demek ki $\lambda_m \le \lambda$ olan bütün $m$'ler için $u_m = 0$ ise ya $\int_Q |\nabla u|^2 \, dx > \lambda \int_Q u^2 \, dx$'tir ya da $Q$ üzerinde hemen her yerde $u = 0$'dır.

*Adım 3, üst sınır.* $N(\lambda) \le q N_1$ olduğunu ileri sürüyoruz. $E$, $\lambda_k \le \lambda$ olan $\varphi_k$'lerin germesi olsun. Boyutu $N(\lambda)$'dır ve $E$ üzerinde $D(u, u) \le \lambda \lVert u \rVert^2$'dir. $N(\lambda) > q N_1$ olduğunu varsayalım. $q$ dış küpün her birinin üzerinde $\lambda_m \le \lambda$ olan $N_1$ tane $C_m$ çarpımı vardır. Bunların hepsine ortogonal olmak, $u \in E$ için $q N_1$ doğrusal denklemden oluşan bir sistemdir. Demek ki sistemin $E$'de bir $u \ne 0$ çözümü vardır. Dış küpler $U$'yu, sıfır ölçülü bir küme farkıyla, örter. Adım 2'nin eşitsizliğini bütün dış küpler üzerinden toplarız ve $D(u, u) > \lambda \lVert u \rVert^2$ elde ederiz; bu bir çelişkidir. Lemma ile şunlar geçerlidir:
$$ N(\lambda) \le q \, \frac{\omega_n}{2^n} \Big( \frac{a\sqrt\lambda}{\pi} + \sqrt n \Big)^n , \qquad \limsup_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} \le \frac{\omega_n}{(2\pi)^n} \, q a^n . $$

*Adım 4, küçük küpler.* $\lambda$'ya göre limitler, sabit tutulan her $a$ için alınmıştır. Şimdi $a \to 0$ olsun. $U$'nun her noktası, $a$ yeterince küçük olur olmaz bir iç küpün içindedir, dolayısıyla baskın yakınsaklık gereğince $p a^n \to |U|$ olur. Dış küpler $U$'yu içerir ve $U$'ya uzaklığı en çok $a\sqrt n$ olan noktaların kümesi içindedir. $a \to 0$ iken bu kümeler $\overline U$'ya azalır. Buradan $\limsup q a^n \le |\overline U| = |U|$'dur, çünkü $\partial U$ sıfır ölçülü bir kümedir. İki sınır limitte uyuşur.
:::

$k$-ıncı özdeğer, bütün $\lambda < \lambda_k$'ler için $N(\lambda) < k \le N(\lambda_k)$ eşitsizliğini sağlar. Demek ki @eq:psv-weyl $\frac{k}{\lambda_k^{n/2}} \to \frac{\omega_n |U|}{(2\pi)^n}$ verir, yani şu geçerlidir:
$$ \lambda_k \sim (2\pi)^2 \Big( \frac{k}{\omega_n |U|} \Big)^{2/n} \qquad (k \to \infty) . $$ {#eq:psv-weyl-k}
$n = 1$ ve $\omega_1 = 2$ için bu, telin kuralı olan $\lambda_k \sim \big( \frac{k\pi}{L} \big)^2$'dir.

::: example ex:psv-count (Bir kare ve bir disk için sayma)
$n = 2$ için yasa $N(\lambda) \approx \frac{|U| \lambda}{4\pi}$'dir. Bu, kenarı $\pi$ olan kare için $\frac{\pi\lambda}{4}$, birim disk için $\frac\lambda4$'tür.

| $\lambda$ | $N$, kare | yasa | $N$, disk | yasa |
|---|---|---|---|---|
| $100$ | $69$ | $78.5$ | $21$ | $25$ |
| $1000$ | $756$ | $785.4$ | $232$ | $250$ |
| $10\,000$ | $7754$ | $7854.0$ | $2456$ | $2500$ |

Kare için sayım, bir çeyrek diskteki $m, k \ge 1$ olan kafes noktalarının sayımıdır. Disk için sayım @alg:psv-bessel-zeros algoritmasını kullanır ve $m \ge 1$ için $J_m$'nin her sıfırı iki kez sayılır. @fig:psv-weyl sayımın yasanın altında kaldığını gösteriyor.
:::

::: figure fig:psv-weyl {fig=n9-psv-weyl width=0.95}
$0 \le \lambda \le 200$ için $N(\lambda)$ sayımı (basamaklar) ve Weyl yasasının ilk terimi (doğru). Kesikli eğri, ilk terim eksi $\frac{|\partial U| \sqrt\lambda}{4\pi}$'dir. (a) Kenarı $\pi$ olan kare. (b) Birim disk.
:::

Şekildeki açıklığın bir nedeni vardır. Kare için ilk terim, eksenler üzerindeki noktaları da, yaklaşık yarısını, sayar. Bu, $\frac12 \cdot 2\sqrt\lambda = \sqrt\lambda$ kadar fazladır ve $785.4 - 31.6 = 753.8$, $756$'ya yakındır. $|\partial U| = 4\pi$ olduğundan düzeltme $\frac{|\partial U| \sqrt\lambda}{4\pi}$'dir. Disk için $232$'ye karşı $250 - 15.8 = 234.2$ verir. Genel kümeler için ikinci bir terim ispatlamıyoruz.

Demek ki bir davulun özdeğerleri alanını belirler. Biçimini belirler mi? Bu, Kac'ın ünlü sorusuydu [@kac1966] ve @exr:psv-isospectral cevabı verir.

::: check chk:psv-weyl
1. $\mathbb{R}^3$'ün birim yuvarı için $\omega_3 = \frac{4\pi}{3}$'tür. Yasa, en çok $\lambda$ olan kaç özdeğer öngörür?
2. Dış küpler üzerinde neden kosinüsleri kullanırız?
3. İspat, $\partial U$'nun sıfır ölçülü bir küme olduğunu nerede kullanır?
4. İspatta hangi limit önce gelir, $\lambda \to \infty$ mi yoksa $a \to 0$ mı, ve neden?
:::
