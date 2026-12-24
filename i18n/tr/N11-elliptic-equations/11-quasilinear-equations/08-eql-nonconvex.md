---
title: "Çözümün olmadığı durumlar"
source: content/N11-elliptic-equations/11-quasilinear-equations/08-eql-nonconvex.md
source_hash: "2162ed75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yanlış yöne eğri olan bir çember

Halkalar için $\operatorname{arcosh} R$ yüksekliğinin üstünde *radyal* bir zar bulmadık. Belki başka bir zar vardır? Ve içteki sınır değerleri değişiyorsa yalnızca bir yanı yüksek olan bir zar bulunabilir mi? Bir sonraki önerme bütün çözümler için bir seferde bir sınır verir. Dış çember üzerindeki değerleri kullanır, başka hiçbir şeyi değil.

::: proposition prop:eql-annulus (İç halkayı görmeyen bir sınır)
$U = \{ x \in \mathbb{R}^2 : 1 < |x| < R \}$ olsun. $u \in C^2(U)$ minimal yüzey denklemini çözsün, $u$, $\{ 1 < |x| \le R \}$ üzerinde sürekli olsun ve $|x| = R$ için $u \le 0$ olsun. O zaman
$$ u(x) \le \operatorname{arcosh} R - \operatorname{arcosh} |x| \qquad \text{şunların hepsi için: } 1 < |x| \le R . $$ {#eq:eql-annulus}
:::

::: proof
$1 < \varrho < R$ olsun. $c = \varrho$ ile @eq:eql-catenoid zarı şudur:
$$ v_\varrho(x) = \varrho \, \Big( \operatorname{arcosh} \frac R\varrho - \operatorname{arcosh} \frac{|x|}\varrho \Big) , \qquad \varrho \le |x| \le R . $$
$|x| = R$ için $0$'dır ve $|x| = \varrho$'daki eğimi $-\infty$'dur. $m$, $u - v_\varrho$'nun $\varrho < |x| < R$ halkasının sınırı üzerindeki maksimumu olsun. @thm:eql-comparison gereğince bu halkada $u \le v_\varrho + m$'dir. $m > 0$ olduğunu varsayın. $|x| = R$ için $u - v_\varrho \le 0$ olduğundan $|x_1| = \varrho$ ve $u(x_1) = v_\varrho(x_1) + m$ olan bir $x_1$ noktası vardır. $s > 0$ ve $e = \frac{x_1}{\varrho}$ için şunu elde ederiz:
$$ \frac{u(x_1 + se) - u(x_1)}{s} \le \frac{v_\varrho(x_1 + se) - v_\varrho(x_1)}{s} . $$
$s \to 0$ iken sağ taraf $-\infty$'a ıraksar. Sol taraf $\nabla u(x_1) \cdot e$'ye yakınsar ve $x_1$, $U$'nun bir noktası olduğundan bu sonlu bir sayıdır. Bu bir çelişkidir. Demek ki $m \le 0$'dır ve $\varrho \le |x| \le R$ için $u \le v_\varrho$'dur. $\varrho \to 1$ alırız.
:::

$u$, $\bar U$ üzerinde sürekli olan bir çözüm olsun. O zaman iç çember üzerinde $u \le \operatorname{arcosh} R$'dir. Demek ki dış çember üzerindeki tel yassıysa ve iç çember üzerindeki tel bir tek noktada bile $\operatorname{arcosh} R$'den yüksekse Dirichlet probleminin çözümü yoktur.

İspatı işleten şey düşey eğimdir. Eğimi düşey olan bir karşılaştırma fonksiyonuna orada bir çözüm hiçbir zaman değemez. Harmonik bir problemde böyle bir fonksiyon yoktur.

::: corollary cor:eql-puncture (Bir nokta bir zarı tutamaz)
$u \in C^2$, düzlemde $0 < |x| < R$ için minimal yüzey denklemini çözsün, $u$, $0 < |x| \le R$ için sürekli olsun ve $|x| = R$ için $u \le 0$ olsun. O zaman $u \le 0$'dır.
:::

::: proof
$0 < \varepsilon < R$ olsun. $\frac1\varepsilon u(\varepsilon x)$ fonksiyonu $1 < |x| < \frac R\varepsilon$ için denklemi çözer. @prop:eql-annulus gereğince $|x| > \varepsilon$ için $u(x) \le \varepsilon \operatorname{arcosh} \frac R\varepsilon - \varepsilon \operatorname{arcosh} \frac{|x|}\varepsilon$'dur. $\operatorname{arcosh} s \le \log 2s$ olduğundan iki terim de $\varepsilon$ ile $0$'a yakınsar.
:::

$0$'ın yakınında $u$ hakkında hiçbir şey varsayılmadı. $\log \frac{R}{|x|}$ harmonik fonksiyonu, $\Delta u = 0$'ın bir tekil noktaya izin verdiğini gösterir. Bir sabun zarı bir iğnenin ucundan kayıp düşer.

::: remark rem:eql-jenkins-serrin (Hangi bölgeler iyidir?)
$U \subset \mathbb{R}^n$ sınırlı ve sınırı $C^2$ sınıfından olsun. $\partial U$'nun *ortalama eğriliği*, asli eğriliklerinin ortalamasıdır; bir yuvar için pozitiftir. Jenkins ve Serrin 1968'de kesin koşulu buldu [@jenkinsserrin1968]. Minimal yüzey denklemi için Dirichlet probleminin $C^2$ sınıfından bütün sınır değerleri için ancak ve ancak $\partial U$'nun ortalama eğriliği hiçbir yerde negatif değilse bir çözümü vardır. Düzlemde, $U$ bağlantılıysa, bu $U$'nun dışbükey olması demektir. Uzayda daha zayıftır. Merkez çizgisi $\varrho_1$ yarıçaplı bir çember ve kesiti $\varrho_2$ yarıçaplı bir disk olan dolu bir halka alın. Dışbükey değildir, ama $\varrho_1 \ge 2 \varrho_2$ ise yüzeyinin ortalama eğriliği hiçbir yerde negatif değildir. @exr:eql-serrin varlık kısmının adımlarını izletir. Orada @sec:eql-boundary-gradient kısmındaki düzlemlerin yerini eğri engeller alır.
:::

## Fazla güçlü bir sağ taraf

Olanaklı engel yalnızca bölge değildir. $1$ boyutunda her bölge bir aralıktır, dolayısıyla dışbükeydir, ama yine de şu problemin çözümü olmayabilir.

::: example ex:eql-one-dimension (Kırılan bir köprü)
$(0, \ell)$ üzerinde $u(0) = u(\ell) = 0$ ile $-u'' = 1 + (u')^2$'yi ele alın. $\theta = \arctan u'$ fonksiyonunun türevi $\frac{u''}{1 + (u')^2} = -1$'dir. Demek ki $\theta(x) = a - x$ ve $u(x) = \log \cos(x - a) + b$'dir. İki sınır değeri yalnızca $a = \frac \ell2$ için eşittir. $\theta$ açısı $(0, \ell)$'de $- \frac\pi2$ ile $\frac\pi2$ arasında kalmalıdır, dolayısıyla $\ell \le \pi$ gerekir. $\ell < \pi$ için çözüm şudur:
$$ u(x) = \log \frac{\cos(x - \ell/2)}{\cos(\ell/2)} , \qquad \max u = - \log \cos \frac \ell2 . $$ {#eq:eql-one-dimension}
$\ell = \pi$ için $\log \cos (x - a)$ fonksiyonu sınırlı değildir ve çözüm yoktur. $\ell \to \pi$ iken $u$'nun maksimumu sonsuza ıraksar. $\ell = 3$ için $2.65$, $\ell = 3.1$ için $3.87$'dir.
:::

Burada önce planın 1. adımı işlemez: $|u|$ için bir sınır yoktur. $Tv$, iki uçta $0$ değeriyle $-u'' = 1 + (v')^2$'nin çözümü olsun. O zaman $u = tTu$, $-u'' = t \, (1 + (u')^2)$ demektir ve yukarıdaki gibi bunun tam olarak $t\ell < \pi$ için bir çözümü vardır. $t \to \frac\pi\ell$ iken çözümler, @fig:eql-homotopy (b) içindeki gibi, sonsuza kaçar. $\mathbb{R}^n$'deki bir yuvarda $-\Delta u = 1 + |\nabla u|^2$ denklemi aynı biçimde davranır ve kritik büyüklüğü bir özdeğer verir (@exr:eql-one-plus). Sağ taraf sınırlıysa böyle bir şey olamaz (@exr:eql-bounded-right).

| Problem | Sınırlı olan | Yitirilen |
|:--|:--|:--|
| düzgün dışbükey bir bölge üzerinde zar | $\lvert u\rvert$, $\lvert\nabla u\rvert$, $[\nabla u]_\gamma$ | hiçbiri |
| bir halka üzerinde zar | $\lvert u\rvert$ | iç çemberde $\lvert\nabla u\rvert$ |
| $-u'' = 1 + (u')^2$, $\ell \ge \pi$ | hiçbiri | $\lvert u\rvert$ |

::: check chk:eql-nonconvex
1. Halkaların yarıçapları $1$ ve $3$, dış telin yüksekliği $0$'dır. İç telin yükseklikleri $1.5$ ile $1.8$ arasındadır. Grafik olan bir zar var mıdır?
2. @prop:eql-annulus önermesinin ispatında $\varrho > 1$ neden gereklidir?
3. @cor:eql-puncture sonucunun $\Delta u = 0$ ve $n = 3$ için yanlış olduğunu gösteren bir fonksiyon verin.
4. @rem:eql-jenkins-serrin içindeki $\varrho_1 \ge 2 \varrho_2$ koşulunu, dolu halkanın eksenine en yakın noktalarında kontrol edin.
:::
