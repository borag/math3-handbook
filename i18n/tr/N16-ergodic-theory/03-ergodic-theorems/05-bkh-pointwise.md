---
title: "Noktasal ergodik teorem"
source: content/N16-ergodic-theory/03-ergodic-theorems/05-bkh-pointwise.md
source_hash: "3cf40013"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elimizde $L^2$ içinde bir limit, bir noktadaki limit için bir aday ve en büyük ortalama için bir sınır var. Sonraki teorem bunları bir araya getirir. Sonraki bölümlerin çoğu bu teoremi kullanır.

::: theorem thm:bkh-birkhoff (Noktasal ergodik teorem)
$(X, \mathcal{B}, \mu, T)$ bir sistem ve $f \in L^1(\mu)$ olsun. O zaman
$$ A_N f(x) \to \mathbb{E}[f \mid \mathcal{I}](x) \quad \text{hemen hemen her nokta için: } x , \qquad \text{ve} \qquad \lVert A_N f - \mathbb{E}[f \mid \mathcal{I}] \rVert_1 \to 0 . $$ {#eq:bkh-birkhoff}
:::

Bu, Birkhoff'un **noktasal ergodik teorem**idir (pointwise ergodic theorem). Dönüşümün tersinir, uzayın standart, sistemin ergodik olması gerekmez.

::: proof
$f$'yi gerçek değerli alabiliriz. $g$, $\mathbb{E}[f \mid \mathcal{I}]$'nin $\mathcal{I}$-ölçülebilir ve her noktada sonlu olan bir versiyonu olsun. @lem:bkh-invariant gereğince her yerde $g \circ T = g$'dir, dolayısıyla $A_N g = g$ olur. $f$ yerine $f - g$ koyarız ve $\mathbb{E}[f \mid \mathcal{I}] = 0$ olan bu yeni $f$ için $A_N f \to 0$ olduğunu göstermeliyiz.

*Hemen hemen her nokta.* $\varepsilon > 0$ ve $F = \{ x : \limsup_N A_N f(x) > \varepsilon \}$ olsun. Şu eşitlikten
$$ A_N f(Tx) = \frac{N + 1}{N} A_{N+1} f(x) - \frac{f(x)}{N} $$
üst limitin $Tx$'te ve $x$'te aynı olduğunu görürüz. Demek ki $T^{-1}F = F$, yani $F \in \mathcal{I}$'dir.

@thm:bkh-maximal teoremini $f' = (f - \varepsilon) 1_F$'ye uygulayın. $F$ değişmez olduğundan $A_N f' = 1_F \cdot (A_N f - \varepsilon)$ olur. Bu, $F$ dışında $0$'dır ve $F$'nin her noktasında bir $N$ için pozitiftir. Demek ki teoremdeki $E$ kümesi $F$'dir ve
$$ 0 \le \int_F (f - \varepsilon) \, d\mu = \int_F \mathbb{E}[f \mid \mathcal{I}] \, d\mu - \varepsilon \mu(F) = - \varepsilon \mu(F) . $$
Buradan $\mu(F) = 0$ çıkar. Hemen her yerde $\limsup_N A_N f \le 0$ elde etmek için $\varepsilon = 1, \frac12, \frac13, \dots$ alın. Aynısı $-f$ için, hemen her yerde $\liminf_N A_N f \ge 0$ verir.

*$L^1$ içinde yakınsaklık.* Baştaki $f$'ye dönün. $K > 0$ için, $\lvert f \rvert \le K$ olan yerde $f_K = f$, diğer yerlerde $f_K = 0$ olsun. $T$ dönüşümü integralleri korur, dolayısıyla $\lVert A_N(f - f_K) \rVert_1 \le \lVert f - f_K \rVert_1$ olur. Koşullu beklenen değer $L^1$'in bir büzülmesidir (@prop:cexp-contraction). Bu yüzden
$$ \lVert A_N f - \mathbb{E}[f \mid \mathcal{I}] \rVert_1 \le 2 \lVert f - f_K \rVert_1 + \lVert A_N f_K - \mathbb{E}[f_K \mid \mathcal{I}] \rVert_1 . $$
Sabit tutulan $K$ için son fonksiyon, birinci kısma göre hemen her yerde $0$'a yakınsar ve mutlak değeri en çok $2K$'dir. Baskın yakınsaklıktan normu $0$'a yakınsar. Demek ki sol tarafın üst limiti en çok $2 \lVert f - f_K \rVert_1$'dir ve bu, $K \to \infty$ için $0$'a yakınsar.
:::

@fig:bkh-pointwise teoremi ikiye katlama dönüşümü için gösterir.

::: figure fig:bkh-pointwise {fig=n16-bkh-pointwise width=0.95}
İkiye katlama dönüşümünün yirmi yörüngesi boyunca $f = 1_{[0, 1/2)}$ fonksiyonunun $A_N f$ ortalamaları; $N$ logaritmik ölçektedir. Hepsi $\frac12$'ye yaklaşır, her biri kendi zamanlarında.
:::

Bu sistem ergodiktir ve hemen hemen bütün yörüngelerin limiti aynıdır. Sonraki örnekte iki limit vardır.

::: example ex:bkh-two-parts (İki ergodik parça)
$T$, $[0, 1)$'in her yarısını ikiye katlayarak kendisine göndersin: $[0, \frac12)$ üzerinde $Tx = 2x \bmod \frac12$ ve $[\frac12, 1)$ üzerinde $Tx = \frac12 + \big( 2(x - \frac12) \bmod \frac12 \big)$ olsun. Her yarı, ikiye katlama dönüşümünün $\frac12$ ile ölçeklenmiş bir kopyasını taşır. Demek ki $T$, $m$'yi korur ve değişmez bir kümenin her yarıyla kesişimi ya bir sıfır ölçülü kümedir ya da o yarının hemen hemen tümüdür. Sıfır ölçülü kümeler farkıyla $\mathcal{I}$ şunlardan oluşur: $\emptyset$, iki yarı ve $[0, 1)$. Koşullu beklenen değer, $x$'i içeren yarı üzerindeki ortalamadır. $f(x) = x^2$ için bu şunu verir:
$$ \begin{gathered} \lim_{N \to \infty} A_N f(x) = 2 \int_0^{1/2} t^2 \, dt = \frac{1}{12} \ \text{ hemen hemen her nokta için: } x < \tfrac12 , \\ 2 \int_{1/2}^{1} t^2 \, dt = \frac{7}{12} \ \text{ hemen hemen her nokta için: } x \ge \tfrac12 . \end{gathered} $$
$f$'nin bütün uzay üzerindeki integrali $\frac13$'tür ve tipik hiçbir yörüngenin ortalaması bu değildir (@fig:bkh-two-parts).
:::

::: figure fig:bkh-two-parts {fig=n16-bkh-two-parts width=0.95}
@ex:bkh-two-parts örneğindeki sistem. Solda: dönüşüm. Sağda: her yarıda beş yörünge boyunca $x^2$'nin ortalamaları; limitler $\frac{1}{12}$ ve $\frac{7}{12}$'dir. Kesikli çizgi $\frac13$ integralidir.
:::

Bölüm 10, bu örneğin tipik olduğunu gösterir: her standart sistem ergodik parçalardan oluşur ve $A_N f$'nin $x$'teki limiti, $f$'nin $x$'in parçası üzerindeki integralidir.

::: pitfall pit:bkh-null-set (Sıfır ölçülü küme $f$'ye bağlıdır)
Teorem her $f$ için bir sıfır ölçülü küme verir, bütün $f$'ler için tek bir sıfır ölçülü küme vermez. $x$, $[0, 1)$'in bir noktası olsun ve $f$, bu noktanın ikiye katlama dönüşümü altındaki yörüngesinin gösterge fonksiyonu olsun. Yörünge sayılabilirdir, dolayısıyla $\int f \, dm = 0$'dır. Ama bütün $N$ için $A_N f(x) = 1$'dir. Demek ki her nokta bir $f$ için istisnadır. Sayılabilir çoklukta fonksiyon için tek bir sıfır ölçülü küme yeter, çünkü sıfır ölçülü kümelerin sayılabilir bir birleşimi bir sıfır ölçülü kümedir.
:::

::: check chk:bkh-pointwise
1. $T$, sonlu bir kümenin bir permütasyonu olsun ve her noktanın ölçüsü aynı olsun. @thm:bkh-birkhoff ne söyler?
2. İspat @thm:bkh-von-neumann teoremini kullanır mı?
3. $f \ge 0$ integrallenebilir olsun. Hemen her yerde $\mathbb{E}[f \mid \mathcal{I}] = 0$ ise $\int f \, d\mu = 0$ olduğunu gösterin.
:::
