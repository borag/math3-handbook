---
title: Bir Gauss değişkeninin karesi
source: content/P8-high-dimensional-probability/01-sub-gaussian/05-sgv-psi1.md
source_hash: "e416bd00"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Gauss vektörünün uzunluğunun karesi, karelerin bir toplamıdır. Ama standart bir Gauss değişkeni $g$'nin karesi alt Gauss değildir. Kuyruğu $\mathbb{P}(g^2 \ge t) = \mathbb{P}(|g| \ge \sqrt{t})$ olur ve bu, $e^{-t/2}$ gibi azalır. Moment üreten fonksiyonu $(1 - 2\lambda)^{-1/2}$, $\lambda \ge \frac{1}{2}$ için sonsuzdur. Bu yüzden @thm:sgv-equivalence içindeki (4) önermesi bütün $\lambda$ değerleri için geçerli olamaz. Küçük $\lambda$ için ne geçerli olabilir?

## İkinci norm

::: definition def:sgv-psi1 (Alt üstel norm) {lean="none: Mathlib has no Orlicz norm"}
$X$ gerçek bir rastgele değişken olsun. $X$'in **alt üstel norm**u (sub-exponential norm) şudur:
$$ \lVert X \rVert_{\psi_1} = \inf\Big\{ s > 0 : \mathbb{E}\exp\Big(\frac{|X|}{s}\Big) \le 2 \Big\} , $$
böyle bir $s$ yoksa değer $\infty$ olarak alınır. $\lVert X \rVert_{\psi_1} < \infty$ ise $X$'e alt üstel deriz.
:::

Önceki gibi, infimum pozitif ve sonlu olduğunda ona erişilir. @prop:sgv-norm ispatında $e^{x^2}$ yerine $e^x$ alınırsa şunlar elde edilir: $\lVert \cdot \rVert_{\psi_1}$ bir normdur, $\lVert X - \mathbb{E}[X] \rVert_{\psi_1} \le 2\lVert X \rVert_{\psi_1}$ olur ve $|X| \le M$ olması $\lVert X \rVert_{\psi_1} \le M/\log 2$ verir.

::: example ex:sgv-exponential (Üstel dağılım)
$X$, beklenen değeri 1 olan üstel dağılıma sahip olsun. $s > 1$ için $\mathbb{E}[e^{X/s}] = \int_0^\infty e^{-x(1 - 1/s)}\,dx = \frac{s}{s - 1}$ buluruz ve bu, $s = 2$ için 2'dir. Demek ki $\lVert X \rVert_{\psi_1} = 2$. Momentler $\mathbb{E}[X^p] = \Gamma(p + 1)$ ile verilir, bu yüzden $\lVert X \rVert_{L^p}$, $p/e$ gibi büyür.
:::

::: proposition prop:sgv-psi1 (Alt üstel bir kuyruğun dört betimlemesi) {lean="none: Mathlib has no Orlicz norm"}
$X$ bir rastgele değişken olsun. $K > 0$ için şu önermeleri ele alalım:

1. bütün $t \ge 0$ için $\mathbb{P}(|X| \ge t) \le 2e^{-t/K}$;
2. bütün gerçek $p \ge 1$ için $\lVert X \rVert_{L^p} \le Kp$;
3. $\mathbb{E}\exp(|X|/K) \le 2$, yani $\lVert X \rVert_{\psi_1} \le K$;
4. $\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$, $|\lambda| \le \frac{1}{K}$ olan bütün $\lambda$ için.

Burada (3), $K$ ile (1)'i verir; (1), $2K$ ile (2)'yi verir; (2), $2eK$ ile (3)'ü verir ve (1), $3K$ ile (3)'ü verir. $\mathbb{E}[X] = 0$ ise (3), $K$ ile (4)'ü verir. (4), $K$ ile geçerliyse $\mathbb{E}[X] = 0$ olur ve (1), $\frac{5}{2}K$ ile geçerlidir.
:::

(1), (2) ve (3) arasındaki adımlar, $t^2$ yerine $t$ alınarak @thm:sgv-equivalence için yapılan adımlardır. (3)'ten (4)'e geçiş adımının ispatı farklıdır ve Bernstein eşitsizliği bu adıma dayanır.

::: proof
$\mathbb{E}[X] = 0$ ise (3), (4)'ü verir. $u = |X|/K$ ve $\tau = |\lambda|K \le 1$ olsun. Üstel seride $k \ge 2$ olan $\tau^k$ kuvvetleri en çok $\tau^2$'dir, bu yüzden şu elde edilir:
$$ e^{\lambda X} - 1 - \lambda X \le \sum_{k \ge 2} \frac{\tau^ku^k}{k!} \le \tau^2 \sum_{k \ge 2} \frac{u^k}{k!} \le \tau^2(e^u - 1) . $$
Beklenen değer alalım. $\lambda X$ teriminin beklenen değeri 0'dır ve (3) gereğince $\mathbb{E}[e^u - 1] \le 1$ olur. Demek ki $\mathbb{E}[e^{\lambda X}] \le 1 + \tau^2 \le e^{\tau^2} = e^{K^2\lambda^2}$.

Diğer adımlar @exr:sgv-psi1-proof çözümündedir.
:::

## Kareler ve çarpımlar

::: lemma lem:sgv-product (Kareler ve çarpımlar) {lean="none: Mathlib has no Orlicz norm"}
$X$ ve $Y$ aynı olasılık uzayı üzerinde rastgele değişkenler olsun. Şunlar geçerlidir:
$$ \lVert X^2 \rVert_{\psi_1} = \lVert X \rVert_{\psi_2}^2 , \qquad \lVert XY \rVert_{\psi_1} \le \lVert X \rVert_{\psi_2}\,\lVert Y \rVert_{\psi_2} , $$
yeter ki sağdaki her iki norm da sonlu olsun.
:::

::: proof
Birinci iddia tanımın kendisidir: $\mathbb{E}\exp(X^2/s^2) \le 2$, $s$'nin $\lVert X \rVert_{\psi_2}$ için kabul edilebilir olduğunu, aynı zamanda $s^2$'nin $\lVert X^2 \rVert_{\psi_1}$ için kabul edilebilir olduğunu söyler. İkinci iddia için $a$ ve $b$, $X$ ve $Y$'nin normları olsun. Bunlardan biri 0 ise hemen hemen kesinlikle $XY = 0$ olur. Aksi hâlde $\frac{|XY|}{ab} \le \frac{X^2}{2a^2} + \frac{Y^2}{2b^2}$ olur ve Cauchy-Schwarz eşitsizliği şunu verir:
$$ \mathbb{E}\exp\Big(\frac{|XY|}{ab}\Big) \le \mathbb{E}\Big[e^{X^2/(2a^2)}\,e^{Y^2/(2b^2)}\Big] \le \Big(\mathbb{E}\,e^{X^2/a^2}\Big)^{1/2}\Big(\mathbb{E}\,e^{Y^2/b^2}\Big)^{1/2} \le \sqrt{2}\,\sqrt{2} = 2 . $$
:::

Lemma bağımsızlık gerektirmez. Örneğin $\lVert g^2 \rVert_{\psi_1} = \frac{8}{3}$ olur ve merkezleme ile $\lVert g^2 - 1 \rVert_{\psi_1} \le \frac{16}{3}$ elde edilir.

Her alt Gauss değişken alt üsteldir, çünkü $\lVert X \rVert_{\psi_1} = \lVert X \cdot 1 \rVert_{\psi_1} \le \lVert X \rVert_{\psi_2}/\sqrt{\log 2}$. Karşıtı yanlıştır. $g^3$ gibi değişkenler alt üstel bile değildir.

::: check chk:sgv-psi1
1. $X$, beklenen değeri $\mu$ olan üstel dağılıma sahip olsun. $\lVert X \rVert_{\psi_1}$ ve $\lVert \sqrt{X} \rVert_{\psi_2}$ değerlerini bulun.
2. $g$ ve $g'$ bağımsız standart Gauss değişkenleri olsun. $\lVert gg' \rVert_{\psi_1}$ ve $\mathbb{P}(|gg'| \ge t)$ için birer üst sınır bulun.
:::
