---
title: Genelleştirilmiş en küçük kareler
source: content/P2-statistics/12-normal-linear-model/04-nlm-gls.md
source_hash: "1cfdcf49"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss-Markov teoremi, varyansları eşit ve birbiriyle korelasyonsuz hatalar ister. Birçok veri kümesi bu koşulu bozar. Büyük bir niceliğin ölçümleri, küçük bir niceliğin ölçümlerinden çoğu zaman daha geniş yayılır. Zaman içinde art arda alınan okumalar çoğu zaman korelasyonludur. Farklı büyüklükteki grupların ortalamalarının varyansları farklıdır. Bu kısım, varyansların ve korelasyonların örüntüsü bilinen her türlü hatayı ele alır.

## Model ve kestirici

$V$, bilinen $n \times n$ boyutlu bir [[positive-definite|pozitif tanımlı]] matris olsun ve şunu varsayalım:
$$ \mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon} , \qquad E\boldsymbol{\varepsilon} = \mathbf{0} , \qquad \operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V , $$
ve $\operatorname{rank} X = p$ olsun. $\sigma^2$ ölçeği bilinmez, $V$ ise kovaryansın biçimini belirler. Sıradan en küçük kareler kestiricisi hâlâ yansızdır, çünkü $E\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}X\boldsymbol{\beta} = \boldsymbol{\beta}$. Ama kovaryansı artık şudur:
$$ \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 (X^{\mathsf T}X)^{-1}X^{\mathsf T}VX(X^{\mathsf T}X)^{-1} , $$ {#eq:nlm-ols-wrong-cov}
$\sigma^2(X^{\mathsf T}X)^{-1}$ değildir ve Bölüm 10'daki standart hatalar yanlıştır.

::: definition def:nlm-gls (Genelleştirilmiş en küçük kareler)
$\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V$ olan modelde **genelleştirilmiş en küçük kareler** (generalized least squares) kestiricisi, $(\mathbf{y} - X\mathbf{b})^{\mathsf T}V^{-1}(\mathbf{y} - X\mathbf{b})$ ifadesini en küçük yapan $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$ vektörüdür, yani şudur:
$$ \hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = (X^{\mathsf T}V^{-1}X)^{-1}X^{\mathsf T}V^{-1}\mathbf{Y} . $$ {#eq:nlm-gls}
$V = \operatorname{diag}(v_1, \dots, v_n)$ olduğunda, $w_i = \frac{1}{v_i}$ ağırlıklarıyla $\sum_i w_i(y_i - \mathbf{x}_i^{\mathsf T}\mathbf{b})^2$ ifadesini en küçük yapar; bu duruma **ağırlıklı en küçük kareler** (weighted least squares) denir.
:::

::: lean def:nlm-gls
:::

Ağırlıklı en küçük karelerin ağırlıkları, varyansların tersleridir. Varyansı iki kat olan bir okuma yarı kadar sayılır. @eq:nlm-gls formülü, problemi sıradan bir probleme çeviren bir sonraki teoremden çıkar.

## Beyazlatma

$V$ matrisi pozitif tanımlıdır, bu yüzden $V^{1/2}V^{1/2} = V$ olan pozitif tanımlı bir $V^{1/2}$ karekökü vardır (@thm:spec-square-root). $V^{-1/2} = (V^{1/2})^{-1}$ tersi de simetriktir. Modeli soldan $V^{-1/2}$ ile çarpın:
$$ \mathbf{Y}^* = X^*\boldsymbol{\beta} + \boldsymbol{\varepsilon}^* , \qquad \mathbf{Y}^* = V^{-1/2}\mathbf{Y} , \quad X^* = V^{-1/2}X , \quad \boldsymbol{\varepsilon}^* = V^{-1/2}\boldsymbol{\varepsilon} . $$
Yeni hataların ortalaması $\mathbf{0}$, kovaryansı $\sigma^2 V^{-1/2}VV^{-1/2} = \sigma^2 I_n$ olur. Kovaryansı $\sigma^2 I_n$ olan hatalara beyaz gürültü denir, bu yüzden bu adıma beyazlatma denir. Yeni model, Bölüm 10'un koşullarını sağlar.

::: theorem thm:nlm-aitken (Aitken teoremi)
$\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$ olsun; $\operatorname{rank} X = p$, $E\boldsymbol{\varepsilon} = \mathbf{0}$ ve $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 V$ olsun, burada $V$ bilinen ve pozitif tanımlı bir matristir.

1. Her $\mathbf{a} \in \mathbb{R}^p$ için $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$, $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ için en iyi doğrusal yansız kestiricidir.
2. $\operatorname{Cov}\hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = \sigma^2(X^{\mathsf T}V^{-1}X)^{-1}$.
3. $s_V^2 = \frac{1}{n - p}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}_{\mathrm{GLS}})^{\mathsf T}V^{-1}(\mathbf{Y} - X\hat{\boldsymbol{\beta}}_{\mathrm{GLS}})$ istatistiği $\sigma^2$ için yansızdır.
4. Hatalar normalse, @thm:ols-normal-inference sonuçları; $\hat{\boldsymbol{\beta}}$, $s^2$ ve $(X^{\mathsf T}X)^{-1}$ yerine sırasıyla $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$, $s_V^2$ ve $(X^{\mathsf T}V^{-1}X)^{-1}$ ile geçerlidir.
:::

::: proof
$V^{-1/2}$ tersinir olduğundan $X^* = V^{-1/2}X$ matrisinin rankı $p$'dir. Onun en küçük kareler kestiricisi şudur:
$$ (X^{*\mathsf T}X^*)^{-1}X^{*\mathsf T}\mathbf{Y}^* = (X^{\mathsf T}V^{-1/2}V^{-1/2}X)^{-1}X^{\mathsf T}V^{-1/2}V^{-1/2}\mathbf{Y} = \hat{\boldsymbol{\beta}}_{\mathrm{GLS}} , $$
çünkü $V^{-1/2}V^{-1/2} = V^{-1}$. Bu kestirici $\lVert \mathbf{y}^* - X^*\mathbf{b} \rVert^2 = (\mathbf{y} - X\mathbf{b})^{\mathsf T}V^{-1}(\mathbf{y} - X\mathbf{b})$ ifadesini en küçük yapar. Bu da @eq:nlm-gls formülünü ispatlar.

1. Doğrusal bir $\mathbf{c}^{\mathsf T}\mathbf{Y}$ kestiricisi $(V^{1/2}\mathbf{c})^{\mathsf T}\mathbf{Y}^*$ ifadesine eşittir ve $\mathbf{c} \mapsto V^{1/2}\mathbf{c}$, $\mathbb{R}^n$ üzerinde birebir örten bir fonksiyondur. Dolayısıyla $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ için $\mathbf{Y}$'den ve $\mathbf{Y}^*$'dan elde edilen doğrusal yansız kestiriciler aynı rastgele değişkenlerdir. Beyazlatılmış modelde @thm:nlm-gauss-markov uygulanır.
2. Beyazlatılmış modelde @thm:ols-moments gereğince kovaryans $\sigma^2(X^{*\mathsf T}X^*)^{-1} = \sigma^2(X^{\mathsf T}V^{-1}X)^{-1}$ olur.
3. Bu istatistik, beyazlatılmış modelin artık kareler toplamının $n - p$'ye bölünmesidir ve @prop:ols-rss-expectation gereğince yansızdır.
4. $\boldsymbol{\varepsilon}$ normalse, $\boldsymbol{\varepsilon}^* = V^{-1/2}\boldsymbol{\varepsilon}$ de normaldir (@thm:sdist-mvn-affine) ve kovaryansı $\sigma^2 I_n$'dir. Beyazlatılmış modele @thm:ols-normal-inference uygulanır.
:::

::: lean thm:nlm-aitken
:::

$LL^{\mathsf T} = V$ olan her tersinir $L$ matrisi de beyazlatır: $L^{-1}\boldsymbol{\varepsilon}$'nin kovaryansı $\sigma^2 L^{-1}VL^{-\mathsf T} = \sigma^2 I_n$ olur ve ispat aynen geçer. Bir program, simetrik karekök yerine, üçgensel ve ucuz olan @thm:cholesky teoremindeki [[cholesky-factorization|Cholesky çarpanını]] kullanır.

::: example ex:nlm-spring-wls (Okumalarının yayılımı yükle artan yay)
$x_i$ yükünde yay okumasının hatasının varyansı $\sigma^2 x_i$ olsun. Bu durumda $V = \operatorname{diag}(1, 2, 3, 4, 5)$ ve ağırlıklar $w_i = \frac{1}{x_i}$ olur. Buradan şu bulunur:
$$ X^{\mathsf T}V^{-1}X = \begin{pmatrix} 2.2833 & 5 \\ 5 & 15 \end{pmatrix} , \qquad X^{\mathsf T}V^{-1}\mathbf{y} = \begin{pmatrix} 7.3667 \\ 20 \end{pmatrix} , $$
@eq:nlm-gls formülü $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}} = (1.135, 0.955)$ verir. Kovaryansı $\sigma^2\begin{pmatrix} 1.622 & -0.541 \\ -0.541 & 0.247 \end{pmatrix}$ olur. Aynı $V$ altında @eq:nlm-ols-wrong-cov formülü, sıradan en küçük kareler için $\sigma^2\begin{pmatrix} 2.1 & -0.7 \\ -0.7 & 0.3 \end{pmatrix}$ kovaryansını verir ve fark, teoremin söylediği gibi pozitif yarı tanımlıdır. Verilerden $s_V^2 = 0.191$ bulunur ve standart hatalar sabit terim için $0.556$, eğim için $0.217$'dir.
:::

@fig:nlm-gls ağırlıkların ne yaptığını gösteriyor. Sağdaki noktalar gürültülüdür ve sıradan en küçük kareler doğrunun bu noktalarca oynatılmasına izin verir. Ağırlıklı en küçük kareler ise çoğunlukla soldaki sakin noktaları dinler. İki kestirici de yansızdır ama ağırlıklı eğimin yayılımı daha küçüktür, tıpkı @thm:nlm-aitken teoreminin öngördüğü gibi.

::: figure fig:nlm-gls {fig=p2-nlm-gls width=1}
$Y_i = 2 + 0.5x_i + \varepsilon_i$ ve $\operatorname{sd}\varepsilon_i = 0.25x_i$ ile simülasyonla üretilmiş kırk nokta; yayılım $x$ ile artar (tohum 7). (a) panelinde veriler, gerçek doğru, sıradan en küçük kareler doğrusu ve $x_i^{-2}$ ağırlıklı en küçük kareler doğrusu görünüyor. (b) panelinde 2000 simüle edilmiş veri kümesi üzerinden iki eğim kestiricisinin örnekleme dağılımları görünüyor: ikisi de $0.5$ etrafındadır ve ağırlıklı olan daha dardır.
:::

## Hesaplama

::: algorithm alg:nlm-gls (Beyazlatmayla genelleştirilmiş en küçük kareler)
Girdi: rankı $p$ olan $n \times p$ boyutlu bir $X$ matrisi, $\mathbf{y} \in \mathbb{R}^n$ ve pozitif tanımlı bir $V$. Çıktı: $\hat{\boldsymbol{\beta}}_{\mathrm{GLS}}$ ve standart hataları.

1. $V$'nin, $LL^{\mathsf T} = V$ olan alt üçgensel Cholesky çarpanı $L$'yi hesaplayın. Bir pivot pozitif değilse durun: $V$ pozitif tanımlı değildir.
2. $L X^* = X$ denklemini sütun sütun, $L\mathbf{y}^* = \mathbf{y}$ denklemini de ileri yerine koyma ile çözün.
3. $\mathbf{y}^*$ vektörünü $X^*$ üzerine, @alg:ols-qr ile sıradan en küçük kareler yoluyla uydurun.
4. Katsayıları, $s_V^2$ değerini ve beyazlatılmış uyumun standart hatalarını bildirin.
:::

Adım 2 hiçbir zaman $V^{-1}$'i oluşturmaz. İşte bu adım, `linmodel` paketinin `GLS` fonksiyonunda; fonksiyon sonra Bölüm 10'daki `regress.Fit` fonksiyonunu çağırır:

```go file=examples/P2/linmodel/linmodel.go region=whiten
    p := len(X[0])
    Xw := make([][]float64, n)
    for i := range Xw {
        Xw[i] = make([]float64, p)
    }
    col := make([]float64, n)
    for j := 0; j < p; j++ { // solve L x* = x for each column x of X
        for i := range col {
            col[i] = X[i][j]
        }
        for i, v := range forward(L, col) {
            Xw[i][j] = v
        }
    }
    yw := forward(L, y) // Cov(L^{-1} Y) = sigma^2 L^{-1} V L^{-T} = sigma^2 I
```

Ağırlıklı en küçük karelerde $L = \operatorname{diag}(\sqrt{v_i})$ olur ve adım 2, $X$'in $i$. satırını ve $y_i$'yi $\sqrt{w_i}$ ile çarpar. `WLS` fonksiyonu bunu genel çözücü olmadan yapar. Bir test, $V = I$ ile `GLS`'nin sıradan uyumu verdiğini ve köşegen bir $V$ ile `GLS`'nin `WLS` ile aynı uyumu verdiğini kontrol eder.

::: pitfall pit:nlm-estimated-v (Kestirilmiş bir V, bilinen bir V değildir)
Uygulamada $V$ nadiren bilinir. Yaygın bir yöntem, sıradan en küçük kareleri uydurur, varyansları artıklardan modeller, sonra kestirilmiş ağırlıklarla yeniden uydurur. Sonuç işe yarar ama @thm:nlm-aitken teoremi ona uygulanmaz: ağırlıklar verilere bağlıdır, kestirici artık doğrusal değildir ve standart hataları ağırlıklardaki hatayı yok sayar. Varyans modeli yanlışsa bu standart hatalar olması gerekenden çok daha küçük çıkabilir. @sec:nlm-robustness içindeki sandviç standart hataları, varyanslar için bir model gerektirmez.
:::

@eq:nlm-gls kestiricisini ve onun en iyi olduğunun ispatını Alexander Aitken 1936 tarihli bir makalede verdi [@aitken1936].

::: check chk:nlm-gls
1. Üç okumanın varyansları $\sigma^2$, $4\sigma^2$ ve $4\sigma^2$, ortalamaları ise aynı $\mu$'dür. $\mu$ için en iyi doğrusal yansız kestiricinin ağırlıklarını bulun.
2. Beyazlatılmış modelde neden $\operatorname{Cov}\boldsymbol{\varepsilon}^* = \sigma^2 I_n$ olur?
3. @ex:nlm-spring-wls örneğinde hangi eğim kestiricisinin varyansı daha küçüktür ve hangi çarpanla?
:::
