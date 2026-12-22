---
title: Alıştırmalar
source: content/N10-dynamical-systems/08-symbolic-dynamics/exercises.md
source_hash: "8057df7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:symb-distance {level=1}
$\Sigma_2$ içinde $s = \overline{01}$, $t = \overline{0}$ ve $r = 0\overline{1}$ olsun.

1. @eq:symb-metric ile $d(s, t)$, $d(t, r)$ ve $d(s, r)$ değerlerini hesaplayın ve üç nokta için üçgen eşitsizliğini kontrol edin.
2. $r \in [s_0 \ldots s_{n-1}]$ olacak şekilde en büyük $n$ sayısını bulun ve $d(s, r)$ değerini @prop:symb-cylinders içindeki sınırlarla karşılaştırın.
3. $\beta \colon \Sigma_4 \to \Sigma_2$ dönüşümü her $j$ sembolünü iki ikili basamağıyla yazsın, yani $\beta(2\,0\,3\ldots) = 10\,00\,11\ldots$ olsun. $\beta$ dönüşümünün bir homeomorfizma olduğunu gösterin.
:::

::: exercise exr:symb-period-three {level=1}
1. $\sigma^3(s) = s$ koşulunu sağlayan sekiz $s \in \Sigma_2$ noktasını sıralayın ve onları $\sigma$ yörüngelerine ayırın.
2. @sec:symb-markov içindeki $\pi(s) = \sum_k s_k 2^{-(k+1)} \bmod 1$ dönüşümüyle bu noktaların çember üzerinde verdiği noktaları bulun ve bunları @prop:orb-doubling-periodic içindeki ikiye katlama dönüşümünün periyodu $3$ olan noktalarıyla karşılaştırın. Neden yalnızca yedi nokta var?
3. $\Sigma_3$ kaydırmasının asal periyodu $3$ olan kaç noktası vardır ve bu noktalar kaç yörünge oluşturur?
:::

::: exercise exr:symb-golden-trace {level=1}
$A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ matrisi altın oran kaydırmasının matrisi olsun.

1. $A^2$, $A^4$ ve $A^5$ matrislerini hesaplayın ve $\operatorname{tr} A^5 = 11$ olduğunu gösterin.
2. Altın oran kaydırmasının $\sigma^5(s) = s$ koşulunu sağlayan $11$ noktasını, içinde (sondan başa geçişte de) $11$ görünmeyen, uzunluğu $5$ olan kelimelerin tekrarları olarak sıralayın.
3. $\operatorname{tr} A^n = \varphi^n + (-1/\varphi)^n$ olduğunu gösterin ve $n = 5$ için değeri kontrol edin.
:::

::: exercise exr:symb-prime-six {level=2}
1. @eq:orb-divisor-sum ve @thm:symb-shift ile $\Sigma_2$ kaydırmasının asal periyodu $6$ olan noktalarının sayısını ve bunların yörünge sayısını bulun.
2. Aynısını altın oran kaydırması için @thm:symb-trace ile yapın.
3. $\Sigma_2$ içinde asal periyodu $n$ olan yörüngelerin sayısının, $\mu_M$ Möbius fonksiyonu olmak üzere, $\frac1n \sum_{d \mid n} \mu_M(n/d) 2^d$ olduğunu gösterin. Bunun, daha kısa bir kelimenin tekrarı olmayan, uzunluğu $n$ olan ikili kolyelerin sayısı olduğunu gösterin.
:::

::: exercise exr:symb-not-mixing {level=2}
Şu matrisi alın:
$$ A = \begin{bmatrix} 0 & 1 & 1 \\ 1 & 0 & 0 \\ 1 & 0 & 0 \end{bmatrix} . $$

1. $A$ matrisinin çizgesini çizin ve $A$ matrisinin indirgenemez olduğunu ama ilkel olmadığını gösterin.
2. $n$ tek sayıyken $\operatorname{tr} A^n = 0$ ve $n$ çift sayıyken $\operatorname{tr} A^n = 2^{n/2 + 1}$ olduğunu gösterin.
3. Bütün tek $n$ sayıları için $\sigma^n(U) \cap V = \emptyset$ olacak şekilde $U$ ve $V$ açık kümelerini bularak $\Sigma_A$ kaydırmasının topolojik geçişli olduğunu ama topolojik karıştırıcı olmadığını gösterin.
4. $\sigma^2$ dönüşümünün $\Sigma_A \cap [0]$ kümesini kendi içine gönderdiğini ve orada iki sembollü tam kaydırmaya eşlenik olduğunu gösterin.
:::

::: exercise exr:symb-golden-entropy {level=2}
1. Altın oran kaydırmasındaki uzunluğu $n$ olan kelimelerin sayısının, son sembole bakarak, $W_{n+2} = W_{n+1} + W_n$ eşitliğini sağladığını gösterin ve $W_n = F_{n+2}$ olduğunu çıkarın.
2. Binet formülüyle, @thm:symb-growth teoreminin söylediği gibi $\frac1n \log W_n \to \log \varphi = 0.4812$ olduğunu gösterin.
3. $X$, her $1$ sembolünün ardından en az iki $0$ geldiği $\Sigma_2$ alt kaydırması olsun. $X$ kümesini uygun bir alfabe üzerinde $\Sigma_{A'}$ olarak yazın ve büyüme hızını bulun.
:::

::: exercise exr:symb-tent-third {level=2}
$x \le \frac12$ için $T_3(x) = 3x$ ve $x \ge \frac12$ için $T_3(x) = 3 - 3x$ olsun; bu eğimi $3$ olan çadır dönüşümüdür. $I_0 = [0, \frac13]$ ve $I_1 = [\frac23, 1]$ olsun.

1. Yörüngeleri $[0, 1]$ içinde kalan noktaların $\Lambda$ kümesinin Cantor kümesi $C$ olduğunu gösterin.
2. $I_0$ ve $I_1$ aralıklarının sembolleriyle $\frac13$, $\frac14$ ve $\frac34$ noktalarının $T_3$ altındaki güzergâhlarını bulun.
3. Güzergâhın, $C$ üzerindeki $T_3$ dönüşümünden $\Sigma_2$ üzerindeki kaydırmaya bir eşleniklik olduğunu gösterin ve güzergâhı $\overline{01}$ olan noktayı bulun.
:::

::: exercise exr:symb-tent-markov {level=2}
$T$ çadır dönüşümü olsun ve $0, \frac13, \frac12, \frac23, 1$ noktalarını kullanın.

1. Bu noktaların $T$ için dört aralıklı bir Markov bölüntüsü verdiğini gösterin ve geçiş matrisi $M$'yi bulun.
2. Aralıkların uzunluklarının $M$ matrisinin $2$ özdeğerine karşılık gelen bir özvektörünü oluşturduğunu gösterin.
3. $n = 1, 2, 3$ için $\operatorname{tr} M^n$ değerlerini hesaplayın ve $T^n(x) = x$ olan $2^n$ nokta ile karşılaştırın. Hangi periyodik noktaların birden fazla kodu vardır ve bu kodlar nelerdir?
:::

::: exercise exr:symb-invariants {level=2}
1. $h$, $\Sigma_A$ kaydırmasından $\Sigma_{A'}$ kaydırmasına bir eşleniklik olsun. $h$ dönüşümünün $\sigma^n(s) = s$ olan noktaları $\Sigma_{A'}$ içindeki bu tür noktaların üzerine gönderdiğini gösterin ve her $n$ için $\operatorname{tr} A^n = \operatorname{tr} A'^n$ olduğunu çıkarın.
2. İki sembollü tam kaydırmanın, altın oran kaydırmasının ve @eq:symb-matrix-b içindeki $B$ matrisinin kaydırmasının hiçbir ikisinin eşlenik olmadığını gösterin.
3. $\Sigma_A$ ve $\Sigma_{A^{\mathsf T}}$ kümelerinin periyodik nokta sayılarının aynı olduğunu gösterin. $R(s)_i = s_{-i}$ ile dizileri tersine çevirmenin, $A$ için iki yönlü kaydırmadan $A^{\mathsf T}$ için iki yönlü kaydırmanın tersine bir eşleniklik olduğunu gösterin.
:::

::: exercise exr:symb-zeta-golden {level=2}
1. Altın oran kaydırmasının zeta fonksiyonu olan $1/(1 - t - t^2)$ ifadesini $t^6$ terimine kadar açın ve katsayıları, @thm:symb-trace içindeki yörünge sayılarıyla @eq:symb-euler üzerinden kontrol edin.
2. $\zeta(t) = 1/(1 - t - t^2)$ için $\frac{d}{dt} \log \zeta(t)$ ifadesini hesaplayın ve $n \le 5$ için $\operatorname{tr} A^n$ değerlerini yeniden bulun.
3. Bir dönüşümün zeta fonksiyonu $1/(1 - 2t - t^2)$ olsun. Kaç sabit noktası ve asal periyodu $2$ olan kaç noktası vardır?
:::

::: exercise exr:symb-count-compute {level=2 compute=true}
`shift` paketinin `Words`, `Periodic`, `Search` ve `Zeta` fonksiyonlarını kullanın (@alg:symb-count).

1. @exr:symb-not-mixing içindeki matris ve şu matris için:
$$ C = \begin{bmatrix} 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 1 \\ 1 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{bmatrix} , $$
$n \le 12$ olmak üzere $W_n$ ve $N_n$ değerlerini kuvvetlerden hesaplayın ve `Search` ile kontrol edin.
2. $C$ matrisinin Perron kökünü $W_{n+1}/W_n$ oranından tahmin edin ve $\det(tI - C)$ polinomunun en büyük köküyle karşılaştırın.
3. `Zeta` ile $1/\det(I - tC)$ ifadesinin katsayılarını hesaplayın ve $t^8$ terimine kadar $\exp(\sum N_n t^n/n)$ ile kontrol edin.
:::

::: exercise exr:symb-lean {level=2 lean=true}
Lean içinde altın oran kaydırmasının matrisini `Matrix (Fin 2) (Fin 2) ℕ` tipinde `!![1, 1; 1, 0]` olarak tanımlayın. Beşinci kuvvetinin izinin, @exr:symb-golden-trace içindeki periyodu $5$ olan noktaların sayısı olan $11$ olduğunu ispatlayın. Kuvveti `pow_succ` ile açın, sonra elemanları `Matrix.trace_fin_two` ile birlikte `simp` taktiğine hesaplatın.
:::

::: exercise exr:symb-shift-proof {level=3}
@thm:symb-shift teoreminin 2. ve 5. maddelerini ispatlayın.

1. $n \ge 2$ için $\sigma$ dönüşümünün $[w_0 w_1 \ldots w_{n-1}]$ kümesini $[w_1 \ldots w_{n-1}]$ üzerine, $[w_0]$ kümesini de $\Sigma_N$ üzerine gönderdiğini ve her $s$ noktasının ters görüntülerinin tam olarak $0 \le j < N$ için $j s$ biçimindeki $N$ nokta olduğunu gösterin.
2. $\sigma$ dönüşümünün açık kümeleri açık kümelere gönderdiğini çıkarın.
3. $s \ne t$ olsun ve bu diziler ilk olarak $n$-inci yerde farklı olsun. $d(\sigma^n(s), \sigma^n(t)) \ge 1$ olduğunu gösterin.
4. İki yönlü kaydırmanın, bir $n \in \mathbb{Z}$ için $\sigma^n$ ile aynı özelliğe sahip olduğunu ve tek yönlü kaydırma için $1$ sabitinin daha büyük hiçbir sayıyla değiştirilemeyeceğini gösterin.
:::

::: exercise exr:symb-edge-shift {level=3}
$M$, elemanları $\{ 0, 1, 2, \ldots \}$ içinde olan $m \times m$ bir matris ve $G$ çizgesinin matrisi olsun; $G$ çizgesinde $i$'den $j$'ye $M_{ij}$ ayrıt vardır. Çizgenin ayrıt kaydırması, her ayrıtın bir sonrakinin başladığı yerde bittiği $e_0 e_1 \ldots$ ayrıt dizilerinin $X_G$ kümesidir.

1. $X_G = \Sigma_{A}$ olacak şekilde, ayrıtlarla indislenen, elemanları $0$ ve $1$ olan bir $A$ matrisi olduğunu gösterin ve $A_{ef} = 1$ olması için gereken koşulu söyleyin.
2. $X_G$ içinde $\sigma^n(s) = s$ olan noktaların sayısının $\operatorname{tr} M^n$ olduğunu ispatlayın; bu, @thm:symb-trace sonucunu genelleştirir.
3. $\det(I - tA) = \det(I - tM)$ olduğunu gösterin. (İpucu: ikisinin de zeta fonksiyonu $X_G$ kümesinin zeta fonksiyonudur.)
4. Bunu @sec:symb-markov içindeki kedi dönüşümünün $M = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ matrisine uygulayın: $5 \times 5$ boyutlu $A$ matrisini ve $\operatorname{tr} A^n$ değerini bulun.
:::

::: exercise exr:symb-transitive-proof {level=3}
$A$, her satırında ve her sütununda bir $1$ olan, elemanları $0$ ve $1$ olan bir matris olsun. @thm:symb-transitive teoremindeki karşıt yönleri ispatlayın.

1. Tek sembollü her $[i]$ silindirinin $\Sigma_A$ ile kesiştiğini gösterin.
2. $\Sigma_A$ kaydırmasının topolojik geçişli olduğunu varsayın. Tanımı $U = [i] \cap \Sigma_A$ ve $V = [j] \cap \Sigma_A$ kümelerine uygulayın ve $A$ matrisinin indirgenemez olduğunu çıkarın.
3. Kaydırmanın topolojik karıştırıcı olduğunu varsayın. Bütün $i, j$ için, her $n \ge n_{ij}$ olduğunda $(A^n)_{ij} > 0$ olacak şekilde bir $n_{ij}$ bulunduğunu gösterin ve $A$ matrisinin ilkel olduğunu çıkarın.
4. $A = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ olsun; bu matrisin bir $0$ satırı vardır. $\Sigma_A$ kümesini bulun ve $A$ indirgenemez olmadığı hâlde kaydırmasının topolojik karıştırıcı olduğunu gösterin. 1. ve 2. maddelerin hangi adımı bozulur?
:::

::: exercise exr:symb-logistic-proof {level=3}
$f(x) = 4.1\, x (1 - x)$ olsun. Burada $\mu < 2 + \sqrt5$ olduğundan @thm:symb-logistic ispatı olduğu gibi uygulanamaz.

1. $a$ ve $|f'(a)|$ değerlerini bulun ve $I_0 \cup I_1$ kümesinin bir kısmında $|f'| < 1$ olduğunu gösterin.
2. Bütün $x \in \Lambda_2$ için $|(f^2)'(x)| \ge 1.7$ olduğunu sayısal olarak kontrol edin. (İpucu: $(f^2)'(x) = f'(x) f'(f(x))$ ve $\Lambda_2$ kümesinin dört aralığı vardır.)
3. Uzunluğu $n$ olan $w$ kelimeleri için $I_w$ aralıklarının uzunluklarının, bir $C$ sabiti için en çok $C \cdot 1.7^{-n/2}$ olduğunu çıkarın.
4. @thm:symb-logistic ispatını $\mu = 4.1$ için tamamlayın.
:::

::: exercise exr:symb-morse-source {level=4 source=morse1938}
“Symbolic dynamics” makalesinde [@morse1938] Morse ve Hedlund, negatif eğrilikli bir yüzeyin jeodeziklerini sembol dizileriyle kodlar, sonra bu dizileri kendi başlarına inceler.

1. Bir geodeziğin nasıl bir sembol dizisine dönüştürüldüğünü ve kaydırmanın yerini neyin aldığını bulun.
2. Onların tekrarlayan dizi tanımını ve $0110\,1001\,1001\,0110\ldots$ biçimindeki Morse dizisine ilişkin tartışmalarını bulun. Bu dizinin yörünge kapanışının $\Sigma_2$ kümesinin tamamı olmadığını gösterin.
3. Bir yerden itibaren periyodik olmayan bir dizide görünen, uzunluğu $n$ olan blokların sayısına ilişkin teoremlerini bulun. Bunu sonlu tipte bir alt kaydırmanın $W_n$ sayılarıyla karşılaştırın.
:::

::: exercise exr:symb-bowen-source {level=4 source=bowen1970}
Bowen ve Lanford, sonlu tipte alt kaydırmaların zeta fonksiyonlarının rasyonel olduğunu ispatladı [@bowen1970].

1. @thm:symb-zeta ifadesinin onlardaki biçimini ve ele aldıkları kaydırma sınıfını bulun.
2. Bazı alt kaydırmaların rasyonel olmayan zeta fonksiyonlarına sahip olduğunu gösterirler. Bu argümanı bulun.
3. Sonlu tipte bir alt kaydırmanın $N_n$ sayılarının, @eq:symb-matrix-b içindeki $B$ matrisi için $N_n = N_{n-1} + N_{n-3}$ eşitliğinin sağlandığı gibi, sabit katsayılı doğrusal bir özyineleme sağladığını gösterin. $\zeta$ fonksiyonunun rasyonel olduğunu yeniden çıkarın.
:::
