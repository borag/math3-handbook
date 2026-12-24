---
title: Homotopi küreleri grubu
source: content/G9-differential-topology/10-exotic-spheres/06-exot-group.md
source_hash: "e28d380e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kaç egzotik küre vardır? Bir listenin yapısı yoktur. Ama iki kürenin bir bağlantılı toplamı vardır ve bu toplam yine bir küredir. Kervaire ve Milnor, bunun aynı boyuttaki bütün homotopi kürelerinin kümesini bir grup yaptığını gördü [@kervairemilnor1963].

Bir bağlantılı toplam yönlendirmelere bağlıdır. Bu yüzden artık bütün homotopi küreleri yönlendirilmiştir ve $-\Sigma$, öbür yönlendirmesiyle $\Sigma$'dır. $\Sigma$'dan $\Sigma'$'ya bir *yönlendirilmiş h-kobordizm*, $\partial W = \Sigma' - \Sigma$ olan yönlendirilmiş bir $W$ [[h-cobordism|h-kobordizm]]idir.

::: definition def:exot-theta ($\Theta_n$ grubu) {lean="none: Mathlib has no cobordism relation and no connected sum"}
$n \geq 3$ olsun. $\Theta_n$, $n$ boyutlu bütün yönlendirilmiş homotopi kürelerinin yönlendirilmiş h-kobordizm farkıyla kümesidir. Bağlantılı toplamla birlikte bu kümeye $n$ boyutlu **homotopi küreleri grubu** (group of homotopy spheres) denir.
:::

::: theorem thm:exot-group (Kervaire ve Milnor) {lean="none: Mathlib has no cobordism relation and no connected sum"}
$n \geq 3$ olsun.

1. $[\Sigma] + [\Sigma'] = [\Sigma \# \Sigma']$ işlemi $\Theta_n$ üzerinde iyi tanımlıdır. Bu işlem $\Theta_n$'yi, etkisiz elemanı $[S^n]$ olan değişmeli bir grup yapar ve $-[\Sigma] = [-\Sigma]$ olur.
2. $[\Sigma] = 0$ eşitliği ancak ve ancak $\Sigma$, bir noktanın homolojisine sahip, kompakt ve basit bağlantılı bir manifoldun sınırı ise doğrudur.
3. $n \geq 5$ için iki yönlendirilmiş homotopi küresinin sınıfı ancak ve ancak aralarında yön koruyan bir difeomorfizma varsa aynıdır. $n \geq 5$ için $[\Sigma]$ sınıfı ancak ve ancak $\Sigma$, $S^n$'ye difeomorf ise $0$'dır.
:::

İspat bu kısmın büyük bölümünü kaplar. Adımlar şunlardır: bağıntı, kobordizmlerin toplamı, kurallar ve ters.

## İki kobordizmin toplamı

*Homotopi kürelerinin bağlantılı toplamları homotopi küreleridir.* $\Sigma \# \Sigma'$ toplamının her iki parçası @exr:hcob-minus-disc gereğince basit bağlantılıdır ve bu parçalar $S^{n-1}$'de buluşur. Bu yüzden $\Sigma \# \Sigma'$ basit bağlantılıdır. @prop:tubn-sum-homology gereğince $S^n$'nin kohomolojisine, dualite gereğince de $S^n$'nin homolojisine sahiptir.

*Bağıntı bir denklik bağıntısıdır.* $[0, 1] \times \Sigma$ silindiri $\Sigma \sim \Sigma$ olduğunu gösterir. $W$, $\Sigma$'dan $\Sigma'$'ya gidiyorsa $-W$, $\Sigma'$'dan $\Sigma$'ya gider. $W$, $\Sigma$'dan $\Sigma'$'ya ve $W'$, $\Sigma'$'dan $\Sigma''$'ya gitsin. O hâlde $W \cup_{\Sigma'} W'$, van Kampen teoremi gereğince basit bağlantılıdır. Eksizyon gereğince $H_*(W \cup W', W) \cong H_*(W', \Sigma') = 0$ olur, ayrıca $H_*(W, \Sigma) = 0$'dır. Bu yüzden $H_*(W \cup W', \Sigma) = 0$ olur ve @prop:hcob-homology-form birleşimin bir h-kobordizm olduğunu gösterir.

::: lemma lem:exot-sum-cobordism (Bir h-kobordizm artı bir küre) {lean="none: Mathlib has no cobordism relation and no connected sum"}
$n \geq 3$ olsun, $W$, $\Sigma_0$'dan $\Sigma_1$'e yönlendirilmiş bir h-kobordizm olsun ve $\Sigma'$ yönlendirilmiş bir homotopi küresi olsun. Bütün kürelerin boyutu $n$'dir. O hâlde $\Sigma_0 \# \Sigma'$'dan $\Sigma_1 \# \Sigma'$'ya yönlendirilmiş bir h-kobordizm vardır.
:::

::: proof
*Plan.* Bir bağlantılı toplam bir diski çıkarır ve yerine $\Sigma'$'nın geri kalanını yapıştırır. Bunu bütün $t \in [0, 1]$ zamanları için birlikte, $W$'nin içinden geçen bir yay boyunca yaparız.

*Tüp.* $W$ bağlantılıdır ve boyutu $n + 1 \geq 4$'tür. Bu yüzden $\Sigma_0$'ın bir noktasından $\Sigma_1$'in bir noktasına giden, uçlarında sınıra dik olan ve bunun dışında içte kalan pürüzsüz gömülü bir $c \colon [0, 1] \to W$ yayı vardır. Çünkü her iki ucun yakalarında düz olan bir yol alabiliriz ve en az $3$ boyutta genel konumdaki bir yolun çift noktası yoktur. Bir yayın normal demeti aşikârdır. Bu yüzden yayın çevresindeki bir tüp şu gömmedir:
$$ A \colon D^n \times [0, 1] \to W , \qquad A(\mathbf{0}, t) = c(t) , \qquad A(D^n \times i) \subset \Sigma_i \ \text{ şu değerler için: } i = 0, 1 . $$ {#eq:exot-tube}
$A$'yı öyle seçin ki $t$'nin yönü ve ardından $D^n$'nin pozitif bir çatısı, $W$'de pozitif olsun. $\partial W = \Sigma_1 - \Sigma_0$ olduğundan, o zaman $A(\cdot, 0)$ ve $A(\cdot, 1)$ dönüşümlerinin her ikisi de yönü korur.

*Yapıştırma.* $g \colon D^n \to \Sigma'$ yön değiştiren bir gömme olsun. $V$, $X = W \setminus c([0, 1])$ ile $Y = (\Sigma' \setminus g(\mathbf{0})) \times [0, 1]$ uzaylarının şu kuralla yapıştırılmış birleşimi olsun:
$$ A(\rho u, t) \sim \bigl( g((1 - \rho)u), \, t \bigr) , \qquad 0 < \rho < 1 , \ u \in S^{n-1} . $$ {#eq:exot-sum-gluing}
$Y$'yi de önce $t$'nin yönü, ardından $\Sigma'$'nın yönlendirmesi gelecek şekilde yönlendirin. Açık kümeleri bir difeomorfizmayla yapıştırıyoruz, bu yüzden köşe yoktur. Bu difeomorfizma yönü korur, çünkü hem $g$ hem $\rho \mapsto 1 - \rho$ yönü değiştirir. $V$ iki kompakt parçanın birleşimidir: birincisinde $\rho \geq \frac12$, ikincisinde $\rho \leq \frac12$ olur ve parçalar $\rho = \frac12$ olan yerde buluşur. Bu yüzden $V$ kompakt bir Hausdorff uzayıdır. $t = 0$ ve $t = 1$ için @cor:tubn-cut gereğince iki ucun $V_0 = \Sigma_0 \# \Sigma'$ ve $V_1 = \Sigma_1 \# \Sigma'$ olduğunu görürüz. Dolayısıyla $\partial V = V_1 - V_0$ olur. @fig:exot-sum-tube parçaları gösterir.

*$V$ basit bağlantılıdır.* Yayın koboyutu $n \geq 3$'tür. Bu yüzden $X$'in içi @prop:trnv-complement içindeki madde 2 gereğince basit bağlantılıdır ve bir yaka yardımıyla $X$ de öyledir. $Y$, @exr:hcob-minus-disc gereğince basit bağlantılıdır. $Z = X \cap Y$ kümesi $S^{n-1} \times (0, 1) \times [0, 1]$'dir ve bu küme yol bağlantılıdır. @thm:svk-van-kampen gereğince $V$ basit bağlantılıdır.

*Homoloji.* $X$, $Y$, $Z$'nin $t = 0$ olan parçaları, yani $V_0$ içindeki parçaları için $X_0$, $Y_0$, $Z_0$ yazarız. $Y_0 \to Y$ ve $Z_0 \to Z$ içermeleri homotopi denklikleridir. İki çift Mayer-Vietoris dizisini karşılaştırırız.

Birincisi, $W$, $X$ ile açık tüpün birleşimidir ve kesişimleri $Z$'dir. Aynı şekilde $\Sigma_0$, $X_0$ ile açık bir diskin birleşimidir ve kesişimleri $Z_0$'dır. İçerme, $\Sigma_0 \to W$ için, disk ile tüp için ve $Z_0 \to Z$ için izomorfizmalar verir. Beş lemması gereğince $H_*(X_0) \cong H_*(X)$ izomorfizmalarını da verir.

İkincisi, $V = X \cup Y$ ve $V_0 = X_0 \cup Y_0$ olur, kesişimler de $Z$ ve $Z_0$'dır. Artık $X$, $Y$ ve $Z$ için izomorfizmaları biliyoruz. Beş lemması gereğince $H_*(V_0) \cong H_*(V)$ olur. Bu yüzden $H_*(V, V_0) = 0$ olur ve $V$, @prop:hcob-homology-form gereğince bir h-kobordizmdir.
:::

## Kurallar ve ters

::: proof of="thm:exot-group"
*Toplam iyi tanımlıdır.* $\Sigma_0 \sim \Sigma_1$ ve $\Sigma'_0 \sim \Sigma'_1$ olsun. @lem:exot-sum-cobordism ve @thm:tubn-connected-sum içindeki madde 2 gereğince şu geçerlidir:
$$ \Sigma_0 \# \Sigma'_0 \sim \Sigma_1 \# \Sigma'_0 \cong \Sigma'_0 \# \Sigma_1 \sim \Sigma'_1 \# \Sigma_1 \cong \Sigma_1 \# \Sigma'_1 . $$ {#eq:exot-sum-defined}
Burada yön koruyan bir $\alpha \colon \Sigma \to \Sigma'$ difeomorfizması bir h-kobordizm verir: $1 \times \Sigma$ ucunu $\alpha$ ile $\Sigma'$'ya özdeşlediğimiz $[0, 1] \times \Sigma$ silindiri.

*Kurallar.* @thm:tubn-connected-sum gereğince toplam değişmeli ve birleşmelidir, ayrıca $\Sigma \# S^n \cong \Sigma$ olur.

*Madde 2.* $\Sigma = \partial P$ olsun; burada $P$ kompakt ve basit bağlantılıdır ve bir noktanın homolojisine sahiptir. $P$'nin içinden küçük bir $D$ diskinin içini çıkarın. Geri kalan $V$, @prop:trnv-complement gereğince basit bağlantılıdır, çünkü bir noktanın koboyutu $n + 1 \geq 3$'tür. Eksizyon gereğince $H_*(V, \partial D) \cong H_*(P, D) = 0$ olur. $P$'yi $\partial V = \Sigma - \partial D$ olacak şekilde yönlendiririz. Bu yüzden $V$, $S^n$'den $\Sigma$'ya bir h-kobordizmdir ve $[\Sigma] = 0$ olur. Tersine, $V$, $S^n$'den $\Sigma$'ya bir h-kobordizm olsun. O hâlde $P = D^{n+1} \cup V$ basit bağlantılıdır ve $H_*(P, D^{n+1}) \cong H_*(V, S^n) = 0$ olur.

*Ters.* $f \colon D^n \to \Sigma$ yön koruyan bir gömme olsun ve $\Sigma^\circ = \Sigma \setminus f(\operatorname{int} D^n)$ olsun. $P$, @prop:tubn-corners içindeki gibi köşeleri pürüzsüzleştirilmiş $\Sigma^\circ \times [0, 1]$ çarpımı olsun. Sınırı, $\Sigma^\circ$'nin iki kopyasından ve bunların arasındaki $\partial\Sigma^\circ \times [0, 1]$ şeridinden oluşur. Şerit bir yakadır. Bu yüzden @cor:tubn-cut gereğince $\partial P$, $\Sigma^\circ$'nin [[double-of-manifold|çiftlenmişi]]dir. İki kopyadan birinin yönlendirmesi öbür yönlendirmedir.

Aynı çiftlenmiş manifold $\Sigma \# (-\Sigma)$'dır: $-\Sigma$ içine bir gömme olarak $f$ dönüşümü yönü değiştirir, bu yüzden @eq:tubn-connected-sum içinde $g = f$ alabiliriz ve $g \circ f^{-1}$ yapıştırma dönüşümü özdeşliktir. @exr:hcob-minus-disc gereğince $\Sigma^\circ$ basit bağlantılıdır ve bir noktanın homolojisine sahiptir, $P$ de öyledir. Madde 2 gereğince $[\Sigma \# (-\Sigma)] = 0$ olur.

*Madde 3.* Bu, @cor:hcob-diffeomorphic içindeki madde 2'dir. $\Sigma$ ile $S^n$ arasında yön değiştiren bir difeomorfizma, $S^n$'nin bir yansımasından sonra yön koruyan bir difeomorfizma olur.
:::

::: figure fig:exot-sum-tube {fig=g9-exot-sum-tube width=1.0}
@lem:exot-sum-cobordism için verilen ispat; kürelerin bir boyutu çizilmiştir. (a) $c$ yayı ve $A$ tüpü ile $W$ h-kobordizmi. (b) Bir diski çıkarılmış $\Sigma'$'nın $[0, 1]$ ile çarpımı. (c) Sonuçta elde edilen $V$, $\Sigma_0 \# \Sigma'$'dan $\Sigma_1 \# \Sigma'$'ya gider.
:::

*Boyut 7.* @sec:exot-invariant kısmında söylediğimiz gibi $\Omega_7 = 0$ olduğundan, $\ell$ sayısı her yönlendirilmiş homotopi 7-küresi için tanımlıdır. @cor:hcob-diffeomorphic gereğince bunlardan aynı sınıfta olan ikisi yön koruyan bir dönüşümle difeomorftur, bu yüzden $\ell$ sayıları aynıdır. @thm:exot-milnor-invariant gereğince $\ell$ bir $\Theta_7 \to \mathbb{Z}/7$ homomorfizmasıdır. $h + j = 1$ olan $[M_{h,j}]$ elemanları ve $[\Sigma_E]$, $\Theta_7$'nin içindedir.

*Küçük boyutlar.* $n = 2$ için her homotopi küresi @thm:hndl-surfaces gereğince $S^2$'dir. $n = 3$ için her biri, Perelman'ın teoremi gereğince $S^3$'tür [@perelman2002]. Bu yüzden $\Theta_3 = 0$ olur. $n = 4$ için Kervaire ve Milnor $\Theta_4 = 0$ olduğunu ispatladı [@kervairemilnor1963]. Bu, her homotopi 4-küresinin $S^4$'e h-kobordant olduğunu söyler. $S^4$'e difeomorf olduğunu söylemez, çünkü h-kobordizm teoremi $\dim W \geq 6$ koşulunu gerektirir.

## Burulmuş küreler

Smale'in teoremi gereğince bir homotopi küresi iki diskten oluşur. Bu yüzden bütün bilgi yapıştırma dönüşümündedir.

::: definition def:exot-twisted-sphere (Burulmuş küre) {lean="none: Mathlib has no gluing of manifolds with boundary"}
$\varphi$, $S^{n-1}$'in yön koruyan bir difeomorfizması olsun, $n \geq 2$. Şu yönlendirilmiş kapalı manifolda
$$ \Sigma_\varphi = D^n \cup_\varphi (-D^n) $$ {#eq:exot-twisted}
$\varphi$'nin **burulmuş küre**si (twisted sphere) denir. Birinci diskin sınırındaki bir $x$ noktası, ikinci diskin $\varphi(x)$ noktasıyla özdeşlenir.
:::

$-D^n$'nin sınırı $-S^{n-1}$'dir. Bu yüzden $\varphi$ sınır yönlendirmelerini değiştirir ve @prop:tubn-gluing içindeki madde 4 gereğince iki diskin yönlendirmeleri birbirine uyar.

::: proposition prop:exot-twisted (Burulmuş küreler) {lean="none: Mathlib has no gluing of manifolds with boundary"}
1. $\Sigma_\varphi$, $S^n$'ye homeomorftur.
2. Yön koruyan bir $\Sigma_\varphi \to S^n$ difeomorfizması ancak ve ancak $\varphi$, $D^n$'nin bir difeomorfizmasına genişliyorsa vardır.
3. $n \geq 6$ olsun. $n$ boyutlu her yönlendirilmiş $\Sigma$ homotopi küresi için bir $\varphi$ ve yön koruyan bir $\Sigma \cong \Sigma_\varphi$ difeomorfizması vardır.
:::

::: proof
*Madde 1.* Bu, @eq:hcob-cone eşitliğidir.

*Madde 2.* $\Phi$, $D^n$'nin $\varphi$'yi genişleten bir difeomorfizması olsun. $\varphi$ yönü koruduğu için $\Phi$ de korur. Birinci disk üzerindeki özdeşlik ile ikinci disk üzerindeki $\Phi^{-1}$ birbirine uyar ve @prop:tubn-isotopic-gluing içindeki madde 2, $\Sigma_\varphi$'den $\Sigma_{\mathrm{id}} = S^n$'ye bir difeomorfizma verir.

Tersine, $F \colon \Sigma_\varphi \to S^n = D^n \cup_{\mathrm{id}} (-D^n)$ yön koruyan bir difeomorfizma olsun. $F$'nin birinci diske kısıtlaması ile $S^n$'nin birinci diskinin içermesi, yön koruyan iki $D^n \to S^n$ gömmesidir. @thm:tubn-disc gereğince $S^n$'nin bir difeomorfizması birini öbürüne götürür. $F$'yi bununla bileştiririz. Bu yüzden $F$'nin birinci diskten birinci diske özdeşlik olduğunu varsayabiliriz. O zaman $F$, ikinci diski ikinci diske $D^n$'nin bir $\beta$ difeomorfizmasıyla götürür. $x \in S^{n-1}$ birinci sınırın bir noktası olsun. Bu nokta $\Sigma_\varphi$ içinde ikinci diskin $\varphi(x)$ noktasıdır, $S^n$ içinde ise ikinci diskin $x$ noktasıdır. Bu yüzden $\beta(\varphi(x)) = x$ olur ve $\beta^{-1}$, $\varphi$'yi genişletir.

*Madde 3.* $f \colon D^n \to \Sigma$ yön koruyan bir gömme olsun. @thm:hcob-poincare içindeki madde 1 gereğince $D^n$'den $\Sigma \setminus f(\operatorname{int} D^n)$ üzerine bir $g$ difeomorfizması vardır. $g$ yönü koruyorsa onu $D^n$'nin bir yansımasıyla bileştirin. Böylece $g$ yönü değiştirir. $S^{n-1}$ üzerinde $\varphi = g^{-1} \circ f$ olsun. @cor:tubn-cut gereğince $\Sigma$, yapıştırma dönüşümü $\varphi$ olan iki diskin birleşimidir ve ikinci diskin yönlendirmesi $-D^n$'ninkidir.
:::

@fig:exot-twisted madde 2'nin iki yanını gösterir. Madde 3, $n = 5$ için de doğrudur, çünkü @sec:hcob-spheres kısmında söylediğimiz gibi her homotopi 5-küresi $S^5$'e difeomorftur.

::: figure fig:exot-twisted {fig=g9-exot-twisted width=1.0}
Bir burulmuş küre. (a) İki disk ve sınırları arasında bir $\varphi$ difeomorfizması. (b) $\varphi$ diskin bir $\Phi$ difeomorfizmasına genişliyorsa, $\Phi^{-1}$ ikinci diskteki burulmayı giderir. (c) Merkezden çıkan ışınlar her zaman bir genişleme verir. Bu genişleme bir homeomorfizmadır, ama genel olarak merkezde türevi yoktur.
:::

::: corollary cor:exot-diffeomorphism-s6 ($S^6$'nın bir difeomorfizması) {lean="none: it needs an exotic sphere, and Mathlib has none"}
$S^6$'nın, yönü koruyan ve $D^7$'nin bir difeomorfizmasına genişlemeyen bir difeomorfizması vardır.
:::

::: proof
@prop:exot-twisted içindeki madde 3 gereğince, $S^6$'nın bir $\varphi$ difeomorfizması için $M_{2,-1} \cong \Sigma_\varphi$ olur. $\varphi$, $D^7$'ye genişleseydi $M_{2,-1}$, $S^7$'ye difeomorf olurdu. Bu, @thm:exot-seven-spheres ile çelişir.
:::

@exr:hcob-linear-gluing içindeki madde 3 gereğince böyle bir $\varphi$ özdeşliğe izotop da değildir. Demek ki $n$ boyutlu egzotik küreler bize $S^{n-1}$'in difeomorfizmaları hakkında bilgi verir. @exr:exot-mapping-class bir adım daha ileri gider.

::: check chk:exot-group
1. $\Sigma$, kendisine yön değiştiren bir difeomorfizması olan, $7$ boyutlu yönlendirilmiş bir homotopi küresi olsun. $[\Sigma] \in \Theta_7$ için ne sonuç çıkar?
2. @lem:exot-sum-cobordism için verilen ispat $n \geq 3$ koşulunu nerede kullanır?
3. $[M_{2,-1}] + [M_{4,-3}]$ için sayının $\ell = 0$ olduğunu gösterin. Bundan toplamın $S^7$ olduğu sonucu çıkar mı?
4. $\varphi$ ve $\psi$, $S^{n-1}$'in yön koruyan difeomorfizmaları olsun ve $\psi$, $D^n$'ye genişlesin. $\Sigma_{\varphi\psi} \cong \Sigma_\varphi$ olduğunu gösterin.
:::
