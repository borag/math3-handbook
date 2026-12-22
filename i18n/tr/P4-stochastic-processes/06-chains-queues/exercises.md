---
title: "Alıştırmalar"
source: content/P4-stochastic-processes/06-chains-queues/exercises.md
source_hash: "23421c7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ctq-mm2-matrix {level=1}
Her birinin hızı $\mu$ olan iki sunucu, $\lambda$ hızıyla gelen müşterilere hizmet verir.

1. M/M/2 kuyruğunun Q-matrisinin ilk dört satırını ve sıçrama matrisinin ilk dört satırını yazın.
2. $\rho = \lambda/(2\mu) < 1$ için durağan dağılımı yalnızca $\rho$ cinsinden bulun.
:::

::: exercise exr:ctq-mean-holding {level=1}
Kısım 6.1'in destek hattı için zamanı dakikayla sayın.

1. Her $k$ durumundaki ortalama kalma süresini bulun.
2. Arayanların sayısı son dört dakikadır $2$'dir. Sayı değişene kadar geçen ortalama süre nedir ve sayı hangi olasılıkla yukarı gider?
3. Uzun vadede zincir saatte kaç sıçrama yapar? $\pi(0) = \frac19$ ve $\pi(1) = \pi(2) = \frac29$ değerlerini kullanın.
:::

::: exercise exr:ctq-yule-geometric {level=1}
$N$, hızı $1$ olan ve $1$'den başlayan Yule süreci olsun. İleri denklemle, $n \ge 1$ için $\mathbb{P}(N_t = n) = e^{-t} (1 - e^{-t})^{n-1}$ olduğunu gösterin. Denklemin kontrol edilmesinin neden bir ispat olduğunu söyleyin. $\mathbb{E}[N_t]$'yi bulun.
:::

::: exercise exr:ctq-nonexplosion {level=2}
@prop:ctq-nonexplosion önermesini doğrudan ispatlayın ve sınırlarını test edin.

1. Bütün $y$'ler için $q(y) \le M$ olsun. Yalnızca $E_n = q(Y_{n-1}) S_n$ saatleri için güçlü yasayla, hemen hemen kesin olarak $\zeta = \infty$ olduğunu gösterin.
2. $x$ sıçrama zinciri için kalıcı olsun. Aynı biçimde $\zeta = \infty$ olduğunu gösterin.
3. Hızları $b_n = n (\ln (n + 1))^\beta$ olan saf doğum zinciri hangi $\beta \ge 0$ için patlar?
:::

::: exercise exr:ctq-uniformization {level=2}
$S = \{1, 2\}$, $q(1, 2) = 2$ ve $q(2, 1) = 1$ olsun.

1. $K = I + Q/3$'ü ve kuvvetlerini hesaplayın ve @eq:ctq-uniformization eşitliğinden $P_t$'yi bulun.
2. $P_t$'yi geri denklemden bulun ve karşılaştırın.
:::

::: exercise exr:ctq-mmc-loss {level=2}
$c$ temsilcisi olan bir hattın bekleme sırası yoktur: bütün temsilcileri meşgul bulan bir arayan çekip gider. Çağrılar, hızı $\lambda$ olan bir Poisson süreci olarak gelir ve her hizmetin hızı $\mu$'dür. $a = \lambda/\mu$ olsun.

1. Her $a > 0$ için meşgul temsilcilerin sayısının durağan dağılımını bulun.
2. Yitirilen arayanların oranının @prop:ctq-erlang-c önermesindeki $B_c$ sayısına yakınsadığını gösterin.
3. Bu oranı $c = 3$ ve $a = 2$ için hesaplayın. Neden $C(3, 2)$'den küçük olduğunu açıklayın.
:::

::: exercise exr:ctq-erlang-c {level=2}
İki temsilcinin her biri kendi çağrılarını $\lambda$ hızıyla alır ve $\mu$ hızıyla hizmet verir; $\rho = \lambda/\mu < 1$'dir. Ortak bir sıra düşünüyorlar.

1. $C(1, \rho) = \rho$ olduğunu kontrol edin ve $C(2, 2\rho)$'yu bulun.
2. Ortak bir sırayla bir arayanın daha küçük bir olasılıkla beklediğini ve ortalama beklemenin, ayrı sıralardaki ortalama beklemenin yarısından az olduğunu gösterin.
:::

::: exercise exr:ctq-series {level=2}
Müşteriler, hızı $\lambda$ olan bir Poisson süreci olarak, $\mu_1$ hızlı $c_1$ sunucusu olan bir istasyona gelir. Sonra $\mu_2$ hızlı $c_2$ sunucusu olan ikinci bir istasyona giderler. $i = 1, 2$ için $\lambda < c_i \mu_i$ olsun. Birinci kuyruk durağan olsun, ikincisi ise birinciden bağımsız olarak kendi durağan dağılımıyla başlasın. Burke teoremiyle ve @prop:ctq-jackson olmadan, sabit tutulan bir $t$ anındaki iki müşteri sayısının bağımsız olduğunu gösterin. İki süreç bağımsız mıdır?
:::

::: exercise exr:ctq-explosion-drift {level=3}
$V \ge 0$, $c > 0$ ile @eq:ctq-drift-condition koşulunu sağlasın ve her $K$ için $\{V \le K\}$ sonlu olsun.

1. $M_n = V(Y_n) \prod_{k=0}^{n-1} \frac{q(Y_k)}{q(Y_k) + c}$'nin, $x$'ten başlayan sıçrama zinciri için negatif olmayan bir üst martingal olduğunu gösterin.
2. $R = \sum_k 1/q(Y_k) < \infty$ olsun. $M_n$'deki çarpımların pozitif bir sayının yukarısında kaldığını ve hemen hemen her böyle yol boyunca $V(Y_n)$'nin sınırlı olduğunu gösterin.
3. @thm:ctq-explosion ile sonuca varın.
4. Doğum hızları $\lambda_k \le c (k + 1)$ olan bir doğum-ölüm zincirinin, ölüm hızları ne olursa olsun, patlamadığını gösterin.
:::

::: exercise exr:ctq-explosion-law {level=2}
$\zeta$, hızları $n^2$ olan ve $1$'den başlayan saf doğum zincirinin patlama zamanı olsun.

1. $\zeta$'nın ortalamasını ve varyansını bulun.
2. $s \ge 0$ için $\mathbb{E}[e^{-s \zeta}] = \prod_{n \ge 1} (1 + s/n^2)^{-1}$ olduğunu gösterin. Küçük $t$'ler için $\mathbb{P}(\zeta \le t)$'nin $t$'nin her kuvvetinden küçük olduğu sonucuna varın.
:::

::: exercise exr:ctq-yule-limit {level=3}
@prop:ctq-yule önermesini ispatlayın.

1. $n$'den başlayan zincirin dağılımının, $1$'den başlayan bağımsız $n$ Yule sürecinin toplamının dağılımı olduğunu gösterin. Her $h > 0$ için $M_k = e^{-kh} N_{kh}$ değişkenlerinin bir martingal oluşturduğu sonucuna varın.
2. $M_k$'nin hemen hemen kesin yakınsadığını, $h = 1/m$ için limitin $h$'ye bağlı olmadığını ve $e^{-t} N_t$'nin bütün gerçek $t$'ler boyunca yakınsadığını gösterin.
3. Limitin dağılımını @exr:ctq-yule-geometric alıştırmasından bulun.
:::

::: exercise exr:ctq-backward-many {level=3}
$Q$ patlamalı ve $g_t(x) = \mathbb{P}_x(\zeta \le t)$ olsun.

1. $g_0 = 0$ ve $\frac{d}{dt} g_t(x) = \sum_y q(x, y) g_t(y)$ olduğunu gösterin.
2. $\nu$, $S$ üzerinde herhangi bir dağılım olsun. $u_t(x, y) = P_t(x, y) + g_t(x) \nu(y)$'nin, bütün satır toplamları $1$'e eşit olarak, geri denklemi çözdüğünü gösterin.
3. Satır toplamları en çok $1$ olan negatif olmayan matrisler arasında, geri denklemin ancak ve ancak $Q$ patlamasız ise yalnız bir çözümü olduğu sonucuna varın.
:::

::: exercise exr:ctq-invariant {level=3}
Saatler kalıcılığın türünü değiştirebilir. $\{0, 1, 2, \ldots\}$ üzerinde, sıçrama zinciri $0$'dan $1$'e giden, $k \ge 1$'den ise $p$ olasılıkla yukarı ve $1 - p$ olasılıkla aşağı giden doğum-ölüm zincirlerini kullanın.

1. $p = \frac13$ olsun; o zaman sıçrama zinciri pozitif kalıcıdır. $X$'in sıfır kalıcı olduğu $q(k)$ hızlarını bulun.
2. $p = \frac12$ olsun; o zaman sıçrama zinciri sıfır kalıcıdır. $q(k) = (k + 1)^2$ için $X$'in pozitif kalıcı olduğunu gösterin ve $m_0$'ı bulun.
3. 2\. maddede hızlar sınırsızdır. Zincir neden patlamaz?
:::

::: exercise exr:ctq-burke {level=3}
1. Bir M/M/1 kuyruğu boş başlar. $\mathbb{P}(D_h \ge 1) \le \lambda \mu h^2$ olduğunu gösterin. $D$'nin hızı $\lambda$ olan bir Poisson süreci olmadığı sonucuna varın. @thm:ctq-burke teoreminin hangi varsayımı sağlanmaz?
2. $\rho < 1$ olan durağan M/M/1 kuyruğunda $D'$, $(t, t + h]$'deki ayrılışların sayısı olsun. Küçük $h$'ler için $\mathbb{P}(D' \ge 1 \mid X_t = 0) < \mathbb{P}(D' \ge 1)$ olduğunu gösterin.
:::

::: exercise exr:ctq-feller {level=4 source=feller1940}
$\{1, 2, \ldots\}$ üzerinde, hızları $n^2$ olan saf doğum zincirini ele alın. Şimdi patlama zamanında zinciri $1$'e geri koyuyoruz; orada yeni saatlerle yeniden başlıyor. Bunu her patlamada yapıyoruz. $\tilde P_t(x, y)$, yeni $\tilde X$ sürecinin geçiş olasılıkları olsun.

1. $\tilde X$'in $\zeta_1 < \zeta_2 < \cdots$ patlama zamanlarının $\infty$'a ıraksadığını, dolayısıyla $\tilde P_t$'nin bütün satır toplamlarının $1$ olduğunu gösterin.
2. $\tilde P$'nin geri denklemi çözdüğünü, $\tilde P_{s+t} = \tilde P_s \tilde P_t$ ve $\tilde P \ne P$ olduğunu gösterin.
3. $\tilde P$'nin ileri denklemi çözmediğini gösterin. $y = 1$ sütununa bakın.
:::

::: exercise exr:ctq-jackson {level=4 source=jackson1957}
Bir Jackson ağı @prop:ctq-jackson önermesinin varsayımlarını sağlasın ve durağan olsun.

1. Ters zincirin, parametreleri $\hat \alpha_i$, $\hat r_{ij}$ olan Jackson ağının zinciri olduğunu ve bu ağın açık olduğunu gösterin.
2. $D^i_t$, $(0, t]$'de ağdan $i$ istasyonundan ayrılan müşterilerin sayısı olsun. $D^1, \ldots, D^N$'nin, hızları $\lambda_i r_{i0}$ olan bağımsız Poisson süreçleri olduğunu ve $t$'ye kadarki değerlerinin $X_t$'den bağımsız olduğunu gösterin.
3. @ex:ctq-jackson örneğindeki ağda bütün dış hızlar aynı $\gamma$ çarpanıyla çarpılır. @prop:ctq-jackson hangi $\gamma$'lar için uygulanır? Sınırına ilk ulaşan istasyonlar hangileridir?
:::

::: exercise exr:ctq-agents {level=2 compute=true}
Bir destek hattı saatte $100$ çağrı alır ve ortalama hizmet süresi $3$ dakikadır. Arayanların en çok $\%20$'si beklemek zorunda kalmalıdır.

1. Erlang formülüyle en küçük temsilci sayısını hesaplayın.
2. Hattı bu temsilci sayısıyla ve bir temsilci eksikle simüle edin. Bekleyen arayanların oranlarını formülle karşılaştırın.
:::

::: exercise exr:ctq-lean-semigroup {level=2 lean=true}
$Q$, sonlu bir indis kümesi üzerinde gerçek bir matris olsun. Gerçek $s$ ve $t$ için $e^{(s + t) Q} = e^{sQ} e^{tQ}$ olduğunu Lean'de ispatlayın. `Matrix.exp_add_of_commute` kullanın. İspat, $Q$'nun iki çarpanda da aynı olduğunu nerede kullanır?
:::
