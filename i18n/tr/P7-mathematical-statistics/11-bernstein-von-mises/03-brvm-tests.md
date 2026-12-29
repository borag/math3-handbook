---
title: Ayıran testler
source: content/P7-mathematical-statistics/11-bernstein-von-mises/03-brvm-tests.md
source_hash: "eb00a1c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $\varepsilon > 0$ için şunu sağlayan $\psi_n = \psi_n(X_1, \ldots, X_n)$ test fonksiyonları varsa $\theta_0$ parametresi *ayrılmıştır*:
$$ E_{\theta_0} \psi_n \to 0 , \qquad \sup_{\lvert \theta - \theta_0 \rvert \ge \varepsilon} E_\theta (1 - \psi_n) \to 0 . $$ {#eq:brvm-separated}
Burada $\theta$, $\Theta$'yı dolaşır ve boş küme üzerinden bir supremum $0$'dır. Bu kısımda $r = \lvert \theta - \theta_0 \rvert$, $P_0 = P_{\theta_0}$ ve $E_0 = E_{\theta_0}$'dır.

::: lemma lem:brvm-tests (Zayıf testlerden güçlü testlere) {lean="none: needs differentiability in quadratic mean"}
$\theta_0$ ayrılmış olsun.

1. Her $\varepsilon > 0$ için $\{ r \ge \varepsilon \}$'a karşı hata olasılıkları üstel hızla küçülen testler vardır.
2. Model ayrıca $\theta_0$ iç noktasında, bilgisi tersinir bir $I$ olmak üzere, karesel ortalamada türevlenebilir olsun. O zaman şu özelliği olan bir $c > 0$ sabiti vardır. Her $M_n \to \infty$ dizisi için, değerleri $\{0, 1\}$'de olan ve $E_0 \phi_n \to 0$ koşulunu sağlayan öyle $\phi_n$ testleri vardır ki bütün büyük $n$'ler için şu geçerlidir:
$$ E_\theta (1 - \phi_n) \le \exp ( {-c} \, n \min ( r^2, 1 ) ) \quad \text{eğer } r \ge \frac{M_n}{\sqrt n} . $$ {#eq:brvm-tests}
:::

$\theta_0$'dan uzakta, verinin birçok bloğu üzerinde sabit tek bir test, $\theta_0$'ın yakınında ise skorun ortalamasını kullanırız (@fig:brvm-shells).

::: figure fig:brvm-shells {fig=p7-brvm-shells width=0.98 panels=2}
İspat ve bir örnek. (a) Düzlemde bir parametre kümesi. Yarıçapı $M_n/\sqrt n$ olan yuvar boyalıdır. Test, halkada skoru, $\delta$ yarıçapının dışında ise blokları kullanır. (b) $N(\theta, 1)$, $\theta_0 = 0$ ve $n = 100$ için ikinci tür hatanın logaritması: $\lvert \bar X \rvert \ge 0.25$ için reddeden testin kesin değeri (düz) ve $c = \frac18$ ile $-c \, n \min(\theta^2, 1)$ sınırı (kesikli). Sınır $0.29$'dan başlayarak geçerlidir.
:::

::: proof
*Madde 1.* @eq:brvm-separated gereğince bir $\psi = \psi_{k_0}$ için $E_0 \psi \le \frac14$, $r \ge \varepsilon$ ise $E_\theta (1 - \psi) \le \frac14$'tür. $n \ge k_0$ için veriyi, uzunluğu $k_0$ olan $m = \lfloor n/k_0 \rfloor$ bloğa bölün ve kalanı dışarıda bırakın. $\psi$'nin bloklardaki değerlerinin ortalaması en az $\frac12$ ise $\phi_n = 1$, değilse $\phi_n = 0$ olsun. İki türden herhangi bir hata, bu ortalamanın beklenen değerinden en az $\frac14$ uzakta olması demektir. Hoeffding eşitsizliği (@thm:hoeffding) gereğince her hata en çok $e^{-m/8} \le e^{-n/(16 k_0)}$'dır, çünkü $m \ge n/(2k_0)$'dır. $n < k_0$ için $\phi_n = 0$ olsun. O zaman @eq:brvm-exponential, $C = e$ ile geçerlidir.

*Madde 2, $\theta_0$'ın yakınında.* $s$, $\theta_0$'daki skor olsun, $s^L = s \, \mathbf{1} \{ \lvert s \rvert \le L \}$ ve $Y = s^L - E_0 s^L$ olsun. $L \to \infty$ iken $H = E_0 s^L s^{\mathsf T}$ matrisi baskın yakınsaklıkla $I$'ya gider. Bu yüzden, bütün $v$ vektörleri için $\lvert H v \rvert \ge 2a \lvert v \rvert$ olacak biçimde $L$ ve $a > 0$ sabitleyebiliriz. $h = \theta - \theta_0$ için şunu ileri sürüyoruz:
$$ E_\theta Y = H h + o( \lvert h \rvert ) , \qquad h \to 0 . $$ {#eq:brvm-cut-score}
@eq:cgla-dqm gereğince $\sqrt{p_\theta} - \sqrt{p_{\theta_0}} = \frac12 h^{\mathsf T} s \sqrt{p_{\theta_0}} + R$'dir ve $L^2(\mu)$'de $\lVert R \rVert = o(\lvert h \rvert)$ olur. $2 \sqrt{p_{\theta_0}}$ ile çarpar ve sol tarafın karesini ekleriz; bu karenin integrali $\lvert h \rvert^2$ mertebesindedir. Bu, $p_\theta - p_{\theta_0}$'ı verir. $Y$ sınırlı ve $E_0 Y = 0$ olduğundan şu sağlanır:
$$ E_\theta Y = \int Y (p_\theta - p_{\theta_0}) \, d\mu = E_0 [ Y s^{\mathsf T} ] h + o(\lvert h \rvert) = H h + o(\lvert h \rvert) . $$
Son adım $E_0 s = 0$ olmasını kullanır (@prop:cgla-dqm-score).

Demek ki $r \le \delta$ için $\lvert E_\theta Y \rvert \ge a r$ olan bir $\delta \in (0, 1]$ vardır. $\lvert P_n Y \rvert \ge \sqrt{M_n/n}$ ise $\phi_n' = 1$, değilse $0$ olsun. $E_0 \lvert Y \rvert^2 \le L^2$ olduğundan Chebyshev eşitsizliği $E_0 \phi_n' \le L^2/M_n \to 0$ verir.

Şimdi $\frac{M_n}{\sqrt n} \le r \le \delta$ ve $M_n \ge 4/a^2$ olsun. O zaman $\sqrt{M_n/n} \le r / \sqrt{M_n} \le \frac a2 r$ olur. $\phi_n' = 0$ ise $\lvert P_n Y - E_\theta Y \rvert \ge \frac a2 r$'dir ve bir koordinatta fark en az $\frac{a r}{2 \sqrt k}$'dir. $Y$'nin her koordinatı, uzunluğu $2L$ olan bir aralıkta kalır. Hoeffding eşitsizliği gereğince şu sağlanır:
$$ E_\theta (1 - \phi_n') \le 2k e^{-2 c_1 n r^2} , \qquad c_1 = \frac{a^2}{16 k L^2} . $$
Burada $n r^2 \ge M_n^2 \to \infty$ olur. Demek ki bütün büyük $n$'ler için, $\theta$'ya göre düzgün olarak, $2k$ çarpanı en çok $e^{c_1 n r^2}$, hata en çok $e^{-c_1 n r^2}$'dir.

*Madde 2, $\theta_0$'dan uzakta.* $\varepsilon = \delta$ ile Madde 1, bütün büyük $n$'ler için hataları en çok $e^{-c_2 n}$ olan $\phi_n''$ testlerini verir. $\phi_n = \max(\phi_n', \phi_n'')$ testi ve $c = \min(c_1, c_2)$ iddiayı sağlar.
:::

::: example ex:brvm-exponents (Normal bir ortalama için üsler)
$P_\theta = N(\theta, 1)$, $\theta_0 = 0$ ve $\varepsilon = 1$ olsun. $\lvert \bar X \rvert \ge \frac12$ için reddeden testin hatası $0$'da $2 \Phi(-\frac{\sqrt n}{2})$, $\lvert \theta \rvert \ge 1$'de $\Phi(-\frac{\sqrt n}{2})$'den küçüktür. Birincisi $n = 5$ için $0.2636$, $n = 6$ için $0.2207$'dir. Demek ki blokların uzunluğu $k_0 = 6$'dır ve ispat, $n$, $6$'ya bölünüyorsa $e^{-n/48}$ sınırını verir. Testin kendisinin daha iyi bir $e^{-n/8}$ sınırı vardır.
:::

::: proposition prop:brvm-tests-exist (Testlerin bulunduğu iki durum) {lean="none: not in Mathlib"}
$\theta_0$ parametresi şu durumların her birinde ayrılmıştır:

1. $\Theta$ kompakttır ve $\theta \mapsto P_\theta$ dönüşümü birebir ve $d_{TV}$'ye göre süreklidir;
2. model, doğal parametresiyle, tam ranklı bir üstel ailedir (@def:smod-exponential) ve $\theta_0$, $\Theta$'nın bir iç noktasıdır.
:::

::: proof
*Durum 1.* $B = \{ \theta \in \Theta : r \ge \varepsilon \}$ kümesi kompakttır. $\theta_1 \in B$ olsun. $P_{\theta_1} \ne P_0$ olduğundan $P_{\theta_1}(F) = P_0(F) + 3d$ olan bir $F$ kümesi ve bir $d > 0$ vardır. Verinin $F$'deki oranı en az $P_0(F) + d$ ise reddeden testi alın. $d_{TV}(P_\theta, P_{\theta_1}) < d$ ise $P_\theta(F) > P_0(F) + 2d$'dir. Hoeffding eşitsizliği gereğince $\theta_0$'daki ve $\theta$'daki hatalar en çok $e^{-2nd^2}$'dir. Bu $\theta$'lar $\theta_1$'in bir komşuluğudur. Böyle sonlu sayıda komşuluk $B$'yi örter ve bunların testlerinin maksimumu @eq:brvm-separated koşulunu sağlar.

*Durum 2.* $\varepsilon$, merkezi $\theta_0$ ve yarıçapı $\varepsilon$ olan kapalı yuvar $\Theta$'nın içinde (iç noktalarının kümesinde) kalacak kadar küçük olsun. $\tau(\theta) = E_\theta T = \nabla A(\theta)$ olsun. Bir $u$ birim vektörü için $\theta_u = \theta_0 + \varepsilon u$ olsun. @thm:smod-cumulants gereğince şu sağlanır:
$$ u^{\mathsf T} ( \tau(\theta_u) - \tau(\theta_0) ) = \int_0^\varepsilon u^{\mathsf T} \nabla^2 A(\theta_0 + t u) \, u \, dt > 0 . $$
Bu, $u$'ya göre süreklidir, bu yüzden birim küre üzerindeki en küçük değeri bir $2d > 0$ sayısıdır. $\lvert P_n T - \tau(\theta_0) \rvert \ge d$ ise $\phi_n = 1$, değilse $0$ olsun. Chebyshev eşitsizliği gereğince $E_0 \phi_n \to 0$ olur.

$r \ge \varepsilon$ ile $\theta = \theta_0 + r u \in \Theta$ olsun. $\theta$'nın $\theta_u$'ya karşı olabilirlik oranı, $Z = u^{\mathsf T} P_n T$'nin artan bir $g$ fonksiyonudur ve $E_{\theta_u} g(Z) = 1$'dir. Demek ki $g - 1$ önce en çok $0$, sonra en az $0$'dır ve her $z$ sayısı için şu sağlanır:
$$ P_\theta(Z \le z) - P_{\theta_u}(Z \le z) = E_{\theta_u} [ (g(Z) - 1) \mathbf{1} \{ Z \le z \} ] \le 0 . $$ {#eq:brvm-order}
$\phi_n = 0$ ise $Z \le u^{\mathsf T} \tau(\theta_0) + d \le u^{\mathsf T} \tau(\theta_u) - d$ olur. @eq:brvm-order ve Chebyshev eşitsizliği gereğince şu elde edilir:
$$ E_\theta (1 - \phi_n) \le P_{\theta_u} ( Z \le E_{\theta_u} Z - d ) \le \frac{u^{\mathsf T} \nabla^2 A(\theta_u) \, u}{n d^2} . $$
Sağ taraf, bütün $u$'lar için birlikte, en çok bir sabitin $n$'ye bölümüdür.
:::

::: check chk:brvm-tests
1. Uzak parametreler için test neden skoru değil, blokları kullanır?
2. $\Theta = [0, 1)$ olsun ve $P_\theta$, bir çember üzerinde açısı $2 \pi \theta$ olan bir noktaya küçük bir rastgele hata eklenince elde edilen noktanın dağılımı olsun. $\theta_0 = 0$ neden ayrılmış değildir?
:::
