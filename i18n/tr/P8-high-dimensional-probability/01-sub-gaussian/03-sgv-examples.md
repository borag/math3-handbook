---
title: Bilinen değişkenlerin normları
source: content/P8-high-dimensional-probability/01-sub-gaussian/03-sgv-examples.md
source_hash: "47258b1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verilen bir dağılım için $s \mapsto \mathbb{E}\exp(X^2/s^2)$ fonksiyonu azalır ve norm, bu fonksiyonun 2 düzeyinden geçtiği yerdir.

::: example ex:sgv-norms (Dört norm)
1. $\varepsilon_1$ bir rastgele işaret olsun, yani her biri $\frac{1}{2}$ olasılıkla $\varepsilon_1 = \pm 1$ olsun. O zaman $\varepsilon_1^2 = 1$ olur ve $e^{1/s^2} = 2$ eşitliği $\lVert \varepsilon_1 \rVert_{\psi_2} = 1/\sqrt{\log 2} \approx 1.2011$ verir.
2. $g$ bir standart Gauss değişkeni olsun. @thm:sgv-equivalence ispatındaki integral gereğince $\mathbb{E}\exp(g^2/s^2) = (1 - 2/s^2)^{-1/2}$ eşitliği $s^2 > 2$ için geçerlidir. Bu değer, $1 - 2/s^2 = \frac{1}{4}$ olduğunda 2'dir, dolayısıyla $\lVert g \rVert_{\psi_2} = \sqrt{8/3} \approx 1.6330$ olur. Ortalaması 0 ve varyansı $\sigma^2$ olan bir Gauss değişkeninin normu $\sigma\sqrt{8/3}$'tür.
3. $X$, $a$ ve $-a$ değerlerinin her birini $q$ olasılıkla, diğer durumlarda da 0 değerini alsın; burada $a > 0$ ve $0 < q \le \frac{1}{2}$ olsun. O zaman $1 - 2q + 2q\,e^{a^2/s^2} = 2$ eşitliği şunu verir:
$$ \lVert X \rVert_{\psi_2} = \frac{a}{\sqrt{\log(1 + \frac{1}{2q})}} . $$ {#eq:sgv-three-points}
4. $X$, $[-1, 1]$ üzerinde düzgün dağılımlı olsun. $\int_0^1 e^{x^2/s^2}\,dx = 2$ denkleminin kapalı formda bir çözümü yoktur. @sec:sgv-computing kısmındaki program $0.7727$ verir (ayrıca @exr:sgv-uniform alıştırmasına bakın).
:::

Küçük bir $q$ için üçüncü dağılıma bakın. Standart sapması $a\sqrt{2q}$'dur ve bu, normundan çok daha küçüktür: $a = 1$ ve $q = 0.05$ için iki sayı $0.316$ ve $0.646$'dır. Norm, seyrek görülen büyük değerleri görür, varyans ise onları neredeyse hiç görmez. $a = 1/\sqrt{2q}$ için varyans her $q$ için 1'dir, ama $q \to 0$ iken norm sonsuza ıraksar. Bu yüzden sabiti norma bağlı olan bir teorem, varyans için bir sınırdan fazlasını gerektirir. @fig:sgv-psi2 birinci, ikinci ve dördüncü dağılımı gösterir.

::: figure fig:sgv-psi2 {fig=p8-sgv-psi2 width=0.8}
$s \mapsto \mathbb{E}\exp(X^2/s^2)$ fonksiyonu: $[-1, 1]$ üzerindeki düzgün dağılım (soldaki eğri), bir rastgele işaret (ortadaki) ve bir standart Gauss değişkeni (sağdaki) için. Her eğri 2 düzeyinden (kesikli) alt Gauss normunda geçer: $0.773$, $1.201$ ve $1.633$. Gauss eğrisi $s = \sqrt{2}$ noktasında sonsuza gider.
:::

## Bu bir normdur

::: proposition prop:sgv-norm (Alt Gauss normu için kurallar) {lean="none: Mathlib has no Orlicz norm"}
1. Hemen hemen kesin olarak eşit olan değişkenler özdeş sayılırsa, bir olasılık uzayı üzerindeki alt Gauss değişkenler bir vektör uzayı oluşturur ve $\lVert \cdot \rVert_{\psi_2}$ bu uzay üzerinde bir normdur. Hemen hemen kesin olarak $|X| \le |Y|$ ise $\lVert X \rVert_{\psi_2} \le \lVert Y \rVert_{\psi_2}$ olur.
2. Hemen hemen kesin olarak $|X| \le M$ ise $\lVert X \rVert_{\psi_2} \le M/\sqrt{\log 2}$ olur.
3. $\mathbb{E}[X^2] \le \lVert X \rVert_{\psi_2}^2$.
4. $\lVert X - \mathbb{E}[X] \rVert_{\psi_2} \le 2\lVert X \rVert_{\psi_2}$.
:::

::: proof
1. Normu 0 olan değişkenin yalnızca $X = 0$ olduğunu tanımdan sonra gördük. $\lVert aX \rVert_{\psi_2} = |a|\,\lVert X \rVert_{\psi_2}$ kuralı ve monotonluk tanımdan çıkar. Üçgen eşitsizliği için $a = \lVert X \rVert_{\psi_2}$ ve $b = \lVert Y \rVert_{\psi_2}$ olsun. Bunlardan biri $\infty$ ise ya da biri 0 ve ona ait değişken hemen hemen kesin olarak 0 ise ispatlanacak bir şey yoktur. Şimdi her ikisi de pozitif ve sonlu olsun. $x \mapsto e^{x^2}$ fonksiyonu dışbükeydir ve $x \ge 0$ için artandır. Dolayısıyla şu geçerlidir:
$$ \exp\Big(\frac{(X + Y)^2}{(a + b)^2}\Big) \le \exp\Big(\Big(\frac{a}{a + b}\cdot\frac{|X|}{a} + \frac{b}{a + b}\cdot\frac{|Y|}{b}\Big)^2\Big) \le \frac{a}{a + b}\,e^{X^2/a^2} + \frac{b}{a + b}\,e^{Y^2/b^2} . $$
@eq:sgv-attained gereğince sağ tarafın beklenen değeri en çok 2'dir, dolayısıyla $\lVert X + Y \rVert_{\psi_2} \le a + b$ olur.
2. $s = M/\sqrt{\log 2}$ için $\exp(X^2/s^2) \le e^{\log 2} = 2$ elde ederiz.
3. $K = \lVert X \rVert_{\psi_2} > 0$ için $1 + x \le e^x$ eşitsizliği $1 + \mathbb{E}[X^2]/K^2 \le \mathbb{E}\exp(X^2/K^2) \le 2$ verir.
4. $K = \lVert X \rVert_{\psi_2} > 0$ ve $m = \mathbb{E}[X]$ olsun. Dışbükey $x \mapsto e^{x^2/K^2}$ fonksiyonu için Jensen eşitsizliği $e^{m^2/K^2} \le 2$ verir. Dolayısıyla sabit $m$ değişkeninin normu en çok $K$'dir ve üçgen eşitsizliği $\lVert X - m \rVert_{\psi_2} \le 2K$ verir.
:::

Madde 4, 2 çarpanı karşılığında ortalamayı çıkarmamıza izin verir. Bu adıma merkezleme denir. Bu adım olmadan $\mathbb{E}[e^{\lambda X}] \le e^{K^2\lambda^2}$ sınırı yanlıştır; @fig:sgv-centring bunu bir madenî para için gösterir. $1 + \varepsilon_1$ değişkeninin değerleri 0 ve 2, ortalaması 1, normu $K = 2/\sqrt{\log 3} \approx 1.908$'dir. $\lambda = 0$ yakınında moment üreten fonksiyonu $1 + \lambda + O(\lambda^2)$'dir, $e^{K^2\lambda^2}$ ise yalnızca $1 + O(\lambda^2)$'dir.

::: figure fig:sgv-centring {fig=p8-sgv-centring width=1.0 panels=2}
Merkezleme. (a) Bir rastgele işaret için $\mathbb{E}[e^{\lambda\varepsilon_1}] = \cosh\lambda$ (düz çizgi), $e^{\lambda^2/2}$ eğrisinin (kesikli) altında ve $K^2 = 1/\log 2$ olmak üzere $e^{K^2\lambda^2}$ eğrisinin (noktalı) çok altında kalır. (b) $1 + \varepsilon_1$ değişkeninin ortalaması 1, normu $K = 1.908$'dir. $\frac{1}{2}(1 + e^{2\lambda})$ fonksiyonu (düz çizgi), 0'dan işaretli $\lambda = 0.3175$ noktasına kadar $e^{K^2\lambda^2}$ eğrisinin (noktalı) üstündedir.
:::

::: check chk:sgv-examples
1. 1 ve 0 değerlerinin her birini $\frac{1}{2}$ olasılıkla alan $X$ için $\lVert X \rVert_{\psi_2}$ normunu bulun; aynısını $X - \frac{1}{2}$ için de yapın.
2. Ortalaması 3 ve varyansı 4 olan bir Gauss değişkeninin normu için bir üst sınır bulun.
:::
