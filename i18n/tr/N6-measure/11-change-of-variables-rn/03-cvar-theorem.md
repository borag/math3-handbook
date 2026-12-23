---
title: Değişken değiştirme teoremi
source: content/N6-measure/11-change-of-variables-rn/03-cvar-theorem.md
source_hash: "df8d60df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki açık kümeler arasında bir $\varphi : U \to V$ difeomorfizması, $\varphi$ ve $\varphi^{-1}$ fonksiyonlarının $C^1$ sınıfından olduğu bir birebir örten fonksiyondur (@def:diffeomorphism). @fig:cvar-opening içindeki dönüşüm bir örnektir. Burada $U = \{ x > 0 \}$ ve $V$, $\{ (u, 0) : u \le 0 \}$ yarı doğrusu çıkarılmış düzlemdir.

::: theorem thm:cvar-change-of-variables (Değişken değiştirme)
$U, V \subseteq \mathbb{R}^n$ açık olsun ve $\varphi : U \to V$ bir $C^1$ difeomorfizma olsun.

1. Her ölçülebilir $E \subseteq U$ için $m(\varphi(E)) = \int_E |\det D\varphi| \, dm$ olur.
2. Her ölçülebilir $f : V \to [0, \infty]$ için şu eşitlik geçerlidir:
$$ \int_V f \, dm = \int_U (f \circ \varphi) \, |\det D\varphi| \, dm . $$ {#eq:cvar-cov}
3. Ölçülebilir bir $f : V \to \mathbb{R}$ fonksiyonu, ancak ve ancak $(f \circ \varphi) |\det D\varphi|$ fonksiyonu $U$ üzerinde integrallenebilir ise $V$ üzerinde integrallenebilirdir ve bu durumda @eq:cvar-cov geçerlidir.
:::

::: proof
Plan dört adımdan oluşur. $E \mapsto m(\varphi(E))$ ölçüsünün bir $g$ yoğunluğu vardır. Küçük küpler ve @prop:cvar-cube-image ile $g \le |\det D\varphi|$ elde ederiz. Monoton yakınsaklık, eşitsizliği fonksiyonlara taşır. Aynı eşitsizliği $\varphi^{-1}$ için kullanmak eşitliği verir.

*Bir ölçü.* Ölçülebilir $E \subseteq U$ için $\nu(E) = m(\varphi(E))$ olsun. Bu tanım @cor:cvar-c1-measurable gereğince anlamlıdır. $\varphi$ birebir olduğundan $\nu$ bir ölçüdür. $m(E) = 0$ ise $\nu(E) = 0$ olur, yani $\nu \ll m$. Kompakt bir $K \subseteq U$ kümesinin $\varphi(K)$ görüntüsü kompakttır, dolayısıyla $\nu(K) < \infty$ olur. $U$ ise sayılabilir çoklukta kompakt kümenin birleşimidir. Bu yüzden $\nu$ σ-sonludur ve @thm:radn-radon-nikodym gereğince $\nu(E) = \int_E g \, dm$ eşitliğini her ölçülebilir $E \subseteq U$ için sağlayan ölçülebilir bir $g : U \to [0, \infty)$ vardır.

*Yoğunluk en çok $|\det D\varphi|$ kadardır.* $K \subseteq U$ kompakt olsun. $\nu(K) < \infty$ olduğundan $g \mathbf{1}_K$ fonksiyonu $\mathbb{R}^n$ üzerinde integrallenebilirdir ve @thm:ldiff-lebesgue-differentiation gereğince hemen her nokta onun bir Lebesgue noktasıdır. Bu türden sayılabilir çoklukta $K$ kümesinin içleri $U$'yu örter ve $K$'nin iç noktası olan bir $x$ için $x$ çevresindeki küçük küpler $K$ içinde kalır. $Q(x, s)$ küpleri $B(x, \sqrt{n} s)$ yuvarlarının içindedir ve onların sabit bir kısmını doldurur. Bu yüzden $s \to 0$ iken $x$'e iyi biçimde büzülürler (@def:ldiff-shrink-nicely). Böylece @prop:ldiff-nicely ve @prop:cvar-cube-image gereğince hemen her $x \in U$ ve her $\varepsilon > 0$ için şunu elde ederiz:
$$ g(x) = \lim_{s \to 0} \frac{1}{s^n} \int_{Q(x, s)} g \, dm = \lim_{s \to 0} \frac{m(\varphi(Q(x, s)))}{s^n} \le |\det D\varphi(x)| + \varepsilon . $$
Demek ki hemen her yerde $g \le |\det D\varphi|$ olur ve şu eşitsizlik geçerlidir:
$$ m(\varphi(E)) \le \int_E |\det D\varphi| \, dm \qquad \text{her ölçülebilir küme için: } E \subseteq U . $$ {#eq:cvar-half}

*Fonksiyonlar.* $f \ge 0$, $V$ üzerinde ölçülebilir olsun. $\{ f \circ \varphi > t \}$ kümesi $\varphi^{-1}(\{ f > t \})$ kümesidir ve $\varphi^{-1}$ için @cor:cvar-c1-measurable gereğince ölçülebilirdir. $f = \mathbf{1}_{\varphi(E)}$ için $f \circ \varphi = \mathbf{1}_E$ olur, dolayısıyla @eq:cvar-half, $\int_V f \le \int_U (f \circ \varphi) |\det D\varphi|$ eşitsizliğini söyler. Bu eşitsizlik doğrusallıkla basit $f$ için, monoton yakınsaklık teoremiyle (@thm:mct-monotone) her ölçülebilir $f \ge 0$ için geçerlidir.

*Eşitlik.* $\psi = \varphi^{-1} : V \to U$ ters fonksiyonu da bir $C^1$ difeomorfizmadır. Zincir kuralı gereğince $D\varphi(\psi(y)) \, D\psi(y) = I$ olur, yani $|\det D\varphi(\psi(y))| \, |\det D\psi(y)| = 1$. Eşitsizliği $\psi$'ye ve $U$ üzerindeki $h = (f \circ \varphi) |\det D\varphi|$ fonksiyonuna uygulayın:
$$ \int_U (f \circ \varphi) |\det D\varphi| \, dm \le \int_V (h \circ \psi) |\det D\psi| \, dm = \int_V f \, dm . $$
Böylece $f \ge 0$ için @eq:cvar-cov geçerlidir ve madde 1, $f = \mathbf{1}_{\varphi(E)}$ durumudur. Madde 3 için madde 2'yi $|f|$, $f^+$ ve $f^-$ fonksiyonlarına uygulayın.
:::

Kompakt bir Jordan ölçülebilir $D$ kümesi üzerinde sürekli bir $f$ için iki taraf da Riemann integralidir. $D$ üzerindeki Riemann integrali, $f \mathbf{1}_D$ fonksiyonunun bir kutu üzerindeki integralidir. @thm:lint-riemann ispatı $\mathbb{R}^n$ içindeki kutular için de işler ve @prop:omeas-jordan ile birlikte bu Riemann integrallerinin Lebesgue integralleriyle aynı olduğunu gösterir. Böylece @thm:cvar-change-of-variables, N2'deki @thm:change-of-variables teoremini kapsar. İspattaki $g$ yoğunluğu, $\frac{d\nu}{dm}$ Radon-Nikodym türevidir ve ispat $\frac{d\nu}{dm} = |\det D\varphi|$ olduğunu gösterir.

::: example ex:cvar-square-map
$\varphi(x, y) = (x^2 - y^2, 2xy)$ dönüşümü için $\det D\varphi(x, y) = 4(x^2 + y^2)$ olur. Dönüşüm $\{ x > 0 \}$ üzerinde birebirdir. Bu yüzden $Q = [0.5, 1.5] \times [0, 1]$ için şunu buluruz:
$$ m(\varphi(Q)) = \int_{0.5}^{1.5} \int_0^1 4(x^2 + y^2) \, dy \, dx = 4 \Big( \frac{1.5^3 - 0.5^3}{3} + \frac13 \Big) = \frac{17}{3} . $$
:::

@alg:cvar-image-area, ince bir ızgaranın $\varphi(Q)$ içinde kalan noktalarını sayarak bu sayıyı kontrol eder.

::: algorithm alg:cvar-image-area (Bir görüntünün alanını saymayla bulma)
1. girdi: $\varphi$, $Q$ karesi, $\varphi(Q)$'yu içeren kenarı $a$ olan bir $W$ kutusu ve $k \ge 1$
2. $W$'yu kenarı $h = a / k$ olan $k^2$ kareye bölün ve merkezlerinden $\varphi(Q)$ içinde kalanların sayısı $c$ olsun
3. $c h^2$ değerini döndürün ve onu $|\det D\varphi|$ fonksiyonunun $Q$ üzerindeki orta nokta toplamıyla karşılaştırın
:::

Bir $(u, v)$ merkezi, $x > 0$ olan karekökü $Q$ içinde kalıyorsa $\varphi(Q)$ içindedir.

```go file=examples/N6/jacobian/jacobian.go region=area
for i := range n {
    for j := range n {
        u := u0 + (float64(i)+0.5)*h
        v := v0 + (float64(j)+0.5)*h
        if InImage(u, v) {
            count++
        }
    }
}
```

::: check chk:cvar-theorem
1. $\mathbb{R}^n$ üzerinde $\varphi(x) = 2x$ olsun. $\int f(2x) \, dx$ integralini $\int f$ cinsinden bulun.
2. İspatta $\nu \ll m$ neden doğrudur?
3. $\varphi(x) = x^3$, $\mathbb{R}$'nin bir $C^1$ difeomorfizması mıdır?
:::
