---
title: "Bir grup üzerinde Fourier dönüşümü"
source: content/N8-fourier-analysis/10-pontryagin-duality/04-pont-fourier.md
source_hash: "48b6d8e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:pont-fourier ($G$ üzerinde Fourier dönüşümü)
$G$, $dx$ Haar ölçüsüyle bir LCA grubu ve $f \in L^1(G)$ olsun. **LCA grupları üzerinde Fourier dönüşümü** (Fourier transform on LCA groups), $f$'yi şu fonksiyona gönderir:
$$ \hat f(\chi) = \int_G f(x) \, \overline{\chi(x)} \, dx , \qquad \chi \in \hat G . $$ {#eq:pont-fourier}
:::

::: lean def:pont-fourier
:::

@thm:pont-dual-examples teoreminin koordinatlarıyla bu, Kısım 10.1'deki tablonun son sütunudur. Koordinatı $\xi$ ya da $n$ olan karakterdeki değer için $\hat f(\xi)$ ya da $\hat f(n)$ yazarız. @prop:pont-gelfand gereğince $\hat f(\chi) = \varphi_\chi(f)$'dir. Demek ki $f \mapsto \hat f$, $L^1(G)$'nin [[gelfand-transform|Gelfand dönüşümüdür]] (@def:gelf-transform) ve cebirsel özellikleri her grup için geçerlidir:
$$ \widehat{f * g} = \hat f \, \hat g , \qquad \widehat{\tau_h f}(\chi) = \overline{\chi(h)} \, \hat f(\chi) , \qquad \widehat{\psi f}(\chi) = \hat f(\chi \overline{\psi}) , \qquad \widehat{f^*} = \overline{\hat f} , $$ {#eq:pont-rules}
burada $\psi \in \hat G$ ve $f^*(x) = \overline{f(-x)}$'tir. Birincisi @eq:pont-multiplicative eşitliğidir, öbürleri ise tanımdan ve ölçünün değişmezliğinden çıkar.

::: proposition prop:pont-riemann-lebesgue ($G$ üzerinde Riemann-Lebesgue lemması) {lean="none: this library has only the bound by the norm of `f`, not that the transform vanishes at infinity"}
$f \in L^1(G)$ olsun. O zaman $\hat f$, $\hat G$ üzerinde süreklidir, $|\hat f| \le \lVert f \rVert_1$'dir ve $\hat f$ sonsuzda $0$'a yakınsar: her $\varepsilon > 0$ için $\{ \chi : |\hat f(\chi)| \ge \varepsilon \}$ kümesi kompakttır.
:::

::: proof
Sınır $|\chi| = 1$ olduğundan geçerlidir, süreklilik ise @prop:pont-gelfand önermesinin 2. maddesidir. $D = \hat G \cup \{0\}$, 3. maddenin ispatındaki zayıf-yıldız kompakt küme olsun. Bu küme üzerinde $\varphi \mapsto \varphi(f)$ süreklidir ve $\varphi = 0$'daki değeri $0$'dır. Demek ki $\{\varphi \in D : |\varphi(f)| \ge \varepsilon\}$, $D$'de kapalıdır, dolayısıyla kompakttır ve $\hat G$'nin içindedir.
:::

$\mathbb{R}^n$ ve $\mathbb{T}$ üzerinde bu, Bölüm 5 ve 1'in lemmasıdır; burada pürüzsüz fonksiyonlar kullanılmadan ispatlandı. $\mathbb{Z}$ üzerinde, $\hat{\mathbb{Z}}$ kompakt olduğundan, yalnızca $\hat f$'nin sürekli olduğunu söyler.

$\hat f$ dönüşümleri, sonsuzda $0$'a yakınsayan sürekli fonksiyonların $C_0(\hat G)$ uzayının bir alt cebirini oluşturur. @eq:pont-rules gereğince bu alt cebir, $\hat f$ ile birlikte $\overline{\hat f}$'yi de içerir. $\hat G$'nin noktalarını ayırır ve hiçbir $\chi$ ortak bir sıfır değildir. Demek ki, sabitler eklenerek $D$ üzerinde uygulanan Stone-Weierstrass teoremi (@lem:gelf-complex-sw) gereğince, dönüşümler $C_0(\hat G)$'de yoğundur.

## Kompakt ve ayrık gruplar

::: theorem thm:pont-compact-discrete (Kompakt ve ayrık gruplar)
$G$ bir LCA grubu olsun.

1. $G$ kompakt ise $\hat G$ ayrıktır.
2. $G$ ayrık ise $\hat G$ kompakttır.
:::

::: proof
1. @eq:pont-neighbourhood içinde $K = G$ ve $\varepsilon = 1$ alın. $\chi \in W(G, 1)$ için $\chi(G)$ görüntüsü, çemberin, $\operatorname{Re} z > \frac12$ yarı düzleminde bulunan bir alt grubudur. $0 < |\alpha| < \frac{\pi}{3}$ olan bir $e^{i\alpha} \ne 1$ içerseydi, bir $e^{im\alpha}$ kuvveti için $\frac{\pi}{3} \le |m\alpha| \le \frac{2\pi}{3}$ olurdu ve bu kuvvet yarı düzlemin dışında kalırdı. Demek ki $W(G, 1) = \{1\}$'dir. O hâlde $1$, $\hat G$'nin açık bir noktasıdır ve öteleme gereğince her nokta açıktır.
2. Ayrık bir grubun kompakt alt kümeleri sonludur, dolayısıyla $\hat G$'nin topolojisi noktasal yakınsaklığın topolojisidir. $\hat G$, $\mathbb{T}^G$ çarpımında, bütün $x, y$'ler için $\chi(x + y) = \chi(x) \chi(y)$ olan $\chi$ dönüşümlerinin alt uzayıdır. Bu koşullar kapalıdır ve $\mathbb{T}^G$, Tychonoff teoremi (@thm:tych-tychonoff) gereğince kompakttır.
:::

::: lean thm:pont-compact-discrete
:::

Kompakt bir grup üzerinde karakterler ortogonaldir. Haar ölçüsünün toplam kütlesi $1$ olsun. $\chi \ne 1$ ise $\chi(h) \ne 1$ olan bir $h$ seçin. Değişmezlik gereğince $\int \chi(x) \, dx = \chi(h) \int \chi(x) \, dx$'tir, dolayısıyla şu geçerlidir:
$$ \int_G \chi(x) \, \overline{\psi(x)} \, dx = \begin{cases} 1 , & \chi = \psi , \\ 0 , & \chi \ne \psi . \end{cases} $$ {#eq:pont-orthogonal}
Bu, $\mathbb{T}$ üzerindeki $e_n$ ortonormal sistemini ve @thm:fagr-orthogonality teoreminin ortogonallik bağıntılarını verir.

## Çarpımlar

::: proposition prop:pont-dual-product (Bir çarpımın duali) {lean="none: Mathlib has no dual of a product of locally compact abelian groups"}
$G$ ve $H$ LCA grupları olsun. $\chi \in \hat G$ ve $\psi \in \hat H$ için $(\chi \otimes \psi)(x, y) = \chi(x) \psi(y)$ olsun. O zaman $(\chi, \psi) \mapsto \chi \otimes \psi$, topolojik grupların bir $\hat G \times \hat H \cong \widehat{G \times H}$ izomorfizmasıdır.
:::

::: proof
Dönüşüm bir homomorfizmadır. $G \times H$'nin bir $\omega$ karakteri $\omega(x, y) = \omega(x, 0) \, \omega(0, y)$ eşitliğini sağlar, dolayısıyla $\chi = \omega(\cdot, 0)$ ve $\psi = \omega(0, \cdot)$'den gelir, başka hiçbir çiftten gelmez. $G \times H$'nin kompakt bir alt kümesi, izdüşümleri olan kompakt kümelerin bir $K \times L$ çarpımının içindedir ve $0 \in K$ ve $0 \in L$ olduğunu varsayabiliriz. $K$ üzerinde $|\chi - 1| < \frac{\varepsilon}{2}$ ve $L$ üzerinde $|\psi - 1| < \frac{\varepsilon}{2}$ ise $K \times L$ üzerinde $|\chi \otimes \psi - 1| < \varepsilon$ olur. Tersine, $K \times L$ üzerinde $|\chi \otimes \psi - 1| < \varepsilon$ ise $(x, 0)$ ve $(0, y)$ noktaları $K$ üzerinde $|\chi - 1| < \varepsilon$ ve $L$ üzerinde $|\psi - 1| < \varepsilon$ verir.
:::

Demek ki $\mathbb{R}^n$'nin duali, $e^{2\pi i x \cdot \xi}$ karakterleriyle $\mathbb{R}^n$'dir. $\mathbb{T}^m$ torunun duali, $e^{i(n_1 \theta_1 + \dots + n_m \theta_m)}$ karakterleriyle $\mathbb{Z}^m$'dir. @fig:pont-torus içindeki resim $m = 2$ durumunu gösteriyor.

::: figure fig:pont-torus {fig=n8-pont-torus width=0.95}
Solda: karşılıklı kenarları yapıştırılmış $[0, 2\pi)^2$ karesi olarak çizilen $\mathbb{T}^2$ toru ve $e^{i(2\theta_1 + \theta_2)}$ karakterinin $1$ değerini aldığı doğrular. Sağda: duali olan $\mathbb{Z}^2$ ve bu karakterin $(2, 1)$ noktası. Oklar, doğrulara dik olan $(2, 1)$ yönündedir.
:::

Sonlu bir $G$ değişmeli grubu devirli grupların bir çarpımıdır, dolayısıyla @prop:fagr-product gereğince $\hat G$, $G$'ye izomorftur.

::: algorithm alg:pont-characters (Devirli grupların sonlu bir çarpımının karakterleri)
1. girdi: $n_1, \dots, n_r$ mertebeleri ve bir $x = (x_1, \dots, x_r)$ elemanı.
2. $M = n_1 \cdots n_r$ olsun. Her $k = 0, \dots, M - 1$ indisi için $k$'yi karışık tabanda, $0 \le k_i < n_i$ olmak üzere $(k_1, \dots, k_r)$ olarak yazın.
3. $t = \sum_i \frac{k_i x_i \bmod n_i}{n_i}$ değerini hesaplayın ve $e^{2\pi i t}$'yi saklayın.
4. çıktı: $M$ karakterin $x$'teki değerleri.
:::

```go file=examples/N8/lca/lca.go region=characters
for k := range vals {
    t, q := 0.0, k
    for i, n := range orders {
        t += float64(q%n*x[i]%n) / float64(n)
        q /= n
    }
    sin, cos := math.Sincos(2 * math.Pi * t)
    vals[k] = complex(cos, sin)
}
```

$G = \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$ ve $x = (1, 1)$ için program, altıncı dereceden $6$ birim kökün her birini bir kez listeler. Demek ki $x$, $G$'yi üretir ve $G \cong \mathbb{Z}/6\mathbb{Z}$'dir. $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$ ve $x = (1, 1)$ için yalnızca dördüncü dereceden $4$ birim kökü, her birini iki kez olmak üzere bulur.

::: check chk:pont-fourier
1. $f \in L^1(G)$ için aşikâr karakterdeki $\hat f(1)$ değeri nedir?
2. Ayrık $\mathbb{Q}$ grubunun duali kompakt mıdır?
3. $\mathbb{T}^2$'nin hangi karakterleri $\{(\theta, \theta)\}$ köşegeni üzerinde sabittir?
:::
