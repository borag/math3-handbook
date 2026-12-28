---
title: Teorem
source: content/F14-monoidal-categories/10-tannaka-finite-groups/03-tnfg-theorem.md
source_hash: "83443ed2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:tnfg-end gereğince doğal bir aile, $K[G]$'nin bir elemanıdır. $K[G]$'nin hangi elemanları @eq:tnfg-tensor eşitliklerini de sağlar?

::: definition def:tnfg-tensor-automorphism (Tensör otomorfizması)
$F \colon \mathcal{C} \to \mathsf{Vect}_K$ güçlü bir monoidal funktör olsun. $F$'nin bir **tensör otomorfizması** (tensor automorphism), tersinir bir $\theta \colon F \Rightarrow F$ monoidal doğal dönüşümüdür (@def:mnct-monoidal-transformation). Bunlar bileşke altında bir $\operatorname{Aut}^{\otimes}(F)$ grubu oluşturur.
:::

$\operatorname{Rep}_K(G)$'nin $\omega$ unutkan funktörü katı monoidaldir, dolayısıyla $F = \omega$ için koşullar @eq:tnfg-tensor eşitlikleridir. Her $g \in G$ elemanı $\theta_V(v) = gv$ tensör otomorfizmasını verir.

::: theorem thm:tnfg-tannaka (Sonlu gruplar için Tannaka teoremi)
$G$ sonlu bir grup, $K$ da herhangi bir karakteristikte bir cisim olsun. $g$'yi etkisine gönderen $G \to \operatorname{Aut}^{\otimes}(\omega)$ dönüşümü bir grup izomorfizmasıdır. Her $\omega \Rightarrow \omega$ monoidal doğal dönüşümü görüntünün içindedir, dolayısıyla tersinirdir.
:::

::: proof
$G$'deki çarpım bileşke olarak etki eder, dolayısıyla dönüşüm bir homomorfizmadır. $\theta$ bir $\omega \Rightarrow \omega$ monoidal doğal dönüşümü ve $a \in K[G]$ onun elemanı olsun. $\theta_{V \otimes W}$ ailesi $\Delta(a)$'nın, $\theta_V \otimes \theta_W$ ise $a \otimes a$'nın etkisidir. @lem:tnfg-two-variables içindeki teklik gereğince @eq:tnfg-tensor içindeki birinci eşitlik $\Delta(a) = a \otimes a$ olduğunu söyler. İkincisi $\varepsilon(a) = 1$ olduğunu söyler. Demek ki $a$, $K[G]$'nin grup benzeri bir elemanıdır ve @prop:hpfm-grouplike gereğince grup benzeri elemanlar $G$'nin elemanlarıdır. $G$'nin farklı $g$ elemanlarının $K[G]$ üzerindeki etkileri farklıdır.
:::

$\omega$ ve $\otimes$ ile birlikte temsillerden gruba geçişe, Hopf cebirleri için (@thm:tnfg-recognition) ve daha genel gruplar için de, **Tannaka geri kurması** (Tannaka reconstruction) denir. Yarı basitlik gerektirmez. Karakteristik $p$'de $\mathbb{Z}/p$ için $p$ elemanın hepsi tek indirgenemez temsil üzerinde $1$ ile etki eder, ama $K[G]$ üzerinde farklıdırlar (@exr:tnfg-modular).

::: example ex:tnfg-s3 (Üçgen grubunun altı noktası)
$G = S_3$, $K = \mathbb{C}$ ve $\zeta = e^{2 \pi i / 3}$ olsun. İndirgenemez temsiller $K$, $L$ işaret temsili ve tabanı $e_1, e_2$ olan $V$ düzlemidir. Bir $c$ 3-devri $V$ üzerinde $e_1 \mapsto \zeta e_1$ ve $e_2 \mapsto \zeta^{-1} e_2$ ile etki eder; bir $t$ transpozisyonu ise $e_1$ ile $e_2$'nin yerlerini değiştirir. Maschke teoremi gereğince doğal bir aile $\theta_K$, $\theta_L$ ve $\theta_V$ ile verilir. $\theta$ monoidal olsun. O zaman $\theta_K = 1$'dir. $\theta_L = b$ ve $\theta_V$'nin matrisi $\begin{pmatrix} p & q \\ r & s \end{pmatrix}$ olsun. $V \otimes V \cong K \oplus L \oplus V$ ayrışımı (@ex:rphf-fusion-s3) denklemler verir. $e_1 \otimes e_2 + e_2 \otimes e_1$'in doğrusu aşikârdır, $e_1 \otimes e_2 - e_2 \otimes e_1$'in doğrusu ise $L$'dir. $e_1 \mapsto e_2 \otimes e_2$ ve $e_2 \mapsto e_1 \otimes e_1$ olan $V \to V \otimes V$ dönüşümü bir temsil dönüşümüdür. $V \otimes V$ üzerinde $\theta_V \otimes \theta_V$ ile, bu üç dönüşüme @eq:tnfg-natural eşitliğini uygular ve katsayıları karşılaştırırız:
$$ ps + qr = 1 , \qquad ps - qr = b , \qquad s^2 = p , \quad p^2 = s , \quad q^2 = r , \quad r^2 = q , \quad qs = 0 , \quad pr = 0 . $$ {#eq:tnfg-s3-equations}
$q = 0$ ise $r = 0$ ve $ps = 1$ olur. Demek ki $p^3 = 1$, $s = p^2$ ve $b = 1$'dir. $q \neq 0$ ise $s = 0$ ve $p = s^2 = 0$ olur. Demek ki $qr = 1$, $q^3 = 1$, $r = q^2$ ve $b = -1$'dir. Birinci dönüşüm ayrıca $pq = 0$ ve $rs = 0$ verir ve her iki durumda da bu geçerlidir. Her türden üç çözüm vardır (@fig:tnfg-s3). İlk üçü $1, c, c^2$, öbürleri $t, ct, c^2 t$'dir.
:::

::: figure fig:tnfg-s3 {fig=f14-tnfg-s3 width=0.95}
@eq:tnfg-s3-equations denklemlerinin altı çözümü. Solda: $q = r = 0$'dır ve $p$, $1$'in bütün küpköklerini alır. Sağda: $p = s = 0$'dır ve $q$, $1$'in bütün küpköklerini alır.
:::

`examples/F14/tannaka` paketi, sonlu bir cisim üzerindeki matrisler için @eq:tnfg-natural doğrusal denklemlerini çözer ve sonra @eq:tnfg-tensor eşitliklerini sağlayan aileleri sayar. $\mathbb{F}_7$ üzerinde $S_3$ için $K[S_3]$'ün $7^6$ elemanının hepsini test eder ve 6 tane bulur. $\mathbb{F}_5$ üzerinde $Q_8$ için $5^8$ elemanı test eder ve 8 tane bulur.

```go file=examples/F14/tannaka/tannaka.go region=monoidal
for a := range vectors(len(g.Mul), g.P) { // a[x] is the coefficient of x
    sum, ok := 0, true
    for x := range a {
        sum += a[x]
        for y := range a { // a ⊗ a = Δ(a) at x ⊗ y
            ok = ok && (x == y && a[x]*a[x]%g.P == a[x] || x != y && a[x]*a[y] == 0)
        }
    }
    if ok && sum%g.P == 1 {
        found = append(found, slices.Clone(a))
    }
}
```

## Fonksiyonlar cebiri

İkinci bir ispat $\omega$'dan başka funktörler için de işe yarar. Ona @sec:tnfg-fibre-functors kısmında ihtiyacımız olacak.

$f \colon G \to K$ fonksiyonları değişmeli bir $K^G$ cebiri oluşturur. Grup bunun üzerinde $(gf)(x) = f(xg)$ ile etki eder. $m \colon K^G \otimes K^G \to K^G$ çarpımı ve $u \colon K \to K^G$ birimi temsil dönüşümleridir. Bir $V$ temsili ve bir $\xi \in V^*$ doğrusal formu için şöyle tanımlayalım:
$$ c_\xi \colon V \to K^G , \qquad c_\xi(v)(x) = \xi(xv) . $$ {#eq:tnfg-coefficient}
$c_\xi$ dönüşümü $\xi$'nin *katsayı dönüşümü*dür, $c_\xi(v)$ değerleri ise $V$'nin *matris katsayıları*dır.

::: lemma lem:tnfg-coefficients (Katsayı dönüşümleri)
$V$ ve $W$, $\operatorname{Rep}_K(G)$'nin nesneleri, $\xi \in V^*$ ve $\zeta \in W^*$ olsun.

1. $c_\xi$ bir temsil dönüşümüdür, $\xi$'ye göre doğrusaldır ve $c_\xi(v)(1) = \xi(v)$'dir.
2. Her $f \colon V \to W$ temsil dönüşümü için $c_\zeta \circ f = c_{\zeta \circ f}$ olur.
3. $c_{\xi \otimes \zeta} = m \circ (c_\xi \otimes c_\zeta)$'dir; $V = K$ ve $\xi = 1$ için $c_1 = u$'dur.
4. $V = K^G$ ve $\operatorname{ev}_1(f) = f(1)$ doğrusal formu için $c_{\operatorname{ev}_1}$ dönüşümü birim dönüşümdür.
:::

::: proof
1. $c_\xi(gv)(x) = \xi(xgv) = c_\xi(v)(xg)$'dir ve bu $(g \, c_\xi(v))(x)$'tir. Geri kalanı formülden görülür.
2. $\zeta(x f(v)) = \zeta(f(xv))$.
3. $(\xi \otimes \zeta)(xv \otimes xw) = \xi(xv) \, \zeta(xw)$ ve $c_1(1)(x) = 1$.
4. $\operatorname{ev}_1(xf) = (xf)(1) = f(x)$.
:::

$F \colon \operatorname{Rep}_K(G) \to \mathsf{Vect}_K$, yapısı $(\varphi, \varphi_0)$ olan, $K$-doğrusal güçlü bir monoidal funktör olsun. @prop:hpfm-lax-monoid gereğince $F(K^G)$ uzayı, $F(m) \circ \varphi$ çarpımı ve $F(u) \varphi_0(1)$ birimiyle bir cebirdir.

::: proposition prop:tnfg-points (Dönüşümler noktalardır)
$G$ sonlu bir grup, $K$ bir cisim ve $F \colon \operatorname{Rep}_K(G) \to \mathsf{Vect}_K$, $K$-doğrusal güçlü bir monoidal funktör olsun. $\eta \mapsto \operatorname{ev}_1 \circ \eta_{K^G}$, $\eta \colon F \Rightarrow \omega$ monoidal doğal dönüşümlerinden $\chi \colon F(K^G) \to K$ cebir homomorfizmalarına bir birebir eşlemedir. Böyle her $\eta$ bir izomorfizmadır ve
$$ \xi(\eta_V(y)) = \chi(F(c_\xi)(y)) \qquad \text{şunlar için: } y \in F(V) \text{ ve } \xi \in V^* . $$ {#eq:tnfg-point-formula}
:::

::: proof
*$\eta$'dan $\chi$'ye.* $\eta$ monoidal ve $\chi = \operatorname{ev}_1 \circ \eta_{K^G}$ olsun. @eq:mnct-transformation gereğince ve $m$ ile $u$ için doğallık gereğince $\eta_{K^G} \colon F(K^G) \to K^G$ dönüşümü bir cebir homomorfizmasıdır. Demek ki $\chi$ de öyledir. $c_\xi$ için doğallık gereğince $\chi(F(c_\xi)(y)) = \operatorname{ev}_1 ( c_\xi(\eta_V(y)) ) = \xi(\eta_V(y))$ elde ederiz ve bu @eq:tnfg-point-formula eşitliğidir. Bütün $\xi$'lerin $\eta_V(y)$ üzerindeki bütün değerlerini verir, dolayısıyla $\chi$, $\eta$'yı belirler.

*$\chi$'den $\eta$'ya.* $\chi$ bir cebir homomorfizması olsun. $F$, $K$-doğrusal olduğundan @eq:tnfg-point-formula eşitliğinin sağ yanı $\xi$'ye göre doğrusaldır. Demek ki formül bir $\eta_V(y) \in V$ vektörü tanımlar ve bu vektör $y$'ye göre doğrusaldır. Üç koşulu kontrol ederiz.

- *Doğallık.* $f \colon V \to W$ ve $\zeta \in W^*$ için @lem:tnfg-coefficients içindeki madde 2, $\zeta(\eta_W(F(f) y)) = \chi(F(c_{\zeta \circ f})(y)) = \zeta(f(\eta_V(y)))$ verir.
- *Tensör çarpımları.* $y \in F(V)$ ve $z \in F(W)$ olsun. Madde 3 ve $\varphi$'nin doğallığı gereğince
$$ \begin{aligned} (\xi \otimes \zeta)\bigl( \eta_{V \otimes W} \varphi(y \otimes z) \bigr) &= \chi\bigl( F(m) \, F(c_\xi \otimes c_\zeta) \, \varphi(y \otimes z) \bigr) \\ &= \chi\bigl( F(m) \, \varphi( F(c_\xi) y \otimes F(c_\zeta) z ) \bigr) . \end{aligned} $$
Bu, $\chi$'nin $F(c_\xi) y$ ile $F(c_\zeta) z$'nin çarpımındaki değeridir, dolayısıyla $\xi(\eta_V(y)) \, \zeta(\eta_W(z))$'dir. $\xi \otimes \zeta$ formları $V \otimes W$'nin dualini gerer, dolayısıyla $\eta_{V \otimes W} \circ \varphi = \eta_V \otimes \eta_W$ olur.
- *Birim.* $F(u) \varphi_0(1)$, $F(K^G)$'nin birimi olduğundan $\eta_K(\varphi_0(1)) = \chi(F(u) \varphi_0(1)) = 1$ olur.

$V = K^G$ ve $\xi = \operatorname{ev}_1$ için madde 4, $\operatorname{ev}_1(\eta_{K^G}(y)) = \chi(y)$ verir. Demek ki $\eta$ yeniden $\chi$'ye gider ve iki dönüşüm birbirinin tersidir.

*Tersinirlik.* $\operatorname{Rep}_K(G)$'nin her nesnesinin bir sol duali vardır, dolayısıyla @thm:rgpv-transformation-iso gereğince $\eta$ bir izomorfizmadır.
:::

*@thm:tnfg-tannaka için ikinci ispat.* $F = \omega$ alın. O zaman $F(K^G)$, $K^G$ cebiridir. Tabanı, $\delta_x(x) = 1$ ve $y \neq x$ için $\delta_x(y) = 0$ olan $\delta_x$ fonksiyonlarıdır. Bunlar idempotenttir, toplamları 1'dir ve $x \neq y$ için $\delta_x \delta_y = 0$'dır. Demek ki bir $\chi \colon K^G \to K$ homomorfizması bunlardan tam olarak birini, diyelim $\delta_g$'yi, $1$'e, öbürlerini $0$'a gönderir. Dolayısıyla $\chi(f) = f(g)$'dir. @eq:tnfg-point-formula gereğince $\chi$'nin ailesi bütün $\xi$ için $\xi(\theta_V(v)) = c_\xi(v)(g) = \xi(gv)$ eşitliğini sağlar, dolayısıyla $\theta_V(v) = gv$ olur.

Sonsuz bir grup için $\operatorname{Aut}^{\otimes}(\omega)$ gruptan daha büyük olabilir: $\mathbb{Z}$ için @exr:tnfg-infinite alıştırmasına bakın. Kompakt gruplar için bir koşul daha teoremi onarır; Bölüm 11 ise $\operatorname{Aut}^{\otimes}(\omega)$ grubunun kendisinden başlar.

::: check chk:tnfg-theorem
1. $a = \sum_g a_g g$ için hangi denklemler $a$'nın grup benzeri olduğunu söyler? Onları @prop:hpfm-grouplike olmadan çözün.
2. $F = \omega$ için $\chi(f) = f(g)$ olsun. $\eta_{K^G}$, fonksiyonların bir dönüşümü olarak nedir?
:::
