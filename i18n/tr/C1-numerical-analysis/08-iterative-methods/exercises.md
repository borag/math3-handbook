---
title: Alıştırmalar
source: content/C1-numerical-analysis/08-iterative-methods/exercises.md
source_hash: "472b405e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:itm-jacobi-gs-steps {level=1}
$A = \begin{pmatrix} 4 & -1 & 0 \\ -1 & 4 & -1 \\ 0 & -1 & 4 \end{pmatrix}$ ve $b = (2, 4, 10)^{\mathsf T}$ olsun.

1. $x^{*} = (1, 2, 3)^{\mathsf T}$ olduğunu kontrol edin.
2. $x_0 = 0$ noktasından iki Jacobi adımı ve iki Gauss-Seidel adımı yapın ve her birinin $\lVert x^{*} - x_2 \rVert_\infty$ hatasını verin.
3. $\rho(G_J)$ ve $\rho(G_{GS})$ değerlerini bulun.
:::

::: exercise exr:itm-laplacian-n3 {level=1}
$m = 3$ olsun, yani $h = \frac{1}{4}$.

1. $A_1$ matrisini yazın ve özdeğerlerini @prop:itm-laplacian-eigen ile üç basamak duyarlıkla hesaplayın.
2. $(\sin\frac{\pi}{4}, \sin\frac{\pi}{2}, \sin\frac{3\pi}{4})^{\mathsf T}$ vektörünün bir özvektör olduğunu doğrudan kontrol edin.
3. $\kappa_2(A_1)$ değerini hesaplayın ve onu $\cot^{2}(\pi/8)$ ile ve $4/(\pi^{2} h^{2})$ kestirimiyle karşılaştırın.
:::

::: exercise exr:itm-cg-step {level=1}
$A = \begin{pmatrix} 3 & 1 \\ 1 & 2 \end{pmatrix}$ ve $b = (1, 1)^{\mathsf T}$ olsun.

1. $x_0 = 0$ noktasından eşlenik gradyan yönteminin iki adımını kesirlerle elle yapın. $\alpha_0$, $x_1$, $r_1$, $\beta_0$, $p_1$, $\alpha_1$ ve $x_2$ değerlerini yazın.
2. @cor:itm-cg-distinct ile vaat edildiği gibi $x_2$'nin sistemi çözdüğünü kontrol edin.
3. $r_1^{\mathsf T} r_0 = 0$ ve $p_1^{\mathsf T} A p_0 = 0$ olduğunu kontrol edin.
:::

::: exercise exr:itm-jacobi-spd-diverges {level=2}
$A$, köşegeninde 1 olan ve diğer her elemanında $a$ sayısı bulunan $3 \times 3$ matris olsun.

1. $A$'nın özdeğerlerini bulun ve $A$'nın ancak ve ancak $-\frac{1}{2} < a < 1$ iken pozitif tanımlı olduğunu gösterin.
2. $G_J$'nin özdeğerlerini bulun. $A$ pozitif tanımlı olduğu hâlde $\frac{1}{2} \le a < 1$ iken Jacobi yönteminin bazı başlangıç noktalarında ıraksadığını gösterin.
3. @prop:itm-gauss-seidel-spd bu matrisler için ne söyler?
:::

::: exercise exr:itm-gs-1d {level=2}
$A = \operatorname{tridiag}(-1, 2, -1)$ üçüncü mertebeden olsun.

1. $G_{GS} = (D - L)^{-1} U$ matrisini açıkça hesaplayın.
2. Özdeğerlerini bulun ve onları $G_J$'nin $\cos(k\pi/4)$ özdeğerlerinin kareleriyle karşılaştırın.
3. $G_J$'nin sıfır özdeğeri, @prop:itm-model-rates bağıntısında neden $G_{GS}$ için bir özdeğer vermez ve $G_{GS}$'nin iki sıfır özdeğeri nereden gelir?
:::

::: exercise exr:itm-sor-two {level=2}
$A = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ ve $\omega = 2$ olsun.

1. $G_2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}$ olduğunu gösterin.
2. Özdeğerlerini bulun ve $G_2^{3} = I$ olduğunu gösterin.
3. $\omega = 2$ ile SOR yönteminin bu sistemde $x_0 \ne x^{*}$ başlangıcından ne yaptığını anlatın ve bunu @prop:itm-kahan-bound ile ilişkilendirin.
:::

::: exercise exr:itm-descent-identity {level=2}
$A$ simetrik pozitif tanımlı olsun.

1. En dik iniş yönteminin $x^{*}$'a ancak ve ancak başlangıç hatası $e_0$, $A$'nın bir özvektörü ise tek bir adımda ulaştığını gösterin.
2. $c > 0$ olmak üzere $A = cI$ için her başlangıcın $x^{*}$'a tek bir adımda ulaştığını ve diğer her $A$ için bazı başlangıçların ulaşmadığını gösterin.
3. $A = \operatorname{diag}(1, 4)$ ve $b = 0$ için en dik iniş yönteminin hiç bitmediği bir başlangıç bulun.
:::

::: exercise exr:itm-jacobi-digits {level=2}
$h = \frac{1}{100}$ olan model problemi ele alın, yani $n = 99^{2} = 9801$.

1. @eq:itm-steps ve @prop:itm-model-rates kullanarak Jacobi, Gauss-Seidel ve en iyi SOR yöntemlerinin altı basamak için adım sayılarını kestirin.
2. $\varepsilon = 10^{-6}$ ile @eq:itm-cg-steps bağıntısından eşlenik gradyan yönteminin adım sayısını kestirin.
3. Adım başına $6n$, $6n$, $8n$ ve $16n$ flop maliyetiyle dört yöntemin toplam işini karşılaştırın.
:::

::: exercise exr:itm-cg-monotone {level=2}
1. @thm:nla-cg-optimal kullanarak eşlenik gradyan yönteminin hatanın A-normunu hiçbir zaman artırmadığını gösterin.
2. $A = \operatorname{diag}(1, 100)$ ve $b = (1, 0.1)^{\mathsf T}$ olsun. $x_0 = 0$ noktasından eşlenik gradyan yönteminin bir adımını yapın. $\lVert r_1 \rVert_2 / \lVert r_0 \rVert_2$ ve $\lVert e_1 \rVert_A / \lVert e_0 \rVert_A$ değerlerini hesaplayın.
3. Madde 2, artık üzerinden yapılan bir durdurma testi için ne anlama gelir?
:::

::: exercise exr:itm-gs-dominant {level=3}
$A$ satırlara göre kesin olarak köşegen baskın olsun ve $\gamma = \lVert G_J \rVert_\infty < 1$ olsun.

1. $\lVert x \rVert_\infty = 1$ olmak üzere $y = G_{GS} x$ olsun. $y_i$ için denklemi, $b = 0$ alarak @eq:itm-gauss-seidel biçiminde yazın.
2. $i$ üzerinden tümevarımla $\lvert y_i \rvert \le \gamma$ olduğunu gösterin.
3. $\lVert G_{GS} \rVert_\infty \le \lVert G_J \rVert_\infty$ olduğu ve Gauss-Seidel yönteminin yakınsadığı sonucuna varın.
:::

::: exercise exr:itm-sor-2x2 {level=3}
$0 < a < 1$ olmak üzere $A = \begin{pmatrix} 1 & -a \\ -a & 1 \end{pmatrix}$ olsun.

1. $G_\omega$'nın $\lambda$ özdeğerlerinin $(\lambda + \omega - 1)^{2} = \lambda \omega^{2} a^{2}$ bağıntısını sağladığını doğrudan gösterin.
2. $\omega_{\mathrm{opt}}$ ve $\rho(G_{\omega_{\mathrm{opt}}})$ değerlerini $a$'nın fonksiyonları olarak bulun.
3. $a = 0.99$ için Jacobi, Gauss-Seidel ve en iyi SOR yöntemlerinin $\rho$ değerlerini ve her birinin sekiz basamak için gereken adım sayılarını karşılaştırın.
:::

::: exercise exr:itm-cg-cluster {level=3}
$A$ simetrik pozitif tanımlı olsun ve tüm özdeğerleri $[a, b]$ içinde olsun, yalnızca $\mu_1, \dots, \mu_r > b$ olan $r$ özdeğer hariç.

1. $k \ge r$ için eşlenik gradyan yönteminin hatasının şu eşitsizliği sağladığını gösterin:
$$ \lVert e_k \rVert_A \le 2 \left( \frac{\sqrt{b/a} - 1}{\sqrt{b/a} + 1} \right)^{k - r} \lVert e_0 \rVert_A . $$
2. Bunu @fig:itm-clusters içindeki kümelenmiş matrise uygulayın. Sınır, sekiz basamak için kaç adım vaat eder?
3. Bir aykırı değer $\mu$, $a$'nın altında ve 0'a yakın olduğunda bu akıl yürütme neden çok daha kötü bir sınır verir?
:::

::: exercise exr:itm-laplacian-kronecker {level=3}
$B$ ($p \times p$) ve $C$ ($q \times q$) matrislerinin Kronecker çarpımı, $b_{ij} C$ bloklarından oluşan $pq \times pq$ boyutlu $B \otimes C$ matrisidir.

1. Satır satır sıralamada $A_2 = I \otimes A_1 + A_1 \otimes I$ olduğunu gösterin. Burada $I$, $m$ mertebeli birim matristir.
2. $(B \otimes C)(v \otimes w) = (Bv) \otimes (Cw)$ olduğunu gösterin ve bunu kullanarak @prop:itm-laplacian-eigen önermesindeki madde 2'yi türetin.
3. Üç boyutlu ayrık Laplasyeni aynı biçimde yazın ve özdeğerlerini ile koşul sayısını bulun.
:::

::: exercise exr:itm-young {level=4 source=young1954}
Young'ın tutarlı sıralı matrisler üzerine makalesini okuyun. A özelliğinin ve tutarlı sıralamanın tanımını yazın ve $(\lambda + \omega - 1)^{2} = \lambda \omega^{2} \mu^{2}$ bağıntısını bu genellikte ispatlayın. Sonra @prop:itm-optimal-omega ispatını tamamlayın: büyük gerçek kökün $\omega_{\mathrm{opt}}$'un altında $\omega$ ile azaldığını gösterin. Sonucunuzu @fig:itm-sor-omega eğrisiyle karşılaştırarak kontrol edin.
:::

::: exercise exr:itm-hestenes {level=4 source=hestenes1952}
Hestenes ve Stiefel'in makalesini okuyun. Yöntemi yinelemeli bir yöntem olarak nerede tartıştıklarını ve yuvarlama hataları ile artık normunun davranışı hakkında ne söylediklerini bulun. Önerilerini @pit:itm-cg-rounding ve @pit:itm-cg-stopping ile karşılaştırın.
:::

::: exercise exr:itm-counts {level=2 compute=true}
Bu bölümün Go paketini kullanarak, $b$ birlerden oluşan vektör olacak biçimde model problemi $10^{-8}$ bağıl artığına kadar çözün.

1. $m = 16, 32$ ve $64$ için Jacobi, Gauss-Seidel, $\omega_{\mathrm{opt}}$ ile SOR ve eşlenik gradyan yöntemlerinin adım sayılarını kaydedin ve onları @eq:itm-steps ve @eq:itm-cg-steps tahminleriyle karşılaştırın.
2. $m = 32$ ve $64$ için SOR yöntemini $\omega_{\mathrm{opt}} - 0.05$ ve $\omega_{\mathrm{opt}} + 0.05$ ile çalıştırın. Hangi hata daha pahalıya mal olur ve neden?
3. Her yöntemin adım sayısını $c\,h^{-\alpha}$ biçimine uydurun ve $\alpha$ değerini verin.
:::

## Konuşalım

- Bir meslektaşınız şöyle der: “Yinelemeli yöntemler yeterli belleği karşılayamayanlar içindir. 1 terabayt belleğim olsa her zaman Cholesky kullanırım.” Bu hangi problemler için doğru, hangileri için yanlıştır?
- Jacobi yöntemi tek işlemcide Gauss-Seidel yönteminden daha yavaştır ama her adımı bütün işlemcilerde aynı anda çalışabilir. $10^{4}$ işlemcili bir makinede iki yöntemi nasıl karşılaştırırsınız?
- Eşlenik gradyan yöntemi 1952'de doğrudan bir yöntem olarak yayımlandı ve yirmi yıl boyunca göz ardı edildi. Onu standart bir yöntem yapan ne değişti? Yeni algoritmaları değerlendirmek için bunda bir ders var mı?
- Küçük proje: $f = 1$ ile model problemi eşlenik gradyan yöntemiyle üç ön koşullandırıcıyla çözen bir Go programı yazın: ön koşullandırıcısız, IC(0) ve simetrik Gauss-Seidel (bir ileri ve bir geri tarama). $m = 32, 64, 128, 256$ için adım sayılarını ve süreyi karşılaştırın.
