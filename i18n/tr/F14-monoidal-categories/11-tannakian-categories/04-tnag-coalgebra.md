---
title: Bir lif funktörünün kocebiri
source: content/F14-monoidal-categories/11-tannakian-categories/04-tnag-coalgebra.md
source_hash: "0ea11971"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$N^2 = 0$ olan bir $N$ doğrusal dönüşümüyle birlikte sonlu boyutlu $V$ uzaylarının kategorisini alın. $\omega$, $N$'yi unutsun. Bu kategorinin arkasındaki cebiri, kategoriden ve $\omega$'dan bulabilir miyiz?

Bütün morfizmalarla değişmeli olan $\theta_V \colon V \to V$ doğrusal dönüşümlerinin ailelerini arayın. $N p = q$, $N q = 0$ olan $P = K^2$ nesnesinin özel bir vektörü vardır: her $V$ ve $v \in V$ için $p \mapsto v$ olan tam olarak bir $P \to V$ morfizması vardır. Demek ki $\theta$'yı $\theta_P(p) = \alpha p + \beta q$ belirler ve $\theta_V = \alpha + \beta N$ olur. Aileler $K[N]/(N^2)$ cebirini oluşturur. Bunun dual uzayı, tabanı $1, x$ olan bir $B$ kocebiridir; burada $1$ grup benzeri, $x$ ilkeldir. $B$'nin bir $\rho(v) = v \otimes 1 + N v \otimes x$ koetkisi, $N^2 = 0$ olan bir $N$ dönüşümüdür. Demek ki kategori, boyutu 2 olan bir kocebir üzerindeki komodüllerin kategorisidir.

Daha büyük bir kategori için hiçbir $P$ nesnesi tek başına yetmez ve kocebirlerin bir birleşimini alırız.

::: theorem thm:tnag-coalgebra (İki yandan tam ve sadık bir funktörün kocebiri)
$K$ herhangi bir cisim olsun. $\mathcal{C}$, nesnelerinin izomorfizma sınıfları bir küme oluşturan, $K$-doğrusal bir Abel kategorisi olsun. $\omega \colon \mathcal{C} \to \mathsf{Vect}_K$, değerleri sonlu boyutlu olan, iki yandan tam, sadık ve $K$-doğrusal bir funktör olsun. O zaman $K$ üzerinde bir $B$ kocebiri ve şu özellikleri olan $\rho_X \colon \omega(X) \to \omega(X) \otimes B$ doğal koetkileri vardır:

1. $X \mapsto (\omega(X), \rho_X)$ funktörü, $\mathcal{C}$'den sonlu boyutlu sağ $B$-komodüllerinin kategorisine bir denkliktir.
2. Her $V$ vektör uzayı için
$$ \operatorname{Hom}_K(B, V) \to \operatorname{Nat}(\omega, \omega \otimes V) , \qquad u \mapsto (1 \otimes u) \circ \rho , $$ {#eq:tnag-universal}
dönüşümü birebir örtendir.
:::

Burada $\omega \otimes V$, $X \mapsto \omega(X) \otimes V$ funktörüdür. Madde 2 gereğince $(B, \rho)$ ikilisi tek bir doğrusal izomorfizma farkıyla tektir. Bu, bir kocebir izomorfizmasıdır, çünkü $(\rho \otimes 1) \rho = (1 \otimes \Delta) \rho$ ve $(1 \otimes \varepsilon) \rho = 1$, $\Delta$ ve $\varepsilon$'u belirler.

*İspatın planı.* $\mathcal{C}$'yi $\langle X \rangle$ parçalarına ayırırız. Her parçada, örnekteki gibi, özel bir vektörü olan bir $P_X$ nesnesi buluruz. O zaman @lem:rgpv-generator gereğince parça, sonlu boyutlu bir $A_X$ cebiri üzerindeki modüllerin bir kategorisidir ve $B$, $A_X^*$ kocebirlerinin birleşimidir.

## Bir nesne

Bir $X$ nesnesi için $\langle X \rangle$, sonlu $X^m$ toplamlarının *alt bölümleri*nin, yani bir $X^m$'nin bir alt nesnesinin bir bölümüne izomorf olan nesnelerin tam alt kategorisi olsun. Bu alt kategori alt nesneler, bölümler ve sonlu toplamlar altında kapalıdır. Demek ki bir Abel kategorisidir ve $\mathcal{C}$ içine kapsaması iki yandan tamdır.

$\omega$ hakkında bazı olguları kullanırız. $\omega$ sadık olduğundan bütün $\operatorname{Hom}(X, Y)$ uzayları sonlu boyutludur. $\omega(Z) = 0$ ise $1_Z = 0$ ve $Z = 0$ olur. @lem:rgpv-length gereğince her nesnenin uzunluğu sonludur. $\omega$ funktörü iki yandan tamdır, dolayısıyla çekirdekleri, görüntüleri, alt nesnelerin ters görüntülerini ve iki alt nesnenin kesişimlerini korur. $P \subseteq Z$ için $\omega(P)$'yi $\omega(Z)$'nin bir alt uzayı olarak görürüz. $\omega(P) = \omega(Z)$ ise $\omega(Z/P) = 0$ ve $P = Z$ olur.

::: lemma lem:tnag-generator (Özel bir vektörü olan bir nesne)
$\mathcal{C}$ ve $\omega$, @thm:tnag-coalgebra içindeki gibi olsun. Her $X$ nesnesi için $\langle X \rangle$'in bir $P_X$ nesnesi ve bir $p_X \in \omega(P_X)$ vektörü vardır; öyle ki $\langle X \rangle$'teki bütün $Y$'ler için
$$ \operatorname{Hom}(P_X, Y) \to \omega(Y) , \qquad f \mapsto \omega(f)(p_X) , $$ {#eq:tnag-special-vector}
dönüşümü birebir örtendir. $P_X$ nesnesi $\langle X \rangle$'in bir projektif üretecidir.
:::

::: proof
*Nesne.* $e_1, \dots, e_n$, $\omega(X)$'in bir tabanı olsun. O zaman $\omega(X^n) = \omega(X)^n$, $u$'nun $(u(e_1), \dots, u(e_n))$'ye karşılık geldiği $\operatorname{End}_K(\omega(X))$ uzayıdır. Her $v = \sum_i \lambda_i e_i$ vektörü $\operatorname{ev}_v = \sum_i \lambda_i \operatorname{pr}_i \colon X^n \to X$ morfizmasını verir ve $\omega(\operatorname{ev}_v)(u) = u(v)$ olur. $X^n$'nin iki alt nesnesi $P$ ve $P'$ için $1 \in \omega(P)$ ve $1 \in \omega(P')$ ise aynısı $P \cap P'$ için de geçerlidir. $X^n$'nin uzunluğu sonlu olduğundan böyle bir en küçük alt nesne vardır. Ona $P_X$ deriz ve $p_X = 1$ alırız.

*Birebir.* $\omega(f)(p_X) = 0$ olsun. O zaman $p_X \in \omega(\ker f)$ olur. $P_X$ en küçüğü olduğundan $\ker f = P_X$ ve $f = 0$ olur.

*Örten.* Önce $Y = X^m$ ve $w = (w_1, \dots, w_m) \in \omega(X)^m$ olsun. $(\operatorname{ev}_{w_1}, \dots, \operatorname{ev}_{w_m})$ morfizmasının $P_X$'e kısıtlanışı $1$'i $w$'ye gönderir. Sonra $Y \subseteq X^m$ ve $w \in \omega(Y)$ olsun. $\omega(f)(p_X) = w$ olan bir $f \colon P_X \to X^m$ vardır. $P_X$'in $f^{-1}(Y)$ alt nesnesi için $p_X \in \omega(f^{-1}(Y))$'dir, dolayısıyla bu alt nesne $P_X$'tir. Buna göre $f$, $Y$'ye gider. Son olarak $Y$, bir $Y' \subseteq X^m$'nin bir bölümü olsun. Bir $w \in \omega(Y)$ vektörünün $\omega(Y')$ içinde bir ters görüntüsü vardır ve onun $P_X \to Y'$ morfizmasını $Y' \to Y$ ile bileştiririz.

Demek ki $\langle X \rangle$ üzerinde $\operatorname{Hom}(P_X, -) \cong \omega$ olur. Bu funktör iki yandan tam ve sadıktır; bu da $P_X$'in projektif ve bir üreteç olduğunu söyler.
:::

Örnekteki $X = (K^2, N)$ için $P_X$, $\operatorname{End}(K^2)$'nin $1$ ve $N$ matrislerinin gerdiği alt uzayıdır.

::: lemma lem:tnag-pieces (Bir parçanın cebiri)
$A_X = \operatorname{End}(\omega|_{\langle X \rangle})$, $\omega$'nın $\langle X \rangle$ üzerindeki doğal endomorfizmalarının cebiri olsun.

1. $a \mapsto a_{P_X}(p_X)$ dönüşümü, vektör uzaylarının bir $A_X \to \omega(P_X)$ izomorfizmasıdır. Özel olarak $A_X$ sonlu boyutludur.
2. $Y \mapsto \omega(Y)$ funktörü, $\langle X \rangle$'ten sonlu boyutlu sol $A_X$-modüllerinin kategorisine bir denkliktir.
3. Her $V$ vektör uzayı için her $\omega|_{\langle X \rangle} \to \omega|_{\langle X \rangle} \otimes V$ doğal dönüşümü, $A_X \otimes V$'nin tam olarak bir $\sum_i a_i \otimes v_i$ elemanı için $w \mapsto \sum_i a_i(w) \otimes v_i$ biçimindedir.
4. $\langle X \rangle \subseteq \langle X' \rangle$ ise $A_{X'} \to A_X$ kısıtlaması örtendir.
:::

::: proof
*Madde 1 ve 3.* $P = P_X$ ve $p = p_X$ yazın. @eq:tnag-special-vector ve Yoneda lemması gereğince $\langle X \rangle$ üzerindeki bir $\theta \colon \omega \to \omega \otimes V$ doğal dönüşümü, $\omega(P) \otimes V$'nin $\theta_P(p)$ elemanıyla verilir ve her eleman ortaya çıkar. $V = K$ için bu, madde 1'dir. Madde 3'teki dönüşümün elemanı $\sum_i a_i(p) \otimes v_i$'dir. Demek ki madde 3, madde 1'den çıkar.

*Madde 2.* @lem:rgpv-generator gereğince $\operatorname{Hom}(P, -)$ funktörü, $\langle X \rangle$'ten $\operatorname{End}(P)^{\mathrm{op}}$ üzerindeki sonlu boyutlu sol modüllere bir denkliktir. $a \in A_X$ için $f_a \in \operatorname{End}(P)$, $\omega(f_a)(p) = a(p)$ olan morfizma olsun. O zaman $(ab)(p) = a(\omega(f_b)(p)) = \omega(f_b)(a(p)) = \omega(f_b f_a)(p)$ olur. Demek ki $f_{ab} = f_b f_a$'dır ve $a \mapsto f_a$ bir $A_X \to \operatorname{End}(P)^{\mathrm{op}}$ cebir izomorfizmasıdır. $h \colon P \to Y$ için $a(\omega(h)(p)) = \omega(h f_a)(p)$ olur. Demek ki $\operatorname{Hom}(P, Y) \cong \omega(Y)$ izomorfizması etkileri korur.

*Madde 4.* $P$ nesnesi $\langle X' \rangle$'ün içindedir. $\omega(P)$'nin $A_{X'} p$ alt uzayı $A_{X'}$ üzerinde bir alt modüldür. $X'$ için madde 2 gereğince bu, $P$'nin bir $Q$ alt nesnesi için $\omega(Q)$'dur. $p \in \omega(Q)$ olduğundan $Q = P$'dir. Demek ki $A_{X'} p = \omega(P)$ olur ve madde 1 gereğince $A_X$'in her elemanı bir kısıtlamadır.
:::

## Birleşim

*@thm:tnag-coalgebra için ispat.* *Adım 1: bir parça.* $B_X = A_X^*$ olsun. Bu, $B_X^* = A_X$ olan sonlu boyutlu bir kocebirdir: koçarpım, $A_X$'in çarpımının dualidir. @prop:rphf-dual-modules gereğince sonlu boyutlu sol $A_X$-modülleri, $a(w) = \sum w_0 \, a(w_1)$ ile, sağ $B_X$-komodülleridir. Demek ki @lem:tnag-pieces içindeki madde 2, $\langle X \rangle$'teki $Y$'ler için $\rho^X \colon \omega(Y) \to \omega(Y) \otimes B_X$ doğal koetkilerini verir ve $\langle X \rangle$, sonlu boyutlu $B_X$-komodüllerinin kategorisine denktir. $\operatorname{Hom}_K(B_X, V) = A_X \otimes V$ olduğundan madde 3, $\langle X \rangle$ üzerindeki her $\omega \to \omega \otimes V$ doğal dönüşümünün tam olarak bir $u \colon B_X \to V$ doğrusal dönüşümü için $(1 \otimes u) \rho^X$ olduğunu söyler.

*Adım 2: birleşim.* $\langle X \rangle \subseteq \langle X' \rangle$ ise $X \leq X'$ yazın. O zaman $X, X' \leq X \oplus X'$ olur. $X \leq X'$ için örten $A_{X'} \to A_X$ homomorfizmasının duali, birebir bir $B_X \to B_{X'}$ kocebir dönüşümüdür. Bu dönüşüm $\langle X \rangle$ üzerinde $\rho^X$'i $\rho^{X'}$'ne gönderir, çünkü ikisi $A_{X'}$'nün aynı etkisini verir. Onu bir kapsama olarak görürüz. Her izomorfizma sınıfından bir $X$ için $B_X$ kocebirleri, bir kümeyle indislenen yönlendirilmiş bir sistem oluşturur. Bunun $B$ birleşimi, $B_X$ alt kocebirleri olan bir kocebirdir ve $Y \in \langle X \rangle$ olan bütün $X$'ler için $\rho^X$ koetkileri bir tek $\rho_Y \colon \omega(Y) \to \omega(Y) \otimes B$ koetkisi verir.

*Adım 3: madde 2.* Bir $\theta \colon \omega \to \omega \otimes V$ doğal dönüşümü, her $\langle X \rangle$ üzerinde bir $\theta^X$ doğal dönüşümü ile aynı şeydir; öyle ki $X \leq X'$ için $\theta^{X'}$'nün kısıtlanışı $\theta^X$'tir. Adım 1 gereğince bunlar, $u_{X'}$'nün kısıtlanışı $u_X$ olan $u_X \colon B_X \to V$ doğrusal dönüşümleridir. Bunlar da $u \colon B \to V$ doğrusal dönüşümleridir.

*Adım 4: madde 1.* $\omega$ sadık olduğundan funktör sadıktır. $f \colon \omega(Y) \to \omega(Y')$ bir $B$-komodül dönüşümü olsun ve $X = Y \oplus Y'$ yazın. Her iki koetkinin değerleri $\omega(-) \otimes B_X$'in içindedir ve $B_X \to B$ birebirdir. Demek ki $f$ bir $B_X$-komodül dönüşümüdür ve adım 1 gereğince bir $Y \to Y'$ morfizmasından gelir. Funktör tamdır. Şimdi $W$, sonlu boyutlu bir $B$-komodülü olsun. Sonlu sayıda matris katsayısı vardır, dolayısıyla bunların hepsi aynı $B_X$'in içindedir. O zaman $W$ bir $B_X$-komodülüdür ve adım 1 gereğince $\langle X \rangle$'teki bir $Y$ için $\omega(Y)$'ye izomorftur.

::: example ex:tnag-nilpotent (Bütün nilpotent dönüşümler)
$\mathcal{C}$, $V$ sonlu boyutlu ve $N$ nilpotent olmak üzere $(V, N)$ ikililerinin kategorisi olsun. $X_n$, tabanı $p, Np, \dots, N^{n - 1} p$ olan ve $N^n p = 0$ sağlayan uzay olsun. O zaman $\langle X_n \rangle$, $N^n = 0$ olan ikililerden oluşur ve $p$ vektörüyle $P_{X_n} \cong X_n$ olur. Demek ki $A_{X_n} = K[N]/(N^n)$'dir. Bunun $B_{X_n}$ dualinin, $1, N, \dots, N^{n - 1}$'in duali olan $d_0, \dots, d_{n - 1}$ tabanı vardır ve $\Delta(d_k) = \sum_i d_i \otimes d_{k - i}$ olur. $B$ birleşimi, @ex:hpfm-coalgebras içindeki bölünmüş kuvvetler kocebiridir ve
$$ \rho(v) = \sum_i N^i v \otimes d_i . $$ {#eq:tnag-nilpotent-coaction}
@fig:tnag-coalgebra ilk parçaları gösterir.
:::

::: figure fig:tnag-coalgebra {fig=f14-tnag-coalgebra width=0.95}
Nilpotent dönüşümler kategorisinin parçaları. Solda: $\langle X_1 \rangle \subset \langle X_2 \rangle \subset \langle X_3 \rangle$; $N$, taban vektörleri arasındaki oklarla çizilmiştir. Ortada: cebirler büyür ve kısıtlamalar örtendir. Sağda: her dual kocebir bir sonrakinin içindedir.
:::

::: check chk:tnag-coalgebra
1. $\mathcal{C}$, sonlu boyutlu uzayların kategorisi ve $\omega(V) = V \otimes K^2$ olsun. Hangi $B$ kocebirini elde edersiniz? $X = K$ için $P_X$ nedir?
2. Sonlu boyutlu $\mathbb{Z}$-dereceli uzayların kategorisine hangi kocebir karşılık gelir?
:::
