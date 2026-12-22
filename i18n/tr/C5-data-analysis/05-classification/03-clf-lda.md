---
title: "Diskriminant analizi"
source: content/C5-data-analysis/05-classification/03-clf-lda.md
source_hash: "7e0bc1ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bayes sınıflandırıcısını kestirmenin birinci yolu, her $f_k$ sınıf yoğunluğunu modellemek ve kestirimleri @eq:clf-posterior içinde yerine koymaktır. En basit model her sınıfı çok değişkenli bir normal dağılım yapar.

## Gauss sınıfları

$k$ sınıfının yoğunluğu $f_k$, beklenen değeri $\mu_k$ ve pozitif tanımlı kovaryansı $\Sigma_k$ olan normal yoğunluk olsun (@prop:sdist-mvn-density). $-\frac p2 \log 2\pi$ sabiti her sınıf için aynıdır; bu yüzden Bayes sınıflandırıcısı şu skoru en büyük olan bir $k$ sınıfını seçer:
$$ \delta_k(x) = \log \pi_k - \tfrac12 \log \det \Sigma_k - \tfrac12 (x - \mu_k)^T \Sigma_k^{-1} (x - \mu_k) . $$ {#eq:clf-qda-score}

::: theorem thm:clf-lda-linear (Ortak bir kovaryans doğrusal sınırlar verir)
Bütün sınıfların kovaryansının aynı $\Sigma$ olduğunu varsayalım. O zaman Bayes sınıflandırıcısı, şu değeri en büyük olan bir $k$ sınıfını seçer:
$$ \delta_k(x) = x^T \Sigma^{-1} \mu_k - \tfrac12 \mu_k^T \Sigma^{-1} \mu_k + \log \pi_k , $$
bu, $x$'in afin bir fonksiyonudur. $\mu_k \ne \mu_l$ ise $k$ ve $l$ sınıflarının eşit kaldığı küme bir hiperdüzlemdir. İki sınıf için log bahis oranı şudur:
$$ \log \frac{p_1(x)}{p_0(x)} = w^T x + c , \qquad w = \Sigma^{-1} (\mu_1 - \mu_0) , \quad c = \log \frac{\pi_1}{\pi_0} - \tfrac12 (\mu_1 + \mu_0)^T w . $$ {#eq:clf-lda-odds}
:::

::: proof
$\Sigma_k = \Sigma$ ile @eq:clf-qda-score içinde, $-\frac12 \log \det \Sigma$ terimi ve açılmış kuadratik formun $-\frac12 x^T \Sigma^{-1} x$ terimi her sınıf için aynıdır. Bunları atmak, ifade edilen $\delta_k$'yi bırakır. $\delta_k - \delta_l$ farkı afindir ve gradyanı $\Sigma^{-1} (\mu_k - \mu_l)$'dir; bu, $\mu_k \ne \mu_l$ olduğunda sıfır değildir, dolayısıyla farkın sıfır kümesi bir hiperdüzlemdir. İki sınıf için $\log (p_1 / p_0) = \log (\pi_1 f_1) - \log (\pi_0 f_0) = \delta_1 - \delta_0$'dır ve açmak $w$ ile $c$'yi verir.
:::

::: lean thm:clf-lda-linear
:::

Önsel olasılıklar eşitse en büyük $\delta_k$, $\Sigma$'nın [[mahalanobis-distance|Mahalanobis uzaklığı]]nda $x$'e en yakın olan $\mu_k$ beklenen değerine aittir. Kovaryanslar farklıysa $-\frac12 x^T \Sigma_k^{-1} x$ terimi artık sadeleşmez ve sınırlar kuadratik yüzeylerdir.

## Yerine koyma kuralları

Eğitim kümesinde $k$ sınıfından $n_k$ nokta olsun ve $n = \sum_k n_k$ olsun. $\pi_k$'yi $\hat\pi_k = n_k / n$ ile, $\mu_k$'yi $\hat\mu_k$ sınıf ortalamasıyla, $\Sigma_k$'yi de böleni $n_k - 1$ olan $\hat\Sigma_k$ sınıf örneklem kovaryansıyla kestirin. Birleştirilmiş kovaryans şudur:
$$ \hat\Sigma = \frac{1}{n - K} \sum_{k=1}^K (n_k - 1) \, \hat\Sigma_k . $$

::: definition def:clf-lda (Doğrusal ve kuadratik diskriminant analizi)
@eq:clf-qda-score skorunda $\pi_k$, $\mu_k$ ve her $\Sigma_k$ yerine $\hat\pi_k$, $\hat\mu_k$ ve birleştirilmiş $\hat\Sigma$ konduğunda skoru en büyük olan sınıfı seçen sınıflandırıcıya **doğrusal diskriminant analizi** (linear discriminant analysis, **LDA**) denir. Aynı şeyi $\Sigma_k$ yerine $\hat\Sigma_k$ koyarak yapana **kuadratik diskriminant analizi** (quadratic discriminant analysis, **QDA**) denir.
:::

::: lean def:clf-lda
:::

Kurallar Bayes formülünü, kestirimler gerçek değerlermiş gibi kullanır. LDA $Kp$ ortalama ve $p(p+1)/2$ kovaryans elemanı kestirir; QDA $K p (p+1) / 2$ kovaryans elemanı kestirir. Tümörlerin 10 ortalama ölçümü için bu, LDA'da 55, QDA'da 110 elemandır.

::: algorithm alg:clf-lda (Diskriminant analizi)
Girdi: sınıfları $y_i \in \{1, \dots, K\}$ olan $x_i \in \mathbb{R}^p$ eğitim noktaları; her sınıfta, hepsi birden bir hiperdüzlemde olmayan $n_k > p$ nokta vardır; birleştirilmiş ya da ayrı kovaryans seçimi; yeni bir $x$ noktası.
1. Her $k$ sınıfı için $\hat\pi_k$, $\hat\mu_k$ ve $\hat\Sigma_k$'yi hesaplayın.
2. Kovaryanslar birleştirilmişse her $\hat\Sigma_k$ yerine $\hat\Sigma$ koyun.
3. $\hat\Sigma_k = L_k L_k^T$ Cholesky ayrışımını yapın (@thm:cholesky); böylece $\log \det \hat\Sigma_k = 2 \sum_j \log (L_k)_{jj}$ olur.
4. Yeni nokta için $L_k z_k = x - \hat\mu_k$ sistemini çözün ve $\hat\delta_k(x) = \log \hat\pi_k - \sum_j \log (L_k)_{jj} - \frac12 |z_k|^2$ alın.
5. $\hat\delta_k(x)$'i en büyük olan bir sınıfı döndürün. Kestirilen sonsal $\hat p_k(x) = e^{\hat\delta_k(x)} / \sum_l e^{\hat\delta_l(x)}$'tir.
:::

Uydurmanın maliyeti $O(n p^2 + K p^3)$ işlemdir ve her yeni nokta $O(K p^2)$ işleme mal olur. $n_k$ üzerindeki koşul her $\hat\Sigma_k$'yi pozitif tanımlı yapar. `classify` paketinin `FitGaussian` fonksiyonu 1-3. adımları, `Predict` ise 4. ve 5. adımları yapar.

@fig:clf-lda-qda içindeki resimde kovaryanslar farklıdır; bu yüzden Bayes sınırı bir koniktir ve QDA onun kıvrımını izler. Aynı dağılımdan 2000 yeni noktada (tohum 20260602) LDA 420, QDA 360 hata yapar.

::: figure fig:clf-lda-qda {fig=c5-clf-lda-qda width=0.95}
Her biri 100 noktalı iki simüle sınıf (tohum 20260502): sınıf 0 (dolu) normaldir, beklenen değeri $(0, 0)$ ve kovaryansı $I$'dır; sınıf 1 (içi boş) normaldir, beklenen değeri $(2, 1)$'dir ve kovaryansı bir köşegen boyunca uzatılmıştır. Doğru LDA sınırı, eğri QDA sınırıdır. LDA 200 eğitim noktasının 38'ini, QDA 31'ini yanlış yerleştirir.
:::

Tümörlerde 10 ortalama ölçümü ve @sec:clf-opening kısmındaki ayırmayı alırız. LDA 169 test tümöründe 9 hata, QDA 10 hata yapar. Eğitim kümesinde QDA daha az hata yapar, 29'a karşı 24, çünkü bu kümeye uymak için daha çok parametresi vardır. 30 ölçümün hepsiyle LDA 7, QDA 8 test hatası yapar.

## Fisher diskriminantı

Fisher, hiçbir Gauss modeli olmadan, farklı bir soru sordu: sınıflar en iyi hangi yön boyunca ayrılır? Sınıfların içindeki yayılımı ve aralarındaki yayılımı, sınıf içi ve sınıflar arası matrislerle ölçün:
$$ S_W = \sum_{k=1}^K \sum_{i : y_i = k} (x_i - \hat\mu_k)(x_i - \hat\mu_k)^T , \qquad B = \sum_{k=1}^K n_k (\hat\mu_k - \bar x)(\hat\mu_k - \bar x)^T , $$
burada $\bar x$, $n$ noktanın hepsinin ortalamasıdır. $S_W = (n - K) \hat\Sigma$ olduğuna dikkat edin. $w^T x$ izdüşümünün sınıf içi kareler toplamı $w^T S_W w$, sınıflar arası kareler toplamı $w^T B w$'dir.

::: definition def:clf-fisher (Fisher doğrusal diskriminantı)
$S_W$ pozitif tanımlı olsun. $w \ne 0$ için $J(w) = w^T B w / w^T S_W w$ olsun. $J$'yi maksimize eden bir $w_1$ yönüne **Fisher doğrusal diskriminantı** (Fisher's linear discriminant) denir. $j > 1$ için $w_j$ yönü, her $i < j$ için $w^T S_W w_i = 0$ olan $w \ne 0$ vektörleri arasında $J$'yi maksimize eder. $w_j^T x$ değerleri $x$'in diskriminant koordinatlarıdır.
:::

::: lean def:clf-fisher
:::

::: theorem thm:clf-fisher (Fisher'ın yönleri bir genelleştirilmiş özdeğer problemini çözer)
$S_W = L L^T$ Cholesky ayrışımı olsun ve $C = L^{-1} B L^{-T}$'nin özdeğerleri $\lambda_1 \ge \dots \ge \lambda_p \ge 0$, ortonormal özvektörleri $v_1, \dots, v_p$ olsun. O zaman $w_j = L^{-T} v_j$ şunları sağlar:
$$ B w_j = \lambda_j S_W w_j , \qquad J(w_j) = \lambda_j , $$
ve $w_j$, @def:clf-fisher anlamında bir $j$. yöndür. $\lambda_j$'lerin en çok $K - 1$ tanesi pozitiftir.
:::

::: proof
$w \mapsto v = L^T w$ dönüşümü, sıfırdan farklı vektörlerin birebir örten bir dönüşümüdür. $w^T S_W w = v^T v$ ve $w^T B w = v^T C v$ verir, dolayısıyla $J(w)$, $C$'nin $v$'deki [[rayleigh-quotient|Rayleigh bölümü]]dür. $C$ matrisi simetrik ve pozitif yarı tanımlıdır, dolayısıyla teoremde sözü edilen özvektörleri vardır (@thm:spectral-real). $w^T S_W w_i = 0$ kısıtı $v^T v_i = 0$ biçimini alır. $v = \sum_i c_i v_i$ yazın. $i < j$ kısıtları altında her $i < j$ için $c_i = 0$'dır ve şu eşitsizlik geçerlidir:
$$ J(w) = \frac{\sum_{i \ge j} \lambda_i c_i^2}{\sum_{i \ge j} c_i^2} \le \lambda_j , $$
eşitlik $v = v_j$'de sağlanır. $B = L C L^T$ olduğundan $B w_j = L C v_j = \lambda_j L v_j = \lambda_j S_W w_j$ elde ederiz. Son olarak, $d_k = \hat\mu_k - \bar x$ ve $\sum_k n_k d_k = 0$ olmak üzere $B = \sum_k n_k d_k d_k^T$'dir; dolayısıyla $d_k$'ler en çok $K - 1$ boyut gerer. Bu yüzden $C$'nin rankı en çok $K - 1$'dir, yani en çok $K - 1$ pozitif özdeğeri vardır.
:::

::: lean thm:clf-fisher
:::

$B w = \lambda S_W w$ denklemi bir genelleştirilmiş özdeğer problemidir ve Cholesky çarpanı onu sıradan bir simetrik probleme dönüştürür. İki sınıf için Fisher'ın yönü, LDA sınırının normalidir.

::: proposition prop:clf-fisher-lda (İki sınıf için Fisher ve LDA uyuşur)
$K = 2$ ve $d = \hat\mu_1 - \hat\mu_0 \ne 0$ olsun. O zaman $B = (n_0 n_1 / n) \, d d^T$'dir ve $w_1$, $S_W^{-1} d$'nin bir katıdır; $S_W^{-1} d$ de $\hat\Sigma^{-1} (\hat\mu_1 - \hat\mu_0)$ LDA normalinin bir katıdır.
:::

::: proof
$\bar x = (n_0 \hat\mu_0 + n_1 \hat\mu_1) / n$ olduğundan $\hat\mu_0 - \bar x = -(n_1 / n) d$ ve $\hat\mu_1 - \bar x = (n_0 / n) d$ olur. Bu yüzden $B = (n_0 n_1^2 + n_1 n_0^2) n^{-2} \, d d^T = (n_0 n_1 / n) \, d d^T$'dir. Bu 0 değildir, dolayısıyla $C = L^{-1} B L^{-T}$ pozitif yarı tanımlı ve sıfırdan farklıdır ve $\lambda_1 > 0$'dır. O zaman $B w_1 = (n_0 n_1 / n)(d^T w_1) \, d$'dir ve $\lambda_1 > 0$ ile $B w_1 = \lambda_1 S_W w_1$ eşitliği $S_W w_1 \propto d$ verir. Son olarak $S_W = (n - 2) \hat\Sigma$'dır.
:::

::: lean prop:clf-fisher-lda
:::

Fisher bir yön verir, eşik vermez; LDA, önsel olasılıklardan gelen @eq:clf-lda-odds içindeki $c$ eşiğini ekler. Tümörlerde program, Fisher yönü ile LDA normalini 15 basamağa kadar paralel bulur.

Penguenler, yönlerin bir resim olarak nasıl kullanıldığını gösterir. Gaga uzunluğu, gaga derinliği, yüzgeç uzunluğu ve vücut kütlesi standartlaştırılmış, üç türden 342 pengueni alırız. Sıfırdan farklı özdeğerler $\lambda_1 = 15.02$ ve $\lambda_2 = 2.32$'dir; öteki ikisi, @thm:clf-fisher teoreminin $K = 3$ için söylediği gibi, yuvarlama hatası dışında sıfırdır. @fig:clf-fisher içindeki resim penguenleri iki yön üzerinde çizer.

::: figure fig:clf-fisher {fig=c5-clf-fisher width=0.95}
İki diskriminant koordinatı üzerinde 342 penguen: Adelie (dolu), Chinstrap (içi boş) ve Gentoo (çarpılar). Birinci koordinat ($\lambda_1 = 15.02$) Gentoo penguenlerini çok sola koyar. İkincisi ($\lambda_2 = 2.32$) Chinstrap penguenlerini Adelie penguenlerinin üstüne koyar. LDA 342 penguenin 4'ünü yanlış yerleştirir; bunlar daire içine alınmıştır.
:::

Her yönü, o yön boyunca türlerin içindeki birleştirilmiş varyans 1 olacak biçimde ölçekleriz. O zaman birinci yön, standartlaştırılmış ölçümler üzerinde $w_1 = (-0.48, 2.05, -1.21, -1.04)$'tür: uzun bir yüzgeç ve ağır bir vücuda karşı derinliği büyük bir gaga. Gentoo penguenlerinin gagaları az derin, yüzgeçleri uzundur. İkincisi $w_2 = (2.28, 0.04, -0.19, -1.37)$'dir: hafif bir vücutta uzun bir gaga; bu, Chinstrap penguenlerini belirtir. 342 penguenin hepsine uydurulan LDA 4'ünü yanlış yerleştirir: Chinstrap denen bir Adelie ve Adelie denen üç Chinstrap.

::: check chk:clf-lda
1. Düzlemde üç sınıf ve ortak bir kovaryans varken sınırların kümesi nasıl görünür?
2. QDA, 10 tümör ölçümü üzerinde iki sınıf için, ortalamaları, kovaryansları ve bir önsel olasılığı sayarsak, kaç sayı kestirir?
3. Neden her $c \ne 0$ için $J(c w) = J(w)$'dir ve bu, $w_1$'in uzunluğu hakkında ne söyler?
:::
