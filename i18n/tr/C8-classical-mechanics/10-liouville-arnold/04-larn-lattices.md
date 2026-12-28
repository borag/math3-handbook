---
title: "Ayrık alt gruplar ve torlar"
source: content/C8-classical-mechanics/10-liouville-arnold/04-larn-lattices.md
source_hash: "a2a190c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:larn-action kısmındaki $Y$ manifoldunu, $X_i$ alanlarını, $g^\tau$ etkisini ve $x_0$ noktasını koruyoruz. $\tau$ ve $\sigma$ vektörlerinin $\Theta$ yörünge dönüşümü altındaki görüntüsü ancak ve ancak $\tau - \sigma$, $x_0$'ı kendisine götürüyorsa aynıdır. Demek ki her şey şu kümeye bağlıdır:
$$ \Gamma = \{\tau \in \mathbb{R}^n \mid g^\tau(x_0) = x_0\} . $$ {#eq:larn-stabilizer}

::: lemma lem:larn-stabilizer-discrete (Sabitleyen ayrıktır)
$\Gamma$, $\mathbb{R}^n$'nin, $x_0 \in Y$ noktasına bağlı olmayan kapalı bir alt grubudur. Ayrıktır: $0$ etrafında bir yuvar, $\Gamma$'nın $0$ dışında hiçbir elemanını içermez.
:::

::: proof
Önce, $0 \in \Gamma$'dır. $\tau, \sigma \in \Gamma$ için $g^{\tau - \sigma}(x_0) = g^{-\sigma}(g^\tau(x_0)) = g^{-\sigma}(x_0) = x_0$'dır. Demek ki $\Gamma$ bir alt gruptur. Bir noktanın sürekli $\Theta$ dönüşümü altındaki ters görüntüsü olarak kapalıdır. $y = g^\sigma(x_0)$ başka bir nokta olsun; @lem:larn-open-orbit gereğince her nokta bu biçimdedir. $\tau \in \Gamma$ ise $g^\tau(y) = g^\sigma(g^\tau(x_0)) = y$'dir. Simetri gereğince $x_0$ ve $y$'nin sabitleyenleri eşittir. Son olarak, bir yerel difeomorfizma olduğundan $\Theta$, $0$ etrafındaki bir yuvar üzerinde birebirdir. Bu yuvardaki hiçbir $\tau \ne 0$ için $\Theta(\tau) = \Theta(0) = x_0$ değildir.
:::

::: lean lem:larn-stabilizer-discrete
:::

## $\mathbb{R}^n$'nin bütün ayrık alt grupları

::: proposition prop:larn-discrete-subgroups (Ayrık alt gruplar)
$\Gamma$, $\mathbb{R}^n$'nin ayrık bir alt grubu olsun. O zaman $0 \le d \le n$ olmak üzere, şu eşitliği sağlayan doğrusal bağımsız $v_1, \dots, v_d \in \Gamma$ vektörleri vardır:
$$ \Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_d . $$ {#eq:larn-lattice}
:::

::: lean prop:larn-discrete-subgroups
:::

$v_1, \dots, v_d$'ye $\Gamma$'nın bir tabanı deriz. $d = 0$ için bu, $\Gamma = \{0\}$ demektir. $d = n$ ise $\Gamma$, $\mathbb{R}^n$'de bir kafestir.

::: proof
Önce, sınırlı bir küme $\Gamma$'nın yalnızca sonlu sayıda elemanını içerir. Aksi hâlde farklı elemanlardan oluşan sonsuz bir dizi yakınsardı ve üyelerinin farkları, $\Gamma \setminus \{0\}$'ın istediğimiz kadar kısa elemanları olurdu.

$n$ üzerinden tümevarım kullanırız. $n = 0$ için ispatlanacak bir şey yoktur ve $\Gamma = \{0\}$ için $d = 0$ alırız. Aksi hâlde $v_1$, $\Gamma \setminus \{0\}$'ın en kısa bir vektörü olsun. Birinci adım gereğince vardır. O zaman $\Gamma \cap \mathbb{R}v_1 = \mathbb{Z}v_1$'dir: $cv_1 \in \Gamma$ ise, $\lvert c - m\rvert \le \frac12$ olan bir $m$ tam sayısıyla $mv_1$'i çıkarın. Sonuç $v_1$'den kısadır, dolayısıyla $0$'dır.

$\pi$, $\mathbb{R}^n$'nin, boyutu $n - 1$ olan $v_1^\perp$ tümleyeni üzerine ortogonal izdüşümü olsun. $\pi(\Gamma)$ grubunun ayrık olduğunu iddia ediyoruz. $\gamma \in \Gamma$ ile $w = \pi(\gamma) \ne 0$ olsun. O zaman $\gamma = w + cv_1$'dir ve $v_1$'in bir katını çıkardıktan sonra $\lvert c\rvert \le \frac12$ olur. $\gamma \ne 0$ yine $\Gamma$'dadır, dolayısıyla
$$ \lvert v_1\rvert^2 \le \lvert\gamma\rvert^2 = \lvert w\rvert^2 + c^2\lvert v_1\rvert^2 \le \lvert w\rvert^2 + \tfrac14\lvert v_1\rvert^2 . $$ {#eq:larn-projection}
Demek ki $\pi(\Gamma)$'daki bütün $w \ne 0$'lar için $\lvert w\rvert \ge \frac{\sqrt3}2\lvert v_1\rvert$'dir. Bu, iddiayı ispatlar.

Tümevarım varsayımı gereğince $\pi(\Gamma)$'nın bir $w_2, \dots, w_d$ tabanı vardır. $\pi(v_j) = w_j$ olan $v_j \in \Gamma$ seçin. $w_2, \dots, w_d$ bağımsız ve $\pi(v_1) = 0$ olduğundan $v_1, \dots, v_d$ vektörleri bağımsızdır. $\gamma \in \Gamma$ olsun. O zaman $m_j$ tam sayılarıyla $\pi(\gamma) = \sum_{j \ge 2}m_jw_j$'dir. Demek ki $\gamma - \sum_{j \ge 2}m_jv_j$, $\Gamma \cap \mathbb{R}v_1 = \mathbb{Z}v_1$'dedir.
:::

İzdüşümlü adım ispatın özüdür. Ayrık bir grubun, grubun hiçbir elemanını içermeyen bir yön boyunca izdüşümü ayrık olmayabilir. $\Gamma = \mathbb{Z}^2$ için $(\sqrt2, -1)$ boyunca birinci eksen üzerine izdüşüm $m_1 + m_2\sqrt2$'dir ve bu sayılar $\mathbb{R}$'de yoğundur. Bu, @prop:vff-kronecker önermesinin bir sonucudur.

$n = 1$ için önerme, $\mathbb{R}$'nin ayrık bir alt grubunun $\mathbb{Z}v$ olduğunu söyler. $\mathbb{R}$'nin öteki her alt grubu yoğundur. Bunu @exr:larn-lean alıştırmasında Lean ile ispatlarsınız.

Bir kafesin $v$ ve $v'$ iki tabanı, tersi de bir tam sayı matrisi olan bir $A$ tam sayı matrisiyle $v_j = \sum_iA_{ij}v'_i$ bağıntısıyla bağlıdır. Bu matrislerin grubu $\mathrm{GL}_n(\mathbb{Z})$'dir. Bunlar, determinantı $\pm1$ olan tam sayı matrisleridir (@fig:larn-lattice).

::: figure fig:larn-lattice {fig=c8-larn-lattice width=0.95}
(a) $\mathbb{R}^2$'de, tabanları $v_1 = (2, 0.4)$, $v_2 = (0.6, 1.6)$ ve $v_1$, $v_1 + v_2$ olan bir kafes. İki hücrenin alanı aynıdır: $2.96$. (b) Hücrenin karşılıklı kenarları yapıştırıldığında ortaya çıkan tor. Kenarlar iki kapalı eğri olur.
:::

## Manifold bir tor çarpı bir düzlemdir

$\varphi_1, \dots, \varphi_d$ açıları $2\pi$ modülünde olmak üzere $T^d = (\mathbb{R}/2\pi\mathbb{Z})^d$ olsun.

::: theorem thm:larn-tori (n değişmeli alanı olan manifoldlar)
$Y$, her noktada bağımsız olan $X_1, \dots, X_n$ tam değişmeli alanlarıyla, $n$ boyutlu bağlantılı bir manifold olsun. $v_1, \dots, v_d$, $\Gamma$'nın bir tabanı olsun ve $v_{d + 1}, \dots, v_n$ onu $\mathbb{R}^n$'nin bir tabanına tamamlasın. O zaman
$$ \Psi(\varphi, y) = g^{\tau(\varphi, y)}(x_0) , \qquad \tau(\varphi, y) = \sum_{j \le d}\frac{\varphi_j}{2\pi}v_j + \sum_{j > d}y_jv_j , $$ {#eq:larn-psi}
$T^d \times \mathbb{R}^{n - d}$'den $Y$'ye iyi tanımlı bir difeomorfizmadır. $(\varphi, y)$ koordinatlarında her $X_i$'nin bileşenleri sabittir. $Y$ ancak ve ancak $d = n$ ise kompakttır ve o zaman $Y$, $T^n$'ye difeomorftur.
:::

::: proof
$\varphi_j$'nin $2\pi$ kadar değişmesi $\tau$'yu $v_j \in \Gamma$ kadar değiştirir ve görüntü değişmez. Demek ki $\Psi$ iyi tanımlıdır. $\rho \colon \mathbb{R}^n \to T^d \times \mathbb{R}^{n - d}$, ilk $d$ koordinatı $2\pi$ modülünde alan dönüşüm, $L$ de $\mathbb{R}^n$'nin $(\varphi, y) \mapsto \tau(\varphi, y)$ doğrusal izomorfizması olsun. O zaman
$$ \Psi \circ \rho = \Theta \circ L . $$ {#eq:larn-psi-square}
Burada $\rho$ ve $\Theta \circ L$ yerel difeomorfizmalardır, dolayısıyla $\Psi$ pürüzsüzdür ve bir yerel difeomorfizmadır. $\Theta$ örten olduğundan örtendir. Birebirdir: $\Theta(L(z)) = \Theta(L(z'))$ ise $L(z - z') \in \Gamma$'dır. Demek ki $L(z - z')$, $v_1, \dots, v_d$'nin tam sayı katsayılı bir bileşimidir, yani $\rho(z) = \rho(z')$'dür. Birebir örten bir yerel difeomorfizma bir difeomorfizmadır.

@eq:larn-orbit-map gereğince $\mathbb{R}^n$ üzerindeki $e_i$ alanı $X_i$ ile $\Theta$-ilişkilidir. $L^{-1}$ doğrusal dönüşümü $e_i$'yi sabit bir alana götürür. $d < n$ ise $\mathbb{R}^{n - d}$ çarpanı kompakt değildir, dolayısıyla $Y$ kompakt değildir.
:::

::: lean thm:larn-tori
:::

$\Psi$'nin pürüzsüzlüğü için $\Theta$'nın bir yerel difeomorfizma olması önemlidir. $s \mapsto s^3$'ün gösterdiği gibi, birebir örten pürüzsüz bir dönüşümün tersi pürüzsüz olmayabilir.

::: example ex:larn-free-levels (Bir tor üzerinde ve uzayda serbest hareket)
$\mathbb{R}^n$'deki serbest parçacık için $p = \text{sabit}$ düzeyinde $\Gamma = \{0\}$ ve $d = 0$'dır. Parçacık $Q = T^n$ toru üzerinde hareket ediyorsa $p_i$ integralleri aynıdır. Ama şimdi $\Gamma = 2\pi\mathbb{Z}^n$'dir ve düzeyler torlardır. $Q = \mathbb{R} \times S^1$ için $d = 1$, yani bir silindir elde ederiz.
:::

::: check chk:larn-lattices
1. $\{m + n\sqrt2 \mid m, n \in \mathbb{Z}\}$, $\mathbb{R}$'nin ayrık bir alt grubu mudur? @prop:larn-discrete-subgroups onun hakkında ne der?
2. $\mathbb{R}^2$'de $(2, 0)$, $(0, 2)$ ve $(1, 1)$'in ürettiği $\Gamma$ grubunun bir tabanını bulun.
3. $S^2$ küresi kompakttır, bağlantılıdır ve boyutu 2'dir. @thm:larn-tori onun üzerindeki alanlar hakkında ne der?
:::
