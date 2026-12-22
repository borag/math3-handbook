---
title: Alıştırmalar
source: content/P1-probability/07-joint-distributions/exercises.md
source_hash: "9209570e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:jd-table-marginals {level=1}
Bir $(X, Y)$ ikilisinin ortak olasılık kütle fonksiyonu aşağıdaki tablodadır.

| | $X = 0$ | $X = 1$ | $X = 2$ |
| --- | --- | --- | --- |
| $Y = 0$ | 0.1 | 0.2 | 0.1 |
| $Y = 1$ | 0.2 | 0.3 | 0.1 |

1. $X$ ve $Y$ için marjinal olasılık kütle fonksiyonlarını bulun.
2. $X$ ve $Y$ bağımsız mıdır?
3. $\mathbb{P}(X > Y)$ ve $\operatorname{Cov}(X, Y)$ değerlerini bulun.
:::

::: exercise exr:jd-cdf-rectangle {level=1}
Değerleri $[0, 1]^2$ içinde olan bir $(X, Y)$ ikilisinin ortak dağılım fonksiyonu, $0 \le x, y \le 1$ için $F(x, y) = \frac12 xy(x + y)$ biçimindedir.

1. $F_X$ marjinal dağılım fonksiyonunu bulun.
2. @thm:jd-joint-cdf-properties içindeki dikdörtgen formülüyle $\mathbb{P}(\frac12 < X \le 1, \ \frac12 < Y \le 1)$ değerini bulun.
3. $\frac{\partial^2 F}{\partial x \, \partial y}$ ifadesini hesaplayın ve @ex:jd-x-plus-y ile karşılaştırın.
:::

::: exercise exr:jd-factor-check {level=1}
Her ortak yoğunluk için marjinal yoğunlukları bulun ve $X$ ile $Y$'nin bağımsız olup olmadığına karar verin.

1. $x, y > 0$ için $f(x, y) = e^{-x-y}$.
2. $0 < x < y < 1$ için $f(x, y) = 8xy$.
3. $-1 \le x, y \le 1$ için $f(x, y) = \frac14 (1 + xy)$.
:::

::: exercise exr:jd-exponential-sum {level=2}
$X$ ve $Y$, $\operatorname{Exp}(\lambda)$ dağılımına sahip bağımsız değişkenler olsun. Yoğunluk, $x > 0$ için $\lambda e^{-\lambda x}$'tir.

1. @thm:convolution-density ile $X + Y$ toplamının, $s > 0$ için $\lambda^2 s e^{-\lambda s}$ yoğunluğuna sahip olduğunu ispatlayın.
2. $n$ bağımsız $\operatorname{Exp}(\lambda)$ değişkeninin toplamının, $s > 0$ için $\lambda^n s^{n-1} e^{-\lambda s} / (n-1)!$ yoğunluğuna sahip olduğunu tümevarımla ispatlayın. Bu, @def:gamma-law içindeki gama yoğunluğudur.
3. Bir lambanın ömrü yıl cinsinden $\operatorname{Exp}(1)$ dağılımına sahip ve elinizde bir yedek lamba var. İki lambanın birlikte 3 yıldan uzun dayanma olasılığını bulun.
:::

::: exercise exr:jd-indicator-covariance {level=2}
Bir torbada $N$ top var ve bunların $K$ tanesi kırmızı. Geri koymadan $n \le N$ top çekin. $I_i$, $i$'inci çekilişin kırmızı olmasının gösterge değişkeni olsun ve $p = K/N$ olsun.

1. $\mathbb{P}(I_i = 1) = p$ olduğunu ve $i \ne j$ için $\mathbb{P}(I_i = 1, I_j = 1) = \frac{K(K-1)}{N(N-1)}$ olduğunu gösterin.
2. $i \ne j$ için $\operatorname{Cov}(I_i, I_j)$ değerini bulun. Bu değer neden negatiftir?
3. @thm:variance-of-sum kullanarak hipergeometrik dağılımın $np(1-p) \frac{N-n}{N-1}$ varyansını çıkarın.
:::

::: exercise exr:jd-min-max {level=2}
$U$ ve $V$, $[0, 1]$ üzerinde bağımsız ve düzgün olsun. $m = \min(U, V)$ ve $M = \max(U, V)$ olsun.

1. @ex:jd-min-max-density içindeki yoğunlukla $\mathbb{E}[m]$ ve $\mathbb{E}[M]$ değerlerini bulun.
2. $mM = UV$ olduğunu gösterin ve $\operatorname{Cov}(m, M)$ değerini bulun.
3. $\operatorname{Var}(m)$ ve $\rho(m, M)$ değerlerini bulun.
:::

::: exercise exr:jd-binomial-sum {level=2}
$X \sim \operatorname{Bin}(m, p)$ ve $Y \sim \operatorname{Bin}(n, p)$ bağımsız olsun.

1. @prop:jd-convolution-pmf ve $\sum_k \binom{m}{k} \binom{n}{j-k} = \binom{m+n}{j}$ özdeşliğiyle $X + Y \sim \operatorname{Bin}(m + n, p)$ olduğunu ispatlayın.
2. Özdeşliği, $m$ kadın ve $n$ erkek arasından $j$ kişi seçmenin yollarını sayarak ispatlayın.
3. Sonucu $m + n$ bağımsız denemeyle açıklayın.
:::

::: exercise exr:jd-lean-covariance {level=2 lean=true}
Mathlib'de `cov[X, Y; μ]` kovaryanstır ve `ProbabilityTheory.IndepFun.covariance_eq_zero`, @prop:jd-covariance-rules önermesinin 4. maddesidir. İspatı tamamlayın. Sonra `MemLp X 2 μ` ve `MemLp Y 2 μ` varsayımlarını bu bölümün sözcükleriyle açıklayın.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} {X Y : Ω → ℝ}
    (h : IndepFun X Y μ) (hX : MemLp X 2 μ) (hY : MemLp Y 2 μ) :
    cov[X, Y; μ] = 0 := by
  sorry
```
:::

::: lean exr:jd-lean-covariance
:::

::: exercise exr:jd-bertrand-sim {level=2 compute=true}
Bu alıştırma `examples/P1/bertrand` paketini kullanır.

1. Üç model için $10^6$ kirişle `Simulate` çalıştırın ve sonuçları @sec:jd-change-of-variables kısmındaki tabloyla karşılaştırın.
2. Dördüncü bir model ekleyin: disk içinde düzgün bir nokta ve $[0, \pi)$ içinde düzgün bir doğrultu, birbirinden bağımsız olarak seçin ve noktadan bu doğrultuda geçen kirişi alın. Uzun bir kiriş olasılığını kestirin.
3. Dördüncü modelde kirişin merkeze uzaklığının $R \lvert \sin \Phi \rvert$ olduğunu gösterin. Burada $R$ noktanın merkeze uzaklığı, $\Phi$ ise doğrultu ile yarıçap arasındaki açıdır. Uzun bir kiriş olasılığının kesin değerini hesaplayın ve 2. maddeyle karşılaştırın.
:::

::: exercise exr:jd-convolution-general {level=3}
$(X, Y)$ ikilisinin bir çarpım olması gerekmeyen bir $f$ ortak yoğunluğu olsun.

1. $S = X + Y$ toplamının $f_S(s) = \int_{-\infty}^{\infty} f(x, s - x) \, dx$ yoğunluğuna sahip olduğunu ispatlayın. @thm:convolution-density ispatını izleyin.
2. $[0, 1]^2$ üzerinde $f(x, y) = x + y$ için, $0 \le s \le 1$ iken $f_S(s) = s^2$ ve $1 \le s \le 2$ iken $f_S(s) = s(2 - s)$ olduğunu gösterin.
3. $f_S$ fonksiyonunun integralinin 1 olduğunu kontrol edin ve $\mathbb{E}[S]$ değerini iki yolla bulun.
:::

::: exercise exr:jd-uncorrelated-dependent {level=3}
1. $\Theta$, $[0, 2\pi)$ üzerinde düzgün olsun, $X = \cos \Theta$ ve $Y = \sin \Theta$ olsun. $X$ ve $Y$'nin korelasyonsuz ve bağımlı olduğunu gösterin.
2. $X$ ve $Y$ değişkenlerinin her biri yalnızca iki değer alsın. $X$ ve $Y$ korelasyonsuzsa bağımsız olduklarını ispatlayın.
3. Üçer değer alan, korelasyonsuz ve bağımlı iki değişken bulun.
:::

::: exercise exr:jd-ratio-cauchy {level=3}
(N2 ile bağlantı, isteğe bağlı.) $X$ ve $Y$ bağımsız ve standart normal olsun.

1. $(X, Y)$ ikilisini @sec:jd-change-of-variables kısmındaki gibi kutupsal koordinatlarla yazın. $\Theta$ değişkeni $[0, 2\pi)$ üzerinde düzgün olmak üzere $Y / X = \tan \Theta$ olduğunu gösterin.
2. $Y / X$ oranının, @def:cauchy-law içindeki $\frac{1}{\pi (1 + t^2)}$ Cauchy yoğunluğuna sahip olduğunu çıkarın.
3. Cauchy dağılımının beklenen değeri yoktur. Beklenen değeri olan iki değişkenin oranının neden beklenen değere sahip olmayabileceğini açıklayın.
:::

::: exercise exr:jd-ellipse-probability {level=3}
(N2 ile bağlantı, isteğe bağlı.) $(X, Y)$ ikilisi $\rho$ korelasyonlu standart iki değişkenli normal dağılıma sahip olsun ve $c > 0$ olsun.

1. $W = (Y - \rho X) / \sqrt{1 - \rho^2}$ olsun. @prop:jd-bivariate-normal önermesinin 3. maddesiyle $X$ ve $W$'nin bağımsız ve standart normal olduğunu gösterin.
2. $w = (y - \rho x)/\sqrt{1 - \rho^2}$ için $x^2 - 2\rho xy + y^2 = (1 - \rho^2)(x^2 + w^2)$ olduğunu gösterin.
3. $x^2 - 2\rho xy + y^2 \le (1 - \rho^2) c$ elipsinin olasılığının $1 - e^{-c/2}$ olduğunu kutupsal koordinatlarla ispatlayın.
4. @fig:jd-bivariate-normal-contours içindeki $0.25$, $0.5$, $0.75$ ve $0.95$ olasılıkları için $c$ değerlerini bulun.
:::

::: exercise exr:jd-bertrand {level=4 source=bertrand1889}
1889'da Joseph Bertrand, bir çemberin rastgele bir kirişinin, içine çizilen eşkenar üçgenin kenarından uzun olma olasılığını sordu ve üç cevap verdi [@bertrand1889].

1. Birim çember için, @sec:jd-change-of-variables kısmındaki üç modelin her birinde kirişin $L$ uzunluğunun dağılım fonksiyonunu bulun. Ortalama uzunlukların $4/\pi$, $\pi/2$ ve $4/3$ olduğunu kontrol edin.
2. 1973'te Edwin Jaynes, problemin uzaktan bir çembere atılan çubukları anlattığında tek bir cevabı olduğunu savundu [@jaynes1973]. Savını okuyun ve onun hangi modeli bulduğunu, hangi değişmezliği istediğini açıklayın.
3. Kâğıda çizilmiş bir çembere 50 kez bir çubuk atın ve hangi kirişlerin uzun olduğunu kaydedin. Verileriniz hangi modeli destekliyor?
:::

## Konuşalım

- Bir arkadaşınızla tartışın: bir gazete, öğrencilerin uyku saatleri ile notları arasında 0.3'lük bir korelasyon bildiriyor. Bu sayı ne söyler, ne söylemez?
- Bertrand paradoksunu hiç olasılık bilmeyen birine açıklayın. Problem kötü mü kurulmuştur, yoksa üç cevap üç farklı sorunun cevapları mıdır?
- Küçük proje: yayımlanmış çocuk boylarını, anne babalarının ortalama boylarına karşı çizin. @sec:jd-bivariate-normal kısmındaki ortalamaya dönüşü görüyor musunuz?
