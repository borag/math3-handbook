---
title: "Cartan involüsyonları"
source: content/G12-lie-groups/11-noncompact-groups/02-ncss-involution.md
source_hash: "3ac210f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek bir matris, çarpık simetrik bir kısımla simetrik bir kısmın toplamıdır. $\theta X = -X^T$ dönüşümü birinci kısım üzerinde $1$, ikincisi üzerinde $-1$'dir ve $\mathfrak{sl}(n, \mathbb{R})$'nin bir otomorfizmasıdır. Her yarı basit $\mathfrak{g}$ cebiri üzerinde böyle bir dönüşüm arıyoruz. “Simetrik” sözcüğünün ne demek olduğunu Killing formu söyler.

::: definition def:ncss-cartan-involution (Cartan involüsyonu)
$\mathfrak{g}$'nin, $\theta^2 = 1$ olan ve
$$ \kappa_\theta(X, Y) = -\kappa(X, \theta Y) $$ {#eq:ncss-kappa-theta}
simetrik formunu pozitif tanımlı yapan bir $\theta$ otomorfizmasına $\mathfrak{g}$'nin bir **Cartan involüsyonu** (Cartan involution) denir. Özuzayları $\mathfrak{k} = \{X : \theta X = X\}$ ve $\mathfrak{p} = \{X : \theta X = -X\}$'tir.
:::

::: lean def:ncss-cartan-involution
:::

$\kappa_\theta$ formu simetriktir, çünkü otomorfizmalar $\kappa$'yı korur (@prop:kill-iso). Birim dönüşüm ancak ve ancak $\kappa$ negatif tanımlı ise bir Cartan involüsyonudur. O zaman $\mathfrak{p} = 0$'dır. @thm:lhaa-compact-algebra gereğince bu, kompakt bir Lie cebiri durumudur.

::: lemma lem:ncss-brackets (İki kısım) {lean="none: the proof is long and is left to a later pass"}
$\theta$, $\mathfrak{g}$'nin bir Cartan involüsyonu olsun.

1. $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$'dir ve $[\mathfrak{k}, \mathfrak{k}] \subseteq \mathfrak{k}$, $[\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p}$ ve $[\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k}$ geçerlidir.
2. $\kappa$, $\mathfrak{k}$ üzerinde negatif tanımlı ve $\mathfrak{p}$ üzerinde pozitif tanımlıdır ve $\kappa(\mathfrak{k}, \mathfrak{p}) = 0$'dır.
3. $\operatorname{ad} X$'in $\kappa_\theta$'ya göre devriği $-\operatorname{ad}\theta X$'tir. Demek ki $\operatorname{ad} X$, $X \in \mathfrak{k}$ için çarpık simetrik, $X \in \mathfrak{p}$ için simetriktir.
4. $\theta$, $\mathfrak{g}$'nin her basit idealini korur ve bir ideal üzerinde ancak ve ancak bu ideal kompakt ise $1$'dir.
:::

::: proof
1\. $X = \frac12(X + \theta X) + \frac12(X - \theta X)$ yazın. Parantezler $\theta[X, Y] = [\theta X, \theta Y]$'den çıkar.

2\. $\mathfrak{k}$ üzerinde $\kappa = -\kappa_\theta$, $\mathfrak{p}$ üzerinde $\kappa = \kappa_\theta$'dır. $X \in \mathfrak{k}$ ve $Y \in \mathfrak{p}$ için $\kappa(X, Y) = \kappa(\theta X, \theta Y) = -\kappa(X, Y)$ sayısı $0$'dır.

3\. $\kappa$'nın değişmezliğinden $\kappa_\theta([X, Y], Z) = -\kappa([X, Y], \theta Z) = \kappa(Y, [X, \theta Z]) = \kappa(Y, \theta[\theta X, Z]) = \kappa_\theta(Y, -[\theta X, Z])$ elde ederiz.

4\. $\mathfrak{s}$ bir basit ideal olsun. O zaman $\theta\mathfrak{s}$ bir basit idealdir. $\mathfrak{s}$'ye eşit değilse $\kappa(\mathfrak{s}, \theta\mathfrak{s}) = 0$'dır (@thm:kill-simple-ideals), dolayısıyla $\mathfrak{s}$ üzerinde $\kappa_\theta = 0$'dır; bu bir çelişkidir. $\mathfrak{s}$ üzerinde $\theta = 1$ ise $\kappa$ orada negatif tanımlıdır. Tersine, $\kappa$, $\mathfrak{s}$ üzerinde negatif tanımlı olsun. Madde 2 gereğince $\mathfrak{s}$'deki hiçbir $X \ne 0$ için $\theta X = -X$ değildir, dolayısıyla $\mathfrak{s}$ üzerinde $\theta = 1$'dir.
:::

Matrisler için $\theta$'nın bir formülü vardır.

::: proposition prop:ncss-star (Matris cebirleri) {lean="none: the proof is long and is left to a later pass"}
$\mathfrak{g} \ne 0$, merkezi $0$ olan ve her $X$ ile birlikte $X^*$'ı da içeren, karmaşık $n \times n$ matrislerden oluşan gerçek bir Lie cebiri olsun. O zaman $\mathfrak{g}$ yarı basittir ve $\theta X = -X^*$ bir Cartan involüsyonudur.
:::

::: proof
$-[X, Y]^* = [X^*, Y^*]$ olduğundan $\theta$ dönüşümü $\mathfrak{g}$'nin bir otomorfizmasıdır. $\mathfrak{g}$ üzerinde $\langle X, Y \rangle = \operatorname{Re}\operatorname{tr}(XY^*)$ iç çarpımını kullanın. O zaman $\langle [X, Y], Z \rangle = \operatorname{Re}\operatorname{tr}(XYZ^* - YXZ^*) = \langle Y, [X^*, Z] \rangle$'dir, dolayısıyla $\operatorname{ad} X^*$, $\operatorname{ad} X$'in devriğidir. Demek ki $-\kappa(X, \theta X) = \operatorname{tr}(\operatorname{ad} X\,(\operatorname{ad} X)^T)$, $\operatorname{ad} X$'in bir ortonormal tabandaki elemanlarının karelerinin toplamıdır. $X$, $0$ olan merkezin içinde olmadıkça pozitiftir. Demek ki $\kappa$ dejenere değildir, $\mathfrak{g}$ yarı basittir (@thm:kill-cartan-semisimple) ve $\kappa_\theta$ pozitif tanımlıdır.
:::

::: example ex:ncss-involutions (İki involüsyon)
1. $\mathfrak{sl}(2, \mathbb{R})$'de $X = \begin{pmatrix} x & y + z \\ y - z & -x \end{pmatrix}$ yazın. @prop:kill-sl-n gereğince
$$ \kappa(X, X) = 4\operatorname{tr}(X^2) = 8(x^2 + y^2 - z^2) . $$ {#eq:ncss-kappa-sl2}
Burada $\mathfrak{k}$, $z$ eksenidir ve $\mathfrak{p}$, $z = 0$ düzlemidir (@fig:ncss-involution). $\kappa = 0$ konisinin içindeki başka her doğru, $\kappa$'ya göre ortogonal düzlemiyle birlikte, başka bir Cartan involüsyonuna aittir.
2. $\mathfrak{sl}(n, \mathbb{C})$ karmaşık cebiri aynı zamanda gerçek bir cebirdir. Orada $\mathfrak{k} = \mathfrak{su}(n)$'dir ve $\mathfrak{p} = i\,\mathfrak{su}(n)$, izi $0$ olan Hermitsel matrislerin uzayıdır.
:::

::: figure fig:ncss-involution {fig=g12-ncss-involution width=0.62}
$\mathfrak{sl}(2, \mathbb{R})$ cebiri, @eq:ncss-kappa-sl2 koordinatlarında, $\kappa(X, X) = 0$ konisiyle birlikte. $\mathfrak{k}$ doğrusu koninin içinde, $\kappa < 0$ olan yerdedir. $\mathfrak{p}$ düzlemi koniyle yalnızca $0$'da kesişir.
:::

## Varlık {#sec:ncss-existence}

$\mathfrak{g}$'nin karmaşıklaştırmasının bir [[compact-real-form|kompakt gerçek formu]] vardır (@thm:ccls-compact-form). Bu formu $\mathfrak{g}$'ye uyana kadar döndürüyoruz.

::: theorem thm:ncss-exists (Cartan involüsyonları vardır) {lean="none: the proof needs the compact real form of a complex Lie algebra, which this library has not stated yet"}
Her gerçek yarı basit $\mathfrak{g} \ne 0$ Lie cebirinin bir Cartan involüsyonu vardır.
:::

*Plan:* $\mathfrak{g}$ ve kompakt form, $\mathfrak{g}_{\mathbb{C}}$'nin iki eşlenik almasını, $\sigma$ ve $\tau$'yu verir. Bunlar değişmeliyse $\tau$, $\mathfrak{g}$'yi korur ve aranan involüsyondur. Değilse çarpımları olan $N = \sigma\tau$ kendi tersi değildir. $N$ öz-eşleniktir ve $N^2$'nin bir kökü $\tau$'yu onarır.

::: proof
*İki eşlenik alma.* $\mathfrak{l} = \mathfrak{g}_{\mathbb{C}}$ olsun. Killing formu, $\kappa$'nın karmaşık bilineer genişlemesidir ve onun için de $\kappa$ yazıyoruz. Dejenere değildir, dolayısıyla $\mathfrak{l}$ yarı basittir. $X, Y \in \mathfrak{g}$ için $\sigma(X + iY) = X - iY$ olsun. @thm:ccls-compact-form gereğince, $\mathfrak{l} = \mathfrak{u} \oplus i\mathfrak{u}$ olan ve üzerinde $\kappa$'nın negatif tanımlı olduğu gerçek bir $\mathfrak{u}$ alt cebiri vardır. $U, V \in \mathfrak{u}$ için $\tau(U + iV) = U - iV$ olsun. İki dönüşüm de eşlenik doğrusaldır, parantezleri korur ve kareleri $1$'dir. $\omega$ bunlardan biriyse $\operatorname{ad}\omega x = \omega\operatorname{ad} x\,\omega$'dır, dolayısıyla $\kappa(\omega x, \omega y) = \overline{\kappa(x, y)}$'dir. $\langle x, y \rangle = -\kappa(x, \tau y)$ formu Hermitseldir ve $\langle U + iV, U + iV \rangle = -\kappa(U, U) - \kappa(V, V)$'dir. Demek ki pozitif tanımlıdır.

*$N$ operatörü.* $N = \sigma\tau$ dönüşümü $\mathfrak{l}$'nin karmaşık doğrusal bir otomorfizmasıdır ve $N^{-1} = \tau\sigma$'dır. Öz-eşleniktir: $\langle Nx, y \rangle = -\kappa(Nx, \tau y) = -\kappa(x, \tau\sigma\tau y) = \langle x, Ny \rangle$. Demek ki $\mathfrak{l}$'nin, $Nx_i = \lambda_ix_i$ ve gerçek $\lambda_i \ne 0$ olan bir $x_1, \dots, x_m$ tabanı vardır. $t \in \mathbb{R}$ için $P^t$, $P^tx_i = |\lambda_i|^{2t}x_i$ olan doğrusal dönüşüm olsun. O zaman $P^sP^t = P^{s + t}$, $P^1 = N^2$'dir ve $P^t$, $N$ ile değişmelidir.

*$P^t$ bir otomorfizmadır.* $[x_i, x_j] = \sum_k c_{ijk}x_k$ olsun. $N$'yi uygulayın: $c_{ijk} \ne 0$ ise $\lambda_i\lambda_j = \lambda_k$'dir. Demek ki $|\lambda_i|^{2t}|\lambda_j|^{2t} = |\lambda_k|^{2t}$ ve $P^t[x_i, x_j] = [P^tx_i, P^tx_j]$'dir.

*$\sigma$ ve $\tau$ ile eşleme.* $\tau N\tau = \tau\sigma = N^{-1}$ ve $\sigma N\sigma = \tau\sigma = N^{-1}$'dir. Demek ki $\tau$ ve $\sigma$, $N^2$'nin $\mu > 0$ sayısına ait özuzayını $\mu^{-1}$'e ait olana götürür. Dolayısıyla $\tau P^t\tau = P^{-t}$ ve $\sigma P^t\sigma = P^{-t}$'dir.

*Onarılmış eşlenik alma.* $\tau' = P^{1/4}\tau P^{-1/4}$ olsun. Bu, $P^{1/4}\mathfrak{u}$ kompakt gerçek formuna ait eşlenik almadır. $\tau P^{-1/4} = P^{1/4}\tau$ olduğundan $\tau' = P^{1/2}\tau$ elde ederiz. Bu yüzden $\sigma\tau' = \sigma P^{1/2}\tau = P^{-1/2}N$ ve $\tau'\sigma = P^{1/2}\tau\sigma = P^{1/2}N^{-1}$'dir. İkisi eşittir, çünkü $N^2 = P$'dir. Demek ki $\tau'$, $\sigma$ ile değişmelidir ve $\mathfrak{g} = \{x : \sigma x = x\}$'i korur. $\theta$, $\tau'$'nün $\mathfrak{g}$'ye kısıtlanışı olsun; bu, $\theta^2 = 1$ olan bir otomorfizmadır. $\mathfrak{g}$'deki $X \ne 0$ için $y = P^{-1/4}X$ olsun. O zaman $-\kappa(X, \theta X) = -\kappa(P^{1/4}y, P^{1/4}\tau y) = \langle y, y \rangle > 0$'dır.
:::

## Teklik {#sec:ncss-uniqueness}

Aynı hüner, bu kez $\mathfrak{g}$'nin içinde, iki Cartan involüsyonunu karşılaştırır.

::: theorem thm:ncss-conjugate (Cartan involüsyonları eşleniktir) {lean="none: the proof is long and is left to a later pass"}
$\theta$ ve $\theta'$, $\mathfrak{g}$'nin Cartan involüsyonları olsun. $\varphi = e^{\operatorname{ad} X}$ için $\theta' = \varphi\theta\varphi^{-1}$ olan bir $X \in \mathfrak{g}$ vardır.
:::

::: proof
*Operatör.* $N = \theta'\theta$ olsun, dolayısıyla $N^{-1} = \theta\theta'$'dür. Yukarıdaki gibi $\kappa_\theta(NY, Z) = -\kappa(Y, \theta\theta'\theta Z) = \kappa_\theta(Y, NZ)$'dir. Demek ki $N$'nin, $\mathfrak{g}$'de özvektörlerden oluşan bir tabanı vardır ve yukarıdaki gibi, $\mathfrak{g}$'nin $P^1 = N^2$ olan $P^t$ otomorfizmalarını elde ederiz. $P^t$'nin $t = 0$'daki $D$ türevi bir türetmedir, dolayısıyla $Z \in \mathfrak{g}$ ile $D = \operatorname{ad} Z$ (@thm:kill-derivations-inner) ve $P^t = e^{t\operatorname{ad} Z}$'dir. $X = \frac14Z$ ve $\varphi = P^{1/4} = e^{\operatorname{ad} X}$ olsun.

*Değişmeli involüsyonlar.* $\theta$ ve $\theta'$'nün ikisi de eşlemeyle $N$'yi $N^{-1}$'e, dolayısıyla $P^t$'yi $P^{-t}$'ye götürür. Demek ki $\theta'' = \varphi\theta\varphi^{-1} = P^{1/2}\theta$'dır. Şimdi $\theta'\theta'' = P^{-1/2}N$ ve $\theta''\theta' = P^{1/2}N^{-1}$ eşittir. Demek ki $\theta''$ ve $\theta'$ değişmelidir ve ikisi de Cartan involüsyonudur.

*Bunlar eşittir.* Değilse, üzerinde birinin $1$, ötekinin $-1$ olduğu bir $Y \ne 0$ vektörü vardır. Birincisi $\kappa(Y, Y) < 0$, ikincisi $\kappa(Y, Y) > 0$ olduğunu söyler. Bu bir çelişkidir, dolayısıyla $\theta' = \theta''$'dür.
:::

Demek ki $\dim\mathfrak{k}$ ve $\dim\mathfrak{p}$ sayıları yalnızca $\mathfrak{g}$'ye bağlıdır ve @lem:ncss-brackets gereğince $\kappa$'nın imzasıdır.

::: corollary cor:ncss-compact-forms (Kompakt gerçek formlar eşleniktir) {lean="none: the proof needs the conjugacy of Cartan involutions, which this library has not stated yet"}
$\mathfrak{u}_1$ ve $\mathfrak{u}_2$, karmaşık yarı basit bir $\mathfrak{l} \ne 0$ Lie cebirinin kompakt gerçek formları olsun. $e^{\operatorname{ad} x}\mathfrak{u}_1 = \mathfrak{u}_2$ olan bir $x \in \mathfrak{l}$ vardır.
:::

::: proof
$\mathfrak{l}_{\mathbb{R}}$, gerçek bir Lie cebiri olarak $\mathfrak{l}$ olsun. Karmaşık doğrusal bir dönüşümün $\mathbb{R}$ üzerindeki izi, $\mathbb{C}$ üzerindeki izinin gerçek kısmının iki katıdır. Demek ki $\mathfrak{l}_{\mathbb{R}}$'nin Killing formu $2\operatorname{Re}\kappa$'dır. Dejenere değildir. $\mathfrak{u}_j$ cebiri kompakttır ve merkezi $0$'dır, dolayısıyla $\kappa$ onun üzerinde negatif tanımlıdır (@thm:lhaa-compact-algebra). $\tau_j$, $\mathfrak{l}$'nin $\mathfrak{u}_j$'ye ait eşlenik alması olsun. $\mathfrak{l}_{\mathbb{R}}$'nin, $\tau_j^2 = 1$ olan bir otomorfizmasıdır ve @thm:ncss-exists teoreminin ispatındaki gibi, $x \ne 0$ için $-2\operatorname{Re}\kappa(x, \tau_jx) > 0$'dır. Demek ki $\tau_1$ ve $\tau_2$, $\mathfrak{l}_{\mathbb{R}}$'nin Cartan involüsyonlarıdır. @thm:ncss-conjugate gereğince $\varphi = e^{\operatorname{ad} x}$ ile $\tau_2 = \varphi\tau_1\varphi^{-1}$'dir ve $\tau_2$'nin sabit noktalarının kümesi olan $\mathfrak{u}_2$, $\varphi\mathfrak{u}_1$'dir.
:::

::: check chk:ncss-involution
1. $\mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$ için $\mathfrak{k}$ ve $\mathfrak{p}$'yi bulun.
2. $D = \operatorname{diag}(1, -1)$ ile $X \mapsto DXD$'nin $\mathfrak{sl}(2, \mathbb{R})$'nin bir involüsyonu olduğunu, ama bir Cartan involüsyonu olmadığını gösterin.
:::
