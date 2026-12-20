---
title: Çözümler
source: content/N4-ordinary-differential-equations/04-dependence/solutions.md
source_hash: "04389401"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dep-gronwall
1. @thm:dep-gronwall teoremi $\alpha = 2$ ve $\beta = 3$ ile $u(t) \le 2e^{3t}$ verir, dolayısıyla $u(1) \le 2e^3 \approx 40.2$.
2. Varsayım $u(t) \le 0 + \int_0^t (u(s) + 1) \, ds$ biçimindedir, yani $C = 0$, $L = 1$ ve $\varepsilon = 1$ olur ve $u(t) \le e^t - 1$ bulunur.
3. $u(t) = C e^{L(t - a)}$ fonksiyonu varsayımı eşitlikle sağlar ve sınıra eşittir.
:::

::: answer chk:dep-continuous
1. @eq:dep-two-starts ile uzaklık en çok $10^{-6} e^6 \approx 4.0 \cdot 10^{-4}$ olur.
2. Başlangıç noktaları eşitken @eq:dep-continuous ile en çok $10^{-3}(e^2 - 1) \approx 6.4 \cdot 10^{-3}$ olur.
3. Maksimal aralığın sonuna yakın yerlerde, yakın noktalardan geçen çözümler $x' = x^2$ örneğindeki gibi daha erken durabilir. Kompakt bir aralık kompakt bir tüp, bu tüp üzerinde bir Lipschitz sabiti ve sonlu bir $e^{L(t_1 - t_0)}$ çarpanı verir.
:::

::: answer chk:dep-variational
1. Burada $f'(x) = 2x$ olduğundan $X' = \frac{2}{1 - t} X$ ve $X(0) = 1$ olur. Çözüm $(-\infty, 1)$ üzerinde $X(t) = (1 - t)^{-2}$ biçimindedir.
2. $X(t) = e^{(t - t_0) A}$ olur; burada $A = D\mathbf{f}(\mathbf{x}^*)$ sabit matristir.
3. $A(t)$ matrisi yalnızca bilinen $\mathbf{x}$ çözümüne bağlıdır ve bilinmeyen $X$ yalnızca $A(t)X$ çarpımı içinde yer alır.
:::

::: answer chk:dep-differentiable
1. $z = \partial_\mu e^{\mu t} = t e^{\mu t}$. Burada $D_x f = \mu$ ve $D_\mu f = x = e^{\mu t}$ olur, ayrıca $z' = e^{\mu t} + \mu t e^{\mu t} = \mu z + x$ ve $z(0) = 0$ bulunur.
2. Hayır. $x^{1/3}$ fonksiyonu $0$'da türevlenebilir değildir, orada yerel Lipschitz bile değildir. $0$'dan geçen birçok çözüm vardır, bu yüzden $0$ yakınında bir akış yoktur.
3. Adım 1, tüm $t \in [t_0, t_1]$ için ve $\mathbf{x}(t)$ çevresindeki bir yuvarın tüm noktaları için tek bir $\rho$ ister. Adım 2 ise $t$'ye göre düzgün olarak $A_k \to A$ ister. Süreklilik her $t$ için bir $\rho$ verir, tüm $t$ için tek bir $\rho$ vermez.
:::

::: answer chk:dep-liouville
1. $\operatorname{tr} A = -3$ olduğundan @eq:dep-det-exp ile $\det e^{tA} = e^{-3t}$ bulunur.
2. Diverjans $\partial y/\partial x + \partial(x - x^3 - y)/\partial y = -1$ olduğundan akış alanı korumaz. @prop:dep-volume ile birim karenin $t = 2$ anındaki görüntüsünün alanı $e^{-2} \approx 0.135$ olur.
3. @eq:dep-liouville ile bu, bir gerçek sayının üstelidir.
:::

::: answer chk:dep-one-step
1. Mertebe $2$'dir. @eq:dep-global-error ile sınır $10^2 = 100$ çarpanı kadar küçülür.
2. $p = 1$, $C = 2$ ve $\Lambda = 2$ için @eq:dep-global-error sınırı $\frac{2h}{2}(e^2 - 1) = (e^2 - 1)h \approx 6.4h$ olur.
3. $n$, $2n$ ve $4n$ adımlı çalıştırmaların son değerlerini karşılaştırır. Hata yaklaşık $\mathbf{C}h^p$ ise iki farkın oranı $2^p$ olur ve kesin çözüm sadeleşir.
:::

::: answer chk:dep-step-control
1. Heun yöntemi için $p = 2$ olduğundan iki adımın hatası yaklaşık $3 \cdot 10^{-6}/(2^2 - 1) = 10^{-6}$ olur.
2. $\mathrm{est} > \mathrm{tol}$ olduğu için adım reddedilir. Çarpan $0.9 \cdot 32^{-1/5} = 0.9/2 = 0.45$ olur, dolayısıyla çözücü aynı noktadan $0.45h$ adımını dener.
3. Adımları doğruluk değil kararlılık sınırlar. $-50y$ doğrusal kısmı için bir adım hatayı $R(-50h)$ ile çarpar ve $|R(-50h)| \le 1$ için $50h \le 3.3$, yani $h \le 0.066$ gerekir.
:::

::: answer chk:dep-sensitive
1. $x = y = \sqrt{72}$ ve $z = 27$ için: $x' = 10 \cdot 0 = 0$, $y' = \sqrt{72}(28 - 27) - \sqrt{72} = 0$ ve $z' = 72 - \tfrac83 \cdot 27 = 0$.
2. $10^{-6} e^{0.9t}$ hatası $t = \ln(10^5)/0.9 \approx 12.8$ olduğunda $0.1$'e ulaşır. $10^{-12}$ için süre $\ln(10^{11})/0.9 \approx 28.1$ olur. Altı basamak daha fazla, yalnızca yaklaşık $15$ zaman birimi daha kazandırır.
3. Hayır. Dönmenin akışı düzlemin bir dönmesidir, dolayısıyla tüm $t \ge 0$ için $\lVert \varphi_t(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert = \lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert$ olur. Verilen bir $\delta > 0$ için $\varepsilon = \delta$ alın: $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \varepsilon$ olan her $\boldsymbol{\eta}$, $\varphi_t(\boldsymbol{\xi})$'ye $\delta$'dan daha yakın kalır. Bu yüzden hiçbir $\delta$, @def:dep-sensitive tanımındaki özelliğe sahip değildir.
:::

## Alıştırmalar

::: solution exr:dep-gronwall-2u
@thm:dep-gronwall teoremi $\alpha = 1$ ve $\beta = 2$ ile $u(t) \le e^{2t}$ verir. $u = e^{2t}$ fonksiyonu eşitlik verir, çünkü $1 + \int_0^t 2e^{2s} \, ds = e^{2t}$. $u = 0$ fonksiyonu varsayımı sağlar, çünkü $0 \le 1$. Teorem yalnızca bir üst sınır verir.
:::

::: solution exr:dep-variational-square
$x(t) = \xi/(1 - t\xi)$ çözümü boyunca varyasyonel denklem $X' = 2x(t) X = \frac{2\xi}{1 - t\xi} X$, $X(0) = 1$ olur. $\int_0^t \frac{2\xi}{1 - s\xi} \, ds = -2\log(1 - t\xi)$ olduğundan $X(t) = (1 - t\xi)^{-2}$ bulunur. Doğrudan hesapla, $\partial_\xi \frac{\xi}{1 - t\xi} = \frac{(1 - t\xi) + t\xi}{(1 - t\xi)^2} = (1 - t\xi)^{-2}$ olur. Bu, çözümün var olduğu aralıkta aynı fonksiyondur.
:::

::: solution exr:dep-divergence
1. $\operatorname{div} = \partial y/\partial x + \partial(-x^3)/\partial y = 0$. Akış, her $x'' = g(x)$ denkleminde olduğu gibi alanı korur.
2. $\operatorname{div} = (1 - y) + (-1 + x) = x - y$. Bu $0$ değildir, dolayısıyla akış alanı korumaz: $x > y$ olan noktalar yakınında alanlar büyür, $x < y$ olan noktalar yakınında küçülür.
3. $\operatorname{div} = -1 - 2 = -3$. Alanlar $e^{-3t}$ çarpanı kadar küçülür.
:::

::: solution exr:dep-linear-lambda
Çözüm $(\xi e^{-t}, \eta e^{\lambda t})$ biçimindedir. $(\xi, \eta)$'ya göre türevi $\begin{bmatrix} e^{-t} & 0 \\ 0 & e^{\lambda t} \end{bmatrix}$, $\lambda$'ya göre türevi ise $\mathbf{z} = (0, t\eta e^{\lambda t})$ olur. @eq:dep-parameter-variational içinde $D_{\mathbf{x}} \mathbf{f} = \begin{bmatrix} -1 & 0 \\ 0 & \lambda \end{bmatrix}$ ve $D_\lambda \mathbf{f} = (0, y)$ bulunur. Böylece $z_1' = -z_1$, $z_1(0) = 0$ ile $z_1 = 0$ olur. $z_2' = \lambda z_2 + \eta e^{\lambda t}$, $z_2(0) = 0$ denkleminin çözümü $z_2 = t\eta e^{\lambda t}$'dir, çünkü $z_2' = \eta e^{\lambda t} + \lambda t \eta e^{\lambda t}$.
:::

::: solution exr:dep-initial-time
$0$'a yakın her $s$ için, $(t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi}))$ noktasından geçen çözüm teklik gereğince aynı çözümdür:
$$ \mathbf{x}\big(t; t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})\big) = \mathbf{x}(t; t_0, \boldsymbol{\xi}) . $$
Sağ taraf $s$'ye bağlı değildir. Sol taraf, $\tau' = 1$ ile otonom sisteme uygulanan @thm:dep-differentiable teoremi gereğince $s$'de $C^1$ sınıfındadır. Zincir kuralıyla $s = 0$'da türev alın:
$$ \frac{\partial \mathbf{x}}{\partial t_0}(t; t_0, \boldsymbol{\xi}) + X(t) \, \mathbf{f}(t_0, \boldsymbol{\xi}) = \mathbf{0} , $$
çünkü $\mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})$ ifadesinin $s$'ye göre $0$'daki türevi $\mathbf{f}(t_0, \boldsymbol{\xi})$, başlangıç değerine göre türevi ise $X(t)$'dir. $x' = tx$ için çözüm $\xi e^{(t^2 - t_0^2)/2}$'dir. Bunun $t_0$'a göre türevi $-t_0 \xi e^{(t^2 - t_0^2)/2}$ olur. Ayrıca $X(t) = e^{(t^2 - t_0^2)/2}$ ve $f(t_0, \xi) = t_0 \xi$ olduğundan formül tutar.
:::

::: solution exr:dep-volume-rate
$v(t) = \operatorname{vol} \varphi_t(D)$ olsun. Grup özelliği gereğince, iki taraf da tanımlıysa $\varphi_{t + s}(D) = \varphi_s(\varphi_t(D))$ olur. Bu yüzden kompakt $\varphi_t(D)$ kümesine uygulanan @prop:dep-volume ile
$$ v(t + s) = \int_{\varphi_t(D)} \exp\Big( \int_0^s \operatorname{div} \mathbf{f}(\varphi_r(\boldsymbol{\eta})) \, dr \Big) \, d\boldsymbol{\eta} . $$
Küçük $|s|$ için integrand $1 + s \operatorname{div} \mathbf{f}(\boldsymbol{\eta}) + R(s, \boldsymbol{\eta})$ biçimindedir ve $|R(s, \boldsymbol{\eta})| \le \epsilon(s) |s|$ olur. Burada $\epsilon(s) \to 0$ yakınsaması, $\operatorname{div} \mathbf{f}$ ve akışın orada düzgün sürekli olması nedeniyle kompakt $\varphi_t(D)$ kümesi üzerinde düzgündür. Böylece $\big(v(t + s) - v(t)\big)/s \to \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$ bulunur.
:::

::: solution exr:dep-rk4-lipschitz
$d = \lVert \mathbf{u} - \mathbf{v} \rVert$ olsun ve $\mathbf{s}_i$ ile $\tilde{\mathbf{s}}_i$, $\mathbf{u}$ ve $\mathbf{v}$ noktalarından hesaplanan eğimler olsun. O zaman $\lVert \mathbf{s}_1 - \tilde{\mathbf{s}}_1 \rVert \le Ld$ olur ve şu eşitsizlikler sağlanır:
$$ \lVert \mathbf{s}_2 - \tilde{\mathbf{s}}_2 \rVert \le L\big(d + \tfrac12 h Ld\big) , \quad \lVert \mathbf{s}_3 - \tilde{\mathbf{s}}_3 \rVert \le Ld\big(1 + \tfrac12 hL + \tfrac14 h^2L^2\big) , \quad \lVert \mathbf{s}_4 - \tilde{\mathbf{s}}_4 \rVert \le Ld\big(1 + hL + \tfrac12 h^2L^2 + \tfrac14 h^3L^3\big) . $$
$\tfrac16(1 \cdot \mathbf{s}_1 + 2\mathbf{s}_2 + 2\mathbf{s}_3 + \mathbf{s}_4)$ ağırlıklı toplamı şu sınırı verir:
$$ \tfrac16 Ld \big( 6 + 3hL + h^2L^2 + \tfrac14 h^3L^3 \big) = Ld \big( 1 + \tfrac12 hL + \tfrac16 h^2L^2 + \tfrac1{24} h^3L^3 \big) . $$
:::

::: solution exr:dep-euler-local
Kesin çözüm $e^t$'dir, dolayısıyla $\tau(t, h) = e^{t + h} - e^t - he^t = e^t(e^h - 1 - h)$ olur ve bu yaklaşık $\tfrac12 e^t h^2$'dir. Yöntem $y_k = (1 + h)^k$ verir. $t = 1$ ve $k = N = 1/h$ için hata $e - (1 + h)^{1/h}$ olur. $\tfrac1h \log(1 + h) = 1 - \tfrac12 h + O(h^2)$ olduğundan $(1 + h)^{1/h} = e \cdot e^{-h/2 + O(h^2)} = e - \tfrac12 eh + O(h^2)$ bulunur. $h = 0.01$ için hata $0.01347$, $\tfrac12 eh$ ise $0.01359$'dur. $\Lambda = 1$ ve $C = \tfrac12 e^{1 + h}$ ile @thm:dep-global-error teoremi yaklaşık $\tfrac12 e(e - 1) h \approx 2.3h$ verir. Bu, gerçek $1.36h$ değerinden $2$'den küçük bir çarpanla büyüktür.
:::

::: solution exr:dep-heun-global
$\Phi(t, y, h) = \tfrac12\big(-y - (y - hy)\big) = -y(1 - \tfrac12 h)$ olduğundan $\Lambda = 1 - \tfrac12 h \le 1$ olur ve $\Lambda = 1$ alabiliriz. Kesin çözüm $e^{-t}$'dir ve $\tau(t, h) = e^{-t}\big(e^{-h} - 1 + h - \tfrac12 h^2\big)$ olur. Taylor teoremi ile $|e^{-h} - 1 + h - \tfrac12 h^2| \le \tfrac16 h^3$ olduğundan $|\tau| \le \tfrac16 h^3$ bulunur; yani $p = 2$ ve $C = \tfrac16$. $h = 0.1$ için $t = 1$'deki sınır $\tfrac{h^2}{6}(e - 1) \approx 2.9 \cdot 10^{-3}$ olur. Yöntem $y_{10} = 0.905^{10} = 0.368541$ verir ve $e^{-1} = 0.367879$ olduğundan gerçek hata $6.6 \cdot 10^{-4}$'tür; bu, sınırın yaklaşık dörtte biridir.
:::

::: solution exr:dep-damped
$x' = v$, $v' = -kx - cv$ sisteminin matrisi $\begin{bmatrix} 0 & 1 \\ -k & -c \end{bmatrix}$ olup izi $-c$'dir. @eq:dep-det-exp ile $\det D\varphi_t = e^{-ct}$ bulunur. Daire, her $k$ için $t = 4$ anında $e^{-0.5 \cdot 4} = e^{-2} \approx 0.135$ alana sahiptir. $k$ yay sabiti görüntünün biçimini değiştirir, alanını değiştirmez.
:::

::: solution exr:dep-second-variation
@cor:dep-ck gereğince $x$, $(t, \xi)$ değişkenlerine göre $C^2$ sınıfındadır ve karışık kısmi türevler sıra değiştirebilir. $X' = f'(x) X$ denkleminin $\xi$'ye göre türevini alın: $Y' = f''(x) X \cdot X + f'(x) Y$. $X(0; \xi) = 1$ başlangıç değeri $\xi$'ye bağlı olmadığından $Y(0) = 0$ olur. $f(x) = x^2$ için $Y = \partial_\xi (1 - t\xi)^{-2} = 2t(1 - t\xi)^{-3}$ bulunur. Bunun $t$'ye göre türevi $\frac{2 + 4t\xi}{(1 - t\xi)^4}$ olur ve $2xY + 2X^2 = \frac{4t\xi}{(1 - t\xi)^4} + \frac{2}{(1 - t\xi)^4}$ aynı sonucu verir.
:::

::: solution exr:dep-order-compute
`rk` paketinin `TestOrderRoot` testi iki hesabı da yapar. Sarkaç için $n = 50, 100, 200, 400$ ölçülen $3.873$, $3.944$, $3.973$ ve $3.987$ mertebelerini verir ve bunlar $4$'e yaklaşır. $y' = \sqrt{t}$ için her $n$ değeri $1.500$ verir. Alan $t = 0$'da türevlenebilir değildir, dolayısıyla @def:dep-order içindeki mertebe koşulu sağlanmaz. İlk adımda kesin artış $\tfrac23 h^{3/2}$'dir ve yöntem $\tfrac16 h \big(0 + 4\sqrt{h/2} + \sqrt{h}\big) \approx 0.638\, h^{3/2}$ verir. Dolayısıyla ilk adım tek başına yaklaşık $0.029\, h^{3/2}$ hata yapar ve global hata $h^{3/2}$ mertebesindedir.
:::

::: solution exr:dep-lean
İlk önerme, $\delta = 1$, $K = 2$ ve $\varepsilon = 0$ ile Mathlib sınırıdır. `gronwallBound_ε0` sınırı $e^{2x}$ olarak hesaplar. İkincisi, $c_k = h$ ve $b_k = C$ sabit dizileriyle `discrete_gronwall` teoremini uygular. Dosya Mathlib'e karşı kontrol edildi.

```lean
open Set Real
theorem dep_gronwall (f f' : ℝ → ℝ) (b : ℝ)
    (hf : ContinuousOn f (Icc 0 b))
    (hf' : ∀ x ∈ Ico 0 b, HasDerivWithinAt f (f' x) (Ici x) x)
    (h0 : ‖f 0‖ ≤ 1) (hb : ∀ x ∈ Ico 0 b, ‖f' x‖ ≤ 2 * ‖f x‖) :
    ∀ x ∈ Icc 0 b, ‖f x‖ ≤ exp (2 * x) := by
  intro x hx
  have h := norm_le_gronwallBound_of_norm_deriv_right_le (δ := 1) (K := 2) (ε := 0)
    hf hf' h0 (fun y hy => by simpa using hb y hy) x hx
  simpa [gronwallBound_ε0] using h

theorem dep_discrete (u : ℕ → ℝ) (h C : ℝ) (hh : 0 ≤ h) (hC : 0 ≤ C) (u0 : u 0 = 0)
    (hu : ∀ n, u (n + 1) ≤ (1 + h) * u n + C) (n : ℕ) :
    u n ≤ n * C * exp (n * h) := by
  have := discrete_gronwall (u := u) (c := fun _ => h) (b := fun _ => C) (n₀ := 0)
    (by simp [u0]) (fun k _ => hu k) (fun _ _ => hh) (fun _ _ => hC) (Nat.zero_le n)
  simpa [u0, Finset.sum_const, Nat.card_Ico, nsmul_eq_mul] using this
```
:::

::: solution exr:dep-gronwall-zero
@thm:dep-gronwall teoremi $\alpha = 0$ ile $u \le 0$ verir, dolayısıyla $u = 0$ olur. Teklik için $\mathbf{x}$ ve $\mathbf{y}$, $[t_0, t_1]$ üzerinde aynı problemi çözsün. Grafikleri $U$ içinde kompakt bir alt küme oluşturur ve @lem:exu-compact-lipschitz bunun üzerinde bir $L$ sabiti verir. İntegral denklemlerden $\lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert \le \int_{t_0}^t L \lVert \mathbf{x}(s) - \mathbf{y}(s) \rVert \, ds$ çıkar, dolayısıyla $[t_0, t_1]$ üzerinde $\mathbf{x} = \mathbf{y}$ olur. Soldaki aralık, zamanın yönü çevrildikten sonra aynıdır.
:::

::: solution exr:dep-abel
$(y, y')$ sisteminin matrisi $A(t) = \begin{bmatrix} 0 & 1 \\ -q & -p \end{bmatrix}$ olup $\operatorname{tr} A = -p$ olur. $X = \begin{bmatrix} y_1 & y_2 \\ y_1' & y_2' \end{bmatrix}$ matrisi $X' = AX$ denklemini çözer ve $\det X = w$ olur. @lem:dep-det ile $w(t) = w(t_0) \exp\big(-\int_{t_0}^t p\big)$ bulunur. Üstel hiçbir zaman $0$ olmaz, bu yüzden $w$ bir noktada ancak ve ancak $w(t_0) = 0$ ise sıfırlanır ve o zaman her yerde sıfırlanır.
:::

::: solution exr:dep-variable-steps
@thm:dep-global-error teoreminin ispatındaki gibi, $e_{k+1} \le (1 + h_k \Lambda) e_k + C h_k^{p+1} \le (1 + h_k\Lambda) e_k + C h^p h_k$ olur. $e_k \le (Ch^p/\Lambda)(e^{\Lambda(t_k - t_0)} - 1)$ olduğunu iddia ederiz. Bu, $k = 0$ için doğrudur. $k$ için doğruysa şu eşitsizlik sağlanır:
$$ e_{k+1} \le \frac{Ch^p}{\Lambda} \Big( (1 + h_k\Lambda)\big(e^{\Lambda(t_k - t_0)} - 1\big) + h_k \Lambda \Big) = \frac{Ch^p}{\Lambda} \Big( (1 + h_k\Lambda) e^{\Lambda(t_k - t_0)} - 1 \Big) , $$
ve $1 + h_k \Lambda \le e^{h_k \Lambda}$ eşitsizliği iddiayı $k + 1$ için verir. Uyarlanır bir çözücü değişken adımlar seçer ve sınır yalnızca en büyük adıma bağlıdır.
:::

::: solution exr:dep-gronwall-paper
$M > 0$ için, $C = 0$, $L = M$ ve $\varepsilon = A$ ile @cor:dep-gronwall-affine sonucu şunu verir:
$$ z(x) \le \frac{A}{M}\big(e^{M(x - x_0)} - 1\big) . $$
$s \ge 0$ için $e^{s} - 1 = \int_0^s e^r \, dr \le s e^s$ olduğundan bu değer en çok $A (x - x_0) e^{M(x - x_0)} \le A h e^{Mh}$ olur; lemma budur. $M = 0$ için varsayım doğrudan $z(x) \le A(x - x_0) \le Ah$ verir. Sonucun verdiği sınır, $x = x_0 + h$ noktasında $(1 - e^{-Mh})/(Mh) < 1$ çarpanı kadar daha iyidir.

Bir parametre için $\mathbf{q} = (\mathbf{x}(t; \mu + \Delta\mu) - \mathbf{x}(t; \mu))/\Delta\mu$ olsun ve $\mathbf{z}$, @eq:dep-parameter-variational denklemini çözsün. İntegral denklemleri, @thm:dep-differentiable teoreminin ispatındaki Adım 1'de olduğu gibi, $\Delta\mu$ küçükken küçük olan bir terimle birbirinden ayrılır. Böylece $z = \lVert \mathbf{q} - \mathbf{z} \rVert$, küçük bir $A$ ile lemmanın varsayımını sağlar ve lemma onu tüm aralıkta küçük yapar. Dolayısıyla parametreye göre türev vardır ve varyasyonel denklemi çözer.
:::

::: solution exr:dep-order-three
$b = (\tfrac14, 0, \tfrac34)$ ve $c = (0, \tfrac13, \tfrac23)$ ile: $\sum b_i = 1$, $\sum b_i c_i = \tfrac34 \cdot \tfrac23 = \tfrac12$, $\sum b_i c_i^2 = \tfrac34 \cdot \tfrac49 = \tfrac13$ ve $\sum b_i a_{ij} c_j = b_3 a_{32} c_2 = \tfrac34 \cdot \tfrac23 \cdot \tfrac13 = \tfrac16$ olur. Bunlar $3$. mertebe için dört koşuldur. Ama $\sum b_i c_i^3 = \tfrac34 \cdot \tfrac8{27} = \tfrac29 \ne \tfrac14$ olduğundan $4$. mertebe için bir koşul sağlanmaz ve [@hairer1993, Kısım II.2] gereğince mertebe tam olarak $3$'tür.

$y' = \lambda y$ ve $z = h\lambda$ için eğimler $\lambda y$, $\lambda y(1 + \tfrac13 z)$ ve $\lambda y\big(1 + \tfrac23 z + \tfrac29 z^2\big)$ olur. Böylece $R(z) = 1 + \tfrac14 z + \tfrac34 z\big(1 + \tfrac23 z + \tfrac29 z^2\big) = 1 + z + \tfrac12 z^2 + \tfrac16 z^3$ bulunur; bu, $e^z$ fonksiyonunun $3$. dereceden Taylor polinomudur.
:::
