---
title: Avcılar ve av hayvanları
source: content/N4-ordinary-differential-equations/11-phase-plane/04-phpl-lotka-volterra.md
source_hash: "50eb4f27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1920'li yıllarda Lotka ve Volterra, farklı nedenlerle, bir av ile bir avcının aynı modelini yazdılar. Lotka kimya alanından geliyordu ve periyodik davranış gösteren tepkimeler arıyordu. Volterra'dan ise biyolog D'Ancona, avlanmanın azaldığı Birinci Dünya Savaşı yıllarında Adriyatik'teki balık avında avcıların oranının neden arttığını açıklamasını istedi. Modelin bir ilk integrali vardır, bu yüzden @sec:phpl-conservative kısmındaki yöntemler uygulanır ve @sec:phpl-nullclines kısmındaki sıfır eğimli eğriler hareketin yönünü gösterir.

::: definition def:phpl-lotka-volterra (Lotka-Volterra sistemi)
$a, b, c, d > 0$ olsun. $x, y \ge 0$ kapalı kadranı üzerinde tanımlı şu sisteme **Lotka-Volterra sistemi** (Lotka-Volterra system) denir:
$$ x' = x (a - b y) , \qquad y' = y (-c + d x) $$ {#eq:phpl-lotka-volterra}
Burada $x$ av nüfusunun büyüklüğü, $y$ ise avcı nüfusunun büyüklüğüdür.
:::

::: lean def:phpl-lotka-volterra
:::

Av, avcı yokken $a$ hızıyla çoğalır. Bir av ile bir avcının her karşılaşması, $xy$ ile orantılı bir hızla, avı azaltır ve avcıları besler. Av yokken avcılar $c$ hızıyla ölür. @sec:phpl-nullclines kısmındaki rekabet eden türlerde olduğu gibi eksenler değişmezdir, bu yüzden açık $Q$ kadranı da değişmezdir. Eksenler üzerinde çözümler açıkça yazılabilir: $y = 0$ ile $x = x_0 e^{at}$ ve $x = 0$ ile $y = y_0 e^{-ct}$. Yani orijin, eksenleri ayırıcı eğrileri olan bir eyerdir. $Q$ içindeki tek denge noktası $\mathbf{p} = (c/d, \, a/b)$ noktasıdır.

@ex:exu-lotka-volterra-time-change içindeki, $1/(xy)$ çarpanlı zaman değişimi, $a = b = c = d = 1$ durumunda bir ilk integral bulur ve aynısı genel durumda da işe yarar. Şu fonksiyon olsun:
$$ H(x, y) = d x - c \log x + b y - a \log y . $$ {#eq:phpl-lv-integral}
$Q$ içindeki bir çözüm boyunca şu eşitlik geçerlidir:
$$ \frac{d}{dt} H = \Big( d - \frac{c}{x} \Big) x (a - b y) + \Big( b - \frac{a}{y} \Big) y (dx - c) = (dx - c)(a - by) + (by - a)(dx - c) = 0 . $$

::: theorem thm:phpl-lotka-volterra (Lotka ve Volterra çevrimleri)
$Q$ içinde @eq:phpl-lotka-volterra sisteminin $\mathbf{p}$ dışındaki her yörüngesi, $\mathbf{p}$ etrafında kapalı bir yörüngedir ve noktalarından geçen $H$ düzey eğrisidir. $(x, y)$, $T$ periyotlu periyodik bir çözümse şu eşitlikler geçerlidir:
$$ \frac1T \int_0^T x(t) \, dt = \frac{c}{d} , \qquad \frac1T \int_0^T y(t) \, dt = \frac{a}{b} . $$ {#eq:phpl-lv-averages}
:::

::: proof
$(0, \infty)$ üzerinde $\varphi(x) = dx - c \log x$ fonksiyonunun $\varphi''(x) = c/x^2 > 0$ türevi vardır, minimumunu $x = c/d$ noktasında alır ve $x \to 0$ ile $x \to \infty$ için sonsuza ıraksar. Aynısı, minimumunu $a/b$ noktasında alan $\psi(y) = by - a \log y$ için de geçerlidir. Yani $H = \varphi + \psi$ minimumu $h_0$'ı $\mathbf{p}$ noktasında alır ve her $h$ için $K_h = \{ H \le h \}$ kümesi $Q$ içinde kompakt bir alt kümedir.

$\mathbf{x}$, $Q$ içindeki $\mathbf{q} \ne \mathbf{p}$ noktasından geçen bir çözüm olsun ve $h = H(\mathbf{q}) > h_0$ olsun. Çözüm, $K_h$ içinde kalan $H = h$ düzey kümesinde kalır, bu yüzden @thm:exu-blowup gereğince her zaman için vardır. $x = c/d$ ve $y = a/b$ sıfır eğimli eğrileri $Q$ bölgesini dört açık bölgeye ayırır. $a - by$ ve $dx - c$ çarpanlarının işaretleri, alanın $R_1 = \{ x > c/d , \, y < a/b \}$ içinde yukarı ve sağa, $R_2 = \{ x > c/d , \, y > a/b \}$ içinde yukarı ve sola, $R_3 = \{ x < c/d , \, y > a/b \}$ içinde aşağı ve sola, $R_4 = \{ x < c/d , \, y < a/b \}$ içinde aşağı ve sağa baktığını gösterir. Yani hareket $\mathbf{p}$ etrafında saat yönünün tersinedir. Çözüm sonraki bütün zamanlar için tek bir bölgede kalamaz. Kalsaydı @prop:phpl-monotone onu $K_h$ içindeki bir denge noktasına yakınsatırdı ve tek denge noktası, $H = h_0 \ne h$ olan $\mathbf{p}$ noktasıdır. $R_1$ içindeyken iki koordinat da artar, bu yüzden $R_1$'den ancak $\{ y = a/b , \, x > c/d \}$ yarı doğrusunu geçerek $R_2$'ye çıkabilir. Aynı biçimde $R_2$'den $R_3$'e, $R_3$'ten $R_4$'e ve $R_4$'ten tekrar $R_1$'e geçer. Her yarı doğruyu da keser, çünkü orada bir koordinatın türevi sıfır değildir.

Dolayısıyla çözüm, $\{ y = a/b , \, x > c/d \}$ yarı doğrusundan ayrıldıktan sonra ona geri döner. Bu yarı doğru üzerinde $H(x, a/b) = \varphi(x) + \psi(a/b)$ olur ve $\varphi$, $x > c/d$ için kesin artandır, bu yüzden $h$ düzeyi yarı doğruyu tek noktada keser. Böylece çözüm aynı noktaya döner ve @exr:exu-periodic gereğince periyodiktir. Her bölgede düzey kümesi, bir yarı doğrudan diğerine giden tek bir yaydır, çünkü orada $y$ bu yay boyunca $x$'in monoton bir fonksiyonudur ve çözüm yayın tamamı boyunca ilerler. Yani yörünge, düzey eğrisinin tamamıdır.

Ortalamalar için birinci denklemi $x$'e bölün: $(\log x)' = a - b y$. Bir periyot üzerinde integralini almak $0 = \log x(T) - \log x(0) = aT - b \int_0^T y \, dt$ verir. Aynı biçimde $(\log y)' = -c + d x$, $x$'in ortalamasını verir.
:::

::: lean thm:phpl-lotka-volterra
:::

Ortalamalar yörüngeye bağlı değildir. Büyük bir çevrim ile küçük bir çevrimin ortalama nüfusları aynıdır ve bunlar denge noktasının koordinatlarıdır.

::: example ex:phpl-lv-numbers (Hesaplanmış bir çevrim)
$x' = x(2 - y)$, $y' = y(x - 1)$ sistemini alın. Burada $a = 2$ ve $b = c = d = 1$ olur ve $\mathbf{p} = (1, 2)$'dir. $\mathbf{p}$ noktasındaki Jacobi matrisi $\begin{pmatrix} 0 & -1 \\ 2 & 0 \end{pmatrix}$ matrisidir ve özdeğerleri $\pm i\sqrt2$'dir, bu yüzden küçük çevrimlerin periyotları $2\pi/\sqrt2 = 4.4429$'a yakındır. $x_0 = 1.1$, $1.5$, $2$, $3$ ve $4$ için $(x_0, 2)$ noktalarından geçen yörüngelerin periyotları $4.4455$, $4.4955$, $4.6149$, $4.9560$ ve $5.3754$'tür: büyük çevrimler daha uzun sürer. $(2, 2)$ noktasından geçen yörünge en üstte $y = 3.321$'e, en altta $y = 1.087$'ye ulaşır ve $x$, $0.406$'ya düşer. Bir periyot boyunca $x$ ve $y$'nin sayısal ortalamaları $1$ ve $2$ ile beş basamağa kadar uyuşur. @fig:phpl-lotka-volterra faz portresini, @fig:phpl-populations ise nüfusları zamana karşı gösterir.
:::

::: figure fig:phpl-lotka-volterra {fig=n4-phpl-lotka-volterra width=0.65}
$x_0 = 1.25$, $1.5$, $2$, $3$ ve $4$ için $(x_0, 2)$ noktalarından geçen $x' = x(2 - y)$, $y' = y(x - 1)$ sisteminin yörüngeleri. Oklar, $(1, 2)$ denge noktası (nokta) etrafındaki saat yönünün tersi hareketi gösterir. $x = 1$ ve $y = 2$ sıfır eğimli eğrileri (kesikli), kadranı @thm:phpl-lotka-volterra ispatındaki dört bölgeye ayırır. $(2, 2)$ noktasından geçen yörünge vurgu renginde çizilmiştir.
:::

::: figure fig:phpl-populations {fig=n4-phpl-populations width=1.0}
$x(0) = y(0) = 2$ olan çözüm için av $x(t)$ (vurgu renginde) ve avcılar $y(t)$ (koyu), $4.615$ periyotlu iki periyot boyunca. Kesikli çizgiler $1$ ve $2$ ortalamalarıdır. Avcıların her tepesi, avın bir tepesinden sonra gelir.
:::

## Balık avı

Volterra, D'Ancona'nın sorusunu yanıtlamak için ortalamaları kullandı. Avlanmanın iki türü de aynı $\varepsilon$ hızıyla azalttığını varsayın ve $0 < \varepsilon < a$ olsun. Sistem şu biçimi alır:
$$ x' = x (a - \varepsilon - b y) , \qquad y' = y (-c - \varepsilon + d x) , $$
Bu sistem yine @eq:phpl-lotka-volterra biçimindedir. @thm:phpl-lotka-volterra gereğince ortalamalar artık av için $(c + \varepsilon)/d$, avcılar için $(a - \varepsilon)/b$'dir. Ölçülü avlanma ortalama av nüfusunu artırır ve ortalama avcı nüfusunu azaltır. Daha az avlanma ters etki yapar ve D'Ancona'nın savaş yıllarının av miktarlarında gördüğü budur. Volterra buna ortalamaların bozulması yasası adını verdi. Aynı akıl yürütme, bir zararlıyı ve onun doğal düşmanını öldüren bir böcek ilacı için de geçerlidir: ilaç ortalama zararlı sayısını artırabilir.

::: pitfall pit:phpl-lv-fragile (Çevrimler kırılgandır)
@thm:phpl-lotka-volterra içindeki kapalı yörüngeler tam $H$ ilk integralinden gelir ve modeldeki küçük bir değişiklik hepsini yok edebilir. Av kendi içinde de rekabet ediyorsa, küçük bir $e > 0$ ile $x' = x(a - ex - by)$ örneğinde olduğu gibi, hiç kapalı yörünge kalmaz ve çözümler spiral çizerek bir denge noktasına yakınsar (@sec:phpl-dulac bunu gösterir). Yani model nüfusların neden salındığını açıklar ama başlangıç değerleriyle belirlenen genlikli çevrim ailesi, doğanın bir gerçeği sayılmamalıdır.
:::

::: check chk:phpl-lotka-volterra
1. $x' = x(3 - y)$, $y' = y(-2 + x/2)$ sisteminin açık kadrandaki denge noktasını ve her çevrim boyunca $y$'nin ortalamasını bulun.
2. @eq:phpl-lotka-volterra sisteminin bir çevriminin hangi noktalarında av nüfusu maksimumunu alır?
3. @eq:phpl-lv-integral içindeki $H$ fonksiyonunu kullanarak, $Q$ içindeki hiçbir çözümün $y = 0$ ekseninin bir noktasına yakınsamadığını gösterin.
:::
