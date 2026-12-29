---
title: Toeplitz operatörleri
source: content/N24-integral-equations/10-toeplitz-szego/03-tplz-toeplitz.md
source_hash: "47cba580"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n = 1, 2, 3, \dots$ için $T_n(a)$ matrisleri, tek bir sonsuz $(a_{j-k})_{j, k \ge 0}$ matrisinin köşeleridir. Hardy uzayında bu matrisin kısa bir betimlemesi vardır: $a$ ile çarpın ve geri izdüşürün.

::: definition def:tplz-toeplitz (Toeplitz operatörü)
$a \in L^\infty(\mathbb{T})$ olsun. Şu operatöre $T(a)$ **Toeplitz operatörü** (Toeplitz operator) denir:
$$ T(a) : H^2 \to H^2 , \qquad T(a) f = P(af) . $$ {#eq:tplz-toeplitz}
$a$ fonksiyonuna $T(a)$ **Toeplitz operatörünün sembolü** (symbol of a Toeplitz operator) denir.
:::

$T(a)$'nın $j$ satırı ve $k$ sütunundaki elemanı $\langle z^j, T(a) z^k \rangle = \langle z^j, a z^k \rangle = a_{j-k}$'dir. Demek ki $T_n(a)$, ilk $n$ satır ve sütundan oluşan köşedir. Operatör sınırlıdır, $\lVert T(a) \rVert \le \lVert a \rVert_\infty$'dur ve $a$'ya göre doğrusaldır. $f, g \in H^2$ için $\langle f, P(ag) \rangle = \langle \overline{a} f, g \rangle$ eşitliğinden şunu elde ederiz:
$$ T(a)^* = T(\overline{a}) . $$ {#eq:tplz-adjoint}
@fig:tplz-projection operatörün iki adımını, çarpımı ve izdüşümü gösterir.

::: figure fig:tplz-projection {fig=n24-tplz-projection width=0.85}
$f = 1 + 2z + 3z^2 + z^3$ ve $a = z + z^{-2}$ için $T(a)$ operatörünün katsayılar üzerindeki etkisi. Birinci satır $f$'yi, ikincisi $af$'yi, üçüncüsü $T(a)f = P(af)$'yi gösterir. İzdüşüm, 0'ın solundaki katsayıları kaldırır.
:::

::: example ex:tplz-shifts (İki kaydırma)
$T(z)$ operatörü $z$ ile çarpar. Katsayılar üzerinde bu, $S$ sağa kaydırmasıdır (@def:bop-shift); $T(z^{-1}) = S^*$ ise $f_0$'ı atan sola kaydırmadır. @prop:bop-shift-isometry gereğince $S^* S = I$'dır, ama $S S^*$, $f_0 = 0$ olan fonksiyonlar üzerine izdüşümdür. Sembollerle yazarsak
$$ T(z^{-1}) \, T(z) = I = T(z^{-1} z) , \qquad T(z) \, T(z^{-1}) \ne I = T(z z^{-1}) . $$
Demek ki iki Toeplitz operatörünün çarpımı, çarpımın Toeplitz operatörü olabilir de olmayabilir de. Çarpanların sırası önemlidir.
:::

## Norm ve kaydırma

$T(a)$'nın matrisinde bir adım aşağı ve bir adım sağa gidersek eleman değişmez. Operatörler için bu, $S^* A S = A$ denklemidir, çünkü $\langle z^j, S^* A S z^k \rangle = \langle z^{j+1}, A z^{k+1} \rangle$'dir. Arlen Brown ile Paul Halmos'un bir teoremi, bunun Toeplitz operatörlerini betimlediğini söyler [@brownhalmos1964]. Sıradaki lemma, bir fonksiyonun büyüklüğünü polinomlarla çarpımlarından okur. Trigonometrik polinom, $k \in \mathbb{Z}$ ile sonlu bir $\sum_k q_k z^k$ toplamıdır.

::: lemma lem:tplz-multiplication (Bir çarpanın büyüklüğü) {lean="none: the proof needs the Fejér means of a function, which the library does not have"}
$a \in L^2(\mathbb{T})$ olsun.

1. Bütün $q$ trigonometrik polinomları için $\lVert aq \rVert_2 \le C \lVert q \rVert_2$ ise hemen hemen her yerde $|a| \le C$'dir.
2. Bütün $q$ trigonometrik polinomları için $\lVert aq \rVert_2 \ge \delta \lVert q \rVert_2$ ise hemen hemen her yerde $|a| \ge \delta$'dır.
:::

::: proof
$N \ge 0$ ve $t \in \mathbb{R}$ olsun. Yalnızca $e^{it}$ noktasının yakınında büyük olan bir polinom alırız:
$$ q(e^{i\theta}) = \frac{1}{\sqrt{N+1}} \sum_{k=0}^{N} e^{ik(\theta - t)} , \qquad |q(e^{i\theta})|^2 = \frac{1}{N+1} \, \frac{\sin^2 \big( (N+1)(\theta - t)/2 \big)}{\sin^2 \big( (\theta - t)/2 \big)} = F_N(\theta - t) . $$
Burada $F_N$, Fejér çekirdeğidir (@prop:fejr-fejer-formula). Çifttir ve ortalaması 1'dir. Demek ki $\lVert q \rVert_2 = 1$ ve $\lVert aq \rVert_2^2 = (F_N * |a|^2)(t)$'dir. Madde 1'in varsayımı altında bu, her $t$ ve $N$ için en çok $C^2$'dir. @thm:fejr-fejer gereğince $L^1(\mathbb{T})$'de $F_N * |a|^2 \to |a|^2$'dir, dolayısıyla bir alt dizi hemen hemen her yerde yakınsar (@prop:lsp-riesz-subsequence). Buradan hemen hemen her yerde $|a|^2 \le C^2$'dir. Madde 2'nin ispatı $\ge$ ile aynıdır.
:::

::: theorem thm:tplz-brown-halmos (Brown ve Halmos) {lean="none: the library has no Toeplitz operators on the Hardy space"}
1. $H^2$ üzerindeki sınırlı bir $A$ operatörü, ancak ve ancak $S^* A S = A$ ise bir Toeplitz operatörüdür.
2. Her $a \in L^\infty(\mathbb{T})$ için $\lVert T(a) \rVert = \lVert a \rVert_\infty$'dur.
:::

::: proof
$A = T(a)$ ise $\langle z^j, S^* A S z^k \rangle = a_{(j+1) - (k+1)} = a_{j-k}$'dir, dolayısıyla $S^* A S = A$'dır.

Tersine, $S^* A S = A$ olsun. $a_l$ sayılarını matriste bulur, bunların $L^2(\mathbb{T})$'deki bir fonksiyonun katsayıları olduğunu gösterir, sonra bu fonksiyonu @lem:tplz-multiplication ile sınırlarız.

Varsayım, $\langle z^{j+1}, A z^{k+1} \rangle = \langle z^j, A z^k \rangle$ olduğunu söyler. Demek ki $j$ satırı ve $k$ sütunundaki eleman yalnızca $l = j - k$'ye bağlıdır. Ona $a_l$ diyelim. Matrisin birinci sütunu ve birinci satırı şunu verir:
$$ \sum_{l \ge 0} |a_l|^2 = \lVert A 1 \rVert_2^2 , \qquad \sum_{l \ge 0} |a_{-l}|^2 = \sum_{l \ge 0} |\langle 1, A z^l \rangle|^2 = \lVert A^* 1 \rVert_2^2 . $$
Demek ki katsayıları $a_l$ olan bir $a \in L^2(\mathbb{T})$ vardır.

$p$ ve $q$ trigonometrik polinomlar olsun. $m$ yeterince büyükse $z^m p$ ve $z^m q$, $H^2$'de polinomlardır. Çember üzerinde $|z^m| = 1$ olduğundan
$$ \langle q, ap \rangle = \langle z^m q, a z^m p \rangle = \langle z^m q, A z^m p \rangle . $$
İkinci eşitlik için: iki taraf da $\overline{q_j} \, p_k \, a_{j-k}$'nin bütün $j$ ve $k$ üzerinden toplamıdır. Demek ki $|\langle q, ap \rangle| \le \lVert A \rVert \, \lVert q \rVert_2 \lVert p \rVert_2$'dir. Trigonometrik polinomlar $L^2(\mathbb{T})$'de yoğundur ve $ap \in L^2(\mathbb{T})$'dir. Buradan her $p$ için $\lVert ap \rVert_2 \le \lVert A \rVert \, \lVert p \rVert_2$'dir ve @lem:tplz-multiplication hemen hemen her yerde $|a| \le \lVert A \rVert$ verir.

Şimdi $a \in L^\infty(\mathbb{T})$'dir ve $T(a)$'nın matrisi $A$'nınkiyle aynıdır. Demek ki $A = T(a)$ ve $\lVert a \rVert_\infty \le \lVert T(a) \rVert$'dir. Verilmiş bir $a \in L^\infty(\mathbb{T})$ için $A = T(a)$ ile başlarız. Bulduğumuz fonksiyon $a$'dır, çünkü katsayıları aynıdır. Demek ki $\lVert a \rVert_\infty \le \lVert T(a) \rVert$'dir; öteki eşitsizlik her $a$ için doğrudur.
:::

Özel olarak operatör, sembolünü belirler. $L^\infty(\mathbb{T})$'nin dışındaki hiçbir fonksiyon sınırlı bir Toeplitz operatörü vermez.

## Çarpımlar ve Hankel operatörleri

Kaydırmalar örneği, $T(ab)$ ile $T(a) T(b)$ arasındaki farkı sordurur. İki çarpanın arasındaki $P$ izdüşümü 0'ın solundaki katsayıları kaldırır. Onları bir yansımayla sağa geri getiririz. $f \in L^2(\mathbb{T})$ için şöyle olsun:
$$ (Jf)(z) = z^{-1} f(z^{-1}) , \qquad J z^k = z^{-k-1} . $$
O zaman $J$ normları korur, $J^2 = I$'dır ve $J$, $H^2$ ile ortogonal tümleyenini birbirine gönderir. Demek ki $I - P = JPJ$'dir.

::: definition def:tplz-hankel (Hankel operatörü)
$a \in L^\infty(\mathbb{T})$ olsun. Şu operatöre $H(a)$ **Hankel operatörü** (Hankel operator) denir:
$$ H(a) : H^2 \to H^2 , \qquad H(a) f = P(a \cdot Jf) . $$ {#eq:tplz-hankel}
Matrisi $(a_{j+k+1})_{j, k \ge 0}$'dır. $\tilde a(z) = a(z^{-1})$ yazarız.
:::

Eleman $\langle z^j, a z^{-k-1} \rangle = a_{j+k+1}$'dir ve $j + k = \text{sabit}$ doğruları üzerinde sabittir. @fig:tplz-matrix iki tür matrisi de gösterir. Operatör yalnızca $a_1, a_2, a_3, \dots$ katsayılarını kullanır, dolayısıyla farklı fonksiyonlar aynı Hankel operatörünü verebilir. $\tilde a$ fonksiyonunun katsayıları $\tilde a_k = a_{-k}$'dir. Demek ki $H(\tilde a)$, $a$'nın yalnızca indisi negatif olan katsayılarını kullanır.

::: proposition prop:tplz-product (İki Toeplitz operatörünün çarpımı) {lean="none: the library has no Toeplitz and no Hankel operators"}
$a, b \in L^\infty(\mathbb{T})$ için
$$ T(ab) = T(a) T(b) + H(a) H(\tilde b) . $$ {#eq:tplz-product}
$b \in H^\infty$ ya da $\overline{a} \in H^\infty$ ise $T(ab) = T(a) T(b)$'dir.
:::

::: proof
$f \in H^2$ olsun. $bf$'yi iki yarısına ayırır, $bf = P(bf) + (I - P)(bf)$, ve $I - P = JPJ$'yi kullanırız:
$$ T(ab) f = P \big( a \, P(bf) \big) + P \big( a \, J P J (bf) \big) . $$
Birinci terim $T(a) T(b) f$'dir. İkinci terimde $J(bf)(z) = z^{-1} b(z^{-1}) f(z^{-1}) = \tilde b \cdot Jf$'dir. Demek ki $PJ(bf) = H(\tilde b) f$'dir ve terim $P \big( a \, J H(\tilde b) f \big) = H(a) H(\tilde b) f$'dir.

$b \in H^\infty$ ise $k < 0$ için $b_k = 0$'dır, dolayısıyla $H(\tilde b) = 0$'dır. $\overline{a} \in H^\infty$ ise $k > 0$ için $a_k = 0$'dır, dolayısıyla $H(a) = 0$'dır.
:::

$b \in H^\infty$ için $T(b)$ operatörü $b$ ile çarpmadır ve matrisi köşegenin üstünde sıfırdır. $\overline{c} \in H^\infty$ ise $T(c)$'nin matrisi köşegenin altında sıfırdır. Önerme üç çarpan için bir kural verir: her $a \in L^\infty(\mathbb{T})$ için
$$ T(cab) = T(c) \, T(a) \, T(b) \qquad \text{eğer } \overline{c} \in H^\infty \text{ ve } b \in H^\infty . $$ {#eq:tplz-three-factors}
Üst üçgensel çarpan solda durur. Bu sıraya @sec:tplz-strong-szego kısmında ihtiyacımız olacak.

İki kaydırma için $a = z$ ve $b = z^{-1}$, $H(z) H(z)$'yi verir. $H(z)$'nin matrisinin köşesinde bir tane 1 vardır ve matris başka her yerde 0'dır. Demek ki $T(z) T(z^{-1}) = I - H(z)^2$, gördüğümüz gibi, birinci köşegen elemanı eksik olan birim operatördür.

## Spektrum

$T(a)$ ne zaman tersinir? $T(a)$, $L^2(\mathbb{T})$ üzerinde $a$ ile çarpma olsaydı cevap şu olurdu: ancak ve ancak $\frac1a$ sınırlıysa. $T(a)$ için bu gereklidir, ama yeterli değildir, çünkü $T(z)$ örten değildir. Önce ölçülebilir bir fonksiyonun hangi değerleri özünde aldığını söylüyoruz. N12 bu kümeyi genel ölçüler için inceler.

$a \in L^\infty(\mathbb{T})$'nin *esas görüntüsü*, her $\varepsilon > 0$ için $m \{ |a - \lambda| < \varepsilon \} > 0$ olan bütün $\lambda \in \mathbb{C}$'lerin kümesidir. Bu, kompakt bir kümedir. Tümleyeni, $a$'nın yalnızca ölçüsü 0 olan bir küme üzerinde değer aldığı sayılabilir çoklukta diskin birleşimidir. Demek ki $a$'nın değerleri hemen hemen her yerde esas görüntüdedir. Bir $\lambda$ sayısı, ancak ve ancak bir $\varepsilon > 0$ için hemen hemen her yerde $|a - \lambda| \ge \varepsilon$ ise esas görüntüde değildir. Sürekli bir $a$ için esas görüntü $a(\mathbb{T})$ eğrisidir.

::: theorem thm:tplz-hartman-wintner (Spektrum için sınırlar) {lean="none: the library has no Toeplitz operators on the Hardy space"}
$a \in L^\infty(\mathbb{T})$ olsun. $a$'nın esas görüntüsü $T(a)$'nın spektrumunun içindedir; spektrum da esas görüntünün kapalı dışbükey örtüsünün içindedir.
:::

::: proof
$\lambda \in \mathbb{C}$ için $T(a) - \lambda = T(a - \lambda)$'dır.

*Esas görüntü spektrumdadır.* $\lambda$ spektrumun dışında olsun; o zaman $T(a - \lambda)$ tersinirdir. $\delta = \lVert T(a - \lambda)^{-1} \rVert^{-1}$ olsun. O zaman her $f \in H^2$ için $\lVert T(a - \lambda) f \rVert_2 \ge \delta \lVert f \rVert_2$'dir. $q$ bir trigonometrik polinom olsun ve $m$, $z^m q \in H^2$ olacak kadar büyük olsun. O zaman
$$ \lVert (a - \lambda) q \rVert_2 = \lVert (a - \lambda) z^m q \rVert_2 \ge \lVert T(a - \lambda) z^m q \rVert_2 \ge \delta \lVert q \rVert_2 . $$
@lem:tplz-multiplication gereğince hemen hemen her yerde $|a - \lambda| \ge \delta$'dır. Demek ki $\lambda$ esas görüntüde değildir.

*Spektrum dışbükey örtüdedir.* $K$, esas görüntünün kapalı dışbükey örtüsü ve $\lambda \notin K$ olsun. $K$ kümesi kompakttır, dolayısıyla $\lambda$'ya en küçük $\delta = |\mu - \lambda| > 0$ uzaklığında olan bir $\mu$ noktası vardır. $\kappa \in K$ ve $0 < t \le 1$ için $\mu + t(\kappa - \mu)$ noktası $K$'dedir, dolayısıyla
$$ \delta^2 \le |\mu - \lambda + t(\kappa - \mu)|^2 = \delta^2 + 2t \operatorname{Re} \big( \overline{(\mu - \lambda)} (\kappa - \mu) \big) + t^2 |\kappa - \mu|^2 . $$
$t$'ye böler ve $t \to 0$ alırız. Gerçek kısım en az 0'dır. $c = \overline{(\mu - \lambda)} / \delta$ ile bu, her $\kappa \in K$ için $\operatorname{Re} \big( c (\kappa - \lambda) \big) \ge \delta$ demektir. Demek ki $K$, $\lambda$'yı içermeyen bir yarı düzlemdedir.

$g = c(a - \lambda)$ olsun. O zaman hemen hemen her yerde $\operatorname{Re} g \ge \delta$'dır. $|g| \le M$ olsun. $t = \delta / M^2$ için
$$ |1 - tg|^2 = 1 - 2t \operatorname{Re} g + t^2 |g|^2 \le 1 - 2t\delta + t^2 M^2 = 1 - \frac{\delta^2}{M^2} < 1 . $$
Demek ki $\lVert I - T(tg) \rVert = \lVert T(1 - tg) \rVert \le \lVert 1 - tg \rVert_\infty < 1$'dir. Neumann serisi (@prop:cmap-neumann) gereğince $T(tg) = tc \, (T(a) - \lambda)$ tersinirdir ve $\lambda$ spektrumda değildir.
:::

@fig:tplz-hull içindeki $a(\mathbb{T})$ eğrisi bir sembolün esas görüntüsüdür ve kesikli doğrular onun dışbükey örtüsünü tamamlar.

::: figure fig:tplz-hull {fig=n24-tplz-hull width=0.6}
$a(z) = z + \frac14 z^4$ için $a(\mathbb{T})$ eğrisi. $T(a)$'nın spektrumu, eğrinin çevrelediği bölge ile eğrinin kendisidir. Açık renkli parça, dışbükey örtünün geri kalanıdır. Nokta $-1$'dir. Dışbükey örtüdedir, ama spektrumda değildir (@exr:tplz-analytic-inverse).
:::

Spektrum iki kümenin arasındadır ve ikisinden de farklı olabilir. @fig:tplz-hull içindeki sembol bir polinomdur. Böyle bir sembol için spektrum, @exr:tplz-analytic-inverse gereğince kapalı diskin $a(\overline{\mathbb{D}})$ görüntüsüdür. Kaydırma için bu, @prop:sptr-shift ile uyumlu olarak kapalı diski verir. Bu özel biçimde olmayan sürekli bir sembol için eğrinin $\lambda$ çevresindeki dolanım sayısı gerekir ve bu, Bölüm 11'in bir konusudur. Gerçek değerli bir sembol için soruyu şimdi cevaplayabiliriz.

::: corollary cor:tplz-real-symbol (Gerçek değerli semboller) {lean="none: the library has no Toeplitz operators on the Hardy space"}
$a \in L^\infty(\mathbb{T})$ gerçek değerli olsun; $\alpha$ ve $\beta$, esas görüntüsündeki en küçük ve en büyük sayı olsun. O zaman $T(a)$'nın spektrumu bütün $[\alpha, \beta]$ aralığıdır.
:::

::: proof
Teorem gereğince $\alpha$ ve $\beta$ spektrumdadır ve spektrum $[\alpha, \beta]$'nın içindedir. $\alpha < \lambda < \beta$ olsun ve $T(a - \lambda)$'nın tersinir olduğunu varsayın. $b = a - \lambda$ ve $f \in H^2$, $T(b) f = 1$'in çözümü olsun. O zaman $bf = 1 + g$'dir; burada $g$'nin yalnızca indisi negatif olan katsayıları vardır. $\overline{f}$ ve $1 + g$ fonksiyonlarının ikisi de $H^2$'deki fonksiyonların eşlenikleridir. Eşlenikler için @lem:tplz-products gereğince $b |f|^2 = \overline{f} (1 + g)$ fonksiyonunun her $n > 0$ indisindeki katsayısı 0'dır. Fonksiyon gerçek değerlidir, dolayısıyla $n < 0$ olan katsayıları da 0'dır ve $b |f|^2$ bir $\gamma$ sabitidir.

$f \ne 0$'dır, dolayısıyla @thm:tplz-log-integrable gereğince hemen hemen her yerde $f \ne 0$'dır. Demek ki $b$'nin işareti hemen hemen her yerde $\gamma$'nın işaretidir ya da, $\gamma = 0$ ise, hemen hemen her yerde $b = 0$'dır. Ama $\alpha < \lambda$ olduğundan ölçüsü pozitif olan bir küme üzerinde $b < 0$, $\lambda < \beta$ olduğundan da ölçüsü pozitif olan bir küme üzerinde $b > 0$'dır. Bu bir çelişkidir.
:::

Demek ki esas görüntüsünde boşluk olan gerçek değerli bir sembol, spektrumunda boşluk olmayan bir operatör verir. Çemberin bir yarısında $a = 1$, öteki yarısında $a = 0$ ise $L^2(\mathbb{T})$ üzerinde $a$ ile çarpma, spektrumu $\{0, 1\}$ olan bir izdüşümdür. $T(a)$'nın spektrumu ise $[0, 1]$'dir.

::: pitfall pit:tplz-sections (Bir çarpımın köşeleri)
$T(ab) = T(a) T(b)$ olsa bile köşelerin $T_n(ab) = T_n(a) T_n(b)$ eşitliğini sağlaması gerekmez. $a = z^{-1}$ ve $b = z$ için sol taraf birim matristir. $T_n(z^{-1}) T_n(z)$'de ise son köşegen elemanı 0'dır, çünkü $T_n(z)$'nin $n - 1$ sütunu 0'dır. Köşeler için kural, iki matris de alt üçgenselse ya da ikisi de üst üçgenselse geçerlidir.
:::

::: check chk:tplz-toeplitz
1. $f = 1 + 2z + 3z^2$ için $T(z^{-1}) f$'yi ve $T(z^{-2} + z) f$'yi hesaplayın.
2. $a \in H^\infty$ için $T(a)^* T(a) = T(|a|^2)$ olduğunu gösterin.
3. $a(z) = z + z^{-1}$ için $T(a)$'nın spektrumunda hangi sayılar vardır? $T(a)$'nın sınırlı bir tersi var mıdır?
:::
