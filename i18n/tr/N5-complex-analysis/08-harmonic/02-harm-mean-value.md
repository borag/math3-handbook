---
title: Ortalama değer özelliği
source: content/N5-complex-analysis/08-harmonic/02-harm-mean-value.md
source_hash: "ac4b145b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Holomorf bir fonksiyonun bir çemberin merkezindeki değeri, çember üzerindeki değerlerinin ortalamasıdır (@prop:cif-mean-value). Holomorf fonksiyonların gerçek kısımları bu özelliği devralır, harmonik fonksiyonlar da öyle.

## Bir çember üzerindeki ortalama

::: definition def:harm-mean-value-property (Ortalama değer özelliği)
$U$ açık kümesi üzerinde sürekli bir $u \colon U \to \mathbb{R}$ fonksiyonu verilsin. Her $a \in U$ için şu koşulu sağlayan bir $\rho_a > 0$ yarıçapı varsa, $u$ fonksiyonunun **ortalama değer özelliği** (mean value property) vardır:
$$ u(a) = \frac{1}{2\pi} \int_0^{2\pi} u(a + re^{it}) \, dt \qquad \text{şu değerler için: } 0 < r < \rho_a . $$ {#eq:harm-mean}
:::

::: lean def:harm-mean-value-property
:::

Tanım ortalamayı yalnızca küçük çemberlerde ister. Harmonik fonksiyonlarda bu, iç bölgeleriyle birlikte $U$ içinde kalan bütün çemberlerde geçerlidir.

::: theorem thm:harm-mean-value (Harmonik fonksiyonlar için ortalama değer teoremi)
$u$, $U$ açık kümesi üzerinde harmonik olsun ve $\bar D(a, r) \subseteq U$ olsun. O zaman bu $r$ için @eq:harm-mean geçerlidir. Özel olarak $u$'nun ortalama değer özelliği vardır.
:::

::: proof
Kapalı disk kompakttır ve $U$ açıktır, bu yüzden bir $R > r$ için $D(a, R) \subseteq U$ olur. @thm:harm-conjugate-exists gereğince $D(a, R)$ üzerinde $\operatorname{Re} f = u$ olan holomorf bir $f$ vardır. @eq:cif-mean-value eşitliğinde gerçek kısımları alın.
:::

::: lean thm:harm-mean-value
:::

@fig:harm-mean-value, harmonik bir fonksiyonun bir çember üzerindeki değerlerini gösterir. Değerler merkezdeki değerin hem üstünde hem altında yer alır ve üstteki ve alttaki alanlar eşittir.

::: figure fig:harm-mean-value {fig=n5-harm-mean-value width=0.6}
$u = e^x \cos y$ harmonik fonksiyonunun, $a = 0.5 + 0.3i$ merkezli birim çember üzerindeki $0 \le t \le 2\pi$ için $u(a + e^{it})$ değerleri. Yatay doğru, merkezdeki $u(a) = e^{0.5} \cos 0.3 \approx 1.575$ değeridir ve eğrinin ortalaması aynı sayıdır.
:::

## Maksimum ilkesi

::: theorem thm:harm-maximum (Maksimum ilkesi)
$U$ bir bölge ve $u$, $U$ üzerinde harmonik olsun.

1. $u$'nun, $U$ içindeki bir noktada yerel maksimumu ya da yerel minimumu varsa, $u$ bütün $U$ üzerinde sabittir.
2. $U$ sınırlıysa ve $u$, $\bar U$ üzerinde sürekli bir fonksiyona genişliyorsa, $u$, $\bar U$ üzerindeki maksimumunu ve minimumunu $\partial U$ sınırının noktalarında alır.
:::

::: proof
1. $u$'nun $D(a, \rho)$ üzerinde $u \le M$ olacak şekilde $M = u(a)$ yerel maksimumu olsun. $0 < r < \rho$ için @thm:harm-mean-value şunu verir:
$$ 0 = \frac{1}{2\pi} \int_0^{2\pi} \big( M - u(a + re^{it}) \big) \, dt . $$
İntegrand süreklidir ve negatif değildir, bu yüzden $0$'dır. Böylece $D(a, \rho)$ üzerinde $u = M$ olur.

$E$, $U$ içinde $u = M$ olan bir komşuluğa sahip noktaların kümesi olsun. $E$ açıktır ve $a$'yı içerir. $b \in U$, $E$'nin noktalarının bir limiti olsun ve $D(b, s) \subseteq U$ diskini alın. Bu disk üzerinde, holomorf bir $f$ için $u = \operatorname{Re} f$ olur. Disk, $E$ ile boş olmayan bir açık kümede kesişir ve orada $f' = u_x - iu_y = 0$ olur. [[identity-theorem]] gereğince $D(b, s)$ üzerinde $f' = 0$ olur, dolayısıyla $f$ sabittir ve $b \in E$ olur. Yani $E$, $U$ içinde kapalıdır. $U$ bölgesi bağlantılıdır, bu yüzden $E = U$ olur. Yerel minimum için bunu $-u$'ya uygulayın.

2. $\bar U$ kümesi kompakttır, bu yüzden $u$ maksimumunu bir $b$ noktasında alır. $b \in U$ ise 1. madde $u$'yu $U$ üzerinde sabit yapar, süreklilikle de $\bar U$ üzerinde sabit yapar. O zaman maksimum $\partial U$ üzerinde de alınır. $U$ sınırlı olduğundan $\partial U$ boş değildir. Aynısı minimum için de geçerlidir.
:::

::: lean thm:harm-maximum
:::

1\. maddenin ispatı daha fazlasını gösterir: bir bölge üzerinde harmonik olan ve boş olmayan bir açık alt kümede sabit olan bir fonksiyon sabittir. N2, 2. maddeyi başka bir yöntemle ispatlamıştı (@prop:hder-no-interior-max).

## Dirichlet problemi

::: definition def:harm-dirichlet-problem (Dirichlet problemi)
$U$ sınırlı bir bölge ve $g \colon \partial U \to \mathbb{R}$ sürekli olsun. $U$ ve $g$ için **Dirichlet problemi** (Dirichlet problem), $\bar U$ üzerinde sürekli, $U$ üzerinde harmonik ve $\partial U$ üzerinde $g$'ye eşit olan bir $u$ fonksiyonu arar.
:::

::: lean def:harm-dirichlet-problem
:::

Fizikte $g$, bir levhanın kenarında sabit tutulan bir sıcaklıktır ve $u$ içerideki durağan sıcaklıktır. Ya da $g$, yük içermeyen bir bölgenin sınırındaki elektrik potansiyelidir ve $u$ içerideki potansiyeldir. @sec:harm-physics bu modellere geri döner.

::: corollary cor:harm-uniqueness (Dirichlet problemi için teklik)
Sınırlı bir bölge için Dirichlet probleminin en çok bir çözümü vardır.
:::

::: proof
$u_1$ ve $u_2$ çözümler olsun. O zaman $w = u_1 - u_2$, $\bar U$ üzerinde sürekli, $U$ üzerinde harmonik ve $\partial U$ üzerinde $0$'dır. @thm:harm-maximum gereğince $\bar U$ üzerindeki maksimumu ve minimumu $0$'dır. Yani $w = 0$.
:::

::: lean cor:harm-uniqueness
:::

Sonuç kararlılığı da verir. $u_1$ ve $u_2$, sınır değerleri $g_1$ ve $g_2$ olan problemi çözüyorsa, $\bar U$ üzerinde $|u_1 - u_2| \le \max_{\partial U} |g_1 - g_2|$ olur. Sınır değerlerindeki küçük hatalar içeride küçük hatalar verir.

Varlık daha zordur. Disk için @sec:harm-dirichlet çözümü bir integral olarak yazar. Sınırlı genel bir bölge için problemin çözümü olmayabilir. Delinmiş disk $0 < |z| < 1$ bir örnektir: @exr:harm-perron sizden bunu göstermenizi ve Perron yönteminin ne zaman başarılı olduğunu görmenizi ister.

Teklik için sınırlılık gerekir. Üst yarı düzlemde $u = 0$ ve $u = \operatorname{Im} z$ ikisi de harmoniktir ve ikisi de gerçek eksen üzerinde sıfırdır.

::: check chk:harm-mean-value
1. $u = x^2 - y^2$, $a = 0$ ve her $r > 0$ için @eq:harm-mean eşitliğini doğrudan integral alarak kontrol edin.
2. $u$, $D(0, 2)$ üzerinde harmonik olsun ve $|z| = 1$ çemberi üzerinde $u = 3$ olsun. $u(0)$ kaçtır? $D(0, 1)$ üzerinde $u$ nedir?
3. $D(0, 1)$ üzerinde sabit olmayan bir harmonik fonksiyon, $D(0, 1/2)$ üzerindeki en büyük değerini $0$ noktasında alabilir mi?
:::
