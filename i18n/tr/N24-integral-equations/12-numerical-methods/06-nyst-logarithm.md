---
title: Tekilliği olan çekirdekler
source: content/N24-integral-equations/12-numerical-methods/06-nyst-logarithm.md
source_hash: "4f430aca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k(x, y)$, $x = y$ için sonsuzsa @eq:nyst-system sisteminin matrisinin köşegeni yoktur. Tek tabaka potansiyelinin logaritması, Volterra ile Abel'in $(t - s)^{-\alpha}$ çekirdekleri ve bir eğrinin köşesi, hepsi yeni bir şey gerektirir. İlk iki durumda fikir aynıdır. Çekirdeği, bildiğimiz tekil bir çarpana ve pürüzsüz bir çarpana ayırırız. Sonra yalnızca pürüzsüz çarpanın yerine basit bir fonksiyon koyar ve onun tekil çarpanla çarpımının integralini kesin olarak alırız. Bu, **çarpım integrasyonu**dur (product integration). Bilinen bir yerde pürüzsüz olmayan bir bilinmeyen fonksiyon için düğümleri bu yere taşırız.

## Logaritma için ağırlıklar

$0 \le j < 2n$ olmak üzere $2n$ tane $t_j = \frac{\pi j}{n}$ düğümünü alın. Geçen kısımdaki $N$'nin yerini $2n$ çift sayısı alır. $\mathcal{T}_n$; 1, $1 \le m < n$ için $\cos ms$, $\sin ms$ ve $\cos ns$, yani toplam $2n$ fonksiyonun gerdiği uzay olsun. $\sin ns$ fonksiyonu bütün düğümlerde 0'dır, bu yüzden listede yoktur.

::: proposition prop:nyst-log-weights (Logaritmik bir çekirdek için kuadratür) {lean="none: the library has no Fourier series of the logarithm"}
Şöyle yazalım:
$$ R_j(t) = -\frac{2\pi}{n} \sum_{m=1}^{n-1} \frac{\cos m(t - t_j)}{m} - \frac{\pi}{n^2} \cos n(t - t_j) , \qquad 0 \le j < 2n . $$ {#eq:nyst-log-weights}

1. $f \in \mathcal{T}_n$ ve bütün $t$'ler için
$$ \int_0^{2\pi} \log \Big( 4 \sin^2 \frac{t - s}{2} \Big) f(s) \, ds = \sum_{j=0}^{2n-1} R_j(t) \, f(t_j) . $$ {#eq:nyst-log-rule}
Bu özelliği olan fonksiyonlar yalnızca $R_j$ fonksiyonlarıdır.
2. Bütün $t$ ve $n$ için $\sum_j |R_j(t)| \le \frac{2\pi^2}{\sqrt3} < 11.4$'tür.
3. $\delta \to 0$ iken $\omega(\delta) \to 0$ olan ve bütün $t$, $t'$ ve $n$ için $\sum_j |R_j(t) - R_j(t')| \le \omega(|t - t'|)$ koşulunu sağlayan bir $\omega$ fonksiyonu vardır.
:::

::: proof
1. $L(s) = \frac{1}{2n} \big( 1 + 2 \sum_{m=1}^{n-1} \cos ms + \cos ns \big)$ fonksiyonu $\mathcal{T}_n$'dedir. Bir düğümde $\cos nt_l = e^{int_l}$'dir, dolayısıyla $L(t_l)$, $\frac{1}{2n}$ çarpı $-n < m \le n$ olan $2n$ tane $e^{imt_l}$ sayısının toplamıdır. Bu, $l = 0$ için 1, öteki düğümler için 0'dır. $L(s - t_j)$ fonksiyonu da $\mathcal{T}_n$'dedir, çünkü $\cos n(s - t_j) = (-1)^j \cos ns$'dir. Demek ki $f \in \mathcal{T}_n$ için $f(s) = \sum_j f(t_j) L(s - t_j)$'dir, çünkü iki tarafın $2n$ düğümdeki değerleri aynıdır ve boyut $2n$'dir. @eq:siec-log-series ve $\log(4 \sin^2 \frac u2) = 2 \log |2 \sin \frac u2|$ gereğince
$$ \int_0^{2\pi} \log \Big( 4 \sin^2 \frac{t - s}{2} \Big) \, e^{ims} \, ds = -\frac{2\pi}{|m|} \, e^{imt} \quad (m \ne 0) , \qquad \int_0^{2\pi} \log \Big( 4 \sin^2 \frac{t - s}{2} \Big) \, ds = 0 . $$ {#eq:nyst-log-modes}
Bunu $L(s - t_j)$'ye uygularız. Sonuç tam olarak $R_j(t)$'dir ve bu @eq:nyst-log-rule eşitliğini verir. $f(s) = L(s - t_j)$ için formül, bunu başka hiçbir fonksiyonun yapmadığını da gösterir.

2. $R_j(t)$ sayısı, $j$'nin fonksiyonu olarak, $-n < m \le n$ olan $2n$ tane $e^{-imt_j}$ vektörünün katlarının toplamıdır. Çarpan $0 < |m| < n$ için $-\frac{\pi}{n|m|} e^{imt}$, $m = 0$ için 0, $m = n$ için $-\frac{\pi}{n^2} \cos nt$'dir. Bu vektörler birbirine diktir ve normlarının karesi $2n$'dir. Demek ki
$$ \sum_j |R_j(t)|^2 = 2n \Big( \sum_{0 < |m| < n} \frac{\pi^2}{n^2 m^2} + \frac{\pi^2}{n^4} \cos^2 nt \Big) \le \frac{2\pi^2}{n} \cdot 2 \sum_{m=1}^\infty \frac{1}{m^2} = \frac{2\pi^4}{3n} . $$
Cauchy-Schwarz eşitsizliği gereğince $\big( \sum_j |R_j(t)| \big)^2 \le 2n \cdot \frac{2\pi^4}{3n} = \frac{4\pi^4}{3}$'tür.

3. Aynı biçimde, $\delta = |t - t'|$ olmak üzere, $\sum_j |R_j(t) - R_j(t')|$'nin karesi en çok $8\pi^2 \sum_{m \ge 1} \frac{1}{m^2} \max_{\pm} |e^{\pm imt} - e^{\pm imt'}|^2 \le 8 \pi^2 \sum_{m \ge 1} \frac{\min(4, m^2 \delta^2)}{m^2}$'dir. Bu seri $\delta$'ya göre düzgün yakınsar ve $\delta \to 0$ iken her terim 0'a yakınsar.
:::

Buna **logaritmik çekirdek için kuadratür** (quadrature for a logarithmic kernel) denir. Ağırlıklar E. Martensen ile R. Kussmaul'a dayanır [@martensen1963; @kussmaul1969]. Yalnızca $t - t_j$'ye bağlıdırlar. $n = 2$ ve $t = t_0$ için $-\frac{5\pi}{4}$, $\frac\pi4$, $\frac{3\pi}{4}$ ve $\frac\pi4$'tür (@exr:nyst-weights-four). Bir programda tek bir döngüdürler:

```go file=examples/N24/nystrom/logarithm.go region=weight
sum := 0.0
for m := 1; m < n; m++ {
    sum += math.Cos(float64(m)*d) / float64(m)
}
N := float64(n)
return -2*math.Pi/N*sum - math.Pi/(N*N)*math.Cos(N*d)
```

Şimdi bir çekirdek şu biçimde olsun:
$$ k(t, s) = k_1(t, s) \, \log \Big( 4 \sin^2 \frac{t - s}{2} \Big) + k_2(t, s) $$ {#eq:nyst-log-kernel}
burada $k_1$ ve $k_2$, iki değişkende de $2\pi$ periyotlu sürekli fonksiyonlardır. Birinci terim için yeni ağırlıkları, ikincisi için eşit ağırlıkları kullanırız:
$$ (K_n u)(t) = \sum_{j=0}^{2n-1} \Big( R_j(t) \, k_1(t, t_j) + \frac\pi n \, k_2(t, t_j) \Big) \, u(t_j) . $$ {#eq:nyst-log-operator}

## Symm denklemi

Symm denkleminin $S_0$ operatörünün çekirdeği $-\frac{1}{2\pi} \log |x - y|$'dir. @sec:siec-logarithm kısmındaki gibi $g(s) = \psi(\gamma(s)) |\gamma'(s)|$ ve $F = f \circ \gamma$ olsun. @eq:siec-quotient ile verilen $q$ fonksiyonuyla $|\gamma(t) - \gamma(s)|^2 = 4 \sin^2 \frac{t - s}{2} \, |q(t, s)|^2$'dir. Demek ki $S_0 \psi = f$, $\Lambda g + Bg = F$ denklemidir; burada
$$ (\Lambda g)(t) = -\frac{1}{4\pi} \int_0^{2\pi} \log \Big( 4 \sin^2 \frac{t - s}{2} \Big) g(s) \, ds , \qquad (Bg)(t) = -\frac{1}{2\pi} \int_0^{2\pi} \log |q(t, s)| \, g(s) \, ds . $$ {#eq:nyst-symm-split}
@fig:nyst-log iki çekirdeği gösterir. $|q|$ fonksiyonu hiçbir zaman 0 değildir ve $|q(t, t)| = |\gamma'(t)|$'dir. İkinci çekirdek $\gamma'$ kadar pürüzsüzdür.

::: figure fig:nyst-log {fig=n24-nyst-log width=0.72}
Yarı eksenleri 2 ve 1 olan elips üzerindeki Symm denkleminin $-\frac{1}{2\pi} \log |\gamma(1) - \gamma(s)|$ çekirdeği, $s$'nin fonksiyonu olarak (düz çizgi). Bu, $-\frac{1}{4\pi} \log(4 \sin^2 \frac{1 - s}{2})$ (kesikli çizgi) ile pürüzsüz bir fonksiyonun (noktalı çizgi) toplamıdır. Birinci parçanın özel ağırlıkları, ikincinin eşit ağırlıkları vardır.
:::

::: algorithm alg:nyst-symm (Kapalı bir eğri üzerinde Symm denklemi)
Girdi: kapasitesi 1 olmayan pürüzsüz bir `c` eğrisi, bir $n$ sayısı ve bir $f$ fonksiyonu. Çıktı: $2n$ düğümdeki $g_j \approx \psi(\gamma(t_j)) |\gamma'(t_j)|$ sayıları.

1. Elemanları $a_{ij} = -\frac{1}{4\pi} R_j(t_i) - \frac{1}{2n} \log |q(t_i, t_j)|$ olan matrisi kurun.
2. $\sum_j a_{ij} g_j = f(\gamma(t_i))$ sistemini çözün.

Eğriden uzak bir $x$ noktasındaki potansiyel o zaman $-\frac{1}{2n} \sum_j \log|x - \gamma(t_j)| \, g_j$'dir.

```go file=examples/N24/nystrom/logarithm.go region=symm
q := c.Nodes(2 * n)
r := logWeights(n)
a := make([][]float64, 2*n)
for i := range a {
    a[i] = make([]float64, 2*n)
    for j := range a[i] {
        smooth := q.Speed[i]
        if i != j {
            s := math.Sin(math.Pi * float64(i-j) / float64(2*n))
            smooth = math.Hypot(q.X[i]-q.X[j], q.Y[i]-q.Y[j]) / math.Abs(2*s)
        }
        l := (i - j + 2*n) % (2 * n)
        a[i][j] = -r[l]/(4*math.Pi) - math.Log(smooth)/float64(2*n)
    }
}
```
:::

::: example ex:nyst-symm (Elips üzerinde Symm denklemi)
$\gamma(t) = (2 \cos t, \sin t)$ ve $f = e^{x_1} \cos x_2$ olsun. Kapasite $\frac32$'dir (@ex:layr-capacity-ellipse). Burada çözüm bilinmektedir. $\rho = \frac13$ ile $|q(t, s)| = \frac32 |1 - \rho e^{i(t+s)}|$'dir ve @eq:nyst-symm-split şunu verir:
$$ \cos mt \mapsto \frac{1 + \rho^m}{2m} \cos mt , \qquad \sin mt \mapsto \frac{1 - \rho^m}{2m} \sin mt , \qquad 1 \mapsto -\log \tfrac32 . $$ {#eq:nyst-symm-ellipse}
Demek ki $F$'nin her Fourier katsayısı bir sayıya bölünür. Tabloda $g$'nin düğümlerdeki en büyük hatası, ki $\max |g| = 12.4$'tür, ve potansiyelin $(.5, .3)$'teki hatası vardır. Son sütunlarda maksimum normundaki koşul sayıları vardır. İkinci türün matrisi, aynı düğümler üzerinde $K - \frac12$'nin matrisidir.

| $N = 2n$ | $g$'nin hatası | $(.5, .3)$'teki hata | koşul sayısı, Symm | koşul sayısı, ikinci tür |
| --- | --- | --- | --- | --- |
| 8 | $5.5 \cdot 10^{-1}$ | $8.4 \cdot 10^{-2}$ | 10.0 | 3.35 |
| 16 | $6.4 \cdot 10^{-4}$ | $2.6 \cdot 10^{-4}$ | 18.2 | 3.33 |
| 32 | $1.4 \cdot 10^{-11}$ | $2.6 \cdot 10^{-6}$ | 34.4 | 3.33 |
| 48 | $1.6 \cdot 10^{-13}$ | $5.4 \cdot 10^{-10}$ | 50.4 | 3.33 |

Symm denkleminin koşul sayısı yaklaşık $N + 2$'dir.
:::

Bu neden yakınsar? $\Lambda g + Bg = F$ denklemi birinci türdendir ve @thm:nyst-anselone ikinci türden bir denklem gerektirir. İspat, Fourier serileri için köşegen olan $\Lambda$ operatörünü dışarı alır. Tersi, $m$ numaralı katsayıyı $2|m|$ ile çarpar ve bu bir türevdir. Pürüzsüz bir çekirdek bir türev yitirebilir ve hâlâ pürüzsüzdür.

::: theorem thm:nyst-log-convergence (Logaritmik çekirdekler için yakınsama) {lean="none: the library has no quadrature rules for integral equations"}
1. $k_1$ ve $k_2$ sürekli ve $2\pi$ periyotlu olsun, $K$'nin çekirdeği @eq:nyst-log-kernel olsun ve $u = Ku$'nun tek çözümünün 0 olduğunu varsayın. O zaman @eq:nyst-log-operator ile verilen $K_n$ operatörleri sürekli periyodik fonksiyonlar üzerinde topluca kompakttır ve her $u$ için $K_n u \to Ku$'dur. Demek ki $u_n = g + K_n u_n$'nin çözümleri $u = g + Ku$'nun çözümüne maksimum normunda yakınsar.
2. $k_1$, $k_2$ ve $g$'nin her mertebeden türevleri varsa, her $p$ için, bütün büyük $n$'lerde $\lVert u_n - u \rVert \le C_p \, n^{-p}$ olan bir $C_p$ sayısı vardır.
3. $\gamma$ ve $f \circ \gamma$'nın her mertebeden türevleri olsun ve $\Gamma$'nın kapasitesi 1'den farklı olsun. O zaman bütün büyük $n$'ler için @alg:nyst-symm algoritmasının sisteminin tam olarak bir çözümü vardır ve her $p$ için $\max_j |g_j - \psi(\gamma(t_j)) |\gamma'(t_j)|| \le C_p \, n^{-p}$ olan bir $C_p$ sayısı vardır.
:::

::: proof
*Madde 1.* $c_0 = \int_0^{2\pi} |\log(4 \sin^2 \frac s2)| \, ds$ olsun. Sürekli ve periyodik bir $f$ için $E_n f(t)$, @eq:nyst-log-rule eşitliğinin iki tarafının farkı olsun. Bir trigonometrik polinom için, $n$ büyük olduğunda, 0'dır. @prop:nyst-log-weights önermesinin 2. maddesi gereğince, $E_n p = 0$ olan her $p$ polinomu için $|E_n f(t)| \le (c_0 + \frac{2\pi^2}{\sqrt3}) \lVert f - p \rVert$'dir. Fejér teoremi gereğince (@thm:fejr-fejer) $p$, $f$'ye istediğimiz kadar yakın olabilir. Demek ki $E_n f(t) \to 0$'dır. Bunu $f = k_1(t, \cdot) u$'ya uygular ve her $t$ için $(K_n u)(t) \to (Ku)(t)$ elde ederiz. @prop:nyst-log-weights önermesinin 2. ve 3. maddeleri ile $k_1$ ve $k_2$'nin düzgün sürekliliği, $\lVert u \rVert \le 1$ olan $K_n u$ fonksiyonlarının sınırlı ve eş sürekli olduğunu gösterir. Kalanı @prop:nyst-collective önermesinin ispatındaki gibidir ve sonra @thm:nyst-anselone uygulanır.

*Madde 2, pürüzsüzlük.* $r \ge 0$ için $H^r$, $\sum_m (1 + m^2)^r |\hat v_m|^2 < \infty$ olan bütün $v$'lerin uzayı olsun. $K$'nin $H^r$'yi $H^{r+1}$'e gönderdiğini gösteriyoruz. O zaman $u = g + Ku$, $H^0 = L^2$'dedir, dolayısıyla $H^1$'dedir, $H^2$'dedir ve böyle devam eder; $u$'nun her mertebeden türevleri vardır. Pürüzsüz $k_2$ çekirdeği için bu basittir. Öteki terim için $k_1(t, s) = \sum_{l,m} \kappa_{lm} e^{ilt} e^{ims}$ yazarız; burada $\kappa_{lm}$'ler $|l| + |m|$'nin her kuvvetinden daha hızlı azalır. Logaritmalı operatör, @eq:nyst-symm-split içindeki $\Lambda$ ile, $-4\pi\Lambda$'dır ve @eq:nyst-log-modes gereğince $H^r$'yi $H^{r+1}$'e gönderir. $e^{ims}$ ile çarpma $H^r$ üzerinde sınırlıdır ve normu en çok $(2 (1 + m^2))^{r/2}$'dir, çünkü $1 + (j + m)^2 \le 2 (1 + j^2)(1 + m^2)$'dir. Demek ki $-4\pi \kappa_{lm} e^{ilt} \, \Lambda \, e^{ims}$ operatörlerinin $l$ ve $m$ üzerinden toplamı, $H^r$'den $H^{r+1}$'e giden operatörlerin normunda yakınsar.

*Madde 2, hız.* $f_t = k_1(t, \cdot) u$ fonksiyonlarının Fourier katsayıları için $|\hat f_t(m)| \le C |m|^{-p-1}$'dir ve $C$, $t$'ye bağlı değildir. Kural, Fourier serisinin $|m| < n$ olan parçası için kesindir. Demek ki $|E_n f_t(t)| \le (c_0 + \frac{2\pi^2}{\sqrt3}) \sum_{|m| \ge n} |\hat f_t(m)| \le C' n^{-p}$'dir. $k_2$'li terimin, @thm:nyst-periodic teoreminin 1. maddesi gereğince, böyle bir sınırı vardır. Demek ki $\lVert K_n u - Ku \rVert \le C'' n^{-p}$'dir ve @thm:nyst-anselone iddiayı verir.

*Madde 3.* Planın dört adımı vardır.

1. Denklemi, pürüzsüz bir $h$ çekirdeği olan bir $H$ integral operatörüyle, ikinci türde, $g = G + Hg$ olarak yazarız.
2. Doğrusal sistem, $H_n$'nin eşit adımlar ve bir $h_n$ çekirdeği kullandığı, $\mathcal{T}_n$'deki bir $g^* = G_n + H_n g^*$ denklemiyle aynıdır.
3. $h_n$, $h$'ye ve $G_n$, $G$'ye yakındır.
4. $h$ çekirdeği için eşit adımlar @thm:nyst-anselone gereğince yakınsar ve operatörlerdeki küçük bir değişiklik önemli değildir.

*Adım 1.* $J$, çekirdeği $\frac{1}{2\pi}$ olan operatör olsun; demek ki $Jg$, $g$'nin ortalamasıdır. $\Lambda_1 = \Lambda + J$ olsun. Bu operatör 0 numaralı katsayıyı 1 ile, $m$ numaralı katsayıyı $\frac{1}{2|m|}$ ile çarpar. Tersi 1 ile ve $2|m|$ ile çarpar.
$$ b(t, s) = \frac{1}{2\pi} + \frac{1}{2\pi} \log |q(t, s)| $$
fonksiyonu, $J - B$'nin çekirdeği olsun. Bu çekirdeğin de, $\Lambda_1^{-1}$'i $t$'nin fonksiyonu olarak $b(t, s)$'ye uygulayınca elde ettiğimiz $h(t, s)$ fonksiyonunun da her mertebeden türevleri vardır. $\Lambda g + Bg = F$ denklemi $\Lambda_1 g = F + (J - B) g$'dir, dolayısıyla şudur:
$$ g = G + Hg , \qquad G = \Lambda_1^{-1} F , \qquad (Hg)(t) = \int_0^{2\pi} h(t, s) \, g(s) \, ds . $$
Sürekli bir $g$ için $g = Hg$ ise $\Lambda g + Bg = 0$'dır, dolayısıyla $S_0 \psi = 0$'dır ve @thm:siec-symm-curve gereğince $\psi = 0$'dır. Demek ki $I - H$ birebirdir. $g = G + Hg$ çözümünün her mertebeden türevleri vardır.

*Adım 2.* Sürekli bir $v$ için $P_n v \in \mathcal{T}_n$, $2n$ düğümde aynı değerleri alan fonksiyon olsun. $g_j$ bilinmeyenleri için $g^* = \sum_j g_j L(\cdot - t_j) \in \mathcal{T}_n$ olsun. @eq:nyst-log-rule gereğince matrisin birinci parçası, $\Lambda g^*$'nin düğümlerdeki değerlerini hatasız verir. $\mathcal{T}_n$'deki fonksiyonlar için ortalama $\frac{1}{2n} \sum_j g_j$'dir. Demek ki sistem, $\Lambda_1 g^*$ ile
$$ F(t) + \frac\pi n \sum_{j=0}^{2n-1} b(t, t_j) \, g^*(t_j) $$
fonksiyonunun düğümlerdeki değerlerinin aynı olduğunu söyler. $\Lambda_1$ köşegen olduğundan birinci fonksiyon $\mathcal{T}_n$'dedir. Demek ki ikincinin $P_n$ altındaki görüntüsüdür. $\Lambda_1^{-1}$'i uygular ve şunu elde ederiz:
$$ g^* = G_n + H_n g^* , \qquad G_n = \Lambda_1^{-1} P_n F , \qquad (H_n v)(t) = \frac\pi n \sum_{j=0}^{2n-1} h_n(t, t_j) \, v(t_j) , $$ {#eq:nyst-symm-second}
burada $h_n(t, s)$, $t$'nin fonksiyonu olarak $b(t, s)$'ye uygulanan $\Lambda_1^{-1} P_n$'dir. Tersine, @eq:nyst-symm-second denkleminin her sürekli çözümü $\mathcal{T}_n$'dedir ve düğümlerdeki değerleri sistemi çözer.

*Adım 3.* $v$'nin her mertebeden türevleri olsun. $|m| < n$ için $P_n e^{ims} = e^{ims}$'dir. $|m| \ge n$ için $P_n e^{ims}$ fonksiyonu ya $\cos ns$'dir ya da $|m'| < n$ olan bir $e^{im's}$'dir, çünkü düğümlerde yalnızca $m$'nin $2n$ modülüne göre değeri önemlidir. Demek ki $\Lambda_1^{-1} P_n e^{ims}$'nin mutlak değeri en çok $2n$, $\Lambda_1^{-1} e^{ims}$'ninki en çok $2|m|$'dir. Bunu $v$'nin Fourier serisi üzerinden toplarız:
$$ \lVert \Lambda_1^{-1} (P_n v - v) \rVert \le \sum_{|m| \ge n} (2n + 2|m|) \, |\hat v_m| \le 4 \sum_{|m| \ge n} |m| \, |\hat v_m| \le C_p \, n^{-p} . $$ {#eq:nyst-interpolation-error}
$v = F$ için bu, $\lVert G_n - G \rVert$ için bir sınırdır. $v = b(\cdot, s)$ için $|h_n - h|$'nin bir sınırıdır ve $C_p$, $s$'ye bağlı değildir.

*Adım 4.* $\tilde H_n$, eşit adımlı ve $h$ çekirdekli operatör olsun. @thm:nyst-anselone gereğince $(I - \tilde H_n)^{-1}$ operatörleri büyük $n$ için vardır ve bir $C$ sayısıyla sınırlıdır. $H_n - \tilde H_n$'nin normu en çok $2\pi \max |h_n - h|$'dir ve 0'a yakınsar. Neumann serisi gereğince $(I - H_n)^{-1}$ büyük $n$ için vardır ve $2C$ ile sınırlıdır. Demek ki sistemin tam olarak bir çözümü vardır. $g = G + Hg$'den şunu elde ederiz:
$$ (I - H_n)(g^* - g) = (G_n - G) + (H_n - \tilde H_n) g + (\tilde H_n g - Hg) . $$
İlk iki terim, Adım 3 gereğince, $O(n^{-p})$'dir. Sonuncusu, eşit adımların $h(t, \cdot) g$ fonksiyonları için hatasıdır ve @thm:nyst-periodic teoreminin 1. maddesi gereğince $O(n^{-p})$'dir. Demek ki $\lVert g^* - g \rVert \le C'_p n^{-p}$'dir ve $g^*(t_j) = g_j$'dir.
:::

R. Kress'in kitabı logaritmayı bu ağırlıklarla ele alır [@kress2014]. Başka kurallar tekilliğin yakınındaki yalnızca birkaç düğümü ya da ağırlığı değiştirir ve başka yerlerde eşit adımları bırakır [@kapurrokhlin1997; @alpert1999]. Bunlar $q$ fonksiyonuna değil, yalnızca çekirdeğin değerlerine ihtiyaç duyar. Bu yüzden @sec:nyst-multipole kısmındaki hızlı yöntemle birlikte kullanılabilirler.

*Koşul sayıları.* İkinci türden bir denklem için koşul sayıları, @prop:nyst-system önermesinin 4. maddesi ve @thm:nyst-anselone gereğince, sınırlı kalır. Symm denklemi için büyürler. $z_j = (-1)^j$ vektörünü alın. Bu vektör $\cos ns$'nin düğümlerdeki değerlerini taşır, dolayısıyla $\Lambda$ onu $\frac{1}{2n} (-1)^j$'ye çevirir. Pürüzsüz parça onu, kuralın bir hatası dışında, pürüzsüz bir fonksiyonun yüksek numaralı bir katsayısına çevirir ve bu daha da küçüktür. Demek ki ters matrisin normu en az yaklaşık $2n = N$'dir, matrisin kendisi ise 0'a yakınsamaz. Elips olmayan, noktaları $(1 + .3 \cos 5t)(\cos t, \sin t)$ olan bir eğriyle karşılaştırın:

| $N$ | 40 | 80 | 160 | 320 |
| --- | --- | --- | --- | --- |
| koşul sayısı, Symm | 35 | 63 | 116 | 222 |
| koşul sayısı, ikinci tür | 10.5 | 10.5 | 10.5 | 10.6 |

$N$ ile orantılı bir koşul sayısı yok etme için tehlike değildir. $N = 1000$ ile on altı basamağın yaklaşık üçünü yitiririz. Bu, @sec:nyst-projection kısmındaki yinelemeli çözücüler için bir maliyettir.

## Abel türünden çekirdekler

Şimdi $0 < \alpha < 1$ olsun, $h$, $[0, T]^2$ üzerinde sürekli olsun ve
$$ (Ku)(t) = \int_0^t \frac{h(t, s)}{(t - s)^\alpha} \, u(s) \, ds , \qquad 0 \le t \le T . $$ {#eq:nyst-abel-kernel}
Bir $0 = t_0 < t_1 < \dots < t_m = T$ ağı üzerinde $\Pi_m v$, değerleri $v(t_i)$ olan ve komşu noktaların arasında doğrusal olan fonksiyon olsun. $h(t, \cdot) u$ çarpımının yerine $\Pi_m \big( h(t, \cdot) u \big)$ koyar ve $(t - s)^{-\alpha}$ çarpanını tutarız:
$$ (K_m u)(t) = \int_0^t (t - s)^{-\alpha} \, \Pi_m \big( h(t, \cdot) \, u \big)(s) \, ds . $$ {#eq:nyst-product-operator}

::: proposition prop:nyst-product-integration (Zayıf bir tekillik için çarpım integrasyonu) {lean="none: the library has no Volterra equations"}
En uzun adımları 0'a yakınsayan bir ağ dizisi alın. $K_m$ operatörleri $C[0, T]$ üzerinde topluca kompakttır ve her $u$ için $K_m u \to Ku$'dur. $g \in C[0, T]$ ile $u = g + Ku$ olsun. Büyük $m$ için $u_m = g + K_m u_m$ denkleminin tam olarak bir çözümü vardır ve
$$ \lVert u_m - u \rVert \le C \max_{0 \le t \le T} \big\lVert \Pi_m \big( h(t, \cdot) u \big) - h(t, \cdot) u \big\rVert $$
eşitsizliği, ne $m$'ye ne de $g$'ye bağlı olan bir $C$ sayısıyla geçerlidir.
:::

::: proof
$M = \max |h|$ ve $c = \frac{T^{1 - \alpha}}{1 - \alpha}$, yani $\int_0^t (t - s)^{-\alpha} \, ds$'nin en büyük değeri olsun. $\lVert \Pi_m v \rVert \le \lVert v \rVert$ olduğundan $\lVert K_m u \rVert \le cM \lVert u \rVert$'dir. $t' < t$ için, $s > t$ ve $s > t'$ için 0 olan $(t - s)^{-\alpha}$ ve $(t' - s)^{-\alpha}$ çekirdeklerinin farkının $L^1$ normu en çok
$$ \int_0^{t'} \big( (t' - s)^{-\alpha} - (t - s)^{-\alpha} \big) \, ds + \int_{t'}^t (t - s)^{-\alpha} \, ds \le \frac{2 (t - t')^{1 - \alpha}}{1 - \alpha} . $$
kadardır. Demek ki $|(K_m u)(t) - (K_m u)(t')| \le \lVert u \rVert \big( \frac{2M (t - t')^{1-\alpha}}{1 - \alpha} + c \max_s |h(t, s) - h(t', s)| \big)$'dir. $\lVert u \rVert \le 1$ olan $K_m u$ fonksiyonları sınırlı ve eş süreklidir ve @thm:asc-arzela-ascoli gereğince operatörler topluca kompakttır. Ayrıca
$$ \lVert K_m u - Ku \rVert \le c \, \max_t \big\lVert \Pi_m \big( h(t, \cdot) u \big) - h(t, \cdot) u \big\rVert . $$
$h(t, \cdot) u$ fonksiyonları eş süreklidir, dolayısıyla adımlar 0'a yakınsarken sağ taraf 0'a yakınsar. Geriye $u = Ku$'nun tek çözümünün 0 olduğunu göstermek kalır. Bunu @sec:volt-weak kısmından biliyoruz; doğrudan bir ispat da vardır. $\mu > 0$ için $\lVert u \rVert_\mu = \max_t e^{-\mu t} |u(t)|$ olsun. $u = Ku$ ise
$$ e^{-\mu t} |u(t)| \le M \int_0^t (t - s)^{-\alpha} e^{-\mu(t - s)} e^{-\mu s} |u(s)| \, ds \le \frac{M \, \Gamma(1 - \alpha)}{\mu^{1 - \alpha}} \, \lVert u \rVert_\mu . $$
Büyük $\mu$ için çarpan 1'den küçüktür, dolayısıyla $u = 0$'dır. Şimdi @thm:nyst-anselone iddiayı verir.
:::

$t = t_i$ noktalarında denklem üçgensel bir doğrusal sistemdir ve bir program $u_i$'yi ondan önceki değerlerden bulur. $(t - s)^{-\alpha}$ çarpı bir doğrusal fonksiyonun integralleri elemanterdir. Bu, `Volterra` fonksiyonudur; `Pair` ise bir adım için iki integrali verir:

```go file=examples/N24/nystrom/product.go region=volterra
u := make([]float64, len(t))
u[0] = g(0)
for i := 1; i < len(t); i++ {
    sum, own := g(t[i]), 0.0
    for j := 1; j <= i; j++ {
        left, right := Pair(t[i], t[j-1], t[j], a)
        sum += left * h(t[i], t[j-1]) * u[j-1]
        if j < i {
            sum += right * h(t[i], t[j]) * u[j]
        } else {
            own = right * h(t[i], t[i])
        }
    }
    u[i] = sum / (1 - own)
}
return u
```

$u$ ile $h$'nin $s$'ye göre iki sürekli türevi varsa hata, en uzun $d$ adımı için, $O(d^2)$'dir. Ama böyle denklemlerin çözümleri genel olarak 0'da pürüzsüz değildir. @ex:volt-erfc örneğinin $u = e^t \operatorname{erfc} \sqrt t$ fonksiyonu orada $1 - \frac{2}{\sqrt\pi} \sqrt t$ gibidir. Birinci adımdaki doğrusal bir fonksiyon bunu izleyemez. Çözümün pürüzsüz olmadığı yerde bir **dereceli ağ**ın (graded mesh) adımları kısadır:
$$ t_i = T \Big( \frac im \Big)^r , \qquad 0 \le i \le m , \quad r \ge 1 . $$ {#eq:nyst-graded}
$0 < \beta < 1$ ile $|u(t) - u(0)| \le C t^\beta$ ve $|u''(t)| \le C t^{\beta - 2}$ olduğunu varsayın. $r \ge \frac2\beta$ ise doğrusal interpolasyonun hatası, sanki $u$ pürüzsüzmüş gibi, $O(m^{-2})$'dir (@exr:nyst-graded). Pürüzsüz bir $h$ için aynısı, yöntemin interpolasyonunu yaptığı $h(t, \cdot) u$ çarpımı için de geçerlidir. $\beta = \frac12$ için bu, $r = 4$'tür.

::: example ex:nyst-graded (Eşit ve dereceli adımlar)
$[0, 1]$ üzerinde $u(t) = 1 - \int_0^t \frac{u(s)}{\sqrt{\pi (t - s)}} \, ds$ denklemi için $\alpha = \frac12$ ve $h = -\pi^{-1/2}$'dir. Tabloda ağın noktalarındaki en büyük hata vardır.

| $m$ | 10 | 20 | 40 | 80 | 160 | 320 |
| --- | --- | --- | --- | --- | --- | --- |
| $r = 1$ | $1.2 \cdot 10^{-2}$ | $6.4 \cdot 10^{-3}$ | $3.4 \cdot 10^{-3}$ | $1.7 \cdot 10^{-3}$ | $8.9 \cdot 10^{-4}$ | $4.5 \cdot 10^{-4}$ |
| $r = 2$ | $1.4 \cdot 10^{-3}$ | $3.6 \cdot 10^{-4}$ | $9.3 \cdot 10^{-5}$ | $2.3 \cdot 10^{-5}$ | $5.9 \cdot 10^{-6}$ | $1.5 \cdot 10^{-6}$ |
| $r = 4$ | $1.2 \cdot 10^{-3}$ | $3.0 \cdot 10^{-4}$ | $7.6 \cdot 10^{-5}$ | $1.9 \cdot 10^{-5}$ | $4.9 \cdot 10^{-6}$ | $1.2 \cdot 10^{-6}$ |

$r = 4$ ile iki kat adım hatayı 4'e böler. Önermenin ve alıştırmanın ispatladığı budur. $r = 1$ ile çarpan 2'dir. Ağın noktalarında yöntem, ispatından daha iyidir: interpolasyon hatası o zaman yalnızca $O(m^{-1})$ olduğu hâlde, burada $r = 2$ üssü yeterlidir.
:::

Birinci tür Abel denklemi aynı ağırlıkları kullanabilir. $[0, 1]$ üzerinde $u = e^t$ ile $\int_0^t (t - s)^{-1/2} u(s) \, ds = f(t)$ alın; demek ki $f(t) = \sqrt\pi \, e^t \operatorname{erf} \sqrt t$'dir. Basamak fonksiyonlarıyla (@alg:abeq-invert) hatalar, 10, 20, 40 ve 80 eşit adım için, adımların orta noktalarında, $1.9 \cdot 10^{-2}$, $8.7 \cdot 10^{-3}$, $4.3 \cdot 10^{-3}$ ve $2.1 \cdot 10^{-3}$'tür. Doğrusal fonksiyonlarla ve bilinen $u(0) = 1$ değeriyle ağın noktalarındaki hatalar $2.1 \cdot 10^{-3}$, $5.4 \cdot 10^{-4}$, $1.4 \cdot 10^{-4}$ ve $3.4 \cdot 10^{-5}$'tir. Bunlar bir programın sonuçlarıdır. Yukarıdaki ispat ikinci tür denklemler içindir.

## Köşeler

Bir eğrinin köşesinde çift tabaka potansiyelinin çekirdeğinin sınırı yoktur ve yoğunluk pürüzsüz değildir (@sec:layr-surfaces). Eğri yine de pürüzsüz yayların birleşimidir ve her yay üzerindeki dereceli bir ağ düğümleri köşelere yaklaştırır. Bir çokgenin $0 \le v \le 1$ kenarı için yeni bir $s$ değişkeninde $m$ eşit adım ve
$$ v(s) = \frac{s^p}{s^p + (1 - s)^p} , \qquad s_j = \frac{j + \frac12}{m} , \quad w_j = \frac{v'(s_j)}{m} . $$ {#eq:nyst-corner-mesh}
alın. Burada $v$, 0'dan 1'e gider. Kenar üzerindeki integral için $w_j$'yi kenarın uzunluğuyla çarpın. $p = 1$ için adımlar eşittir. $p > 1$ için $v'$ türevi iki uçta da 0'dır ve düğümler köşelerin yakınında birbirine yakındır.

::: example ex:nyst-square (Bir karede Dirichlet problemi)
$\Omega$, köşeleri $(\pm1, \pm1)$ olan kare ve $f = e^{x_1} \cos x_2$ olsun. Tabloda, her kenarda $m$ düğüm için, $D\varphi$'nin $(.5, .3)$'teki hatası vardır.

| $m$ | $p = 1$ | $p = 2$ | $p = 3$ | $p = 4$ |
| --- | --- | --- | --- | --- |
| 8 | $4.7 \cdot 10^{-3}$ | $1.1 \cdot 10^{-2}$ | $3.0 \cdot 10^{-2}$ | $5.4 \cdot 10^{-2}$ |
| 16 | $1.2 \cdot 10^{-3}$ | $2.5 \cdot 10^{-5}$ | $9.9 \cdot 10^{-4}$ | $1.2 \cdot 10^{-2}$ |
| 32 | $3.0 \cdot 10^{-4}$ | $1.4 \cdot 10^{-7}$ | $1.0 \cdot 10^{-7}$ | $2.3 \cdot 10^{-5}$ |
| 64 | $7.6 \cdot 10^{-5}$ | $8.6 \cdot 10^{-9}$ | $5.5 \cdot 10^{-14}$ | $8.7 \cdot 10^{-11}$ |

Eşit adımlarla hata $m^{-2}$ gibi azalır. $p = 3$ ve bütün eğri üzerinde 256 düğümle sonucun 13 doğru basamağı vardır.
:::

Tablo bir ölçümdür. Teoremlerimiz onu kapsamaz, çünkü köşeleri olan bir eğri üzerinde operatör kompakt değildir. R. Kress bu türden bir değişken değiştirme için yakınsaklığı 1990'da ispatladı [@kress1990].

::: check chk:nyst-logarithm
1. $f(s) = \cos ms$ ve $n = 8$ olduğunda @eq:nyst-log-rule hangi $m$ için kesindir? Kural, bir düğümde $f(s) = \sin 8s$ için ne verir?
2. Eğrinin kapasitesi 1 ise @alg:nyst-symm algoritmasında ne ters gider?
3. @eq:nyst-graded içinde $m = 10$, $T = 1$ ve $r = 4$ olsun. İlk ve son adımların uzunluğu ne kadardır?
:::
