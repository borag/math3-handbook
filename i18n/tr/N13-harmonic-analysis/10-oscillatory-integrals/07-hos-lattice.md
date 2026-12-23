---
title: "Kafes noktaları"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/07-hos-lattice.md
source_hash: "3bc762c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çember problemi

$N(R)$, $|k| \le R$ olan $k \in \mathbb{Z}^2$ noktalarının sayısı olsun. Her noktanın çevresine kenarı $1$ olan bir kare koyun. Karelerin toplam alanı $N(R)$'dir. Kareler, yarıçapı $R + \frac{\sqrt2}{2}$ olan diskin içindedir ve yarıçapı $R - \frac{\sqrt2}{2}$ olan diski örter. Demek ki
$$ |N(R) - \pi R^2| \le \pi \big( \sqrt2 \, R + \tfrac12 \big) . $$ {#eq:hos-gauss-bound}
@fig:hos-lattice, $R = 10$ durumunu gösteriyor. Hatanın en iyi üssü sorusu Gauss çember problemidir.

::: figure fig:hos-lattice {fig=n13-hos-lattice width=0.5}
Yarıçapı $10$ olan diskteki $317$ tam sayı noktası. Diskin alanı $314.16$'dır.
:::

::: algorithm alg:hos-lattice (Bir diskteki tam sayı noktalarını sayma)
Girdi: bir $R \ge 0$ tam sayısı.

1. $y = R$ ve $0$ sayımıyla başlayın. $x$, $0$'dan $R$'ye gitsin.
2. $x^2 + y^2 > R^2$ olduğu sürece $y$'yi $1$ azaltın. O zaman $x$'in sütununda $2y + 1$ nokta vardır.
3. $x = 0$ için $2y + 1$, $x > 0$ için $2(2y + 1)$ ekleyin; ikincisi $-x$'in sütununu da sayar.
:::

```go file=examples/N13/oscillatory/oscillatory.go region=lattice
y := r
for x := int64(0); x <= r; x++ {
    for x*x+y*y > r*r {
        y--
    }
    if x == 0 {
        count += 2*y + 1
    } else {
        count += 2 * (2*y + 1)
    }
}
```

Maliyet $O(R)$'dir ve sayım kesindir.

| $R$ | $N(R)$ | $N(R) - \pi R^2$ | $R^{2/3}$ |
| --- | --- | --- | --- |
| $10$ | $317$ | $2.84$ | $4.6$ |
| $100$ | $31417$ | $1.07$ | $21.5$ |
| $1000$ | $3141549$ | $-43.65$ | $100$ |
| $10000$ | $314159053$ | $-212.36$ | $464.2$ |

Hatalar $R$'den çok daha küçüktür; nedeni eğriliktir: çemberin yalnızca kısa parçaları tam sayı noktalarının bir sırası boyunca gider.

::: theorem thm:hos-lattice (Bir diskteki tam sayı noktaları) {lean="none: new; Mathlib has only the main term for lattice points in bounded sets"}
Öyle bir $C$ sabiti vardır ki bütün $R \ge 1$ için $|N(R) - \pi R^2| \le C R^{2/3}$'tür.
:::

Poisson toplama formülünü diskin $\chi_R$ gösterge fonksiyonuna uygularız. $k = 0$ frekansı $\pi R^2$ verir. $\chi_1$'in dönüşümünün büyüklüğü $|\xi|^{-3/2}$'dir ve $\sum_k |k|^{-3/2}$ ıraksar. Bu yüzden önce $\chi_R$'yi bir $\delta$ ölçeğinde pürüzsüzleştiririz. Bu, $\frac1\delta$'nın üstündeki frekansları keser ve $R\delta$ mertebesinde bir hataya mal olur. En iyi $\delta$ iki hatayı eşit yapar.

::: proof
*Diskin dönüşümü.* Şunu gösteririz:
$$ |\hat\chi_1(\xi)| \le C \, |\xi|^{-3/2} \qquad (\xi \ne 0) . $$ {#eq:hos-disc}
$x \mapsto \xi \, e^{-2\pi i x \cdot \xi}$ vektör alanının diverjansı $-2\pi i |\xi|^2 e^{-2\pi i x \cdot \xi}$'dir. Çemberin $x$'teki normali $x$'tir. Demek ki akı biçimindeki Green teoremi (@prop:green-flux-form) şunu verir:
$$ \hat\chi_1(\xi) = -\frac{1}{2\pi i |\xi|^2} \int_{S^1} (\xi \cdot x) \, e^{-2\pi i x \cdot \xi} \, d\sigma(x) . $$
İntegral, $\mu_j = x_j \sigma$ ölçüleriyle $\xi_1 \hat\mu_1(\xi) + \xi_2 \hat\mu_2(\xi)$'dir. $n = 2$ için @thm:hos-surface-decay gereğince modülü en çok $C |\xi| \, |\xi|^{-1/2}$'dir. Bu, @eq:hos-disc eşitsizliğini ispatlar. Ölçekleme gereğince $\chi_r$'nin dönüşümü $r^2 \hat\chi_1(r\xi)$'dir.

*Pürüzsüz sayım.* $\rho \in C_c^\infty(\mathbb{R}^2)$ negatif olmasın, desteği birim diskin içinde olsun ve $\int \rho \, dx = 1$ olsun. $0 < \delta \le 1$ ve $r > 0$ için $N_\delta(r) = \sum_{k \in \mathbb{Z}^2} (\chi_r * \rho_\delta)(k)$ olsun. $\chi_r * \rho_\delta$ fonksiyonu $C_c^\infty(\mathbb{R}^2)$'dedir ve dönüşümü $r^2 \hat\chi_1(r\xi) \, \hat\rho(\delta\xi)$'dir. @thm:psum-lattice teoremini $\mathbb{Z}^2$ kafesi ve $x = 0$ ile uygularız. $k = 0$ terimi $r^2 \hat\chi_1(0) \hat\rho(0) = \pi r^2$'dir. $\hat\rho$ bir Schwartz fonksiyonu olduğundan $|\hat\rho(\xi)| \le \frac{C}{1 + |\xi|}$'dir. Demek ki @eq:hos-disc gereğince
$$ |N_\delta(r) - \pi r^2| \le C r^2 \sum_{k \ne 0} (r|k|)^{-3/2} \, \frac{1}{1 + \delta|k|} = C r^{1/2} \sum_{k \ne 0} \frac{|k|^{-3/2}}{1 + \delta|k|} . $$
$2^j \le |k| < 2^{j+1}$ olan en çok $C 4^j$ tane $k$ noktası vardır ve bunların katkısı hem en çok $C 2^{j/2}$ hem de en çok $C 2^{-j/2} \delta^{-1}$'dir. Birinci sınırı $2^j \le \frac1\delta$ için, ikincisini $2^j > \frac1\delta$ için kullanırız. İki geometrik toplam da en çok $C\delta^{-1/2}$'dir. Buradan
$$ |N_\delta(r) - \pi r^2| \le C \, r^{1/2} \, \delta^{-1/2} \qquad (r > 0, \ 0 < \delta \le 1) . $$ {#eq:hos-smooth-count}

*Yukarıdan ve aşağıdan.* $R \ge 2$ ve $0 < \delta \le 1$ olsun. $(\chi_r * \rho_\delta)(x)$ değeri, $\chi_r$'nin, $x$'e uzaklığı en çok $\delta$ olan noktalar üzerinde bir ortalamasıdır. $|x| \le R$ ise bu noktaların hepsi yarıçapı $R + \delta$ olan disktedir. $|x| > R$ ise bunların hiçbiri yarıçapı $R - \delta$ olan diskte değildir. Demek ki
$$ \chi_{R - \delta} * \rho_\delta \le \chi_R \le \chi_{R + \delta} * \rho_\delta , \qquad N_\delta(R - \delta) \le N(R) \le N_\delta(R + \delta) . $$ {#eq:hos-sandwich}
Şimdi $r = R \pm \delta \le 2R$ için @eq:hos-smooth-count şunu verir:
$$ |N(R) - \pi R^2| \le \pi \big( (R + \delta)^2 - R^2 \big) + C (R/\delta)^{1/2} \le C \big( R\delta + (R/\delta)^{1/2} \big) . $$
İki terim $\delta = R^{-1/3}$ için eşittir ve o zaman ikisi de $R^{2/3}$'tür. $1 \le R \le 2$ için teorem, $N(R) \le 13$ olduğundan geçerlidir.
:::

@fig:hos-lattice-error, $R \le 1000$ tam sayıları için hataları gösteriyor. $|N(R) - \pi R^2|$'nin $R^{2/3}$'e oranının en büyüğü $2.60$'tır ve $R = 72$'dedir. Bu $1000$ hatanın $981$'i negatiftir. Bunun sezgisel bir nedeni vardır. Büyük $R$ için Poisson toplamındaki $k$ teriminin çarpanı yaklaşık $\cos(2\pi R|k| - \frac{3\pi}{4})$'tür; bunu burada ispatlamıyoruz. $R$ ve $|k|$ tam sayıysa bu çarpan $-\frac{1}{\sqrt2}$'dir.

::: figure fig:hos-lattice-error {fig=n13-hos-lattice-error width=0.9}
$1$'den $1000$'e $R$ tam sayıları için $N(R) - \pi R^2$ hatası, $\pm R^{2/3}$ eğrileriyle (kesikli) birlikte.
:::

Sanı, her $\varepsilon > 0$ için $O(R^{1/2 + \varepsilon})$'dur ve hâlâ çözülmemiştir. Huxley, üstel toplamlarla $\frac{131}{208} = 0.6298$ üssünü elde etti [@huxley2003] (@exr:hos-huxley). Yuvarlar için aynı ispat işe yarar (@exr:hos-ball).

::: check chk:hos-lattice
1. $\chi_1$'in dönüşümü yalnızca $O(|\xi|^{-1})$ olsaydı hangi $\delta$'yı seçerdik? Hangi sınır çıkardı?
2. Poisson toplama formülünü neden $\chi_R$'nin kendisine uygulamayız?
3. $R$ bir tam sayı olmak üzere $|x_1|, |x_2| \le R$ karesindeki tam sayı noktalarının sayısını hesaplayın ve alanla karşılaştırın.
:::
