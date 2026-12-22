---
title: "Alıştırmalar"
source: content/C5-data-analysis/01-data-as-matrices/exercises.md
source_hash: "da91c52f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dmx-encode-three {level=1}
Bir sütunda kırmızı, yeşil, mavi, yeşil, kırmızı, kırmızı renkleri vardır. Sütunun one-hot kodlaması olan $E$'yi yazın. Sabit terimli ve bu değişkenli bir tasarım matrisi kaç sütun ister ve $[\mathbf{1} \ E]$'nin rankı kaçtır?
:::

::: exercise exr:dmx-mahalanobis-2x2 {level=1}
$S = \begin{bmatrix} 4 & 2 \\ 2 & 3 \end{bmatrix}$, $x = (2, 1)$ ve $y = (0, 0)$ olsun. $d_M(x, y)$'yi hesaplayın ve $\lVert x - y \rVert_2$ ile karşılaştırın. Mahalanobis uzaklığı neden daha küçüktür?
:::

::: exercise exr:dmx-rescaled-copy {level=1}
$u \in \mathbb{R}^n$, varyansı pozitif olan bir sütun, $a \ne 0$ ile $v = a u + b \mathbf{1}$ olsun. $u$ ile $v$'nin örneklem korelasyonunun $a$'nın işareti olduğunu gösterin.
:::

::: exercise exr:dmx-one-hot-rank {level=2}
@prop:dmx-one-hot-rank önermesini $[\mathbf{1} \ E]$'nin Gram matrisinden yeniden ispatlayın. Sonra $E$ ve $F$, $k$ ve $l$ düzeyli iki değişkenin one-hot kodlamaları olsun ve $kl$ düzey çiftinin hepsi geçsin. $[\mathbf{1} \ E \ F]$'nin rankının $k + l - 1$ olduğunu gösterin.
:::

::: exercise exr:dmx-mahalanobis-invariance {level=2}
@thm:dmx-mahalanobis-invariance teoremini ikinci bir yolla ispatlayın. $X$ ve $Y$'yi $L_X$ ve $L_Y$ Cholesky çarpanlarıyla beyazlatın ve $Q = L_Y^{-1} A L_X$'in ortogonal olduğunu gösterin.
:::

::: exercise exr:dmx-gram-distance {level=2}
@thm:dmx-gram-distance teoremini, $\mathbb{R}^n$'nin $e_i$ standart taban vektörleriyle, $d_{ij} = (e_i - e_j)^{\mathsf T} G (e_i - e_j)$ eşitliğinden ispatlayın. Sonra $J \mathbf{1} = 0$ olduğunu gösterin ve $-\frac12 J D J = J G J = X_c X_c^{\mathsf T}$ sonucunu çıkarın.
:::

::: exercise exr:dmx-mean-imputation {level=2}
@prop:dmx-mean-imputation önermesinde $n - m$ boşluğu $\bar{x}_m$ yerine bir $c$ sabitiyle doldurun. Doldurulmuş sütunun kendi ortalamasından sapmalarının kareleri toplamının $(m - 1) s_m^2 + \frac{m(n - m)}{n} (\bar{x}_m - c)^2$ olduğunu gösterin. Hangi $c$ en küçük varyansı verir?
:::

::: exercise exr:dmx-distance-concentration {level=3}
@thm:dmx-distance-concentration teoreminde $n = n_d$, $d$ ile büyüsün. $n_d / d \to 0$ iken sonucun geçerli olduğunu gösterin. $\xi$ sınırlıysa, Hoeffding eşitsizliğini kullanarak $\log(n_d)/d \to 0$ olmasının yettiğini gösterin.
:::

::: exercise exr:dmx-whitening {level=3}
@prop:dmx-whitening önermesini ispatlayın. Ayrıca $\Lambda^{-1/2} V^{\mathsf T}(x_i - \bar{x})$ PCA beyazlatmasının Cholesky beyazlatmasından yalnızca bir ortogonal matris çarpanıyla ayrıldığını gösterin.
:::

::: exercise exr:dmx-ball-volume {level=3}
@prop:dmx-ball-volume önermesini ispatlayın. İlk iki koordinat üzerinden kutupsal biçimde integral alarak $V_d = V_{d-2} \cdot 2\pi/d$ olduğunu gösterin ve formülü $d = 1$ ve $d = 2$ için kontrol edin. Stirling formülünden $V_d \to 0$ ve $V_d/2^d \to 0$ sonuçlarını çıkarın.
:::

::: exercise exr:dmx-star {level=3}
Yıldızın merkezi $c$, yaprakları $a_1, a_2, a_3$ olsun; yol uzaklıkları merkezden bir yaprağa 1, yapraklar arasında 2 olsun. Bu uzaklıkların üçgen eşitsizliğini sağladığını gösterin. Üçgen eşitsizliğindeki eşitlik durumunu kullanarak, hiçbir Öklid uzayında aralarındaki uzaklıklar bunlar olan noktalar bulunmadığını gösterin.
:::

::: exercise exr:dmx-schoenberg {level=4 source=schoenberg1935}
$D$, $n$ boyutlu bir benzemezlik matrisi olsun. Schoenberg teoremini ispatlayın: $d_{ij} = \lVert x_i - x_j \rVert_2^2$ olan $x_1, \ldots, x_n \in \mathbb{R}^k$ noktaları ancak ve ancak $-\frac12 J D J$ pozitif yarı tanımlı ve rankı en çok $k$ ise vardır.
:::

::: exercise exr:dmx-rubin {level=4 source=rubin1976}
Verinin dağılımının bir $\theta$ parametresi, veri verildiğinde $R$'nin dağılımının ise ayrı bir $\phi$ parametresi olsun. MAR altında, $\theta$'nın $X_{\mathrm{obs}}$ ve $R$'den elde edilen olabilirliğinin, $R$ göz ardı edilerek $X_{\mathrm{obs}}$'tan elde edilen olabilirlikle orantılı olduğunu gösterin. $R$'yi göz ardı etmenin bir ortalamanın kestirimini yanlı yaptığı bir MNAR örneği verin.
:::

::: exercise exr:dmx-compute-shares {level=2 compute=true}
`examples/C5/describe` paketini kullanarak, dört penguen ölçümünün varyans paylarını ham veri için, standartlaştırılmış veri için ve kütlenin kilogram cinsinden olduğu veri için hesaplayın. Her birinci temel doğrultuyu açıklayın.
:::

::: exercise exr:dmx-lean {level=2 lean=true}
Her gerçek $X$ matrisi için $X^{\mathsf T} X$'in pozitif yarı tanımlı olduğunu Lean'de, Mathlib ile ispatlayın. `Matrix.posSemidef_conjTranspose_mul_self` kullanın.
:::

::: lean exr:dmx-lean
:::

::: exercise exr:dmx-iris-correlation {level=1 compute=true}
Dört iris ölçümünün örneklem korelasyon matrisini hesaplayın. En büyük korelasyon hangi çiftindir? Onu her türün içinde yeniden hesaplayın ve karşılaştırın.
:::

::: exercise exr:dmx-penguin-mahalanobis {level=2 compute=true}
Her penguen türü için, her kuşun kendi türünün ortalamasına Mahalanobis uzaklığını o türün kovaryansıyla hesaplayın. Her türün en uzak kuşu hangisidir ve bu bir hata mıdır, yoksa gerçek bir kuş mudur?
:::

::: exercise exr:dmx-digits-ratio {level=2 compute=true}
@sec:dmx-dimension kısmı, rakam görüntüleri için en büyük uzaklığın en küçük uzaklığa oranının ortancasını 4.12 bulur. Koordinatları $[0, 1]$ üzerinde düzgün dağılımlı ve bağımsız olan $d$ boyutlu 1797 nokta alın. Ortanca oranın 4.12'nin altına indiği en küçük $d$'yi bulun ve bu $d$'nin rakamlar hakkında bize ne söylediğini açıklayın.
:::

## Konuşalım

- Bir çalışma arkadaşınız her analizden önce her sütunu standartlaştırıyor. Ondan ne zaman bunu bırakmasını istersiniz?
- Ortalama atama birçok programın varsayılan seçimidir. Onu kabul etmeden önce neyi kontrol edersiniz?
- Veri MAR'ı MNAR'dan ayırt edemez. Bir raporda bunlardan biri lehine nasıl bir gerekçe sunarsınız?
