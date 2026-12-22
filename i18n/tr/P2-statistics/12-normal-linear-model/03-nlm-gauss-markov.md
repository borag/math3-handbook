---
title: Gauss-Markov teoremi
source: content/P2-statistics/12-normal-linear-model/03-nlm-gauss-markov.md
source_hash: "7c85c509"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:nlm-slopes eğim için yansız üç kestirici buldu ve en küçük kareler kestiricisinin varyansı en küçüktü. Bu kısım **Gauss-Markov teoremi**ni (Gauss-Markov theorem) ispatlar: hiçbir doğrusal yansız kestirici, hiçbir tasarım için ve katsayıların hiçbir doğrusal fonksiyonu için daha iyi olamaz. İspat, Pisagor teoreminin tek bir uygulamasıdır.

## Teorem

@sec:nlm-linear-unbiased içindeki gibi, hatalar $E\boldsymbol{\varepsilon} = \mathbf{0}$ ve $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$ koşullarını sağlar ve normal olmaları gerekmez. $X$ tasarım matrisinin rankı $p$'dir ve $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{Y}$'dir.

::: theorem thm:nlm-gauss-markov (Gauss-Markov teoremi)
$\mathbf{Y} = X\boldsymbol{\beta} + \boldsymbol{\varepsilon}$ olsun; $\operatorname{rank} X = p$, $E\boldsymbol{\varepsilon} = \mathbf{0}$ ve $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$ olsun.

1. Her $\mathbf{a} \in \mathbb{R}^p$ için $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$ kestiricisi, $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ için en iyi doğrusal yansız kestiricidir. $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ için diğer her doğrusal yansız kestiricinin varyansı kesin olarak daha büyüktür.
2. $C$, $CX = I_p$ koşulunu sağlayan $p \times n$ türünde bir matris ise $\tilde{\boldsymbol{\beta}} = C\mathbf{Y}$, $\boldsymbol{\beta}$ için yansızdır ve $\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}}$ pozitif yarı tanımlıdır.
:::

::: proof
1. $\mathbf{c}_* = X(X^{\mathsf T}X)^{-1}\mathbf{a}$ olsun. O zaman $\mathbf{c}_*^{\mathsf T}\mathbf{Y} = \mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$ ve $X^{\mathsf T}\mathbf{c}_* = \mathbf{a}$ olur, dolayısıyla bu kestirici @eq:nlm-unbiased gereğince yansızdır. $\mathbf{c}^{\mathsf T}\mathbf{Y}$, $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ için herhangi bir doğrusal yansız kestirici olsun ve $\mathbf{d} = \mathbf{c} - \mathbf{c}_*$ alalım. O zaman $X^{\mathsf T}\mathbf{d} = \mathbf{a} - \mathbf{a} = \mathbf{0}$ olur, yani $\mathbf{d}$, $X$'in her sütununa ortogonaldir. $\mathbf{c}_*$ vektörü $X$'in sütunlarının bir bileşimidir, bu yüzden $\mathbf{c}_*^{\mathsf T}\mathbf{d} = 0$ olur ve şu eşitlik geçerlidir:
$$ \operatorname{Var}\mathbf{c}^{\mathsf T}\mathbf{Y} = \sigma^2\lVert \mathbf{c}_* + \mathbf{d} \rVert^2 = \sigma^2\lVert \mathbf{c}_* \rVert^2 + \sigma^2\lVert \mathbf{d} \rVert^2 \ge \operatorname{Var}\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}} . $$
Eşitlik ancak $\mathbf{d} = \mathbf{0}$ ise, yani $\mathbf{c} = \mathbf{c}_*$ ise sağlanır.
2. Ortalama $E\,C\mathbf{Y} = CX\boldsymbol{\beta} = \boldsymbol{\beta}$'dır. $A = (X^{\mathsf T}X)^{-1}X^{\mathsf T}$ ve $D = C - A$ olsun. O zaman $DX = CX - AX = I_p - I_p = 0$ olur. Dolayısıyla $AD^{\mathsf T} = (X^{\mathsf T}X)^{-1}(DX)^{\mathsf T} = 0$ ve $DA^{\mathsf T} = 0$'dır. Bu yüzden şu eşitlik geçerlidir:
$$ \operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2 CC^{\mathsf T} = \sigma^2(A + D)(A + D)^{\mathsf T} = \sigma^2 AA^{\mathsf T} + \sigma^2 DD^{\mathsf T} = \operatorname{Cov}\hat{\boldsymbol{\beta}} + \sigma^2 DD^{\mathsf T} . $$
$DD^{\mathsf T}$ matrisi pozitif yarı tanımlıdır, çünkü $\mathbf{u}^{\mathsf T}DD^{\mathsf T}\mathbf{u} = \lVert D^{\mathsf T}\mathbf{u} \rVert^2 \ge 0$'dır.
:::

::: lean thm:nlm-gauss-markov
:::

İki madde aynı şeyi söyler. Madde 2, $\mathbf{a}^{\mathsf T}(\operatorname{Cov}\tilde{\boldsymbol{\beta}} - \operatorname{Cov}\hat{\boldsymbol{\beta}})\mathbf{a} \ge 0$ sonucunu verir ve bu, $\mathbf{a}^{\mathsf T}C\mathbf{Y}$ kestiricisi için madde 1'dir. Tersine, her $\mathbf{a}$ için madde 1, @def:positive-semidefinite gereğince madde 2'yi verir. Matris biçiminin daha çok kullanımı vardır. $\operatorname{Cov}\tilde{\boldsymbol{\beta}}$ matrisinin izinin, yani koordinatların varyanslarının toplamının, en küçük kareler kestiricisininkinden küçük olmadığını söyler. Ayrıca $\hat{\boldsymbol{\beta}}$ için $\{\mathbf{b} : \mathbf{b}^{\mathsf T}\Sigma^{-1}\mathbf{b} \le k\}$ biçimindeki her elipsoidin, $\tilde{\boldsymbol{\beta}}$ için olanın içinde kaldığını söyler (@exr:nlm-ellipsoid-order).

$\mathbf{c}_*$ vektörü, $X^{\mathsf T}\mathbf{c} = \mathbf{a}$ denkleminin en kısa çözümüdür. Çözümler, $X$'in [[column-space|sütun uzayının]] [[orthogonal-complement|ortogonal tümleyeninin]] bir ötelemesini oluşturur ve en kısa çözüm, sütun uzayında bulunan tek çözümdür. Bu, @ex:nlm-weighted-means örneğinin her boyuttaki resmidir.

::: example ex:nlm-endpoint (Uç nokta doğrusu ve en küçük kareler)
Yay için uç noktalardan geçen bir doğru uyduralım: eğim $\tilde\beta_1 = \frac{Y_5 - Y_1}{4}$, sabit terim $\tilde\beta_0 = \bar{Y} - 3\tilde\beta_1$ olsun; böylece doğru $(3, \bar Y)$ noktasından geçer. İkisi de doğrusal ve yansızdır. Doğrudan hesap şunu verir:
$$ \operatorname{Cov}\tilde{\boldsymbol{\beta}} = \sigma^2 \begin{pmatrix} 1.325 & -0.375 \\ -0.375 & 0.125 \end{pmatrix} , \qquad \operatorname{Cov}\hat{\boldsymbol{\beta}} = \sigma^2 \begin{pmatrix} 1.1 & -0.3 \\ -0.3 & 0.1 \end{pmatrix} . $$
Fark $0.025\,\sigma^2 \begin{pmatrix} 9 & -3 \\ -3 & 1 \end{pmatrix}$'dir ve bu, rankı 1 olan pozitif yarı tanımlı bir matristir. Fark $\mathbf{a} = (1, 3)$ yönünde sıfır olur: $x = 3$ noktasındaki ortalama yanıt $\beta_0 + 3\beta_1$ için iki kestirici de $\bar Y$ verir, yani orada aynı değeri alırlar.
:::

@fig:nlm-gauss-markov matris biçimini bir simülasyonda gösteriyor. İki bulutun merkezi aynıdır, çünkü iki kestirici de yansızdır. En küçük kareler bulutu, bir yön dışında her yönde daha dardır.

::: figure fig:nlm-gauss-markov {fig=p2-nlm-gauss-markov width=1}
$\boldsymbol{\beta} = (1.3, 0.9)$, $\sigma = 0.8$ ve normal hatalarla (tohum 12) simülasyonla üretilen 300 beşli yay ölçümü kümesi için, uç nokta doğrusunun $(\tilde\beta_0, \tilde\beta_1)$ ve en küçük kareler kestiricisinin $(\hat\beta_0, \hat\beta_1)$ kestirimleri. Eğriler, her normal dağılımın $\%95$'ini içeren elipslerdir. En küçük kareler elipsi diğerinin içinde kalır ve ona iki noktada değer; orada @ex:nlm-endpoint örneğindeki $(1, 3)$ yönü eşit varyanslar verir.
:::

## Teoremin söylemedikleri

Teorem, en küçük kareler kestiricisini yalnızca doğrusal yansız kestiricilerle karşılaştırır. Sınıfın dışında iki tür rakip vardır.

Yanlı kestiricilerin hata kareler ortalaması daha küçük olabilir. Ridge regresyonu (@thm:ols-ridge-mse) $\hat{\boldsymbol{\beta}}$ kestiricisini $\mathbf{0}$'a doğru büzer, bir yanlılık ekler ve $X$'in sütunları bağımlıya yakın olduğunda yanlılığın karesinden daha fazla varyansı ortadan kaldırır. Bu, teoremle çelişmez, çünkü [[ridge-regression|ridge regresyonu]] (ridge regression) yansız değildir.

Hatalar normal değilse doğrusal olmayan kestiricilerin varyansı daha küçük olabilir. Hataların kuyrukları ağırsa, $Y_i$ değerlerinin ortancası simetrik bir dağılımın merkezini ortalamadan daha iyi kestirir ve aykırı değerlere direnen uyumlar en küçük kareleri geride bırakır. P7 Matematiksel İstatistik bu uyumları ve büyük örneklem teorilerini ele alır.

Hatalar normal olduğunda ikinci boşluk kapanır. @sec:nlm-model gereğince $(\hat{\boldsymbol{\beta}}, \operatorname{RSS})$ çifti yeterli ve tamdır. $\mathbf{a}^{\mathsf T}\hat{\boldsymbol{\beta}}$ kestiricisi bu çiftin yansız bir fonksiyonudur, bu yüzden Lehmann ve Scheffé teoremi (@thm:pest-lehmann-scheffe) gereğince, $\mathbf{a}^{\mathsf T}\boldsymbol{\beta}$ için doğrusal olsun olmasın bütün yansız kestiriciler arasında en küçük varyansa sahiptir. Aynı nedenle $s^2$, $\sigma^2$ için en iyi yansız kestiricidir.

::: pitfall pit:nlm-best-in-class (En iyi doğrusal yansız, en iyi demek değildir)
BLUE içindeki en iyi sözcüğü küçük bir sınıfla ilgilidir. Hataların kuyrukları ağırsa en küçük kareler, aykırı değerlere direnen bir uyumdan çok daha kötü olabilir; sütunlar neredeyse bağımlıysa bir ridge uyumunun hata kareler ortalaması çok daha küçük olabilir. Teorem, hatalar normale yakınsa ve tasarım iyi koşullanmışsa en küçük kareleri kullanmak için bir gerekçedir. En küçük karelerin her veri kümesi için doğru seçim olduğunun ispatı değildir.
:::

## Ad

Gauss teoremi, gözlemlerin bileşimi üzerine, 1821 ve 1823'te parça parça yayımlanan makalesinde verdi [@gauss1995]. Bu, onun en küçük kareler için ikinci gerekçesiydi. 1809'daki ilki hataların normal olduğunu varsaydı ve en olası değerleri buldu. İkincisi hatalar için hiçbir dağılım gerektirmedi, yalnızca varyanslarını gerektirdi. 1934'te Jerzy Neyman, Rus çalışmalarının gözden kaçırıldığına inandığı için sonuca Markoff teoremi dedi [@neyman1934; @miller2026g]. Robin Plackett 1949'da Markov'un Gauss'u aşmadığını gösterdi [@plackett1949]. Uzlaşma adı olan Gauss-Markov, 1950'lerin kitaplarından sonra yerleşti [@miller2026g].

::: check chk:nlm-gauss-markov
1. @ex:nlm-endpoint örneğinde $\tilde\beta_0 + 3\tilde\beta_1$ ve $\hat\beta_0 + 3\hat\beta_1$ kestiricilerinin varyansını bulun.
2. Ridge kestiricisi için teoremin hangi koşulu sağlanmaz?
3. Madde 1'in ispatı neden yalnızca $E\boldsymbol{\varepsilon} = \mathbf{0}$ değil, $\operatorname{Cov}\boldsymbol{\varepsilon} = \sigma^2 I_n$ koşulunu da gerektirir?
:::
