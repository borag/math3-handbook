---
title: "Eğrilik tensörü"
source: content/G8-riemannian-geometry/04-curvature/02-rcur-tensor.md
source_hash: "dfefcce9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(M, g)$, Levi-Civita koneksiyonu $\nabla$ olan bir Riemann manifoldu olsun.

::: definition def:rcur-tensor (Riemann eğrilik tensörü)
$\nabla$'nın eğriliğine $M$'nin **Riemann eğrilik tensörü** (Riemann curvature tensor) denir:
$$ R(X, Y) Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z . $$ {#eq:rcur-tensor}
Aynı harfi $R(X, Y, Z, W) = \langle R(X, Y) Z, W \rangle$ $4$-doğrusal formu için de kullanırız. Bunun bir haritadaki bileşenleri $R_{ijkl} = \langle R(\partial_i, \partial_j) \partial_k, \partial_l \rangle$'dir.
:::

$p$'deki değer yalnızca $p$'deki vektörlere bağlıdır (@def:lcc-curvature). Bir yerel izometri bir manifoldun Levi-Civita koneksiyonunu öbürününkine götürür, çünkü @thm:lcc-levi-civita böyle yalnız bir koneksiyon olduğunu söyler. Dolayısıyla eğrilik tensörlerini de birbirine götürür.

## Bir haritadaki bileşenler

$\Gamma_{l,ij} = \langle \nabla_{\partial_i} \partial_j, \partial_l \rangle = \frac{1}{2} (\partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij})$ olsun. $\partial_i$ alanları değişmelidir, dolayısıyla @eq:rcur-tensor içindeki parantez sıfırdır. Koneksiyon metriktir, dolayısıyla
$$ \langle \nabla_{\partial_i} \nabla_{\partial_j} \partial_k, \partial_l \rangle = \partial_i \Gamma_{l,jk} - \langle \nabla_{\partial_j} \partial_k, \nabla_{\partial_i} \partial_l \rangle = \partial_i \Gamma_{l,jk} - g^{mp} \, \Gamma_{m,jk} \Gamma_{p,il} . $$
$i$ ile $j$'nin yerini değiştirin ve çıkarın. $\partial_i \partial_j g_{kl}$ terimi götürülür ve şunu elde ederiz:
$$ R_{ijkl} = \tfrac{1}{2} \big( \partial_i \partial_k g_{jl} + \partial_j \partial_l g_{ik} - \partial_i \partial_l g_{jk} - \partial_j \partial_k g_{il} \big) + g^{mp} \big( \Gamma_{m,ik} \Gamma_{p,jl} - \Gamma_{m,jk} \Gamma_{p,il} \big) . $$ {#eq:rcur-chart}
$g_{ij} = \delta_{ij}$ ve $\partial_k g_{ij} = 0$ olan bir noktada $R_{1221}$ bileşeni, @eq:rcur-brioschi formülünün sağ tarafıdır. Demek ki $n = 2$ için $R_{1221}$ sayısı oradaki Gauss eğriliğidir.

::: pitfall pit:rcur-sign (İki işaret ve iki sıra)
Bazı kitaplar $-R(X, Y)Z$ kullanır, bazıları da burada $R_{ijlk}$ olan şey için $R_{ijkl}$ yazar. Her formülü birim küre üzerinde test edin. Bizim kuralımızda orada ortonormal $X$, $Y$ için $\langle R(X, Y)Y, X \rangle = +1$'dir (@eq:lcc-sphere-curvature).
:::

## Simetriler

::: proposition prop:rcur-symmetries (Eğrilik tensörünün simetrileri)
Bir noktadaki bütün $X, Y, Z, W$ vektörleri için:

1. $R(X, Y, Z, W) = -R(Y, X, Z, W)$ ve $R(X, Y, Z, W) = -R(X, Y, W, Z)$;
2. $R(X, Y) Z + R(Y, Z) X + R(Z, X) Y = 0$;
3. $R(X, Y, Z, W) = R(Z, W, X, Y)$.
:::

::: proof
1\. maddenin birinci kısmı @eq:rcur-tensor tanımından açıktır. İkinci kısım için ortonormal bir çatı alın. Koneksiyon metriktir, dolayısıyla $\omega$ matrisi @prop:lcc-metric gereğince çarpık simetriktir. Eğrilik matrisi $\Omega = d\omega + \omega \wedge \omega$'dır (@thm:lcc-structure) ve
$$ \Omega^j_i = d\omega^j_i + \omega^j_k \wedge \omega^k_i = -d\omega^i_j + \omega^k_j \wedge \omega^i_k = -\big( d\omega^i_j + \omega^i_k \wedge \omega^k_j \big) = -\Omega^i_j . $$

2 için, iki taraf da tensör olduğundan, koordinat alanlarını almak yeter. Üç terimin toplamı şudur:
$$ \nabla_i (\nabla_j \partial_k - \nabla_k \partial_j) + \nabla_j (\nabla_k \partial_i - \nabla_i \partial_k) + \nabla_k (\nabla_i \partial_j - \nabla_j \partial_i) , $$
burada $\nabla_i = \nabla_{\partial_i}$'dir. $\nabla$ burulmasız olduğundan her parantez $0$'dır.

3 için @eq:rcur-chart formülüne bakın. $i$ ile $k$'nin ve $j$ ile $l$'nin yerini değiştirin. İkinci türevlerin ilk ikisi yerinde kalır, son ikisi yer değiştirir ve $\Gamma_{m,ij} = \Gamma_{m,ji}$ ve $g^{mp} = g^{pm}$ olduğundan sembollerin iki çarpımı da aynı kalır.
:::

2\. madde, iki **Bianchi özdeşlikleri**nin (Bianchi identities) birincisidir. İkincisi @thm:rcur-bianchi teoremidir. 3\. madde, 1 ve 2'den cebirle de çıkar (@exr:rcur-pair-symmetry). Artık @eq:rcur-count ile karşılaştırabiliriz. $V$, $n$ boyutlu bir gerçek vektör uzayı olsun ve $\mathcal{R}(V)$, $V$ üzerinde 1, 2 ve 3 özelliklerini taşıyan $4$-doğrusal formların uzayı olsun.

::: proposition prop:rcur-dimension (Bileşenlerin sayısı)
$\mathcal{R}(V)$'nin boyutu $\frac{1}{12} n^2(n^2 - 1)$'dir.
:::

::: proof
1 ve 3 gereğince böyle bir form, boyutu $N = \frac{1}{2} n(n-1)$ olan $\Lambda^2 V$ uzayı üzerinde simetrik bir çift doğrusal formdur. Bu formların $S$ uzayının boyutu $\frac{1}{2} N(N+1)$'dir. $T \in S$ için şöyle olsun:
$$ b(T)(x, y, z, w) = T(x, y, z, w) + T(y, z, x, w) + T(z, x, y, w) . $$
Bu form $x, y, z$'ye göre çarpık simetriktir. $z, w$'ye göre de çarpık simetriktir: $z = w$ için birinci terim $0$'dır ve öbür ikisi 3 ve 1 gereğince birbirini götürür. Demek ki $b$, $S$'yi $\Lambda^4 V^*$'ye götürür. $T$, $\Lambda^4 V^*$'de ise $T \in S$ ve $b(T) = 3T$'dir, dolayısıyla $b$ örtendir. Çekirdeği $\mathcal{R}(V)$'dir ve $\frac{1}{2} N(N+1) - \binom{n}{4} = \frac{1}{12} n^2(n^2-1)$'dir.
:::

## Düz metrikler

::: theorem thm:rcur-flat (Düz metrikler)
$M$'nin eğrilik tensörü ancak ve ancak $M$'nin her noktasının $\mathbb{R}^n$'nin bir açık kümesine izometrik olan bir komşuluğu varsa sıfırdır.
:::

::: proof
$\delta_{ij}$ sabit fonksiyonlarının türevleri sıfırdır, dolayısıyla $\mathbb{R}^n$ için $R = 0$'dır ve yerel izometriler $R$'yi korur.

$R = 0$ ve $p \in M$ olsun. @thm:lcc-flat gereğince $p$'nin bir komşuluğu üzerinde paralel bir çatı vardır. Çatının sabit bir değişimiyle onu $p$'de ortonormal yapabiliriz. $\nabla$ metrik ve $\nabla e_i = 0$ olduğundan $\langle e_i, e_j \rangle$ fonksiyonları bağlantılı bir komşuluk üzerinde sabittir. Dolayısıyla çatı bu komşuluk üzerinde ortonormaldir. Koneksiyon formları $0$'dır. @eq:lcc-cartan-first gereğince dual formlar için $d\theta^i = 0$'dır. $p$'nin, bir haritanın bir yuvar üzerine götürdüğü bir $U$ komşuluğu üzerinde kapalı $1$-formlar tamdır (@thm:drc-poincare-lemma), dolayısıyla $x^1, \dots, x^n$ fonksiyonlarıyla $\theta^i = dx^i$'dir. $dx^i$ diferansiyelleri $p$'de bağımsızdır. Demek ki $x = (x^1, \dots, x^n)$, daha küçük bir komşuluktan $\mathbb{R}^n$'nin bir açık kümesi üzerine bir difeomorfizmadır ve $g = \sum_i (\theta^i)^2 = \sum_i (dx^i)^2$'dir.
:::

Teorem yereldir. Kısım 1.5'in düz simitleri için $R = 0$'dır ve bunlar kompakttır, dolayısıyla $\mathbb{R}^n$'ye izometrik değildirler.

## Küçük bir ilmek boyunca taşıma

$p$ çevresinde bir harita alın ve kenarları $s \, \partial_1$ ve $t \, \partial_2$ olan karenin çevresini, önce $\partial_1$ boyunca giderek, dolaşın. @exr:lcc-small-square gereğince onun çevresinde taşıma $P_{s,t} = 1 - st \, R(\partial_1, \partial_2) + {}$ $(s, t)$'ye göre $3$\. mertebeden terimlerdir. Demek ki $-R(\partial_1, \partial_2) w$, $\frac{1}{st} (P_{s,t} w - w)$'nin limitidir. @fig:rcur-loop bunu birim küre üzerinde, enlem ve boylam koordinatlarında $s = t = h$ ile gösteriyor.

::: figure fig:rcur-loop {fig=g8-rcur-loop width=1.0}
Birim küre üzerinde küçük bir karenin çevresinde taşıma. (a) $w$ vektörü karenin çevresini dolaşır ve bir açı kadar dönmüş olarak, $P w$ olarak (vurgu rengiyle) geri gelir. (b) Koordinatlarda kenarı $h$ olan kareler için $\frac{1}{h^2}(Pw - w)$ ile $-R(\partial_1, \partial_2)w$ arasındaki farkın uzunluğu. Bu, $h$ ile orantılı olarak $0$'a yakınsar.
:::

::: check chk:rcur-tensor
1. $R_{1212}$, $R_{1221}$, $R_{1122}$, $R_{1123}$ bileşenlerinden hangileri her Riemann manifoldu üzerinde $0$'dır?
2. $n = 3$ olsun. $R$'nin, öbürlerinin hepsini belirleyen altı bileşenini söyleyin.
3. $\mathbb{R}^3$'te tepesi çıkarılmış bir koni düzdür. Düzlemin bir açık kümesine izometrik midir?
:::
