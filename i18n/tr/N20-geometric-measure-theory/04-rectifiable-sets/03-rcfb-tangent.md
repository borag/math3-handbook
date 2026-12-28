---
title: Yaklaşık teğet düzlemler
source: content/N20-geometric-measure-theory/04-rectifiable-sets/03-rcfb-tangent.md
source_hash: "a2c295a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:rcfb-dense içindeki küme yoğundur, bu yüzden alışılmış anlamda bir teğet yoktur: her noktasının yakınında bütün yönlerde $E$'nin noktaları vardır. Ama yanlış yönlerdeki noktalar az uzunluk taşır. Ölçüye bakan ve gerisini göz ardı eden bir teğet düzleme ihtiyacımız var.

$x$'in bir komşuluğunu $\frac1r$ çarpanıyla büyüten $\eta_{x,r}(y) = \frac{y - x}{r}$ dönüşümünü hatırlayın. @prop:haus-scaling gereğince bir $E$ kümesi ve bir $\varphi \in C_c(\mathbb{R}^n)$ fonksiyonu şunu sağlar:
$$ \int_{\eta_{x,r}(E)} \varphi \, d\mathcal{H}^m = r^{-m} \int_E \varphi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m(y) . $$ {#eq:rcfb-blow-up}

::: definition def:rcfb-tangent-plane (Yaklaşık teğet düzlem)
$E \subset \mathbb{R}^n$ ölçülebilir olsun ve $x \in \mathbb{R}^n$, en az bir $R > 0$ için $\mathcal{H}^m(E \cap B(x, R)) < \infty$ olan bir nokta olsun. $E$'nin $x$ noktasındaki **yaklaşık teğet düzlem**i (approximate tangent plane), şu koşulu sağlayan $T \in \mathbf{G}(n, m)$ uzayıdır:
$$ \lim_{r \to 0} \ r^{-m} \int_E \varphi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m(y) = \int_T \varphi \, d\mathcal{H}^m \qquad \text{her fonksiyon için: } \varphi \in C_c(\mathbb{R}^n) , $$ {#eq:rcfb-tangent}
böyle bir $T$ varsa. $T = T_xE$ yazarız.
:::

Yani $\mathcal{H}^m \llcorner \eta_{x,r}(E)$ ölçüleri $r \to 0$ için $\mathcal{H}^m \llcorner T$ ölçüsüne zayıf yıldız yakınsar (@def:hcov-weak-star). Üç açıklama yararlıdır.

- Böyle en çok bir $T$ vardır, çünkü $T$ limit ölçünün desteğidir.
- $E$ bir sıfır kümesi kadar değişirse düzlem değişmez. $x$ noktasının $E$'de olması gerekmez.
- $T_xE$ varsa @prop:hcov-weak-limits şunu verir: $r^{-m} \mathcal{H}^m(E \cap \overline{B}(x, r)) \to \omega_m$. Yani $E$'nin $x$ noktasındaki yoğunluğu $1$'dir.

::: example ex:rcfb-corner (Bir köşe)
$E \subset \mathbb{R}^2$, başlangıcı $0$ olan, farklı yönlerde ve birbirine zıt olmayan iki ışından oluşsun. O zaman her $r$ için $\eta_{0,r}(E) = E$ olur, bu yüzden @eq:rcfb-tangent içindeki limit $E$ üzerindeki integraldir. Hiçbir doğru aynı integralleri vermez. Yani oradaki yoğunluk $1$ olduğu hâlde $E$'nin $0$ noktasında yaklaşık teğet doğrusu yoktur. Üçüncü açıklamanın karşıtı tek bir noktada yanlıştır.

Köşesi olan bir eğri için, yani $x$'te farklı teğet ışınlarla biten $C^1$ sınıfından iki yay için, limit iki teğet ışın üzerindeki integraldir. Bu, bir sonraki ispatın Adım 1'inin her bir yaya uygulanmasından çıkar. Eğrinin uç nokta olmayan diğer her noktasında teğet doğru vardır.
:::

::: theorem thm:rcfb-tangent (Teğet düzlemler hemen her yerde vardır)
$E \subset \mathbb{R}^n$, her kompakt $K$ kümesi için $\mathcal{H}^m(E \cap K) < \infty$ olan $m$-doğrultulabilir bir küme olsun.

1. $\mathcal{H}^m$'ye göre hemen her $x \in E$ noktasında $T_xE$ yaklaşık teğet düzlemi vardır ve $\Theta^m(\mathcal{H}^m \llcorner E, x) = 1$ olur.
2. $M$, $C^1$ sınıfından $m$ boyutlu bir altmanifold ise $\mathcal{H}^m$'ye göre hemen her $x \in E \cap M$ için $T_xE = T_xM$ olur.
:::

::: proof
*Adım 1: bir yüzey.* $G$, bir $U \subset T$ açık kümesi üzerinde $|D\varphi| \le 1$ koşulunu sağlayan bir $C^1$ fonksiyonu $\varphi \colon U \to T^\perp$ için bu fonksiyonun grafiği olsun. $g(u) = u + \varphi(u)$ ve $x = g(u_0)$ olsun. @cor:arco-change ve $u = u_0 + rv$ değişken değişimi gereğince $\psi \in C_c(\mathbb{R}^n)$ için şu elde edilir:
$$ r^{-m} \int_G \psi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m(y) = \int_{\frac{U - u_0}{r}} \psi \Big( \frac{g(u_0 + rv) - g(u_0)}{r} \Big) Jg(u_0 + rv) \, dv . $$
$B(0, R)$ dışında $\psi = 0$ ise $|v| \ge R$ için integrand $0$'dır, çünkü $|g(u) - g(u')| \ge |u - u'|$. $B(0, R)$ üzerinde integrand düzgün yakınsar. Böylece $r \to 0$ için şunu buluruz:
$$ r^{-m} \int_G \psi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m(y) \to \int_T \psi \big( Dg(u_0) v \big) Jg(u_0) \, dv = \int_{T_xG} \psi \, d\mathcal{H}^m . $$ {#eq:rcfb-smooth-blow-up}

*Adım 2: yüzeyden kümeye.* $M$, $C^1$ sınıfından bir altmanifold olsun. $M$, Adım 1'deki türden, sonlu ölçülü ve $M$ içinde göreli açık olan sayılabilir sayıda $G$ grafiğiyle örtülür. @cor:hcov-density-bounds gereğince $E \setminus G$ ve $G \setminus E$ kümelerinin yoğunluğu $E \cap G$'nin hemen her noktasında $0$'dır. Böyle bir $x$ noktasında, desteği $B(0, R)$ içinde olan $\psi$ için şu geçerlidir:
$$ r^{-m} \Big| \int_E \psi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m - \int_G \psi \Big( \frac{y - x}{r} \Big) d\mathcal{H}^m \Big| \le \sup |\psi| \; r^{-m} \mathcal{H}^m \big( (E \mathbin{\triangle} G) \cap B(x, Rr) \big) \to 0 . $$
Yani $E$'nin $x$ noktasındaki yaklaşık teğet düzlemi $T_xG = T_xM$ olur. Bu, madde 2'dir. Madde 1 buradan çıkar, çünkü $E$'nin hemen her noktası @thm:rcfb-c1 içindeki sayılabilir sayıda $M_i$'den birindedir.
:::

::: corollary cor:rcfb-locality (Teğet düzlemler yereldir)
$E$ ve $E'$, kompakt kümeler üzerinde sonlu ölçülü iki $m$-doğrultulabilir küme olsun. O zaman $\mathcal{H}^m$'ye göre hemen her $x \in E \cap E'$ için $T_xE = T_xE'$ olur.
:::

::: proof
$E \cap E'$ kümesinin hemen her noktası, $E$'ye ait $M_i$ altmanifoldlarından birindedir. Teoremin 2. maddesi gereğince $E \cap E' \cap M_i$ kümesinin hemen her noktasında her iki düzlem de $T_xM_i$'ye eşittir.
:::

@fig:rcfb-tangent, teoremin bir noktada ne söylediğini gösterir. Kümenin diğer parçaları resimden kaybolmaz ama uzunluktaki payları $0$'a gider.

::: figure fig:rcfb-tangent {fig=n20-rcfb-tangent width=0.95}
Bir eğri ve birçok küçük doğru parçası, üç $r$ yarıçapı için $B(x, r)$ diskinde görülüyor. Her disk aynı büyüklüğe gelecek şekilde büyütülmüştür. Eğri teğet doğrusuna yaklaşır ve doğru parçalarının uzunluktaki payı gitgide küçülür.
:::

Teorem, kompakt kümeler üzerinde sonlu ölçü gerektirir: $\mathbb{R}^2$ düzlemi, her yuvarda sonsuz uzunluğu olan $1$-doğrultulabilir bir küme içerir ve o zaman @eq:rcfb-tangent hiçbir noktada anlam taşımaz (@exr:rcfb-infinite). Ayrıca yaklaşık teğet, teğetten daha zayıftır. Hemen her $x \in E$ noktasında, normal yönde $x$'e yakın $E$ noktaları bulunabilir (@exr:rcfb-normal-cone).

::: check chk:rcfb-tangent
1. $E$, düzlemde bir $x$ noktası çıkarılmış bir doğru olsun. $T_xE$ nedir?
2. Bir doğru parçasının bir uç noktasında @eq:rcfb-tangent içindeki limit nedir?
3. @eq:rcfb-tangent içinde neden $\varphi = 1$ alamayız?
:::
