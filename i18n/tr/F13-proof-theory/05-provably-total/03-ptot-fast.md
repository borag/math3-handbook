---
title: Hızlı büyüyen hiyerarşi
source: content/F13-proof-theory/05-provably-total/03-ptot-fast.md
source_hash: "4e64aa7e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:ptot-opening içindeki $F_0, F_1, F_2, \dots$ sırasının iki kuralı vardır: 1 ekleyin ve yineleyin. Üçüncü kural limitlerde devreye girer. Bir $\lambda$ limiti için $F_\lambda$'dan hemen önce gelen bir fonksiyon yoktur. Ama $\lambda$'nın bir $\lambda[0] < \lambda[1] < \dots$ temel dizisi vardır (@def:onot-fundamental-sequence) ve $\lambda[n]$ elemanını $n$ girdisine seçtiririz.

::: definition def:ptot-fast-growing (Hızlı büyüyen hiyerarşi) {lean="none: planned in math3-lean on the codes of Chapter 3, because the function of Mathlib repeats n times"}
$F_\alpha \colon \mathbb{N} \to \mathbb{N}$ fonksiyonlarından oluşan ve $\varepsilon_0$'dan küçük her $\alpha$ kodu için bir fonksiyon içeren şu aileye **hızlı büyüyen hiyerarşi** (fast-growing hierarchy) denir:
$$ F_0(n) = n + 1 , \qquad F_{\alpha + 1}(n) = F_\alpha^{(n + 1)}(n) , \qquad F_\lambda(n) = F_{\lambda[n]}(n) \; \text{ şu limitler için: } \lambda . $$ {#eq:ptot-fast}
Burada $f^{(k)}$, $k$ kez yinelenen $f$'dir, yani $f^{(0)}(n) = n$ ve $f^{(k + 1)}(n) = f(f^{(k)}(n))$.
:::

Bu, $\alpha$ üzerinde bir özyinelemedir, çünkü $\alpha < \alpha + 1$ ve $\lambda[n] < \lambda$. Temel dizilerin elemanları Bölüm 3'tekilerdir: $\omega[n] = n + 1$, $\omega^{\eta + 1}[n] = \omega^\eta \cdot (n + 1)$ ve $\delta$ limit ise $\omega^\delta[n] = \omega^{\delta[n]}$; bir toplamın da yalnızca son terimi değişir. Demek ki $F_\omega(n) = F_{n + 1}(n)$.

::: example ex:ptot-values (İlk değerler)
@exr:ptot-formulas gereğince $F_1(n) = 2n + 1$ ve $F_2(n) = 2^{n + 1}(n + 1) - 1$. Böylece aşağıdaki değerleri elde ederiz.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| $F_0(n)$ | 1 | 2 | 3 | 4 | 5 | 6 |
| $F_1(n)$ | 1 | 3 | 5 | 7 | 9 | 11 |
| $F_2(n)$ | 1 | 7 | 23 | 63 | 159 | 383 |

$F_3(n)$, $F_2$'yi yineler. $F_3(0) = F_2(0) = 1$ ve $F_3(1) = F_2(F_2(1)) = F_2(7) = 2047$ olur. $n = 2$ için üç yineleme vardır: $F_2(2) = 23$, sonra $F_2(23) = 402\,653\,183$ ve sonra
$$ F_3(2) = 402\,653\,184 \cdot 2^{402\,653\,184} - 1 = 3 \cdot 2^{402\,653\,211} - 1 , $$ {#eq:ptot-f3-of-2}
çünkü $402\,653\,184 = 3 \cdot 2^{27}$. Bu, $121\,210\,695$ basamaklı bir sayıdır. $n = 3$ için dört yinelemenin ilk ikisi $63$ ve $F_2(63) = 2^{70} - 1$ verir. Demek ki $F_3(3)$'ün $2^{2^{70}}$'ten fazla basamağı vardır.

$0$'da her fonksiyonun değeri 1'dir: bir ardıl adımı bir kez yineler, bir limit adımı da $\lambda[0]$'a geçer, demek ki $F_\alpha(0) = F_0(0) = 1$. $\omega$ ordinali için $F_\omega(1) = F_2(1) = 7$ ve $F_\omega(2) = F_3(2)$ elde ederiz. $\alpha \ge 3$ ve $n \ge 1$ olan öbür bütün $F_\alpha(n)$ değerleri yazılamayacak kadar büyüktür. Bu, 1 argümanında $F_4(1) = F_3(2047)$ ve $F_{\omega + 1}(1) = F_\omega(7) = F_8(7)$ ile başlar.
:::

@fig:ptot-fast, $F_3(1)$ için yinelemeleri, @fig:ptot-table ise yazılabilen değerlerin nerede bittiğini gösterir.

::: figure fig:ptot-fast {fig=f13-ptot-fast width=0.95}
Parçalarına ayrılmış $F_3(1) = 2047$ değeri. Üst satırda $F_2$ iki kez uygulanır, önce 1'e, sonra 7'ye. Altında, $F_2$'nin her uygulaması $F_1$'in uygulamalarından oluşan bir satırdır. 1 girdisi için bunlardan iki, 7 girdisi için sekiz tane vardır.
:::

::: figure fig:ptot-table {fig=f13-ptot-table width=0.95}
İlk fonksiyonların değerleri. Açık renkli hücrelerdeki sayıların en çok on basamağı vardır. 2 argümanı için olan iki hücrede $121\,210\,695$ basamaklı sayı bulunur. Koyu hücrelerde, basamak sayısının kendisinin yirmiden fazla basamağı vardır.
:::

## Hangi fonksiyon daha büyüktür?

$\beta < \alpha$ için $F_\beta(n) < F_\alpha(n)$ olması beklenir. Tablo bunun küçük $n$ için yanlış olduğunu söyler. $3 < \omega$ olduğu hâlde $F_3(1) = 2047$ ve $F_\omega(1) = 7$'dir. Nedeni, $\omega[1] = 2$ olduğundan $F_\omega(1)$'in $F_2(1)$ olmasıdır. $n$ argümanı için $F_\alpha$ fonksiyonu yalnızca $\alpha$'dan $n$ sayısıyla yapılan yürüyüşteki kodları görür. $\alpha = \omega$ ve $n \ge 2$ ise 3 kodu bu yürüyüştedir.

Demek ki karşılaştırma yürüyüşler boyunca yapılır. $\alpha$'dan $n$ sayısıyla yapılan yürüyüş $\beta$'ya uğruyorsa $\alpha \to_n \beta$ yazın. $\beta = \alpha$ da buna dâhildir. Kodların bir $\gamma + \xi$ toplamına, hiçbir şey soğurulmuyorsa *normal* denir: ikisinden biri 0'dır ya da $\gamma$'nın son üssü en az $\xi$'nin ilk üssü kadardır.

::: lemma lem:ptot-walks (Yürüyüşler hakkında olgular) {lean="none: planned in math3-lean with an own type of codes"}
$n \in \mathbb{N}$ olsun.

1. $\xi \to_n \eta$ ise ve $\gamma + \xi$ normalse $\gamma + \xi \to_n \gamma + \eta$ olur. Ayrıca $\omega^\xi \to_n \omega^\eta$.
2. Her $\lambda$ limiti için $\lambda[n + 1] \to_{n + 1} \lambda[n]$.
3. $\beta < \alpha$ ve $N(\beta) \le n$ ise $\alpha \to_n \beta$ olur. Yürüyüşün $\beta$'ya varan adımı, $\beta + 1$'den $\beta$'ya bir adımdır.
:::

::: proof
Madde 1 ve 2, @exr:onot-walks alıştırmasının 1-3. maddeleridir. Nedeni kısaca şudur.

1. Bir adım, bir kodun yalnızca son terimini değiştirir. Bu yüzden her elemanın önüne $\gamma$ yazarsak $\xi$'den bir yürüyüş, $\gamma + \xi$'den bir yürüyüş olur. Kuvvet için $\xi$'den $\eta$'ya bir adıma bakmak yeter. $\xi$ limit ise $\omega^\xi[n] = \omega^{\xi[n]}$ de bir adımdır. $\xi = \eta + 1$ ise $\omega^\xi[n] = \omega^\eta \cdot (n + 1)$ olur. Her yürüyüş 0'a ulaşır, bu yüzden ilk iddia gereğince son terimler birbiri ardına gider ve sonunda $\omega^\eta$ kalır.
2. $\lambda = \gamma + \omega^\delta$ olsun. $\delta = \eta + 1$ ise $\lambda[n + 1] = \lambda[n] + \omega^\eta$ olur ve son terim önceki gibi gider. $\delta$ limit ise kod üzerinde tümevarımla $\delta[n + 1] \to_{n + 1} \delta[n]$ olur ve 1. madde iddiayı $\omega^\delta$ için ve $\lambda$ için verir.
3. İlk cümle @lem:onot-norm-step lemmasının 3. maddesidir. Son adımın bir $\delta$ limitinden $\delta[n] = \beta$'ya gittiğini varsayalım. $\beta < \delta$ ve $N(\beta) \le n$ olduğundan @lem:onot-norm-step lemmasının 2. maddesi $\beta < \delta[n]$ verir ve bu olanaksızdır. Demek ki adım $\beta + 1$'den başlar.
:::

Bir sayıdan sonraki bütün $n$'ler için $f(n) < g(n)$ ise $g$, $f$'ye *baskındır* deriz.

::: theorem thm:ptot-domination (Hiyerarşinin sırası) {lean="none: planned in math3-lean on the codes of Chapter 3"}
$\alpha$ ve $\beta$ kod, $n \in \mathbb{N}$ olsun.

1. $F_\alpha(n) \ge n + 1$.
2. $F_\alpha(n) < F_\alpha(n + 1)$.
3. $\alpha \to_n \beta$ ise $F_\beta(n) \le F_\alpha(n)$.
4. $\beta < \alpha$ ve $n \ge \max(1, N(\beta))$ ise $F_\beta(n) < F_\alpha(n)$.

Demek ki $F_\alpha$, bütün $\beta < \alpha$ için $F_\beta$'ya baskındır.
:::

::: proof
1, 2 ve 3. maddeleri $\alpha$ üzerinde tümevarımla birlikte ispatlarız. $\alpha = 0$ için üçü de açıktır.

*Ardıl.* $\alpha = \gamma + 1$ olsun ve iddialar $\gamma$ için geçerli olsun. $\gamma$ için 1. madde gereğince $F_\gamma$'nın her uygulaması bir sayıyı büyütür. Demek ki
$$ F_\alpha(n) = F_\gamma^{(n + 1)}(n) \ge F_\gamma(n) \ge n + 1 . $$ {#eq:ptot-succ-step}
Bu, 1. maddedir. $n \ge 1$ ise ikinci bir uygulama vardır ve bu yüzden $F_\alpha(n) > F_\gamma(n)$. 2. madde için önce $F_\gamma^{(n + 1)}$'in kesin artan olmasını, sonra bir uygulama daha kullanırız:
$$ F_\alpha(n) = F_\gamma^{(n + 1)}(n) < F_\gamma^{(n + 1)}(n + 1) < F_\gamma^{(n + 2)}(n + 1) = F_\alpha(n + 1) . $$
Madde 3 için $\alpha \to_n \beta$ ve $\beta \ne \alpha$ olsun. İlk adım $\gamma$'ya götürür, demek ki $\gamma \to_n \beta$. $\gamma$ için 3. madde ve @eq:ptot-succ-step gereğince $F_\beta(n) \le F_\gamma(n) \le F_\alpha(n)$.

*Limit.* $\alpha$ bir limit olsun ve iddialar daha küçük bütün kodlar için geçerli olsun. Madde 1, $\alpha[n]$ için geçerli olduğundan geçerlidir. $\alpha \to_n \beta$ ve $\beta \ne \alpha$ ise $\alpha[n] \to_n \beta$ olur ve bu yüzden $F_\beta(n) \le F_{\alpha[n]}(n) = F_\alpha(n)$. Bu, 3. maddedir. 2. madde için iki farklı fonksiyonu karşılaştırırız:
$$ F_\alpha(n) = F_{\alpha[n]}(n) < F_{\alpha[n]}(n + 1) \le F_{\alpha[n + 1]}(n + 1) = F_\alpha(n + 1) . $$ {#eq:ptot-limit-step}
İlk eşitsizlik, $\alpha[n]$ için 2. maddedir. İkincisi, @lem:ptot-walks lemmasından gelen $\alpha[n + 1] \to_{n + 1} \alpha[n]$ ile $\alpha[n + 1]$ için 3. maddedir.

*Madde 4.* @lem:ptot-walks lemmasının 3. maddesi gereğince $\alpha$'dan $n$ sayısıyla yapılan yürüyüş önce $\beta + 1$'e, sonra $\beta$'ya uğrar. Demek ki $F_{\beta + 1}(n) \le F_\alpha(n)$. Yukarıda, $n \ge 1$ için $F_\beta(n) < F_{\beta + 1}(n)$ olduğunu gördük.
:::

Maddeleri birlikte ispatlarız, çünkü bir limit için 2. madde, daha küçük kodlar için 3. maddeyi kullanır. 3. maddenin kendisi yalnızca 1. maddeyi gerektirir. 4. maddedeki sınır genel olarak küçültülemez. $\beta = 3$ ve $\alpha = \omega$ için $N(\beta) = 3$'tür. $n = 1$'de $F_3$ fonksiyonu daha büyüktür, $n = 2$'de ikisi eşittir, $n = 3$'ten başlayarak ise $F_\omega$ daha büyüktür.

::: pitfall pit:ptot-other-sequences (Diziler önemlidir)
İspat, temel dizilerimizin özel bir özelliğini kullandı: $\lambda[n + 1] \to_{n + 1} \lambda[n]$. $\lambda$'ya yükselen bir dizide bu özellik olmayabilir. $\omega \cdot 2$ için, $0, 1, 2, \dots$ yerlerinde $0, 4, \omega, \omega + 1, \omega + 2, \dots$ dizisini alın. Bu dizi kesin artarak $\omega \cdot 2$'ye yükselir. Ama $G(n) = F_{\lambda[n]}(n)$ olan $G$ fonksiyonu için şunu elde ederiz:
$$ G(1) = F_4(1) = F_3(F_3(1)) = F_3(2047) , \qquad G(2) = F_\omega(2) = F_3(2) . $$
Demek ki $G(1) > G(2)$ ve $G$ artan değildir. Daha kötüsü de olabilir. @exr:ptot-other-omega alıştırmasında $\omega$ için yeni bir dizi, $F_\omega$'yı istenildiği kadar büyük yapar. Bir fonksiyonun “$F_\alpha$ gibi büyüdüğünü” okuduğunuzda önce temel dizilere ve yineleme sayısına bakın.
:::

## İlkel özyinelemeli fonksiyonlar

İlkel özyinelemeli fonksiyonlar ne kadar ileri gider? $F_\omega$'nın altında kalırlar ve onları sınırlamak için sonlu $k$'li $F_k$ fonksiyonları yeter.

::: proposition prop:ptot-primitive-recursive (İlkel özyinelemeli fonksiyonlar) {lean="none: planned in math3-lean on the codes of Chapter 3"}

1. Her ilkel özyinelemeli $f \colon \mathbb{N}^k \to \mathbb{N}$ için öyle bir $m$ doğal sayısı vardır ki $\max x \ge 1$ olan bütün $x$'ler için $f(x) < F_m(\max x)$ olur.
2. Bütün $n \ge 1$ için $A(n, n) < F_\omega(n)$ olur ve $n \mapsto A(n, n)$, $k \in \mathbb{N}$ olan her $F_k$'ye baskındır.
3. $F_\omega$ hesaplanabilirdir ve ilkel özyinelemeli değildir.
:::

::: proof
Önce $m$ üzerinde tümevarımla, $n \ge 1$ için $A(m, n) \le F_m(n)$ olduğunu gösteririz. $m = 0$ için ikisi de $n + 1$'dir. @def:prec-ackermann denklemleri, $A(m + 1, n)$'nin 1'den $A_m(y) = A(m, y)$ fonksiyonunun $n + 1$ uygulamasıyla elde edildiğini söyler. Yoldaki bütün sayılar en az 1'dir. Demek ki tümevarım hipotezi ve @thm:ptot-domination teoreminin 2. maddesi gereğince
$$ A(m + 1, n) = A_m^{(n + 1)}(1) \le F_m^{(n + 1)}(1) \le F_m^{(n + 1)}(n) = F_{m + 1}(n) . $$ {#eq:ptot-ackermann-bound}

1. @thm:prec-ackermann-dominates gereğince bütün $x$'ler için $f(x) < A(m, \max x)$ olan bir $m$ vardır. $\max x \ge 1$ için bu, en çok $F_m(\max x)$'tir.
2. $n \ge 1$ için $A(n, n) \le F_n(n) < F_{n + 1}(n) = F_\omega(n)$. $F_k$ fonksiyonu ilkel özyinelemelidir, çünkü her fonksiyon bir öncekinden bir ilkel özyinelemeyle elde edilir. Demek ki öyle bir $m$ vardır ki bütün $n$ için $F_k(n) < A(m, n)$ olur. $n \ge m$ için bu en çok $A(n, n)$'dir, çünkü $A$ her iki argümanda da artar (@prop:prec-ackermann-monotone).
3. Hesaplanabilir bir fonksiyon $F_{n + 1}(n)$'yi verir, çünkü @eq:ptot-fast özyinelemesi bir programdır. $F_\omega$ ilkel özyinelemeli olsaydı 1. madde, bütün $n \ge 1$ için $F_\omega(n) < F_m(n)$ olan bir $m$ verirdi. Ama $n = m + 1$ için $F_\omega(n) = F_{n + 1}(n) > F_m(n)$ olur.
:::

Önerme yalnızca bir yönde gider. Değerleri 0 ve 1 olan bir fonksiyon ilkel özyinelemeli olmayabilir, hatta hesaplanabilir bile olmayabilir. Kendi üzerinde duran programların kodlarında 1, başka yerlerde 0 değerini alan fonksiyon bir örnektir. Değerlerin büyümesi, bir programın onları bulmak için gerektirdiği zaman hakkında hiçbir şey söylemez. @sec:ptot-classification kısmında çalışma süresini sınırlayacağız ve o zaman “ise” yönü de doğru olacak.

Demek ki hiyerarşinin ilk $\omega$ fonksiyonu ilkel özyinelemeli fonksiyonlara aittir ve $F_\omega$, Ackermann fonksiyonunun rolünü oynar. Hiyerarşi ondan sonra uzun süre devam eder. $F_{\omega + 1}$, $F_{\omega \cdot 2}$, $F_{\omega^2}$, $F_{\omega^\omega}$ ve $F_{\omega^{\omega^\omega}}$ fonksiyonlarının hepsi aynı kısa @alg:ptot-hierarchy programıyla hesaplanabilir. Değerlerine erişilemez ama tanımlarına erişilir ve bir teori onlar hakkında olgular ispatlayabilir.

::: check chk:ptot-fast

1. $F_{\omega + 1}(0)$'ı hesaplayın ve $F_{\omega + 1}(1)$'i, indisi sonlu olan bir $F_k$ fonksiyonuyla yazın.
2. Teorem, $F_{\omega + 1}(n) < F_{\omega \cdot 2}(n)$ eşitsizliğini hangi $n$'den başlayarak verir?
3. @thm:ptot-domination teoreminin ispatı, @pit:ptot-other-sequences içindeki $G$ fonksiyonu için nerede bozulur?
4. @prop:ptot-primitive-recursive önermesinin hangi maddesi $n \ge 1$ koşulunu gerektirir ve 0'da ne olur?
:::
