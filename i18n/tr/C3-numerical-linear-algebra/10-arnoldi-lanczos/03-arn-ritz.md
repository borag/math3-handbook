---
title: Ritz değerleri
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/03-arn-ritz.md
source_hash: "7fe60b3b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Arnoldi süreci bir taban verir. Bu tabandan özdeğer kestirimleri elde etmek için alt uzayda, artığı alt uzaya ortogonal olan yaklaşık bir özvektör ararız. Bu, Galerkin koşuludur ve sonlu elemanlar yöntemiyle aynı fikirdir.

## Rayleigh-Ritz yöntemi

::: definition def:arn-ritz (Rayleigh-Ritz yöntemi)
$\mathcal{K}$, $\mathbb{R}^{n}$ içinde boyutu $k$ olan ve ortonormal tabanı $V$'nin sütunları olan bir alt uzay olsun. **Rayleigh-Ritz yöntemi** (Rayleigh-Ritz procedure), $y \in \mathcal{K}$, $y \ne 0$ olan ve şu koşulu sağlayan $(\theta, y)$ ikililerini bulur:
$$ A y - \theta y \perp \mathcal{K} . $$
$y = V s$ yazılırsa koşul $V^{\mathsf T} A V s = \theta s$ olur. Yani $\theta$, $k \times k$ boyutlu $V^{\mathsf T} A V$ matrisinin bir özdeğeridir ve $s$ bir özvektördür. Böyle her $\theta$ değerine $A$'nın $\mathcal{K}$ için bir **Ritz değeri** (Ritz value), $y$ vektörüne de bir **Ritz vektörü** (Ritz vector) denir.
:::

::: lean def:arn-ritz
:::

Arnoldi tabanıyla Krylov alt uzayı için @thm:arn-arnoldi-relation gereğince $V_k^{\mathsf T} A V_k = H_k$ olur. Bu yüzden Ritz değerleri, küçük Hessenberg matrisi $H_k$'nın özdeğerleridir. Bölüm 7'deki QR algoritması bunları $O(k^{3})$ flopta hesaplar. $A$ simetrikse $H_k$ de simetriktir, Ritz değerleri gerçektir ve $\theta = y^{\mathsf T} A y / y^{\mathsf T} y$, kendi Ritz vektörünün Rayleigh bölümüdür. O zaman Ritz değerleri $[\lambda_{\min}, \lambda_{\max}]$ aralığında kalır.

Ritz vektörleri, gerekene kadar hiç oluşturulmaz. Bir Ritz çiftinin artığı küçük matristen, ek bir maliyet olmadan elde edilir.

::: proposition prop:arn-residual (Bir Ritz çiftinin artığı)
Arnoldi sürecinin $k$ adım durmadan çalıştığını varsayalım ve $\lVert s \rVert = 1$ olmak üzere $H_k s = \theta s$ ve $y = V_k s$ olsun. O zaman
$$ \lVert A y - \theta y \rVert = \lvert h_{k + 1, k} \rvert \, \lvert e_k^{\mathsf T} s \rvert . $$ {#eq:arn-residual}
$A$ simetrikse, $A$'nın bir $\lambda$ özdeğeri $\lvert \lambda - \theta \rvert \le \lvert h_{k + 1, k} \rvert \, \lvert e_k^{\mathsf T} s \rvert$ eşitsizliğini sağlar.
:::

::: proof
@eq:arn-arnoldi gereğince $A y = A V_k s = V_k H_k s + h_{k + 1, k} v_{k + 1} e_k^{\mathsf T} s = \theta y + h_{k + 1, k} (e_k^{\mathsf T} s) \, v_{k + 1}$ olur. $\lVert v_{k + 1} \rVert = 1$ olduğundan bu, @eq:arn-residual sonucunu verir.

$A$ simetrik olsun, ortonormal özvektörleri $u_i$ ve özdeğerleri $\lambda_i$ olsun. $V_k$'nın sütunları ortonormal olduğundan $y$ bir birim vektördür. Bu yüzden $\sum_i c_i^{2} = 1$ olmak üzere $y = \sum_i c_i u_i$ yazılır. O zaman
$$ \lVert A y - \theta y \rVert^{2} = \sum_i c_i^{2} (\lambda_i - \theta)^{2} \ge \min_i (\lambda_i - \theta)^{2} . $$
:::

::: lean prop:arn-residual
:::

Programlar, istenen her Ritz çiftinin artığı $\lvert \theta \rvert$ ile bir toleransın çarpımından küçük olduğunda durur.

## En iyi monik polinom

$\mathcal{K}_k(A, v_1)$ içindeki her vektör, derecesi $k$'dan küçük bir $q$ polinomu için $q(A) v_1$ biçimindedir. Ritz değerlerinin polinomlarla bir tanımı vardır ve bu tanım, bu bölümdeki bütün yakınsama sonuçlarının temelidir.

::: theorem thm:arn-minimal ($H_k$'nın karakteristik polinomu en iyisidir) {lean="none: the proof uses the Arnoldi relation, thm:arn-arnoldi-relation, which is also not stated"}
Arnoldi sürecinin $k$ adım durmadan çalıştığını varsayalım ve $p_k(t) = \det(t I - H_k)$ olsun. O zaman derecesi $k$ olan her monik $p$ polinomu için
$$ \lVert p_k(A) v_1 \rVert \le \lVert p(A) v_1 \rVert , $$
olur ve eşitlik yalnızca $p = p_k$ için sağlanır. Ayrıca $p_k(A) v_1 = (h_{21} h_{32} \cdots h_{k + 1, k}) \, v_{k + 1}$ olur.
:::

::: proof
Önce $0 \le j \le k - 1$ için $A^{j} v_1 = V_k H_k^{j} e_1$ olduğunu ve şu eşitliği gösteririz:
$$ A^{k} v_1 = V_k H_k^{k} e_1 + c \, v_{k + 1} , \qquad c = h_{21} h_{32} \cdots h_{k + 1, k} . $$
$j = 0$ için $v_1 = V_k e_1$ olur. $j \le k - 1$ için $A^{j} v_1 = V_k H_k^{j} e_1$ olsun. @eq:arn-arnoldi gereğince
$$ A^{j + 1} v_1 = A V_k H_k^{j} e_1 = V_k H_k^{j + 1} e_1 + h_{k + 1, k} (e_k^{\mathsf T} H_k^{j} e_1) \, v_{k + 1} . $$
$H_k$ üst Hessenberg olduğundan $H_k^{j} e_1$ vektörünün $j + 1$. elemanından sonraki elemanları sıfırdır ve bu eleman $h_{21} h_{32} \cdots h_{j + 1, j}$ değerindedir. Böylece $j \le k - 2$ için $e_k^{\mathsf T} H_k^{j} e_1 = 0$ olur ve $e_k^{\mathsf T} H_k^{k - 1} e_1 = h_{21} \cdots h_{k, k - 1}$ olur. Bu, iki iddiayı da ispatlar.

Demek ki derecesi $k$'dan küçük her $q$ polinomu için $q(A) v_1 = V_k q(H_k) e_1$ olur ve $p_k(A) v_1 = V_k p_k(H_k) e_1 + c v_{k + 1}$ olur. Cayley-Hamilton teoremi (@thm:minp-cayley-hamilton) gereğince $p_k(H_k) = 0$ olur. Bu yüzden $p_k(A) v_1 = c v_{k + 1}$ olur ve bu vektör $\mathcal{K}_k$'ya ortogonaldir.

Derecesi $k$ olan bir monik $p$, $\deg q < k$ olmak üzere $p = p_k + q$ biçimindedir. O zaman $p(A) v_1 = c v_{k + 1} + q(A) v_1$ olur ve $q(A) v_1 \in \mathcal{K}_k$ vektörü $v_{k + 1}$'e ortogonaldir. Dolayısıyla
$$ \lVert p(A) v_1 \rVert^{2} = c^{2} + \lVert q(A) v_1 \rVert^{2} \ge c^{2} = \lVert p_k(A) v_1 \rVert^{2} . $$
Eşitlik $q(A) v_1 = 0$ olmasını gerektirir. $v_1, A v_1, \dots, A^{k - 1} v_1$ vektörleri boyutu $k$ olan $\mathcal{K}_k$ uzayını gerer, bu yüzden bağımsızdırlar ve $q = 0$ olur.
:::

Demek ki Ritz değerleri, $v_1$ üzerinde en küçük olan monik polinomun kökleridir. $A$ simetrikse ve $v_1 = \sum_i c_i u_i$ ise $\lVert p(A) v_1 \rVert^{2} = \sum_i c_i^{2} p(\lambda_i)^{2}$ olur. Polinomun, $v_1$'in ağırlık taşıdığı her özdeğerde küçük olması gerekir. @fig:arn-ritz-polynomial bunu, $A = \operatorname{diag}(1, \dots, 20)$ ve elemanları eşit olan $v_1$ için gösterir. Dört adımdan sonra Ritz değerleri 1.9327, 7.1256, 13.8744 ve 19.0673'tür ve $\lVert p_4(A) v_1 \rVert = h_{21} h_{32} h_{43} h_{54} = 733.4$ olur. $[1, 20]$ aralığının Chebyshev noktalarındaki dört kök 751.1 verir. Eşit aralıklı dört iç kök olan 4.8, 8.6, 12.4 ve 16.2 ise 1851.8 verir.

::: figure fig:arn-ritz-polynomial {fig=c3-arn-ritz-polynomial width=0.85}
$A = \operatorname{diag}(1, \dots, 20)$ ve elemanları eşit olan $v_1$ için dört Lanczos adımının dört Ritz değerini kök olarak alan monik $p_4$ polinomu (sürekli çizgi) ve $[1, 20]$ içinde eşit aralıklı dört köke sahip monik polinom (kesikli çizgi). Özdeğerler eksen üzerinde işaretlidir. Program, kesikli çizgili polinom için 1851.8 bulunmasına karşılık $\lVert p_4(A) v_1 \rVert = 733.4$ olduğunu kontrol eder.
:::

Dıştaki Ritz değerleri, Chebyshev noktalarında olduğu gibi spektrumun uçlarına yakın durur. @sec:arn-convergence bunu bir sınıra dönüştürür.

## Harmonik Ritz değerleri ve normal olmayan matrisler

Ritz değerleri uçtaki özdeğerleri iyi yaklaşıklar, ama spektrumun içindeki bir özdeğere ulaşmak zordur. **Harmonik Ritz değeri** (harmonic Ritz value), sıfırdan farklı bir $y \in \mathcal{K}_k$ için $A y - \theta y \perp A \mathcal{K}_k$ koşulunu sağlayan bir $\theta$ sayısıdır. O zaman $1/\theta$, $A^{-1}$'in $A \mathcal{K}_k$ alt uzayı için bir Ritz değeridir. Bu yüzden $\theta$, $A$'nın 0'a en yakın özdeğerlerini yaklaşıklar. Bölüm 11 bu sayılarla GMRES polinomunun kökleri olarak karşılaşır.

Normal olmayan bir matris için Ritz değerleri, birçok adım boyunca özdeğerlerden uzak kalabilir. Bir Ritz değeri, $H_k$'nın bir birim özvektörü $s$ ve $y = V_k s$ için $\theta = s^{*} H_k s = y^{*} A y$ olarak yazılır. Bu yüzden A2'deki değerler alanı $W(A)$ içinde yer alır. Bu küme, $x \in \mathbb{C}^{n}$ birim vektörleri için $x^{*} A x$ sayılarından oluşur (@exr:arn-field-of-values). Normal bir matris için $W(A)$, özdeğerlerin dışbükey örtüsüdür. Normal olmayan bir matris için çok daha büyük olabilir.

@fig:arn-nonsymmetric, köşegeninde ve üç üst köşegeninde 1, alt köşegeninde $-1$ bulunan 100. mertebeden Grcar matrisini gösterir. Özdeğerlerinin gerçek kısımları 0.07 ile 1.68 arasındadır, ama $W(A)$ gerçek eksende 2.99'a kadar uzanır. 20 ve 40 adımdan sonraki Ritz değerleri, özdeğerlerle $W(A)$'nın sınırı arasında kalır. 40 adımdan sonra en yakın Ritz değeri bir özdeğerden hâlâ 0.058 uzaktadır.

::: figure fig:arn-nonsymmetric {fig=c3-arn-nonsymmetric width=0.85}
Elemanları sözde rastgele olan bir başlangıç vektöründen 100. mertebeden Grcar matrisi için Arnoldi. Kapalı eğri, değerler alanı $W(A)$'nın sınırıdır, noktalar özdeğerlerdir, gri ve renkli işaretler 20 ve 40 adımdan sonraki Ritz değerleridir. Program, her Ritz değerinin $W(A)$ içinde olduğunu, $W(A)$'nın gerçek eksende 2.99'a ulaştığını ve 40 adımdan sonra en yakın Ritz değerinin bir özdeğerden 0.058 uzak olduğunu kontrol eder.
:::

::: check chk:arn-ritz
1. $k$ adımdan sonra $h_{k + 1, k} = 10^{-3}$ olsun ve $H_k$'nın birim özvektörlerinin son elemanları $0.9$, $0.1$ ve $10^{-6}$ olsun. Hangi Ritz çiftlerinin artığı küçüktür?
2. Simetrik bir matrisin Ritz değerleri neden $[\lambda_{\min}, \lambda_{\max}]$ aralığındadır?
3. $A = \operatorname{diag}(1, \dots, 20)$ için, Ritz değerlerini hesaplamadan $\lVert p_4(A) v_1 \rVert$ değerinin neden en çok 751.1 olduğunu açıklayın.
:::
