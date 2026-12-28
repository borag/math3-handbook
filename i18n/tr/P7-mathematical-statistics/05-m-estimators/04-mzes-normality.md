---
title: Asimptotik normallik
source: content/P7-mathematical-statistics/05-m-estimators/04-mzes-normality.md
source_hash: "90a4b639"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hedefin yakınında pürüzsüz bir denklem neredeyse doğrusaldır (@fig:mzes-linearization), bu yüzden hatanın dağılımını merkezî limit teoremi verir.

## Klasik koşullar

Bir $\theta \mapsto \psi_\theta(x) \in \mathbb{R}^k$ dönüşümü için $\dot\psi_\theta(x)$, kısmi türevlerinin $k \times k$ matrisi olsun ve matrisler için $\lvert \cdot \rvert$ operatör normu olsun.

::: definition def:mzes-classical (Klasik koşullar)
$\Theta \subseteq \mathbb{R}^k$ olsun. Şunlar sağlanıyorsa $\psi_\theta$ fonksiyonları $P$ altında $\theta_0$'da *klasik koşulları* sağlar:

1. $\theta_0$, $\Theta$'nın bir iç noktasıdır ve $P \psi_{\theta_0} = 0$'dır;
2. $\theta_0$ çevresinde bir $U \subseteq \Theta$ yuvarı ve $P M < \infty$ olan bir $M$ fonksiyonu vardır, öyle ki $P$'ye göre hemen hemen her $x$ için $\theta \mapsto \psi_\theta(x)$ dönüşümü $U$ üzerinde sürekli türevlenebilirdir ve $\lvert \dot\psi_\theta(x) \rvert \le M(x)$ olur;
3. $P \lvert \psi_{\theta_0} \rvert^2 < \infty$'dur ve $V = -P \dot\psi_{\theta_0}$ matrisi tersinirdir.

$S = P \psi_{\theta_0} \psi_{\theta_0}^{\mathsf T}$ ve $V^{-1}$'in devriği için $V^{-\mathsf T}$ yazarız.
:::

Aşağıdaki olgu birkaç kez kullanılır. $f_\theta(x)$, $\theta \in U$'ya göre sürekli olan bir sayı, bir vektör ya da bir matris olsun; $\lvert f_\theta \rvert \le M$ ve $PM < \infty$ olsun. Ölçülebilir $\tilde\theta_n$'ler olasılıkta $\theta_0$'a yakınsıyorsa şu sağlanır:
$$ P_n f_{\tilde\theta_n} \to P f_{\theta_0} \quad \text{olasılıkta.} $$ {#eq:mzes-local-lln}
İspat için $q_\delta = \sup \{ \lvert f_\theta - f_{\theta_0} \rvert : \lvert \theta - \theta_0 \rvert \le \delta \}$ olsun. Bu, en çok $2M$'dir ve $\delta$ ile birlikte $0$'a gider, bu yüzden baskın yakınsaklıkla (@thm:mct-dominated) $P q_\delta \to 0$ olur. $\lvert \tilde\theta_n - \theta_0 \rvert \le \delta$ için $\lvert P_n f_{\tilde\theta_n} - P_n f_{\theta_0} \rvert \le P_n q_\delta$'dır. Markov eşitsizliği gereğince bunun $\varepsilon$'u aşma olasılığı en çok $P q_\delta / \varepsilon$'dur. Kalan, $f_{\theta_0}$ için büyük sayılar yasasıdır.

::: theorem thm:mzes-asymptotic-normal (Z-kestiricilerin asimptotik normalliği) {lean="none: Mathlib has no asymptotic theory of estimators"}
$\psi_\theta$, $\theta_0$'da klasik koşulları sağlasın. Olasılıkta $\hat\theta_n \to \theta_0$ ve $P_n \psi_{\hat\theta_n} = o_P(1/\sqrt n)$ olsun. O zaman şu sağlanır:
$$ \sqrt n \, (\hat\theta_n - \theta_0) = V^{-1} G_n \psi_{\theta_0} + o_P(1) \Rightarrow N \big( 0, V^{-1} S V^{-\mathsf T} \big) . $$ {#eq:mzes-linear}
:::

::: proof
$1$'e giden bir olasılıkla $\theta_0$'dan $\hat\theta_n$'ye giden doğru parçası $U$'nun içindedir. Tek noktalı ortalama değer teoremi, $k \ge 2$ iken $\mathbb{R}^k$'ye giden dönüşümler için yanlıştır. Bu yüzden türevi doğru parçası boyunca integre ederiz:
$$ \begin{aligned} P_n \psi_{\hat\theta_n} - P_n \psi_{\theta_0} &= - W_n (\hat\theta_n - \theta_0) , \\ W_n &= - \int_0^1 P_n \dot\psi_{\theta_0 + u (\hat\theta_n - \theta_0)} \, du . \end{aligned} $$ {#eq:mzes-segment}
@eq:mzes-local-lln limitinin $f = \dot\psi$ için ispatı, doğru parçası boyunca alınan bu ortalamayı da kapsar. Demek ki olasılıkta $W_n \to V$ olur. Dolayısıyla $1$'e giden bir olasılıkla $W_n$ tersinirdir ve $W_n^{-1} \to V^{-1}$ olur. @eq:mzes-segment eşitliğini $\sqrt n$ ile çarparız. $P \psi_{\theta_0} = 0$ olduğundan $\sqrt n \, (\hat\theta_n - \theta_0) = W_n^{-1} (G_n \psi_{\theta_0} + o_P(1))$ elde ederiz. Merkezî limit teoremi gereğince $G_n \psi_{\theta_0} \Rightarrow N(0, S)$'dir, bu yüzden bu dizi $O_P(1)$'dir ve $W_n^{-1}$ yerine $o_P(1)$ hatasıyla $V^{-1}$ koyabiliriz. Bu hata limit dağılımını değiştirmez; bunun nedeni her doğrusal form için @thm:wconv-slutsky ve @thm:chf-cramer-wold teoremleridir. $V^{-1}$ dönüşümü $N(0, S)$'yi $N(0, V^{-1} S V^{-\mathsf T})$'ye götürür.
:::

::: figure fig:mzes-linearization {fig=p7-mzes-linearization width=0.8}
Merkezi $\theta_0 = 0$ olan Cauchy dağılımından simüle edilmiş $30$ değer için eğri, $P_n \psi_\theta$ ortalama skorudur. $\theta_0$'da doğrunun yüksekliği $P_n \psi_{\theta_0} = 0.186$'dır ve eğimi $-V = -\frac12$'dir. Doğrunun sıfırı olan $0.371$, $V^{-1} P_n \psi_{\theta_0}$'dır, yani @eq:mzes-linear içindeki ilk terimin $\sqrt n$ çarpanı olmadan hâlidir. Eğrinin sıfırı $\hat\theta_n = 0.280$'dir.
:::

## En çok olabilirlik

::: corollary cor:mzes-mle (En çok olabilirliğin limit dağılımı) {lean="none: Mathlib has no differentiable statistical models"}
Model, $\theta_0$ çevresindeki bir yuvarda @def:unbi-regular tanımının bilgi koşullarını sağlasın ve $s_\theta$ skoru $P_{\theta_0}$ altında $\theta_0$'da klasik koşulları sağlasın. O zaman $V = S = I(\theta_0)$ olur. Olasılıkta $\hat\theta_n \to \theta_0$ ve $P_n s_{\hat\theta_n} = o_P(1/\sqrt n)$ ise $P_{\theta_0}$ altında şu sağlanır:
$$ \sqrt n \, (\hat\theta_n - \theta_0) = I(\theta_0)^{-1} G_n s_{\theta_0} + o_P(1) \Rightarrow N \big( 0, I(\theta_0)^{-1} \big) . $$ {#eq:mzes-mle-law}
:::

::: proof
Tanım gereği $S = I(\theta_0)$'dır. $V = I(\theta_0)$ olduğunu, sabit bir $h$ ve $t \to 0$ için $D_t = D(P_{\theta_0} \Vert P_{\theta_0 + t h})$'nin iki açılımıyla gösteririz. $P = P_{\theta_0}$, $s = s_{\theta_0}$, $p_t = p_{\theta_0 + th}$ olsun ve ortak $\mathcal{X}_0$ kümesi üzerinde $l_t = \ln (p_t/p_0)$ olsun.

*Logaritmayla.* $\mathcal{X}_0$ üzerinde Taylor formülü $l_t = t h^{\mathsf T} s + t^2 \int_0^1 (1 - u) \, h^{\mathsf T} \dot s_{\theta_0 + uth} h \, du$ verir. Burada $P s = 0$'dır. $M$ sınırı ve baskın yakınsaklık şunu verir:
$$ D_t = - P l_t = \tfrac12 t^2 \, h^{\mathsf T} V h + o(t^2) , \qquad \lvert l_t \rvert \le t \lvert h^{\mathsf T} s \rvert + t^2 \lvert h \rvert^2 M . $$ {#eq:mzes-first-expansion}

*Yoğunluğun kareköküyle.* $\mathcal{X}_0$ üzerinde $W = 2(\sqrt{p_t/p_0} - 1)$ olsun. @lem:unbi-interchange lemmasının 2. maddesi gereğince $L^2(P)$'de $W/t \to h^{\mathsf T} s$, dolayısıyla $P W^2 = t^2 h^{\mathsf T} I(\theta_0) h + o(t^2)$ olur. İki yoğunluk da $\mathcal{X}_0$ üzerinde yaşar, bu yüzden $\int_{\mathcal{X}_0} p_t \, d\mu = 1$'dir ve şu sağlanır:
$$ P W = 2 \int_{\mathcal{X}_0} \sqrt{p_t p_0} \, d\mu - 2 = - \int_{\mathcal{X}_0} \big( \sqrt{p_t} - \sqrt{p_0} \big)^2 d\mu = - \tfrac14 P W^2 . $$
Şimdi $l_t = 2 \ln(1 + \frac W2) = W - \frac14 W^2 + R$'dir. $\lvert W \rvert \le 1$ için logaritmanın serisi $\lvert R \rvert \le \lvert W \rvert^3$ verir. $\lvert W \rvert > 1$ için $\lvert R \rvert \le \lvert l_t \rvert + 2 W^2$'dir. $0 < \eta < 1$ için şunu elde ederiz:
$$ P \lvert R \rvert \le \eta P W^2 + 2 P W^2 \mathbf{1}\{\lvert W \rvert > \eta\} + P \lvert l_t \rvert \mathbf{1}\{\lvert W \rvert > 1\} . $$
İkinci terim $o(t^2)$'dir, çünkü $W/t$, $L^2(P)$'de yakınsar ve $P(\lvert W \rvert > \eta) \to 0$ olur. Üçüncü terim için @eq:mzes-first-expansion içindeki sınır gerekir, çünkü $W < -1$ olduğu yerde logaritmanın bir alt sınırı yoktur. $M$'li parça $o(t^2)$'dir. Cauchy-Schwarz eşitsizliği gereğince $h^{\mathsf T} s$'li parça en çok $t \, ( P (h^{\mathsf T} s)^2 \mathbf{1}\{\lvert W \rvert > 1\} )^{1/2} P(\lvert W \rvert > 1)^{1/2}$'dir. $P(\lvert W \rvert > 1) \le P W^2 = O(t^2)$ olduğundan bu da $o(t^2)$'dir. Önce $t \to 0$, sonra $\eta \to 0$ olsun. $P \lvert R \rvert = o(t^2)$ elde ederiz, dolayısıyla $D_t = - P W + \frac14 P W^2 + o(t^2) = \frac12 P W^2 + o(t^2) = \frac12 t^2 h^{\mathsf T} I(\theta_0) h + o(t^2)$ olur.

Demek ki her $h$ için $h^{\mathsf T} V h = h^{\mathsf T} I(\theta_0) h$'dir. $V$ matrisi simetriktir, çünkü $-\dot s_\theta$ ikinci türevlerin bir matrisidir. Dolayısıyla $V = I(\theta_0)$'dır ve @thm:mzes-asymptotic-normal, @eq:mzes-mle-law sonucunu verir.
:::

$k = 1$ için bu, @thm:mle-asymptotic-normal teoremine yakındır. Üçüncü bir türev için sınırın yerini $\dot s_\theta$ için bir sınır alır ve bilgi $\theta_0$ yakınında sürekli olmalıdır.

::: example ex:mzes-cauchy-law (Cauchy merkezi için limit dağılımı)
Skor, $u = x - \theta$ olmak üzere $s_\theta(x) = \frac{2u}{1 + u^2}$'dir. Türevi $2$ ile sınırlıdır ve $I = \frac12$'dir. Demek ki @ex:mzes-cauchy-consistent gereğince tutarlı olan en çok olabilirlik kestiricisi için $\sqrt n \, (\hat\theta_n - \theta_0) \Rightarrow N(0, 2)$ olur.
:::

::: pitfall pit:mzes-support (İki matris farklı olabilir)
$X$, $\theta^2$ olasılıkla $1$, diğer durumlarda $0$ olsun ve $\theta_0 = 0$ olsun. $P_0$ altında yalnızca $X = 0$ ortaya çıkar ve $\ln p_\theta(0) = \ln(1 - \theta^2)$'dir. $\theta = 0$'da birinci türevi $0$ ve ikinci türevi $-2$'dir, bu yüzden $S = 0$ ve $V = 2$ olur. Yoğunluğun pozitif olduğu küme $\theta_0$'da değişir, bu yüzden bilgi koşulları sağlanmaz.
:::

## Sıfırlar var, ama hangisi?

::: proposition prop:mzes-roots (Hedefin yakınında bir sıfır) {lean="none: Mathlib has the fixed point theorem, but no theory of estimators"}
$\psi_\theta$, $\theta_0$'da klasik koşulları sağlasın. O zaman öyle bir $\varepsilon > 0$ vardır ki, $1$'e giden bir olasılıkla, $P_n \psi_\theta = 0$ denkleminin $\lvert \theta - \theta_0 \rvert \le \varepsilon$ olan tam olarak bir $\hat\theta_n$ çözümü vardır. İspattaki olayın dışında $\hat\theta_n = \theta_0$ olsun. O zaman $\hat\theta_n$ ölçülebilirdir ve olasılıkta $\hat\theta_n \to \theta_0$ olur.
:::

::: proof
$B$, merkezi $\theta_0$ ve yarıçapı $\varepsilon$ olan kapalı yuvar ve $g_n(\theta) = \theta + V^{-1} P_n \psi_\theta$ olsun. $g_n$'nin sabit noktaları çözümlerdir. $q_\varepsilon$, $f = \dot\psi$ için @eq:mzes-local-lln limitinin ispatındaki gibi olsun; o zaman $g_n$'nin $V^{-1} (V + P_n \dot\psi_\theta)$ türevinin $B$ üzerindeki normu en çok $\lvert V^{-1} \rvert \, \big( \lvert V + P_n \dot\psi_{\theta_0} \rvert + P_n q_\varepsilon \big)$'dur. $\varepsilon$'u $\lvert V^{-1} \rvert \, P q_\varepsilon < \frac14$ olacak biçimde seçin. Büyük sayılar yasası gereğince, $1$'e giden bir olasılıkla bu norm $B$ üzerinde en çok $\frac12$'dir ve $\lvert V^{-1} P_n \psi_{\theta_0} \rvert \le \frac\varepsilon2$'dir. O zaman $g_n$, $B$ üzerinde bir büzülme dönüşümüdür ve $\lvert g_n(\theta) - \theta_0 \rvert \le \frac12 \lvert \theta - \theta_0 \rvert + \lvert V^{-1} P_n \psi_{\theta_0} \rvert \le \varepsilon$ olur. Demek ki $g_n$, $B$'yi $B$'nin içine götürür ve Banach sabit nokta teoremi (@thm:cmap-banach) gereğince tam olarak bir sabit noktası vardır. Bu nokta, $\theta_0$'dan başlayan yinelemelerin limitidir, bu yüzden ölçülebilirdir. Son eşitsizlik $\theta = \hat\theta_n$ için $\lvert \hat\theta_n - \theta_0 \rvert \le 2 \lvert V^{-1} P_n \psi_{\theta_0} \rvert \to 0$ verir.
:::

Ama yuvar, bilinmeyen $\theta_0$'a bağlıdır.

::: pitfall pit:mzes-several-zeros (Olabilirlik denkleminin bir sıfırı tutarlı olmayabilir)
Cauchy modelinde $-5.1$, $-4.3$, $0.2$, $0.9$, $6.4$, $7.0$ değerlerinden oluşan altı verinin log-olabilirliğinin, $-4.21$, $0.51$ ve $6.34$ yakınında üç yerel maksimumu vardır. Her biri skorun bir sıfırıdır. Daha çok veri bunu düzeltmez [@reeds1985]. $\theta_0 = 0$ olsun; en büyük $X_{(n)}$ değerinin $3n + 1$'in üstünde ve ötekilerin hepsinin en çok $n$ olduğunu varsayın. $\theta = X_{(n)} - 1$'de en büyük değer skorların toplamına $1$ ekler ve öteki değerlerin her biri $-\frac1n$'den büyük bir katkı yapar. Demek ki toplam orada pozitiftir, $\theta = X_{(n)}$'de ise negatiftir. Bu ikisinin arasında $3n$'nin ötesinde bir sıfır vardır. Bu olayın olasılığı $n \, P(X > 3n + 1) \, P(X \le n)^{n - 1} \to \frac{1}{3 \pi} e^{-1/\pi} = 0.077$ olur. Demek ki en büyük sıfır tutarlı değildir.
:::

::: check chk:mzes-normality
1. $\psi_\theta(x) = 2(x - \theta)$ için $V$ ve $S$'yi hesaplayın. $2$ çarpanı limit dağılımı için neden önemli değildir?
2. @cor:mzes-mle sonucunun ispatının hangi adımında bütün yoğunlukların aynı küme üzerinde pozitif olduğunu kullanıyoruz?
3. Cauchy dağılımı için teorem $n = 200$ iken hangi standart hatayı verir?
:::
