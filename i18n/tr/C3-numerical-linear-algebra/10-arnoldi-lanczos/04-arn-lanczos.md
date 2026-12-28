---
title: Lanczos süreci
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/04-arn-lanczos.md
source_hash: "e90ea05f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simetrik bir matris için Arnoldi süreci çok sadeleşir. Hessenberg matrisi üç köşegenli olur ve her yeni vektör için yalnızca ondan önceki iki vektör gerekir.

## Üç terim

::: proposition prop:arn-lanczos-recurrence (Lanczos indirgeme bağıntısı) {lean="none: it follows from the Arnoldi relation, thm:arn-arnoldi-relation, which is also not stated"}
$A$ simetrik olsun ve Arnoldi süreci $k$ adım boyunca durmadan çalışsın. O zaman $H_k$, köşegeni $\alpha_j = h_{jj}$ olan ve yanında $\beta_j = h_{j + 1, j} = h_{j, j + 1} > 0$ elemanları bulunan simetrik üç köşegenli bir $T_k$ matrisidir ve
$$ \beta_j v_{j + 1} = A v_j - \alpha_j v_j - \beta_{j - 1} v_{j - 1} \qquad (1 \le j \le k) , $$ {#eq:arn-lanczos}
olur; burada $\beta_0 v_0 = 0$ alınır.
:::

::: proof
@thm:arn-arnoldi-relation gereğince $H_k = V_k^{\mathsf T} A V_k$ simetriktir. Simetrik bir üst Hessenberg matrisinin ilk alt köşegenin altında sıfırları vardır ve simetri gereğince ilk üst köşegenin üstünde de sıfırları vardır, yani matris üç köşegenlidir. $h_{j + 1, j}$ elemanları norm olduğu için süreç durmuyorsa pozitiftir ve $h_{j, j + 1} = h_{j + 1, j}$ olur. @eq:arn-arnoldi içindeki $j$. sütun artık şöyle okunur: $A v_j = \beta_{j - 1} v_{j - 1} + \alpha_j v_j + \beta_j v_{j + 1}$.
:::

Demek ki $v_1, \dots, v_{j - 2}$ ile iç çarpımlara ihtiyacımız yok: bunlar kesin aritmetikte sıfırdır. Bu, Lanczos yöntemini verir [@lanczos1950].

::: definition def:arn-lanczos (Lanczos süreci)
$A$ simetrik bir $n \times n$ matris ve $v \ne 0$ olsun. **Lanczos süreci** (Lanczos process) $v_0 = 0$, $\beta_0 = 0$, $v_1 = v / \lVert v \rVert$ alır ve $j = 1, 2, \dots$ için şu işlemleri yapar:
$$ w = A v_j - \beta_{j - 1} v_{j - 1} , \quad \alpha_j = v_j^{\mathsf T} w , \quad w \leftarrow w - \alpha_j v_j , \quad \beta_j = \lVert w \rVert , \quad v_{j + 1} = w / \beta_j . $$
$\beta_j = 0$ olunca durur. $k$ adımdan sonra $T_k$, köşegeni $\alpha_1, \dots, \alpha_k$ olan ve yanında $\beta_1, \dots, \beta_{k - 1}$ elemanları bulunan $k \times k$ simetrik üç köşegenli matristir ve
$$ A V_k = V_k T_k + \beta_k v_{k + 1} e_k^{\mathsf T} . $$ {#eq:arn-lanczos-relation}
:::

::: lean def:arn-lanczos
:::

Süreç $\alpha_j$ değerini $\beta_{j - 1} v_{j - 1}$ çıkarıldıktan sonra hesaplar. Kesin aritmetikte bu bir şeyi değiştirmez, çünkü $v_j \perp v_{j - 1}$ olur. Kayan noktada ise Paige'in gösterdiği gibi daha doğru olan sıra budur. `examples/C3/krylov` içindeki `Lanczos` Go fonksiyonu, @sec:arn-finite içindeki yeniden ortogonalleştirmeyi bir seçenek olarak ekler.

::: algorithm alg:arn-lanczos (Lanczos süreci)
1. $v_1 \leftarrow v / \lVert v \rVert$, $\beta_0 \leftarrow 0$
2. $j = 1, 2, \dots, k$ için:
3. | $w \leftarrow A v_j - \beta_{j - 1} v_{j - 1}$
4. | $\alpha_j \leftarrow v_j^{\mathsf T} w$, $\ w \leftarrow w - \alpha_j v_j$
5. | isteğe bağlı olarak $w$ vektörünü önceki vektörlere göre ortogonalleştirin (@sec:arn-finite)
6. | $\beta_j \leftarrow \lVert w \rVert$; $\beta_j = 0$ ise durun
7. | $v_{j + 1} \leftarrow w / \beta_j$
:::

Bir adım, $j$ ne olursa olsun, bir çarpıma ve yaklaşık $9n$ flop'a mal olur. Yalnızca özdeğerleri istiyorsak süreç iki vektör ile $w$ vektörünü tutar. $y = V_k s$ Ritz vektörleri için $V_k$ matrisinin tamamı gerekir. Ya da vektörler geri geldikçe $y$ vektörünü oluşturan, indirgeme bağıntısının ikinci bir çalıştırılması gerekir.

## Ortogonal polinomlar

$A = \sum_{i} \lambda_i u_i u_i^{\mathsf T}$ olsun, burada $u_i$ ortonormal özvektörlerdir ve $v_1$ bir birim vektördür. $f$ ve $g$ polinomları için şunu yazalım:
$$ \langle f, g \rangle = v_1^{\mathsf T} f(A) \, g(A) \, v_1 = \sum_{i = 1}^{n} w_i f(\lambda_i) g(\lambda_i) , \qquad w_i = (u_i^{\mathsf T} v_1)^{2} . $$ {#eq:arn-spectral-measure}
Bu, ayrık bir ölçünün iç çarpımıdır; $A$ ve $v_1$ için spektral ölçüdür. $\lambda_i$ noktasına $w_i$ ağırlığını koyar ve ağırlıklarının toplamı $\lVert v_1 \rVert^{2} = 1$ eder.

$\pi_j(t) = \det(t I - T_j)$ olsun, $\pi_0 = 1$. Determinantı son satırı boyunca açarsak şu bağıntıyı buluruz:
$$ \pi_j(t) = (t - \alpha_j) \, \pi_{j - 1}(t) - \beta_{j - 1}^{2} \, \pi_{j - 2}(t) , $$ {#eq:arn-pi-recurrence}
Burada $\pi_{-1} = 0$'dır. Bunu $\beta_j v_{j + 1} = (A - \alpha_j I) v_j - \beta_{j - 1} v_{j - 1}$ biçiminde yazılan @eq:arn-lanczos ile karşılaştırın. @eq:arn-pi-recurrence ile $j$ üzerinde tümevarım şunu verir:
$$ v_{j + 1} = \frac{\pi_j(A) \, v_1}{\beta_1 \beta_2 \cdots \beta_j} . $$

Dolayısıyla Lanczos vektörlerinin ortonormalliği, $i \ne j$ için $\langle \pi_i, \pi_j \rangle = 0$ ve $\langle \pi_j, \pi_j \rangle = (\beta_1 \cdots \beta_j)^{2}$ olduğunu söyler. $T_j$ matrislerinin karakteristik polinomları, spektral ölçünün monik ortogonal polinomlarıdır ve @eq:arn-pi-recurrence, @thm:bap-three-term içindeki üç terimli indirgeme bağıntısıdır. Katsayılar uyuşur: C1'deki $\alpha_k$ bizim $\alpha_{k + 1}$ değerimizdir ve C1'deki $\beta_k$, bizim $\beta_k^{2} = \langle \pi_k, \pi_k \rangle / \langle \pi_{k - 1}, \pi_{k - 1} \rangle$ değerimizdir. Lanczos süreci, hiç görmediği bir ölçünün indirgeme bağıntısını, integraller yerine $A$ ile çarpımlar kullanarak hesaplar.

## Gauss kuadratürü olarak Lanczos

$T_k = S \Theta S^{\mathsf T}$ yazalım, burada $\Theta = \operatorname{diag}(\theta_1, \dots, \theta_k)$ ve $S$ ortogonaldir. $s_{1i}$, $S$ matrisinin $i$. sütununun ilk elemanı olsun. $\theta_i$ Ritz değerleri $\pi_k$ polinomunun kökleridir ve bunlar C1'deki Gauss kuralının düğümleridir.

::: theorem thm:arn-gauss-quadrature (Lanczos ve Gauss kuadratürü) {lean="none: the statement needs the spectral measure of A at v_1 and the Gauss rule for it, and Mathlib has no Gauss quadrature"}
$A$ simetrik olsun ve Lanczos süreci $v_1$ birim vektöründen başlayıp $\beta_1, \dots, \beta_{k - 1} > 0$ ile $k$ adım çalışsın. O zaman derecesi en çok $2k - 1$ olan her $p$ polinomu için
$$ v_1^{\mathsf T} p(A) \, v_1 = e_1^{\mathsf T} p(T_k) \, e_1 = \sum_{i = 1}^{k} s_{1i}^{2} \, p(\theta_i) . $$ {#eq:arn-gauss}
Sağ taraf, @eq:arn-spectral-measure spektral ölçüsü için $k$ düğümlü Gauss kuralıdır.
:::

::: proof
@thm:arn-minimal ispatı, $H_k = T_k$ alındığında, $a \le k - 1$ için $A^{a} v_1 = V_k T_k^{a} e_1$ olduğunu ve $v_{k + 1} \perp V_k$ iken $A^{k} v_1 = V_k T_k^{k} e_1 + c \, v_{k + 1}$ olduğunu gösterir ($\beta_k = 0$ ise $c = 0$ alın). $m \le 2k - 1$ olsun ve $m = a + b$ yazın, burada $0 \le a \le k - 1$ ve $0 \le b \le k$. O zaman
$$ v_1^{\mathsf T} A^{m} v_1 = (A^{a} v_1)^{\mathsf T} (A^{b} v_1) = e_1^{\mathsf T} T_k^{a} V_k^{\mathsf T} \bigl( V_k T_k^{b} e_1 + c' v_{k + 1} \bigr) = e_1^{\mathsf T} T_k^{m} e_1 , $$
burada $b = k$ olmadıkça $c' = 0$'dır. @eq:arn-gauss içindeki iki taraf da $p$ bakımından doğrusaldır, bu yüzden ilk eşitlik geçerlidir. İkincisi için $e_1^{\mathsf T} p(T_k) e_1 = e_1^{\mathsf T} S p(\Theta) S^{\mathsf T} e_1 = \sum_i s_{1i}^{2} p(\theta_i)$.

$\theta_i$ düğümleri, ölçünün $k$. dereceden ortogonal polinomu olan $\pi_k$ polinomunun kökleridir. Kural, derecesi $k$'dan küçük her polinomu kesin olarak integre eder, yani bu düğümlerle kurulan interpolasyon kuralıdır. Bu da @def:qdr-gauss içindeki Gauss kuralıdır.
:::

$s_{1i}^{2}$ ağırlıkları pozitiftir ve her Gauss kuralında olduğu gibi toplamları $\lVert S^{\mathsf T} e_1 \rVert^{2} = 1$ eder. Kural $2k - 1$ dereceye kadar kesindir, daha yüksek derecede değil. $p = \pi_k^{2}$ için @eq:arn-gauss içindeki sağ taraf 0'dır, sol taraf ise $(\beta_1 \cdots \beta_k)^{2}$ değerindedir (@exr:arn-gauss-degree). @fig:arn-gauss, $A = \operatorname{diag}(1, \dots, 20)$ ve elemanları eşit olan $v_1$ için kuralı gösterir; burada spektral ölçü, 1'den 20'ye kadar her tam sayıya $1/20$ ağırlığını koyar. Beş adımla kural, $j \le 9$ için $v_1^{\mathsf T} A^{j} v_1$ değerini yuvarlama hatası düzeyinde, $j = 10$ için $1.05 \cdot 10^{-5}$ bağıl hatayla verir.

::: figure fig:arn-gauss {fig=c3-arn-gauss width=0.85}
$A = \operatorname{diag}(1, \dots, 20)$ ve elemanları eşit olan $v_1$ için Gauss kuadratürü olarak Lanczos. İnce çubuklar spektral ölçüdür: her özdeğerde $1/20$ ağırlığı. Kalın çubuklar, beş Lanczos adımının $\theta_i$ düğümleri ve $s_{1i}^{2}$ ağırlıklarıdır. Ağırlıklar 1.5091, 5.1774, 10.5, 15.8226 ve 19.4909 noktalarında 0.1227, 0.2368, 0.2811, 0.2368 ve 0.1227'dir. Kural $j \le 9$ için $v_1^{\mathsf T} A^{j} v_1$ değerinde kesindir.
:::

Bu bakış, örneğin $f(t) = 1/t$ ile $v_1^{\mathsf T} f(A) v_1$ kuadratik formları için $e_1^{\mathsf T} f(T_k) e_1$ kestirimlerini verir [@golubmeurant2010]. Ayrıca Bölüm 12'nin kullandığı eşlenik gradyan yöntemi için hata kestirimlerini de verir [@meurantstrakos2006].

## İç içe geçme

$T_k$ matrisi, $T_{k + 1}$ matrisinden son satır ve sütunun çıkarılmasıyla elde edilir. Bu yüzden Cauchy iç içe geçme teoremi uygulanır.

::: proposition prop:arn-ritz-interlace (Ritz değerleri iç içe geçer) {lean="none: the proof is the Cauchy interlacing theorem for T_k inside T_(k+1), and Mathlib has no interlacing theorem for the eigenvalues of symmetric matrices"}
$A$ simetrik olsun ve $\theta_1^{(k)} \ge \dots \ge \theta_k^{(k)}$, $k$ Lanczos adımından sonraki Ritz değerleri olsun. Süreç $k + 1$ adım çalışırsa
$$ \theta_1^{(k + 1)} \ge \theta_1^{(k)} \ge \theta_2^{(k + 1)} \ge \theta_2^{(k)} \ge \dots \ge \theta_k^{(k)} \ge \theta_{k + 1}^{(k + 1)} . $$
:::

İspat @exr:arn-ritz-interlace alıştırmasındadır. Böylece, @fig:arn-opening içindeki yelpazenin gösterdiği gibi, en büyük Ritz değeri $k$ ile artar, en küçüğü azalır.

::: check chk:arn-lanczos
1. $A = \operatorname{diag}(1, 3)$ ve $v = (1, 1)^{\mathsf T}$ için $\alpha_1$, $\beta_1$ ve $\alpha_2$ değerlerini hesaplayın ve $T_2$ matrisinin Ritz değerlerini bulun.
2. Lanczos süreci neden $i \le j - 2$ için $v_i^{\mathsf T} A v_j$ iç çarpımlarına ihtiyaç duymaz?
3. 10 Lanczos adımının Gauss kuralı, hangi dereceye kadar polinomları kesin olarak integre eder?
:::
