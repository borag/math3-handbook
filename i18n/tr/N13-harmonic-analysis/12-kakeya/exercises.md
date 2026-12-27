---
title: "Alıştırmalar"
source: content/N13-harmonic-analysis/12-kakeya/exercises.md
source_hash: "8618ff8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hkk-triangle {level=1}
Yüksekliği $1$ olan bir eşkenar üçgenin alanının $\frac{1}{\sqrt3}$ olduğunu ve bir birim iğnenin onun içinde, uçları yer değiştirinceye dek dönebildiğini gösterin.
:::

::: exercise exr:hkk-three-steps {level=1}
$k = 3$ ve $\alpha = \frac34$ için ağacı kurun. @eq:hkk-perron sınırını ve son kalp ile bütün kulakların alanlarının toplamını hesaplayın. Son ince üçgenin aldığı yol, tabanın uzunluğunun hangi payıdır? Kesin alan $0.407 \, |T|$'dir. Neden toplamdan küçüktür?
:::

::: exercise exr:hkk-crossing {level=1}
Düzlemde genişliği $\delta$ olan iki şerit bir $\theta \in (0, \frac\pi2]$ açısıyla kesişiyor. Kesişimlerinin alanını hesaplayın.
:::

::: exercise exr:hkk-product {level=1}
$B$, $\mathbb{R}^2$'de bir Besicovitch kümesi ve $n \ge 3$ olsun. $B \times [0, 1]^{n-2}$'nin $\mathbb{R}^n$'de bir Besicovitch kümesi olduğunu gösterin.
:::

::: exercise exr:hkk-deltoid {level=2}
1. @ex:hkk-deltoid örneğindeki deltoitin içindeki bölgenin alanını $\frac12 \int_0^{2\pi} \operatorname{Im}(\bar z z') \, d\theta$ integraliyle hesaplayın.
2. Deltoitin basit bir kapalı eğri olduğunu ve örnekteki bütün birim doğru parçalarının onun içindeki kapalı bölgede olduğunu gösterin. İpucu: $|u_i| = 1$ ve $u_1 u_2 u_3 = 1$ olan bütün $\frac14(u_1 + u_2 + u_3)$ noktalarını ele alın.
:::

::: exercise exr:hkk-best-ratio {level=2 source=schoenberg1962}
1. $\alpha^{2k} + 2(1 - \alpha)$'nın $\alpha_k = k^{-1/(2k-1)}$ için en küçük olduğunu ve en küçük değerin $\frac{\log k}{k}$'ye oranının $1$'e yakınsadığını gösterin.
2. Şimdi $i$'inci adımın kendi $\alpha_i$ oranı olsun. $P_i = \alpha_1 \cdots \alpha_i$ olmak üzere, son kalp ile bütün kulakların birlikte alanının $\big( P_k^2 + 2 \sum_{i=1}^k (P_{i-1} - P_i)^2 \big) |T|$ olduğunu gösterin.
3. Bu çarpanın en küçük değerinin $\frac{2}{k+2}$ olduğunu gösterin. Onu hangi oranlar verir?
:::

::: exercise exr:hkk-pal {level=2}
1. Aralarındaki uzaklık $1$ olan doğrular arasında, alanı $0.01$ olan bir Pál bağlantısında iğne, kesen doğru boyunca ne kadar kayar?
2. Bir birim iğne, ölçüsü $0$ olan bir $K$ kümesinin içinde sürekli hareket etsin. Yönünün değişmediğini gösterin.
:::

::: exercise exr:hkk-kakeya-l1 {level=2}
1. $\lVert K_\delta f \rVert_\infty \le \lVert f \rVert_\infty$ ve $\lVert K_\delta f \rVert_{L^1(S^{n-1})} \le C \delta^{-(n-1)} \lVert f \rVert_1$ olduğunu gösterin.
2. İkinci sınırdaki $\delta$ kuvvetinin daha iyi olamayacağını gösterin.
:::

::: exercise exr:hkk-lower {level=2}
$0 < \delta \le \frac14$ için, düzlemde $|x| \le 1$ iken $f(x) = \min(\frac1\delta, \frac{1}{|x|})$ ve başka yerde $f = 0$ olsun. $\lVert f \rVert_2$'yi hesaplayın ve $K_\delta f$ için bir alt sınır bulun. @thm:hkk-cordoba teoremindeki logaritmanın $\frac12$ kuvvetinin daha küçük olamayacağı sonucunu çıkarın.
:::

::: exercise exr:hkk-dimension {level=3}
@lem:hkk-dimension lemmasını ispatlayın.
:::

::: exercise exr:hkk-slices {level=3}
@lem:hkk-slices lemmasını ispatlayın. $m$'yi $\varepsilon^{1/p} f(x') e^{-(\varepsilon x_n)^2/p}$ ve $\varepsilon^{1/p'} g(x') e^{-(\varepsilon x_n)^2/p'}$ fonksiyonlarıyla test edin.
:::

::: exercise exr:hkk-tubes {level=3}
1. Düzlemde $T_1, \dots, T_N$, genişliği $\delta \le \frac12$ olan ve yönlerinin uzaklıkları en az $\delta$ olan tüpler olsun. $\big| \bigcup T_j \big| \ge \frac{c N \delta}{\log(1/\delta)}$ olduğunu gösterin.
2. Bir $T$ üçgenini @thm:hkk-perron teoremindeki gibi $2^k$ ince üçgene kesin. Bunlar nasıl ötelenirse ötelensin, birleşimlerinin alanının en az $\frac ck |T|$ olduğunu gösterin.
:::

::: exercise exr:hkk-partial-sums {level=3}
$f \in L^p(\mathbb{T}^2)$ için $S_N f$, Fourier serisinin $|k| \le N$ üzerindeki kısmi toplamı olsun. $1 \le p < \infty$ ve $p \ne 2$ olsun. $S_N f$'nin $L^p$'de yakınsamadığı bir $f \in L^p(\mathbb{T}^2)$ fonksiyonu olduğunu gösterin.
:::

::: exercise exr:hkk-box {level=3}
@prop:hkk-restriction-kakeya önermesini ispatlayın.
:::

::: exercise exr:hkk-wolff {level=4 source=wolff1995}
$T_1, \dots, T_N$, $\mathbb{R}^3$'te genişliği $\delta \le \frac12$ olan ve yönlerinin uzaklıkları en az $\delta$ olan tüpler olsun ve $N \ge c_0 \delta^{-2}$ olsun. $\theta_{jk} \in [0, \frac\pi2]$, $T_j$ ve $T_k$'nin doğruları arasındaki açı olsun. Bir $\theta_0 > 0$ için örtüşmenin en az yarısının büyük açılardan geldiğini varsayın:
$$ \sum_{\theta_{jk} \ge \theta_0} |T_j \cap T_k| \ge \frac12 \sum_{j, k} |T_j \cap T_k| . $$
$c$, $c_0$ ve $\theta_0$'a bağlı olmak üzere, birleşimin hacminin en az $c \, \delta^{1/2} \, (\log \frac1\delta)^{-1/2}$ olduğunu gösterin.
:::

::: exercise exr:hkk-finite-fields {level=4 source=dvir2009}
$F$, $q$ elemanlı bir cisim olsun ve $K \subseteq F^n$ her yönde bir doğru içersin: her $b \in F^n$, $b \ne 0$ için öyle bir $a \in F^n$ vardır ki bütün $t \in F$ için $a + tb \in K$'dir. Şunu ispatlayın:
$$ |K| \ge \binom{q + n - 1}{n} \ge \frac{q^n}{n!} . $$
:::

::: exercise exr:hkk-search {level=2 compute=true}
$k = 6$ olsun. Altı eşit $\alpha_6$ oranıyla başlayın ve ağacın kesin alanı düştüğü sürece her seferinde tek bir oranı değiştirin. Sonucu $\frac{2}{k+2}$ ile, oranları @exr:hkk-best-ratio alıştırmasındakilerle karşılaştırın. Sonra $k = 3$ ve $\frac23$, $\frac78$, $\frac23$ oranları için alanı hesaplayın. $\frac{2}{k+2}$ en küçük alan mıdır?
:::

::: exercise exr:hkk-lean {level=2 lean=true}
$\alpha_k = 1 - \frac{\log k}{k}$ olsun. $k \to \infty$ için $\alpha_k^{2k} + 2(1 - \alpha_k) \to 0$ olduğunu Lean'de ispatlayın.
:::

::: lean exr:hkk-lean
:::

## Konuşalım

- Kâğıttan bir üçgeni sekiz ince üçgene kesin ve bunları @fig:hkk-step içindeki gibi kaydırın. Yığının gölgesini ne kadar küçültebildiğinizi ölçün.
- Çapı $1$ olan diskin iğne için neden en iyi bölge olmadığını bir arkadaşınıza açıklayın.
- Tartışın: bir kare bir çarpandır, bir disk değildir. Bunu, kümenin sınırının hangi özelliği belirler?
