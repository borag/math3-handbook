---
title: "Anharmonik salınıcı"
source: content/N12-spectral-theory/07-perturbation-theory/07-krel-anharmonic.md
source_hash: "136f7071"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H_{osc}$, @ex:sadj-oscillator örneğindeki salınıcı olsun. $\beta \ge 0$ için
$$ H(\beta) = H_{osc} \dotplus \beta x^4 , $$ {#eq:krel-anharmonic}
@exr:qfrm-form-sum alıştırmasındaki form toplamı olsun; formu $\lVert u' \rVert^2 + \lVert x u \rVert^2 + \beta \lVert x^2 u \rVert^2$'dir. Öz-eşleniktir ve $H(\beta) \ge 1$'dir. Bölüm 8, $H(\beta)$'nın rezolventinin kompakt olduğunu, dolayısıyla en küçük özdeğeri $E(\beta)$'nın yalıtılmış olduğunu gösterir. Bu özdeğer basittir, çünkü $-u'' + (x^2 + \beta x^4) u = E u$'nun $L^2$'deki iki çözümünün Wronskiyeni sabittir ve $0$'a yakınsar.

Fizikçiler $E(\beta)$'nın serisini bir alan teorisinin modeli olarak hesapladılar. Ama $x^4$, @sec:krel-analytic için fazla büyüktür. $u = (1 + x^2)^{-3/2}$ fonksiyonu için $u'' \in L^2$ ve $x^2 u \in L^2$'dir, dolayısıyla $u \in D(H_{osc})$'dur ($[-1, 1]$ üzerinde $\chi = 1$ olan bir $\chi \in C_c^\infty(\mathbb{R})$ alın: $\chi(x/k) u$ fonksiyonları $C_c^\infty(\mathbb{R})$'dedir ve grafik normunda $u$'ya yakınsar), ama $x^4 u \notin L^2$'dir. Demek ki $H_{osc} + \beta x^4$, $D(H_{osc})$ üzerinde tanımlı değildir: aile $\beta = 0$'da (A) tipinde değildir ve @thm:krel-rellich orada uygulanamaz.

Sorunun ikinci bir işareti Dyson'ın bir argümanıdır. $\beta < 0$ için $x^2 + \beta x^4$ potansiyeli $-\infty$'a gider ve form alttan sınırlı değildir (@exr:krel-divergence). Demek ki $E(\beta)$'nın $0$ çevresindeki bir disk üzerinde analitik olması beklenemez.

## Seri

Yine de Rayleigh-Schrödinger katsayıları hesaplanabilir. Birincisi, $x^4$'ün $g_0 = \pi^{-1/4} e^{-x^2/2}$ Gauss fonksiyonundaki beklenen değeridir:
$$ E_1 = \langle g_0, x^4 g_0 \rangle = \frac{1}{\sqrt\pi} \int_{\mathbb{R}} x^4 e^{-x^2} \, dx = \frac34 . $$
Bender ve Wu, katsayıların hepsi için, kesin rasyonel değerler veren bir indirgeme bağıntısı buldular (@alg:krel-bender-wu):
$$ E(\beta) \sim 1 + \frac34 \beta - \frac{21}{16} \beta^2 + \frac{333}{64} \beta^3 - \frac{30885}{1024} \beta^4 + \frac{916731}{4096} \beta^5 - \cdots . $$ {#eq:krel-anharmonic-series}
Katsayılar sırayla işaret değiştirir ve faktöriyeller gibi büyür. Bender ve Wu şunu buldular [@benderwu1969]:
$$ E_k \approx (-1)^{k+1} \sqrt{\frac{24}{\pi^3}} \, \Big( \frac32 \Big)^k \, \Gamma\big( k + \tfrac12 \big) \qquad (k \to \infty) , $$ {#eq:krel-bender-wu}
dolayısıyla $|E_{k+1} / E_k| \approx \frac32 k$'dir ve serinin yakınsaklık yarıçapı $0$'dır. Bunu ispatsız veriyoruz; @exr:krel-divergence oranları kontrol eder. $k = 30$'da $E_k$'nin sağ tarafa oranı yaklaşık $0.954$'tür.

Simon, @eq:krel-anharmonic-series serisinin bir *asimptotik seri* olduğunu ispatladı [@reedsimon1978, Bölüm XII]: her $K$ için şunu sağlayan bir $C_K$ vardır:
$$ \Big| E(\beta) - \sum_{k=0}^{K} E_k \beta^k \Big| \le C_K \beta^{K+1} \qquad (0 \le \beta \le 1) . $$
Küçük $\beta$ için terimler önce azalır, sonra büyür (@fig:krel-anharmonic); en iyi kısmi toplam en küçük terimin yakınında durur ve en küçük hata, en küçük terimin büyüklüğündedir. İki terimin oranı yaklaşık $\frac32 k \beta$'dır, dolayısıyla en küçük terim $k = 2/(3\beta)$ yakınındadır. $\beta = 0.01$ için $8$. mertebeden kısmi toplam $E(\beta)$'ya şimdiden en çok $3 \cdot 10^{-12}$ uzaklıktadır. $\beta = 0.1$ için hata hiçbir zaman $9.8 \cdot 10^{-4}$'ün altına inmez; bu, yaklaşık olarak $6$. mertebedeki değerdir. $\beta = 1$ için hata $1$. mertebeden itibaren büyür (@sec:krel-computing). Daha büyük $\beta$ için, Taylor serileri verilen bir mertebeye kadar @eq:krel-anharmonic-series ile uyuşan rasyonel fonksiyonlar olan Padé yaklaşımları kullanılır. Bu seri için bunlar her $\beta > 0$ için $E(\beta)$'ya yakınsar [@simon1991].

::: figure fig:krel-anharmonic {fig=n12-krel-anharmonic width=0.95}
(a) $0 \le \beta \le 0.5$ için, @sec:krel-computing kısmındaki gibi hesaplanan, @eq:krel-anharmonic operatörünün kesin $E(\beta)$ temel durumu ve @eq:krel-anharmonic-series serisinin $1$ ile $4$ arasındaki mertebelerden kısmi toplamları. Sonraki kısmi toplamlar $E(\beta)$'dan daha erken ayrılır. (b) $\beta = 0.01$ ve $\beta = 0.1$ için $|E(\beta) - \sum_{k \le K} E_k \beta^k|$ hatası, logaritmik ölçekte $K$'ye göre. $\beta = 0.1$ için hata $K = 6$'da en küçüktür ve sonra büyür.
:::

## Stark etkisi

En kötü durum, sabit bir elektrik alanındaki hidrojendir: $-\Delta - \frac{1}{|x|} + \beta x_3$. Schrödinger'in 1926'da bulduğu, serisinin ilk terimleri ölçülen çizgi kaymalarıyla uyuşuyordu. Ama $\beta \ne 0$ için potansiyel bir yönde $-\infty$'a gider, spektrum $\mathbb{R}$'nin tümüdür ve hiçbir özdeğer yoktur [@reedsimon1978, Bölüm XII]. Seri asimptotiktir, ama bir özdeğeri değil, bozunan bir durumu betimler.

::: check chk:krel-anharmonic
1. $\langle g_0, x^2 g_0 \rangle = \frac12$ ve $\langle g_0, x^4 g_0 \rangle = \frac34$ ile, $H(\beta)$ için $g_0$ deneme vektörünün enerjisini hesaplayın ve onu $1 + \frac34 \beta$ ile karşılaştırın.
2. $\beta = 0.1$ için, @eq:krel-anharmonic-series yardımıyla, $1 \le k \le 5$ olan $|E_k| \beta^k$ terimlerinin en küçüğünü bulun ve büyük $k$ için terimlerin neden yeniden büyüdüğünü söyleyin.
:::
