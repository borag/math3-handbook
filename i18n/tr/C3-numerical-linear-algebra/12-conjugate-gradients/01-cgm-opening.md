---
title: Dönüm noktası tek bir resimde
source: content/C3-numerical-linear-algebra/12-conjugate-gradients/01-cgm-opening.md
source_hash: "896218f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$ simetrik pozitif tanımlı bir $n \times n$ matris olsun ve $x^{*}$, $A x = b$ denkleminin çözümü olsun. Eşlenik gradyan yöntemi $x_0 = 0$ noktasından başlar ve $x_k$'yi $\mathcal{K}_k(A, b)$ Krylov alt uzayından alır. Hata $e_k = x^{*} - x_k$ olur ve onu @def:cgm-energy-norm içindeki $\lVert e \rVert_A = (e^{\mathsf T} A e)^{1/2}$ normuyla ölçeriz. En büyük özdeğerin en küçük özdeğere oranı $\kappa = \lambda_n / \lambda_1$ olmak üzere, C1'de $\lVert e_k \rVert_A \le 2 \sigma^k \lVert e_0 \rVert_A$ eşitsizliği ispatlandı. Burada
$$ \sigma = \frac{\sqrt{\kappa} - 1}{\sqrt{\kappa} + 1} . $$ {#eq:cgm-sigma}

@fig:cgm-opening, CG yöntemini @sec:cit-opening kısmındaki $m \times m$ ızgaranın 5 noktalı matrisi üzerinde, Go testlerinin üretecinden alınan bir sağ tarafla çalıştırır. Koşul sayısı $\kappa = \cot^{2}(\pi / (2(m + 1)))$ olur. Bu sayı $m = 15$, $31$ ve $63$ için 103.1, 414.3 ve 1659.4'tür. Hızlar $\sigma = 0.8207$, $0.9063$ ve $0.9521$ olur. 0.9063 değeri, aynı ızgara için Bölüm 9'daki Jacobi yönteminin Chebyshev hızlandırmasının hızıdır. CG bu hıza, özdeğerlerin aralığı kendisine söylenmeden ulaşır.

Resimde üç şey göze çarpar. Hata her adımda, olması gerektiği gibi sınırın altında kalır. $m$ iki katına çıkınca $\sqrt{\kappa}$ iki katına çıkar ve adım sayısı da yaklaşık iki katına çıkar: hatayı $10^{-6}$'ya indirmek için 42, 83 ve 166 adım gerekir. Ayrıca CG'nin ihtiyaç duyduğu adım sayısı, sınırın istediğinin yarısından yalnızca biraz fazladır: sınır 74, 148 ve 296 adım ister.

Bölüm bunların her birini açıklar. @sec:cgm-derivation kısmında CG, Lanczos sürecinden türetilir ve yaklaşık çözümlerinin neden en iyi olduğu gösterilir. @sec:cgm-polynomial kısmında bu optimallik, polinomlarla ilgili bir probleme dönüştürülür. @sec:cgm-chebyshev kısmında bu problem bir aralıkta çözülür ve $\kappa$'dan bundan daha iyi bir sınır çıkmadığı ispatlanır. @sec:cgm-superlinear kısmında aralığın içindeki özdeğerlerin CG'nin sınırdan daha hızlı yakınsamasını nasıl sağladığı gösterilir. @sec:cgm-finite kısmında CG kayan noktalı sayılarla incelenir, @sec:cgm-normal kısmında ise CG en küçük kareler problemine uygulanır.

::: check chk:cgm-opening
1. Büyük $m$ için $\sqrt{\kappa} \approx 2(m + 1)/\pi$ olduğunu gösterin. Adım sayısı neden $m$ gibi artar?
2. $\kappa = 414.3$ değerinden $\sigma$'yı bulun.
3. CG, $\mathcal{K}_k(A, b)$ üzerinde hatanın hangi normunu en küçük yapar?
:::
