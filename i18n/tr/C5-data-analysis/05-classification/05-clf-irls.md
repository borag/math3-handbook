---
title: "Newton yöntemi ve IRLS"
source: content/C5-data-analysis/05-classification/05-clf-irls.md
source_hash: "2d9ec241"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:clf-loglik ile verilen log-olabilirliğin maksimum noktasının kapalı bir biçimi yoktur. Hesse matrisi bilinir ve negatif tanımlıdır, bu yüzden Newton yöntemi doğal seçimdir. Her Newton adımının ağırlıklı bir en küçük kareler uyumu olduğu ortaya çıkar.

## En küçük kareler olarak Newton adımı

$X$'in sütun rankı tam olsun, $\beta$ geçerli nokta olsun ve $\eta_i = x_i^T \beta$, $p_i = \sigma(\eta_i)$, $w_i = p_i (1 - p_i) > 0$ olsun. Çalışma yanıtı şudur:
$$ z_i = \eta_i + \frac{y_i - p_i}{w_i} . $$

::: theorem thm:clf-irls-newton (Newton adımı ağırlıklı bir en küçük kareler uyumudur)
@eq:clf-loglik log-olabilirliği için $\beta^+ = \beta - (\nabla^2 \ell(\beta))^{-1} \nabla \ell(\beta)$ Newton adımı, şu ifadenin tek minimum noktasıdır:
$$ \sum_{i=1}^n w_i \big( z_i - x_i^T b \big)^2 , \qquad \text{yani} \qquad \beta^+ = (X^T W X)^{-1} X^T W z . $$
:::

::: proof
@eq:clf-gradient gereğince Newton adımı $\beta^+ = \beta + (X^T W X)^{-1} X^T (y - p)$'dir. $W z = W X \beta + (y - p)$ olduğundan $X^T W z = X^T W X \beta + X^T (y - p)$ ve dolayısıyla $(X^T W X)^{-1} X^T W z = \beta^+$ olur. Ağırlıklı kareler toplamı, $X^T W X$ pozitif tanımlı olduğundan, $b$'nin kesin dışbükey bir kuadratik fonksiyonudur. Minimum noktası $X^T W X \, b = X^T W z$ normal denklemlerini çözer; bu nokta $\beta^+$'dır.
:::

::: lean thm:clf-irls-newton
:::

Demek ki Newton yöntemi her adımda, ağırlıkları ve çalışma yanıtları son uyumdan alınan bir ağırlıklı en küçük kareler problemini yeniden uydurur. Bu, [[iteratively-reweighted-least-squares|yinelemeli yeniden ağırlıklandırılmış en küçük karelerdir]] (IRLS). Bölüm 2 aynı adı, ağırlıkların artıklardan geldiği @def:linm-irls tanımında kullandı. Burada ağırlıklar $Y_i$'nin $p_i (1 - p_i)$ varyansından gelir.

$-X^T W X$ Hesse matrisi $y$'ye bağlı değildir; bu yüzden kendi beklenen değerine, yani Fisher bilgisinin eksi işaretlisine eşittir. O zaman Newton yöntemi [[fisher-scoring|Fisher skorlama yöntemi]] ile aynıdır (@prop:mle-fisher-scoring). Aynısı, doğal parametresiyle yazılan her üstel aile için geçerlidir.

Bu kısmın sonunun gerektirdiği bir ridge cezasına da izin veririz. $D$, sabit terime ceza uygulanmasın diye $D_{11} = 0$ ve $j \ge 2$ için $D_{jj} = 1$ olan köşegen matris olsun ve şunu alın:
$$ \ell_\lambda(\beta) = \ell(\beta) - \tfrac{\lambda}{2} \beta^T D \beta , \qquad \lambda \ge 0 . $$ {#eq:clf-ridge}
Aynı hesap, $\ell_\lambda$ için Newton adımının $(X^T W X + \lambda D) \beta^+ = X^T W z$ denklemini çözdüğünü gösterir.

::: algorithm alg:clf-irls (Lojistik model için IRLS)
Girdi: birinci sütunu 1 olan $n \times q$ boyutlu bir $X$ matrisi, $y_i \in \{0, 1\}$ sınıfları, bir $\lambda \ge 0$ cezası, bir $\varepsilon$ toleransı ve bir adım sınırı.
1. $\beta = 0$ alın.
2. Her $i$ için $\eta_i = x_i^T \beta$, $p_i = \sigma(\eta_i)$, $w_i = p_i (1 - p_i)$ ve $u_i = w_i z_i = w_i \eta_i + y_i - p_i$ değerlerini hesaplayın.
3. $A = X^T W X + \lambda D$ ve $b = X^T u$'yu oluşturun.
4. $A \beta^+ = b$ sistemini Cholesky ile çözün ve $\beta = \beta^+$ alın.
5. $|\nabla \ell_\lambda(\beta)| < \varepsilon$ olduğunda ya da adım sınırında durun. Aksi hâlde 2. adıma gidin.
:::

Her adım, $A$'yı oluşturmak için $O(n q^2)$, çözmek için $O(q^3)$ işleme mal olur. `IRLS` fonksiyonu 2-4. adımları şöyle yapar.

```go file=examples/C5/classify/logistic.go region=clf-irls
A := make([][]float64, q)
for a := range A {
    A[a] = make([]float64, q)
    if a > 0 {
        A[a][a] = lambda
    }
}
b := make([]float64, q)
for i, x := range D {
    eta := dot(beta, x)
    p := Sigmoid(eta)
    w := p * (1 - p)
    u := w*eta + float64(y[i]) - p // u_i = w_i z_i
    for a := 0; a < q; a++ {
        b[a] += x[a] * u
        for c := 0; c < q; c++ {
            A[a][c] += w * x[a] * x[c]
        }
    }
}
next, err := solve(A, b)
```

## Kuadratik yakınsama

400 eğitim tümörünün 10 ortalama ölçümünde IRLS $\ell(0) = -400 \log 2 = -277.26$ değerinden başlar. 10 adımdan sonra, normu yaklaşık $10^{-13}$ olan bir gradyanla $\ell(\hat\beta) = -54.0822$ değerine ulaşır. 6-9. adımların gradyan normları $0.414$, $2.13 \times 10^{-2}$, $6.27 \times 10^{-5}$ ve $5.17 \times 10^{-10}$'dur. Her biri, bir öncekinin karesinin yaklaşık 0.13 katıdır; bu, @thm:qnwt-local-quadratic teoremindeki kuadratik yakınsamadır.

Gradyan çıkışı Hesse matrisine gerek duymaz. $X^T W X \preceq \frac14 X^T X$ olduğundan $4 / \lambda_{\max}(X^T X)$ adımı güvenlidir. $\ell(\hat\beta) - \ell$ hatası 10 adımdan sonra hâlâ 23.0, 100 adımdan sonra 5.81, 100 000 adımdan sonra 0.090'dır. Doğrusal bağlantılı yarıçap, çevre ve alan Hesse matrisini kötü koşullu yapar ve gradyan adımları onun düz yönü boyunca çok yavaş ilerler. @fig:clf-newton içindeki resim iki yöntemi karşılaştırır.

::: figure fig:clf-newton {fig=c5-clf-newton width=0.95}
$s$ adımdan sonraki $\ell(\hat\beta) - \ell$ hatası, $s + 1$'e karşı, ikisi de logaritmik ölçekte, eğitim tümörlerinin 10 ortalama ölçümü için. IRLS (dolu noktalar) 8 adımda 223'ten $10^{-9}$'un altına iner. Gradyan çıkışı (çizgi) 100 000 adımdan sonra hâlâ 0.090'dadır.
:::

## İlk adım

$\beta = 0$'da her $p_i$ $1/2$, her $w_i$ $1/4$'tür, dolayısıyla $z_i = 4 (y_i - \frac12)$ olur. Ağırlıklar eşittir ve @thm:clf-irls-newton gereğince ilk adım, $z_i$'nin $X$ üzerine sıradan bir en küçük kareler uyumudur. Bu uyum LDA'nın yönünü daha şimdiden bulur.

::: proposition prop:clf-first-step (İlk IRLS adımı LDA yönünü gösterir)
Ortalamaları $\hat\mu_0 \ne \hat\mu_1$ olan iki sınıf olsun ve @sec:clf-lda kısmındaki $S_W$ sınıf içi matrisi pozitif tanımlı olsun. O zaman, $\lambda = 0$ ile $\beta = 0$'dan atılan ilk IRLS adımının eğimleri, bir $c > 0$ sayısı için $c \, S_W^{-1} (\hat\mu_1 - \hat\mu_0)$'dır.
:::

::: proof
Baştaki 1 olmadan ölçümler için $x_i$ yazın ve $d = \hat\mu_1 - \hat\mu_0$ ile $m = n_0 n_1 / n$ koyun. Bir sabit terimle, bir $r_i$ yanıtı için $\gamma$ en küçük kareler eğimleri $S \gamma = \sum_i (x_i - \bar x) r_i$ denklemini çözer; burada $S = \sum_i (x_i - \bar x)(x_i - \bar x)^T$'dir. $x_i - \bar x = (x_i - \hat\mu_{y_i}) + (\hat\mu_{y_i} - \bar x)$ yazın. Çapraz terimler yok olur, çünkü her sınıfın içindeki sapmaların toplamı sıfırdır; dolayısıyla $S = S_W + B$'dir. @prop:clf-fisher-lda gereğince $B = m \, d d^T$'dir ve $S$ pozitif tanımlıdır.

$r_i = 4 y_i - 2$ için $-2$ sabiti düşer, çünkü $\sum_i (x_i - \bar x) = 0$'dır. O zaman sağ taraf $4 n_1 (\hat\mu_1 - \bar x) = 4 m d$'dir. $v = S_W^{-1} d$ koyun. O zaman
$$ S v = S_W v + m \, d \, (d^T v) = (1 + m \, d^T S_W^{-1} d) \, d , $$
dolayısıyla $\gamma = 4 m \, v / (1 + m \, d^T S_W^{-1} d)$ olur. $d^T S_W^{-1} d > 0$ olduğundan $c$ çarpanı pozitiftir.
:::

::: lean prop:clf-first-step
:::

Demek ki ilk adım, @sec:clf-lda kısmındaki Fisher yönü ile bir en küçük kareler sabit terimidir. Eğitim tümörlerinde $\ell$'yi $-277.26$'dan $-117.40$'a çıkarır. Sabit terimi LDA eşiğinden farklıdır, ama kuralı 569 tümörün her birine LDA'nın verdiği kararın aynısını verir; 29 eğitim hatası ve 9 test hatası yapar. Sonraki adımlar yönü döndürür ve en çok olabilirlik kuralı 24 eğitim hatası ve 12 test hatası yapar (@sec:clf-logistic). Eğitim kümesine daha iyi bir uyum, daha iyi bir test hatası vaat etmez.

## Ayrılmış sınıflar ve ridge

30 ölçümün hepsiyle sınıflar ayrılmıştır (@sec:clf-logistic) ve IRLS yakınsayamaz. Yinelemeleri ayıran bir yön boyunca uzaklaşır. Log-olabilirlik 10 adımdan sonra $-0.64$, 20 adımdan sonra $-3.0 \times 10^{-5}$, 30 adımdan sonra $-1.3 \times 10^{-9}$'dur ve her adım onu yaklaşık $0.37 \approx e^{-1}$ ile çarpar. Çok uzakta $\ell$, yön boyunca $-c \, e^{-a t}$ gibi davranır ve bu fonksiyon üzerinde bir Newton adımı $t$'yi $1/a$ kadar ilerletir. O zaman gradyan testi programı 32. adımda, $|\beta| = 7378$ iken durdurur. Orada küçük bir gradyan bir maksimum anlamına gelmez.

Bölüm 4'ün ridge regresyonundaki gibi (@eq:rgl-ridge) bir $\lambda > 0$ ridge cezası bunu giderir. @eq:clf-ridge içindeki cezalı $\ell_\lambda$ kesin içbükeydir. $|\beta| \to \infty$ iken $-\infty$'a ıraksar: bunu eğimler için ceza, sabit terim için ise iki sınıf sağlar. Demek ki $\ell_\lambda$'nın tek bir maksimum noktası vardır. $\lambda = 1$ ile 30 ölçüm üzerinde IRLS 9 adımdan sonra $|\beta| = 3.63$ ile durur ve uydurulan kural 169 test tümöründe 2 hata yapar. $\lambda = 0.1$ ve $\lambda = 10$ ile de 2 hata yapar. Bu, bölümdeki en iyi test sonucudur. Bölüm 4 ağırlığını bir test kümesi üzerinde seçti (@sec:rgl-choose); sonraki bölüm böyle ağırlıkları çapraz doğrulamayla seçer.

## Çok sayıda sınıf

::: definition def:clf-softmax (Softmax fonksiyonu ve multinom lojistik model)
$\eta \in \mathbb{R}^K$'yi, elemanları şunlar olan olasılık vektörüne götüren dönüşüme **softmax fonksiyonu** (softmax function) denir:
$$ \operatorname{softmax}(\eta)_k = \frac{e^{\eta_k}}{\sum_{l=1}^K e^{\eta_l}} . $$
$y_i \in \{1, \dots, K\}$ sınıfları için, katsayı vektörleri $\beta_1, \dots, \beta_K \in \mathbb{R}^q$ olan ve $\eta_{ik} = x_i^T \beta_k$ olmak üzere $Y_i$'lerin bağımsız ve $P(Y_i = k) = p_{ik} = \operatorname{softmax}(\eta_i)_k$ olduğunu söyleyen modele **multinom lojistik model** (multinomial logistic model) denir.
:::

::: lean def:clf-softmax
:::

Her $\beta_k$'ye aynı vektörü eklemek olasılıkları değiştirmez; bu yüzden model bir kısıt ya da bir ceza gerektirir. Bütün katsayılar üzerinde, tek bir çözüm seçen $\frac{\lambda}{2} \sum_k |\beta_k|^2$ cezasını kullanırız. $\beta_1 = 0$ ile $K = 2$ için sınıf 2, lojistik modeldeki $y = 1$'in rolünü oynar. Şu log-olabilirlik
$$ \ell(\beta_1, \dots, \beta_K) = \sum_{i=1}^n \Big( \eta_{i y_i} - \log \sum_{l=1}^K e^{\eta_{il}} \Big) $$
C4'ün [[log-sum-exp|log-sum-exp]] fonksiyonunu içerir. Cezayla birlikte, @eq:clf-ridge içindeki gibi ama sabit terimlere de ceza uygulayarak, $\ell_\lambda = \ell - \frac{\lambda}{2} \sum_k |\beta_k|^2$ fonksiyonunu maksimize ederiz.

::: proposition prop:clf-softmax-hessian (Multinom log-olabilirliğin Hesse matrisi) {lean="none: this library has the gradient and the concavity, but not that the formula gives the second derivatives"}
$\ell$'nin $\beta_k$'ye göre gradyanı $\sum_i (\mathbf{1}\{y_i = k\} - p_{ik}) \, x_i$'dir. Hesse matrisinin $(k, l)$ bloğu şudur:
$$ \frac{\partial^2 \ell}{\partial \beta_k \, \partial \beta_l^T} = -\sum_{i=1}^n p_{ik} (\delta_{kl} - p_{il}) \, x_i x_i^T . $$
Hesse matrisi negatif yarı tanımlıdır, dolayısıyla $\ell$ içbükeydir.
:::

İspat @exr:clf-softmax-hessian alıştırmasıdır. Cezayla birlikte Newton adımı, matrisi $H + \lambda I$ olan bir doğrusal sistem çözer; burada $-H$ bu Hesse matrisidir.

::: algorithm alg:clf-softmax-newton (Multinom lojistik model için Newton yöntemi)
Girdi: birinci sütunu 1 olan $n \times q$ boyutlu bir $X$ matrisi, $y_i \in \{1, \dots, K\}$ sınıfları, bir $\lambda > 0$ cezası, bir $\varepsilon$ toleransı ve bir adım sınırı.
1. Her $\beta_k = 0$ alın.
2. Her $i$ için $\eta_{ik} = x_i^T \beta_k$'yi hesaplayın ve her $\eta_{ik}$'den $\max_k \eta_{ik}$'yi çıkardıktan sonra $p_{ik}$'yi softmax ile hesaplayın.
3. Blokları $g_k = \sum_i (\mathbf{1}\{y_i = k\} - p_{ik}) x_i - \lambda \beta_k$ olan $g$ gradyanını oluşturun.
4. @prop:clf-softmax-hessian önermesindeki blokları eksi işaretleri olmadan alarak $Kq \times Kq$ boyutlu $H + \lambda I$ matrisini oluşturun.
5. $(H + \lambda I) d = g$ sistemini Cholesky ile çözün ve her $k$ için $\beta_k$'ye $d_k$ bloğunu ekleyin.
6. $|g| < \varepsilon$ olduğunda ya da adım sınırında durun. Aksi hâlde 2. adıma gidin.
:::

4\. adım $O(n K^2 q^2)$, 5. adım $O(K^3 q^3)$ işleme mal olur. 2. adımda maksimumu çıkarmak $e^{\eta}$'nın taşmasını önler.

Bunu rakamlar üzerinde deneriz. Bölüm 1'deki 1797 el yazısı rakamın her birinin 64 pikseli vardır ve bunları 16'ya böleriz. 20260505 tohumlu bir karıştırma 597 rakamı test kümesine, 1200 rakamı eğitim kümesine koyar. Burada $K = 10$ ve $q = 65$'tir, dolayısıyla 5. adımdaki sistemin 650 bilinmeyeni vardır. $\lambda = 0.1$ ile Newton yöntemi $\ell_\lambda$'yı 8 adımda $-1200 \log 10 = -2763.10$'dan $-85.07$'ye çıkarır; son gradyan $3.1 \times 10^{-9}$'dur. Uyumda $\ell$ log-olabilirliğinin kendisi $-37.81$'dir. Model eğitim rakamlarında 3, 597 test rakamında 23 hata yapar; test hatalarının dökümünü @fig:clf-digits-confusion verir.

::: figure fig:clf-digits-confusion {fig=c5-clf-digits-confusion width=0.95}
Multinom lojistik modelin ($\lambda = 0.1$) 597 test rakamı üzerindeki karışıklık matrisi: satırlarda gerçek rakam, sütunlarda öngörülen rakam vardır. Köşegen 574 doğru kararı tutar, 23 rakam köşegenin dışına düşer. En büyük hatalar, “dokuz” denen dört tane beş ve “bir” denen üç tane sekizdir.
:::

$\lambda = 0.01$ ile model eğitim hatası yapmaz, yani tümörler gibi eğitim rakamları da ayrılmıştır. O zaman cezasız kestirim yoktur ve ceza yine gereklidir.

::: check chk:clf-irls
1. $\eta_i = 0$ ve $y_i = 1$ olduğunda $z_i$ çalışma yanıtını bulun.
2. Hiçbir maksimum olmadığı hâlde gradyan testi ayrılmış sınıflarda IRLS'yi neden durdurabilir?
3. Her $c$ sayısı için $\operatorname{softmax}(\eta + c \mathbf{1}) = \operatorname{softmax}(\eta)$ olduğunu gösterin.
:::
