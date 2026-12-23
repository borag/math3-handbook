---
title: Bootstrap neden işe yarar
source: content/P2-statistics/09-bootstrap/05-boot-consistency.md
source_hash: "84d5f4fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bootstrap, bir istatistiğin örnekleme dağılımında $F$ yerine $F_n$ kullanır. Örnekleme dağılımı $F$'ye uygun bir anlamda sürekli olarak bağlıysa bu güvenlidir, çünkü $F_n$, $F$'ye yakındır. Bu kısım, ortalamanın bootstrap'inin tutarlı olduğunu ispatlar: bootstrap dağılımı, $n$ büyüdükçe gerçek örnekleme dağılımına yaklaşır. Sonra bootstrap'in her $n$ için başarısız olduğu bir istatistik gösterir.

## Ortalama

$H_n(x) = P\big( \sqrt n (\bar X_n - \mu) \le x \big)$, ortalamanın ölçeklenmiş hatasının dağılım fonksiyonu olsun. Bunun bootstrap kestirimi şudur:
$$ \hat H_n(x) = P^*\big( \sqrt n (\bar X_n^* - \bar X_n) \le x \big) , $$
Bu, $X_1, \dots, X_n$ verisine bağlı olduğu için rastgele bir fonksiyondur. İki fonksiyon arasındaki en büyük uzaklığın 0'a yakınsadığını gösteriyoruz.

::: theorem thm:boot-mean-consistent (Ortalamanın bootstrap'i tutarlıdır) {lean="none: Mathlib has no theorem of Berry and Esseen"}
$X_1, X_2, \dots$ b.a.d. olsun; ortalaması $\mu$, varyansı $\sigma^2 > 0$ ve $\rho = E|X_1 - \mu|^3 < \infty$ olsun. O zaman hemen hemen kesin olarak
$$ \sup_{x \in \mathbb{R}} \big| \hat H_n(x) - H_n(x) \big| \to 0 . $$
:::

İspat, iki fonksiyonu da bir normal dağılım fonksiyonuyla karşılaştırır. P1'deki Berry-Esseen sınırını iki kez kullanır: bir kez gerçek dağılım için, bir kez de veri verildiğinde $F_n$ dağılımı için. Farklı ölçekli normal dağılımlar hakkında bir olguya ihtiyacımız var.

::: lemma lem:boot-normal-scale (Ölçekleri yakın normal dağılımlar)
$c > 0$ için $\sup_u |\Phi(cu) - \Phi(u)| \le \dfrac{|c - 1|}{\min(1, c) \sqrt{2\pi e}}$.
:::

::: proof
$u \ne 0$ alın. Ortalama değer teoremine göre, $u$ ile $cu$ arasında bir $\xi$ için $\Phi(cu) - \Phi(u) = (c - 1) u \, \varphi(\xi)$ olur. $k = \min(1, c)$ ile $|\xi| \ge k|u|$ olduğundan $\varphi(\xi) \le \varphi(ku)$ bulunur. $y \mapsto |y| \varphi(y)$ fonksiyonu en büyük değeri olan $\varphi(1) = \frac{1}{\sqrt{2\pi e}}$ değerini $y = \pm 1$ noktalarında alır. Böylece $|u| \varphi(ku) = \frac1k |ku| \varphi(ku) \le \frac{1}{k\sqrt{2\pi e}}$ olur.
:::

::: lean lem:boot-normal-scale
:::

::: proof (Teoremin ispatı)
Veriyi sabitleyin. $P^*$ altında $X_j^*$ değerleri $F_n$'den b.a.d. çekilir; ortalamaları $\bar X_n$, varyansları $\hat\sigma_n^2$ ve üçüncü mutlak merkezî momentleri $\hat\rho_n = \frac1n \sum_i |X_i - \bar X_n|^3$ olur. $\hat\sigma_n > 0$ iken bu dağılım için Berry-Esseen sınırı (@prop:berry-esseen) şunu verir:
$$ \sup_y \Big| P^*\Big( \frac{\sqrt n (\bar X_n^* - \bar X_n)}{\hat\sigma_n} \le y \Big) - \Phi(y) \Big| \le \frac{C \hat\rho_n}{\hat\sigma_n^3 \sqrt n} . $$
$y = \frac{x}{\hat\sigma_n}$ alın. $x$, $\mathbb{R}$ üzerinde dolaşırken $y$ de dolaşır, dolayısıyla $\sup_x |\hat H_n(x) - \Phi(\frac{x}{\hat\sigma_n})| \le \frac{C\hat\rho_n}{\hat\sigma_n^3 \sqrt n}$ olur. Aynı biçimde gerçek dağılım için sınır $\sup_x |H_n(x) - \Phi(\frac{x}{\sigma})| \le \frac{C\rho}{\sigma^3 \sqrt n}$ verir.

Şimdi veriyi değişken bırakın. Güçlü büyük sayılar yasası (@thm:strong-law) gereğince hemen hemen kesin olarak $\hat\sigma_n^2 = \frac1n \sum_i X_i^2 - \bar X_n^2 \to \sigma^2$ olur. $\hat\rho_n$ için $\mathbb{R}^n$ üzerindeki $\|a\| = \big( \frac1n \sum_i |a_i|^3 \big)^{1/3}$ normunun üçgen eşitsizliğini, yani Minkowski eşitsizliğini kullanırız. $a_i = X_i - \mu$ ve her elemanı $\bar X_n - \mu$ olan sabit vektörle, yine güçlü yasa gereğince, hemen hemen kesin olarak şunu elde ederiz:
$$ \hat\rho_n^{1/3} \le \Big( \frac1n \sum_{i=1}^n |X_i - \mu|^3 \Big)^{1/3} + |\bar X_n - \mu| \to \rho^{1/3} + 0 $$
Böylece $\hat\rho_n$ sınırlı kalır, $\hat\sigma_n$ 0'dan uzak kalır ve hemen hemen kesin olarak $\frac{C\hat\rho_n}{\hat\sigma_n^3\sqrt n} \to 0$ olur.

Son olarak @lem:boot-normal-scale içinde $u = \frac{x}{\sigma}$ ve $c = \frac{\sigma}{\hat\sigma_n}$ alın. $c \to 1$ hemen hemen kesin olduğundan $\sup_x |\Phi(\frac{x}{\hat\sigma_n}) - \Phi(\frac{x}{\sigma})| \to 0$ olur. Üçgen eşitsizliğiyle $\sup_x |\hat H_n(x) - H_n(x)|$, üç uzaklığın toplamından büyük değildir ve her biri hemen hemen kesin olarak 0'a yakınsar.
:::

İspat, $\frac{1}{\sqrt n}$ mertebesinde bir uzaklık verir. Bu, normal yaklaşımın hatasıyla aynı mertebedir. Daha ince bir analiz, çarpık dağılımlarda studentlaştırılmış ortalamanın bootstrap'inin normal yaklaşımdan daha iyi olduğunu gösterir. Bu, @fig:boot-coverage içindeki bootstrap-t aralığının kapsamasıyla uyumludur. Bunu ispatlamıyoruz. @fig:boot-consistency, üstel örneklemler için iki fonksiyonu karşılaştırır.

::: figure fig:boot-consistency {fig=p2-boot-consistency width=0.82}
Ortalaması 1 olan üstel dağılım için $\sqrt n(\bar X_n - 1)$ değerinin gerçek dağılım fonksiyonu (siyah) ve tek bir örneklemden $B = 4000$ ile elde edilen bootstrap dağılım fonksiyonu (mavi); $n = 10$, 50 ve 250 için. En büyük dikey uzaklıklar yaklaşık 0.065, 0.038 ve 0.010'dur.
:::

## Maksimum

$X_1, \dots, X_n$, $(0, \theta)$ üzerinde düzgün dağılsın. $X_{(n)}$ maksimumu $\theta$'yı kestirir ve hatası $\theta - X_{(n)}$, $\frac1n$ mertebesindedir (Bölüm 3). Hatanın bootstrap kopyası $X_{(n)} - X_{(n)}^*$ değeridir; burada $X_{(n)}^*$, bir yeniden örneklemin en büyük değeridir.

::: theorem thm:boot-max-fails (Maksimumun bootstrap'i başarısız olur)
$X_1, \dots, X_n$ b.a.d. ve $(0, \theta)$ üzerinde düzgün dağılımlı olsun. Değerleri birbirinden farklı her örneklem için şu geçerlidir:
$$ P^*\big( X_{(n)}^* = X_{(n)} \big) = 1 - \Big( 1 - \frac1n \Big)^n \ge 1 - e^{-1} , $$
Bu olasılık $1 - e^{-1} \approx 0.632$ değerine yakınsar. $n(\theta - X_{(n)})$ için gerçek dağılımın atomu yoktur: $0 \le t \le n\theta$ için
$$ P\big( n(\theta - X_{(n)}) \le t \big) = 1 - \Big( 1 - \frac{t}{n\theta} \Big)^n \to 1 - e^{-t/\theta} . $$
Dolayısıyla $n(X_{(n)} - X_{(n)}^*)$ için bootstrap dağılım fonksiyonu, $n(\theta - X_{(n)})$ için gerçek dağılım fonksiyonundan 0 noktasında her $n$ için en az $1 - e^{-1}$ kadar farklıdır.
:::

::: proof
Yeniden örneklem, en büyük veri değerini ancak ve ancak $n$ bağımsız $J_j$ indeksinin hiçbiri ona işaret etmiyorsa kaçırır. Her indeks onu $1 - \frac1n$ olasılıkla kaçırır, dolayısıyla $P^*(X_{(n)}^* < X_{(n)}) = (1 - \frac1n)^n$ olur. $\ln(1 - u) \le -u$ olduğundan $(1 - \frac1n)^n \le e^{-1}$ bulunur ve @lem:clt-exp-limit, $c_n = -1$ ile limiti $e^{-1}$ olarak verir.

Gerçek dağılım için ancak ve ancak bütün $X_i < \theta - \frac tn$ ise $n(\theta - X_{(n)}) > t$ olur. Bunun olasılığı $(1 - \frac{t}{n\theta})^n$ olur ve @lem:clt-exp-limit, $c_n = -\frac t\theta$ ile limiti verir. $t = 0$ noktasında gerçek dağılım fonksiyonu 0'dır, bootstrap dağılım fonksiyonu ise $P^*(X_{(n)}^* = X_{(n)}) \ge 1 - e^{-1}$ olur.
:::

::: lean thm:boot-max-fails
:::

@fig:boot-max, bir örneklem için 0 noktasındaki sıçramayı gösterir.

::: figure fig:boot-max {fig=p2-boot-max width=0.68}
$n = 50$ ve $\theta = 1$ olan bir düzgün örneklem için: $n(X_{(n)} - X_{(n)}^*)$ değerinin bootstrap dağılım fonksiyonu, 0 noktasında 0.636 sıçraması olan bir basamak fonksiyonudur; ayrıca $n(1 - X_{(n)})$ değerinin gerçek dağılım fonksiyonu $1 - (1 - \frac tn)^n$.
:::

Başarısızlığın sade bir nedeni vardır. $T(F)$ fonksiyoneli, yani $F$'nin desteğinin sağ ucu, $F$'ye sürekli olarak bağlı değildir: sağda uzakta küçücük bir kütle onu büyük ölçüde değiştirir. Bootstrap dağılımı en büyük veri değerine yapışır. İki çare vardır. Kısım 6, $F_n$ yerine uydurulmuş bir düzgün dağılımdan yeniden örneklem çeker. Başka bir çare, $n$'den çok daha küçük bir $m$ büyüklüğünde yeniden örneklemler çeker; bunu ele almıyoruz. Aynı başarısızlık, birkaç uç değere bağlı diğer istatistiklerde de görülür.

::: check chk:boot-consistency
1. $n = 20$ için bir yeniden örneklemin en büyük veri değerini içerme olasılığı nedir?
2. @thm:boot-mean-consistent ispatında $\hat\rho_n$ neden $\frac1n \sum_i |X_i - \mu|^3$ değerine eşit değildir?
3. @thm:boot-max-fails dağılımın düzgün olmasına bağlı mıdır? İlk iddiası neye ihtiyaç duyar?
:::
