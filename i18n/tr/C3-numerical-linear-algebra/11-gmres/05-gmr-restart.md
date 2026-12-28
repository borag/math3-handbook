---
title: Yeniden başlatmalar ve kısa indirgeme bağıntıları
source: content/C3-numerical-linear-algebra/11-gmres/05-gmr-restart.md
source_hash: "232683f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

GMRES'in $k$. adımı $k$ taban vektörünün hepsine ihtiyaç duyar ve $k$ adım yaklaşık $2 n k^2$ işleme mal olur. Büyük bir matris ve yavaş bir yakınsama için bu çok fazladır, bu yüzden pratikte yeniden başlatılır.

::: definition def:gmr-restarted (Yeniden başlatılan GMRES)
$x_0$'dan başlayarak GMRES'in $m$ adımını çalıştıran, $x_0$'ın yerine $x_m$'yi koyan ve bunu yineleyen yönteme **yeniden başlatılan GMRES** (restarted GMRES) ya da GMRES($m$) denir. Her $m$ adım bir döngü oluşturur.
:::

::: lean def:gmr-restarted
:::

Bellek gereksinimi $m + 1$ vektördür ve bir döngü, $m$ çarpımın dışında yaklaşık $2 n m^2$ işleme mal olur. Her döngü son yaklaşık çözümden başladığı için artık yine de artmaz. Ama her döngü, bir öncekinin Krylov uzayını unutur ve yöntem durağanlaşabilir.

::: proposition prop:gmr-stagnation (Devirli kaydırmada durağanlaşma) {lean="none: the statement needs the Krylov spaces of the cyclic shift for every k < n and the run of GMRES(m) through its restarts, a long computation on indices that is not done here"}
$S$, $n$ mertebesinden devirli kaydırma olsun: $j < n$ için $S e_j = e_{j + 1}$ ve $S e_n = e_1$. Ayrıca $b = e_1$ ve $x_0 = 0$ olsun. Bu durumda GMRES için $k < n$ iken $r_k = e_1$ olur ve $r_n = 0$ olur. $m < n$ iken GMRES($m$) hiçbir zaman $x_0$'ı değiştirmez.
:::

::: proof
$\mathcal{K}_k(S, e_1)$ uzayını $e_1, \dots, e_k$ gerer, dolayısıyla $S \mathcal{K}_k$ uzayını $e_2, \dots, e_{k + 1}$ gerer. $k < n$ için bu uzay $b = e_1$'e ortogonaldir. Bu yüzden en iyi $S x$, 0'dır; $x_k = 0$ ve $r_k = e_1$ olur. $k = n$ iken $S \mathcal{K}_n = \mathbb{R}^n$ ve $r_n = 0$ olur. GMRES($m$)'in bir döngüsü $x_m = 0$ ile biter, bu yüzden sonraki döngü aynı noktadan başlar.
:::

$S$'nin bütün özdeğerleri $n$. dereceden birim köklerdir. $\deg p < n$ için $p$'nin $n$. dereceden birim kökler üzerindeki aritmetik ortalaması $p(0) = 1$'dir, bu yüzden $k < n$ olan her $p \in \mathcal{P}_k^0$ için $\max \lvert p(\lambda_i) \rvert \ge 1$ olur. Burada özdeğer sınırı keskindir ve $S$ üstelik normaldir.

@fig:gmr-restart tipik bir durumu gösteriyor. Matris, $30 \times 30$ ızgarada $-\Delta u + w (u_x + u_y)$ operatörünün merkezî fark matrisinin $h^2$ katıdır; $n = 900$. Artığı $10^{-6}$ katına indirmek için tam GMRES 77 çarpıma, GMRES(20) 127 çarpıma, GMRES(10) 189 çarpıma ve GMRES(5) 244 çarpıma ihtiyaç duyar. Bu sayılar, yeni artığı oluşturan döngü başına bir çarpımı hesaba katmaz. Tam GMRES 78 vektör saklar, GMRES(5) ise 6 vektör saklar. En iyi $m$, bellek ve ortogonalleştirme ile çarpım sayısı arasında bir denge kurar ve probleme bağlıdır; daha küçük bir $m$ bazen daha da hızlıdır.

::: figure fig:gmr-restart {fig=c3-gmr-restart width=0.85}
$30 \times 30$ ızgaranın konveksiyon-difüzyon matrisinde $w = 5$ için $m = 5, 10, 20$ değerleriyle GMRES($m$) ve tam GMRES, $A$ ile yapılan çarpım sayısına karşı. Sayım, yeni artığı oluşturan döngü başına bir çarpımı hesaba katmaz. Etiketler, her eğrinin $10^{-6}$'ya ulaştığı yerde durur.
:::

## Tam ortogonalleştirme yöntemi

$x_k \in x_0 + \mathcal{K}_k$ seçmenin ikinci bir yolu, $r_k \perp \mathcal{K}_k$ Galerkin koşuludur.

::: definition def:gmr-fom (Tam ortogonalleştirme yöntemi)
$H_k$ tekil değilse $H_k y_k = \beta e_1$ olacak biçimde $x_k = x_0 + V_k y_k$ alan yönteme **tam ortogonalleştirme yöntemi** (full orthogonalization method), kısaca FOM, denir.
:::

::: lean def:gmr-fom
:::

O zaman @eq:gmr-residual gereğince $V_k^{\mathsf T} r_k = \beta e_1 - H_k y_k = 0$ olur. FOM, eşlenik gradyan yönteminin Arnoldi benzeridir ve simetrik pozitif tanımlı $A$ için eşlenik gradyan yönteminin kendisidir. Artık normu $h_{k + 1, k} \lvert e_k^{\mathsf T} y_k \rvert$'dir ve @prop:gmr-givens-residual içindeki kosinüslerle GMRES'e bağlanır [@saad2003]:
$$ \lVert r_k^{\mathrm{F}} \rVert = \frac{\lVert r_k^{\mathrm{G}} \rVert}{\lvert c_k \rvert} , \qquad \lvert c_k \rvert = \Bigl( 1 - \frac{\lVert r_k^{\mathrm{G}} \rVert^2}{\lVert r_{k - 1}^{\mathrm{G}} \rVert^2} \Bigr)^{1/2} . $$ {#eq:gmr-fom}
GMRES durağanlaştığında $c_k = 0$ olur, $H_k$ tekildir ve FOM'un yaklaşık çözümü yoktur. GMRES iyi ilerleme kaydettiğinde ikisi birbirine yakındır. Bu yüzden FOM, GMRES'in dönmeleri üzerinde çalışabilir ve $\lvert \gamma_{k + 1} / c_k \rvert$ değerini izleyebilir.

::: algorithm alg:gmr-fom (FOM)
1. $r_0 \leftarrow b - A x_0$, $\gamma_1 \leftarrow \lVert r_0 \rVert$, $v_1 \leftarrow r_0 / \gamma_1$
2. $k = 1, 2, \dots$ için:
3. | @alg:gmr-gmres algoritmasının 3. satırından 5. satırına kadar
4. | $c_k \ne 0$ ve $\lvert \gamma_{k + 1} \rvert \le \mathrm{tol} \cdot \lVert b \rVert \, \lvert c_k \rvert$ ise döngüden çıkın
5. $H_k y = \gamma_1 e_1$ denklemini çözün, $x_k \leftarrow x_0 + V_k y$
:::

`FOM` Go fonksiyonu, $h_{k + 1, k} \lvert e_k^{\mathsf T} y_k \rvert$ artık normlarını döndürür ve `TestFOM` testi @eq:gmr-fom eşitliğini kontrol eder.

## Kısa indirgeme bağıntıları

Eşlenik gradyan yöntemi üç terim kullanır ve birkaç vektör saklar, yine de en iyidir. Her matris için böyle bir yöntem var mıdır? Faber ve Manteuffel hayır cevabını verdi [@faber1984]. $d(A)$, $A$'nın minimal polinomunun derecesi olsun ve $A^{\dagger}$, $\mathbb{C}^n$ üzerindeki bir $\langle \cdot , \cdot \rangle$ iç çarpımında $A$'nın eşlenik operatörü olsun.

::: theorem thm:gmr-faber-manteuffel (Faber ve Manteuffel) {lean="none: the statement is about recurrences of a given length for every starting vector, which the text defines only informally"}
$s \ge 0$ olsun. $x_0 + \mathcal{K}_k(A, r_0)$ üzerinde hatayı $\langle \cdot , \cdot \rangle$ normunda en küçük yapan yaklaşık çözümleri ele alın. Bu yaklaşık çözümler her $r_0$ için $s + 2$ terimli bir indirgeme bağıntısını sağlar ancak ve ancak $d(A) \le s + 2$ ise ya da derecesi en çok $s$ olan bir $q$ polinomu için $A^{\dagger} = q(A)$ ise.
:::

$s = 1$ için ikinci koşul $A^{\dagger} = \alpha A + \gamma I$ der. Öklid iç çarpımında bu, $A$'nın normal olduğu ve özdeğerlerinin bir doğru üzerinde bulunduğu anlamına gelir; örneğin bir Hermitsel matrisin kaydırılmış bir katı böyledir. Genel simetrik olmayan bir matris için bir seçim yapmak gerekir: GMRES gibi uzun indirgeme bağıntılarıyla en iyi olmak ya da @sec:gmr-bicg içindeki yöntemler gibi minimum olmadan kısa indirgeme bağıntıları kullanmak [@liesen2013].

::: check chk:gmr-restart
1. $m < n$ iken GMRES($m$) devirli kaydırmada neden hiç yer değiştirmez?
2. GMRES durağanlaştığında FOM'a ne olur?
3. Faber-Manteuffel teoremi normal olmayan bir matris için ne söyler?
:::
