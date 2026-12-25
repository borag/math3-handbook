---
title: "Üç doğru teoremi"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/02-hip-three-lines.md
source_hash: "10438806"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S = \{ z \in \mathbb{C} : 0 \le \operatorname{Re} z \le 1 \}$ bir kapalı şerit olsun. Bir ölçüyle birlikte, $S(\mu)$ ve $S(\nu)$'deki gibi, harf yine basit fonksiyonları gösterir. Maksimum modül ilkesi, sınırlı bir bölgedeki analitik bir fonksiyonu, bölgenin sınırı üzerindeki değerleriyle sınırlar. Şerit sınırlı değildir, bu yüzden sıradaki ispat fonksiyonu, sonsuzda $0$'a giden bir çarpanla çarpar.

::: theorem thm:hip-three-lines (Üç doğru teoremi)
$F$, $S$ üzerinde sürekli ve sınırlı, $S$'nin içinde holomorf olsun. $0 \le x \le 1$ için $M_x = \sup_{y \in \mathbb{R}} |F(x + iy)|$ olsun. O zaman
$$ M_x \le M_0^{1 - x} M_1^{x} \qquad (0 < x < 1) . $$ {#eq:hip-three-lines}
:::

::: proof
$\delta > 0$ olsun ve hiçbir sayı $0$ olmasın diye $m_0 = M_0 + \delta$ ve $m_1 = M_1 + \delta$ koyun. $\varepsilon > 0$ için şunlar olsun:
$$ G(z) = F(z) \, m_0^{z - 1} m_1^{-z} , \qquad G_\varepsilon(z) = G(z) \, e^{\varepsilon (z^2 - 1)} . $$
$z = x + iy$ ile $|m_0^{z-1} m_1^{-z}| = m_0^{x-1} m_1^{-x}$'tir. Demek ki $G$ sınırlıdır, diyelim ki $|G| \le K$'dir, ve şeridin $x = 0$ ve $x = 1$ olan iki kenarında $|G| \le 1$'dir.

Sonra, $S$ üzerinde $\operatorname{Re}(z^2 - 1) = x^2 - 1 - y^2 \le -y^2$'dir, dolayısıyla $|G_\varepsilon(z)| \le |G(z)| \, e^{-\varepsilon y^2}$'dir. $K e^{-\varepsilon R^2} \le 1$ olan bir $R$ seçin. O zaman $0 \le x \le 1$, $|y| \le R$ dikdörtgeninin dört kenarında, @cor:cif-maximum-boundary gereğince içinde de, $|G_\varepsilon| \le 1$'dir. $|y| \ge R$ için aynı sınır, $R$'nin seçimi gereğince geçerlidir. Demek ki her $\varepsilon > 0$ için $S$ üzerinde $|G_\varepsilon| \le 1$'dir.

Sabit tutulan $z$ için $\varepsilon \to 0$ olsun. O zaman $|G(z)| \le 1$, yani $|F(z)| \le m_0^{1-x} m_1^{x}$'tir. Şimdi $\delta \to 0$ olsun.
:::

::: lean thm:hip-three-lines
:::

Bu, Hadamard'ın **üç doğru teoremi**dir (three lines theorem). $z \mapsto a + (b - a) z$ değişken değiştirmesinden sonra her $a \le \operatorname{Re} z \le b$ şeridi için geçerlidir. Demek ki, $F$ $0$ değilse, $x \mapsto \log M_x$, $[0, 1]$ üzerinde dışbükeydir.

::: example ex:hip-three-lines (İki fonksiyon)
$m_0, m_1 > 0$ ve $F(z) = m_0^{1-z} m_1^{z}$ olsun. O zaman $M_x = m_0^{1-x} m_1^x$'tir, dolayısıyla teorem, yalnızca $M_0$ ve $M_1$'i kullanan en iyi sınırı verir.

$F(z) = e^{3z^2 - 2z}$ olsun. Burada $M_x = e^{3x^2 - 2x}$, $M_0 = 1$ ve $M_1 = e$'dir. Teorem $M_x \le e^x$ olduğunu söyler. $x = \frac13$'te @eq:hip-three-lines eşitsizliğinin iki tarafı $0.7165$ ve $1.3956$'dır. @fig:hip-three-lines iki eğriyi gösterir.
:::

::: figure fig:hip-three-lines {fig=n13-hip-three-lines width=0.7}
$|e^{3z^2 - 2z}|$'nin $\operatorname{Re} z = x$ doğrusu üzerindeki $M_x$ supremumu, logaritmik bir ölçekte. $\log M_x = 3x^2 - 2x$ eğrisi dışbükeydir ve $x = 0$'dan $x = 1$'e giden kirişinin altındadır.
:::

## Ne kadar büyümeye izin vardır

$F$'nin büyümesi üzerine bir koşul olmadan teorem geçerli değildir. $F(z) = e^{-i e^{\pi i z}}$ alın. $z = x + iy$ için $-i e^{\pi i z} = e^{-\pi y} (\sin \pi x - i \cos \pi x)$'tir, dolayısıyla
$$ |F(x + iy)| = \exp\big( e^{-\pi y} \sin \pi x \big) . $$ {#eq:hip-bad-growth}
Şeridin iki kenarında $|F| = 1$'dir. $x = \frac12$ doğrusu üzerinde büyüklüğü $y < 0$ için $\exp(e^{\pi |y|})$'dir.

::: proposition prop:hip-growth (Büyümeyle üç doğru) {lean="none: Mathlib has the bounded case, and its Phragmen-Lindelof file has a strip version with other hypotheses"}
$F$, $S$ üzerinde sürekli ve $S$'nin içinde holomorf olsun. Öyle $A \ge 0$ ve $0 \le a < \pi$ sabitlerinin bulunduğunu varsayın ki
$$ |F(x + iy)| \le \exp\big( A e^{a |y|} \big) \qquad (0 \le x \le 1, \ y \in \mathbb{R}) . $$ {#eq:hip-growth}
$\operatorname{Re} z = 0$ üzerinde $|F| \le M_0$ ve $\operatorname{Re} z = 1$ üzerinde $|F| \le M_1$ ise @eq:hip-three-lines geçerlidir.
:::

::: proof
$G$ son ispattaki gibi olsun. $G$, @eq:hip-growth koşulunu başka bir $A$ ile sağlar. $a < b < \pi$ olsun ve $G_\varepsilon(z) = G(z) \exp\big( {-2\varepsilon} \cos( b (z - \frac12) ) \big)$ koyun. $\cos(b(z - \frac12))$'nin gerçek kısmı $\cos(b(x - \frac12)) \cosh(by) \ge \cos(\frac b2) \cosh(by)$'dir ve $b < \pi$ olduğundan $c = \cos \frac b2 > 0$'dır. Demek ki
$$ |G_\varepsilon(x + iy)| \le |G(x + iy)| \, e^{-2\varepsilon c \cosh(by)} \le \exp\big( A e^{a|y|} - \varepsilon c \, e^{b|y|} \big) . $$
$b > a$ olduğundan sağ taraf $|y| \to \infty$ için $0$'a gider ve şeridin iki kenarında $|G_\varepsilon| \le |G| \le 1$'dir. Önceki gibi, maksimum ilkesi $S$ üzerinde $|G_\varepsilon| \le 1$ verir ve $\varepsilon \to 0$, $|G| \le 1$ verir.
:::

@eq:hip-bad-growth içindeki fonksiyon için $a = \pi$'dir, dolayısıyla $a < \pi$, $a \le \pi$'ye zayıflatılamaz. $z \mapsto e^{i\theta z}$ dönüşümü şeridi, açısı $\theta$ olan bir sektöre götürür. Sonsuzda koşul, @prop:uncp-phragmen-lindelof önermesininki olur.

::: check chk:hip-three-lines
1. $F(z) = \frac{1}{1 + z}$ olsun. $M_x$'i bulun ve $\log M_x$'in dışbükey olduğunu kontrol edin.
2. $F$'nin teoremdeki gibi ve $M_0 = 0$ olduğunu varsayın. $F$ nedir?
3. $e^{z^2}$ ve $e^{-z^2}$ fonksiyonlarından hangisi $S$ üzerinde sınırlıdır? @prop:hip-growth ötekine uygulanır mı?
:::
