---
title: Her ekvatorun yakınında
source: content/P8-high-dimensional-probability/03-concentration/01-cms-opening.md
source_hash: "423d7171"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kürenin bir ekvatordan uzak olan kısmı ne kadar büyüktür? Bir $u$ birim vektörü ve bir $\varepsilon \in [0, 1]$ sayısı için, $S^{n-1}$ küresinin $\langle \xi, u \rangle \ge \varepsilon$ koşulunu sağlayan $\xi$ noktalarının kümesine **küre takkesi** (spherical cap) denir. $u$ vektörü takkenin merkezidir ve $\varepsilon = 0$ kürenin bir yarısını verir.

@eq:rvd-sphere-tail eşitsizliği gereğince iki takkenin birlikte ölçüsü en çok $2 e^{-3n\varepsilon^2/8}$ olur. İki hacmin karşılaştırılması daha iyi bir üs verir.

::: proposition prop:cms-cap (Bir takkenin ölçüsü) {lean="none: Mathlib has the surface measure but no caps"}
$n \ge 1$ olsun, $u \in \mathbb{R}^n$ bir birim vektör olsun ve $0 \le \varepsilon \le 1$ olsun. O zaman şu geçerlidir:
$$ \sigma_{n-1}\big( \{ \xi \in S^{n-1} : \langle \xi, u \rangle \ge \varepsilon \} \big) \le e^{-n \varepsilon^2 / 2} . $$ {#eq:cms-cap}
:::

Bir $A \subseteq S^{n-1}$ kümesinin ölçüsü, $A$ üzerindeki koninin birim yuvardan aldığı paydır. @fig:cms-cap bu koninin daha küçük yarıçaplı bir yuvarın içine sığdığını gösteriyor. Yüksek boyutta bu yuvarın hacmi çok daha küçüktür.

::: figure fig:cms-cap {fig=p8-cms-cap width=0.62}
$\varepsilon = 0.45$ için $\langle \xi, u \rangle \ge \varepsilon$ takkesi (kalın) ve üzerindeki koni (boyalı). Ok $u$ vektörüdür. Gri kiriş takkenin iki ucunu birleştirir. Koni, merkezi $\varepsilon u$ ve yarıçapı $\sqrt{1 - \varepsilon^2} = 0.893$ olan yuvarın içindedir ve bu yuvarın sınırı (kesikli) bu uçlardan geçer.
:::

::: proof
$\varepsilon = 0$ için sınır $1$'dir. $\varepsilon > 0$ olsun, $A$ takke olsun ve $K = \{ r\xi : 0 < r \le 1, \ \xi \in A \}$ onun üzerindeki koni olsun. Yüzey ölçüsünün tanımı (@def:cvar-surface-measure) gereğince $\sigma_{n-1}(A)$, $K$'nin hacminin birim yuvarın hacmine bölümüdür. $K$'yi içeren, $\rho$ yarıçaplı bir yuvar buluruz. O zaman $\sigma_{n-1}(A) \le \rho^n$ olur.

*$\varepsilon \le 1/\sqrt2$ durumu.* Merkezi $\varepsilon u$ ve yarıçapı $\rho = \sqrt{1 - \varepsilon^2}$ olan yuvarı alalım. $K$ içindeki $x = r\xi$ için şu geçerlidir:
$$ \lvert x - \varepsilon u \rvert^2 = r^2 - 2 r \varepsilon \langle \xi, u \rangle + \varepsilon^2 \le r^2 - 2 r \varepsilon^2 + \varepsilon^2 . $$
Sağ taraf $r$'nin dışbükey bir fonksiyonudur, bu yüzden $[0, 1]$ üzerinde en çok uçlardaki değerlerinin büyüğü kadardır. Bu değerler $\varepsilon^2$ ve $1 - \varepsilon^2$'dir ve burada $\varepsilon^2 \le 1 - \varepsilon^2$ olur. Demek ki $K$ yuvarın içindedir ve $\sigma_{n-1}(A) \le (1 - \varepsilon^2)^{n/2} \le e^{-n\varepsilon^2/2}$ olur.

*$\varepsilon > 1/\sqrt2$ durumu.* Merkezi $u/(2\varepsilon)$ ve yarıçapı $\rho = 1/(2\varepsilon)$ olan yuvarı alalım. $K$ içindeki $x = r\xi$ için şu geçerlidir:
$$ \Big\lvert x - \frac{u}{2\varepsilon} \Big\rvert^2 = r^2 - \frac{r}{\varepsilon} \langle \xi, u \rangle + \frac{1}{4\varepsilon^2} \le r^2 - r + \frac{1}{4\varepsilon^2} \le \frac{1}{4\varepsilon^2} . $$
Demek ki $\sigma_{n-1}(A) \le (2\varepsilon)^{-n}$ olur. $\log(2\varepsilon) - \varepsilon^2/2$ fonksiyonu $(0, 1]$ üzerinde artar ve $1/\sqrt2$ noktasındaki değeri $\frac12 \log 2 - \frac14 > 0$ olur. Bu yüzden $(2\varepsilon)^{-n} \le e^{-n\varepsilon^2/2}$ olur.
:::

::: example ex:cms-band (Kuşağın ölçüsü)
Karşılıklı iki takke $\sigma_{n-1}(\lvert x_1 \rvert \le \varepsilon) \ge 1 - 2e^{-n\varepsilon^2/2}$ eşitsizliğini verir. $\varepsilon = \frac1{10}$ için @sec:cms-computing kısmındaki `Band` fonksiyonu ölçünün kendisini hesaplar.

| $n$ | $3$ | $30$ | $100$ | $1000$ | $10\,000$ |
| --- | --- | --- | --- | --- | --- |
| kuşağın ölçüsü | $0.100$ | $0.408$ | $0.680$ | $0.998$ | $1 - 1.2 \cdot 10^{-23}$ |
| $1 - 2e^{-n/200}$ | $-0.97$ | $-0.72$ | $-0.21$ | $0.987$ | $1 - 3.9 \cdot 10^{-22}$ |

Sınır yalnızca $n \varepsilon^2 > 2 \log 2$ ise, burada $n > 138$ için, bir şey söyler. $3$ boyutta ölçü, Arşimet'in bir kürenin kuşakları hakkındaki teoremi gereğince kesin olarak $\varepsilon$'dur (@exr:cms-archimedes).
:::

@prop:rvd-gallery gereğince $\mathbb{E} \, \theta_1^2 = \frac1n$ olur. Demek ki tipik bir noktanın yüksekliği $1/\sqrt n$ mertebesindedir ve genişliği sabit olan bir kuşak büyük $n$ için geniştir.

Hiçbir ekvator özel değildir. $u_1, \ldots, u_N$ birim vektörleri için birleşim sınırı, $\theta$'nın $N$ tane $\lvert \langle \xi, u_j \rangle \rvert \le \varepsilon$ kuşağının hepsinde en az $1 - 2N e^{-n\varepsilon^2/2}$ olasılıkla bulunduğunu gösterir. $\varepsilon < 1$ için hiçbir $\theta$ noktası bütün $u$'ların kuşaklarında aynı anda bulunmaz, çünkü $u = \theta$ için $\langle \theta, u \rangle = 1$ olur.

::: check chk:cms-opening
1. @eq:cms-cap eşitsizliği $n = 1$ için ne söyler ve takkenin ölçüsü nedir?
2. @eq:cms-cap eşitsizliği, $\varepsilon = \frac1{10}$ olan takke için hangi $n$ değerlerinde en çok $10^{-6}$ verir?
3. İspattaki ilk yuvar $\varepsilon > 1/\sqrt2$ için koniyi neden içermez?
:::
