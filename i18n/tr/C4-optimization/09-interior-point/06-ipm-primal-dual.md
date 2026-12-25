---
title: Uygulamada primal-dual yöntemler
source: content/C4-optimization/09-interior-point/06-ipm-primal-dual.md
source_hash: "9407e11f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısa adımlı yöntem merkezî yola yakın bir başlangıç noktası ister ve adımları kısadır. Kullanımdaki yöntemler bu iki koşulu da bırakır. Bir **primal-dual iç nokta yöntemi** (primal-dual interior point method), @eq:ipm-relaxed-kkt denklemleri üzerinde Newton adımlarıyla $x$, $y$ ve $s$'yi birlikte hareket ettirir, $x > 0$ ve $s > 0$ koşulunu korur, hedef $\sigma \mu$'yu ve adım uzunluğunu her adımda seçer. S. Mehrotra'nın yöntemi [@mehrotra1992], doğrusal programlar için yazılmış kodların çoğunun temelidir.

## Olurlu olmayan bir noktadan başlamak

@eq:ipm-newton-system sisteminin ilk iki satırı doğrusaldır, bu yüzden Newton yöntemi bunları tek bir tam adımda çözer. Daha kısa bir adım bunların bir kısmını çözer. $x_+ = x + \alpha_p \Delta x$ ise şu olur:
$$ r_p^+ = b - A x - \alpha_p A \Delta x = (1 - \alpha_p) \, r_p , $$
ve $y$ ile $s$ da $\alpha_d$ adımıyla hareket ederse aynı biçimde $r_d^+ = (1 - \alpha_d) r_d$ olur. Dolayısıyla yöntem, $x = s = e$ ve $y = 0$ gibi, $x > 0$, $s > 0$ olan herhangi bir noktadan başlayabilir. Artıklar $1 - \alpha_p$ ve $1 - \alpha_d$ ile çarpılarak azalır ve ilk tam adımdan sonra sıfır olur. $x$ için $\alpha_p$ adımı ile $(y, s)$ için $\alpha_d$ adımı birbirinden farklı olabilir.

## Öngörücü-düzeltici yöntem

Bir $(x, y, s)$ noktasında afin adım, @eq:ipm-newton-system sisteminin $\sigma = 0$ için çözümüdür. Bu adım doğrusal programın çözümünü hedefler ve ne kadar ileri gidebildiği, $\mu$'nün bu adımda ne kadar azalabileceğini söyler. İleri gidebiliyorsa hedef küçüktür. Tam afin adım, $0$ değil, $(x_j + \Delta x_j^a)(s_j + \Delta s_j^a) = \Delta x_j^a \Delta s_j^a$ çarpımlarını verir ve düzeltici adım bu ikinci mertebeden terimi ortadan kaldırır.

::: algorithm alg:ipm-primal-dual (Mehrotra'nın öngörücü-düzeltici yöntemi) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
Girdi: $A$, $b$, $c$, $x > 0$ ve $s > 0$ olan bir nokta ve bir tolerans $\varepsilon > 0$.
1. tekrarlayın:
2. | $r_p$, $r_d$ ve $\mu = \langle x, s \rangle / n$ değerlerini hesaplayın; $\mu$, $\lVert r_p \rVert$ ve $\lVert r_d \rVert$, $b$ ve $c$'ye göre $\varepsilon$'un altındaysa durun
3. | öngörücü: afin adım $(\Delta x^a, \Delta y^a, \Delta s^a)$ için @eq:ipm-newton-system sistemini $r_c = -XSe$ ile çözün
4. | $\alpha_p^a$ ve $\alpha_d^a$, $x + \alpha_p^a \Delta x^a \ge 0$ ve $s + \alpha_d^a \Delta s^a \ge 0$ olacak şekilde $1$'i geçmeyen en büyük adımlar olsun
5. | $\mu_a = \langle x + \alpha_p^a \Delta x^a, s + \alpha_d^a \Delta s^a \rangle / n$ ve $\sigma = (\mu_a / \mu)^3$ olsun
6. | düzeltici: @eq:ipm-newton-system sistemini aynı matris ve $r_c = \sigma \mu e - XSe - \Delta X^a \Delta S^a e$ ile çözün
7. | $\alpha_p$ ve $\alpha_d$'yi, $x \ge 0$ ve $s \ge 0$ sınırına olan adımın $0.99$ katı ile $1$'in küçüğü olarak belirleyin
8. | $x = x + \alpha_p \Delta x$ ve $(y, s) = (y, s) + \alpha_d (\Delta y, \Delta s)$ olsun
:::

İki çözüm tek bir matrisi paylaşır. Bu bölümün sonundaki Bağlantı kısmının biçiminde bu matris, $D = XS^{-1}$ olmak üzere $A D A^{\mathsf T}$'dir ve onun Cholesky ayrışımı bir adımın ana maliyetidir. İkinci çözüm yalnızca iki üçgen sistem çözümüne mal olur. $\sigma = (\mu_a/\mu)^3$ ifadesindeki küp, deneyle bulunmuş bir kuraldır ve geniş bir problem yelpazesinde iyi çalışır [@mehrotra1992]. `examples/C4/interior/` içindeki `PrimalDual` fonksiyonunda adım şöyledir:

```go file=examples/C4/interior/primaldual.go region=mehrotra
rc := make([]float64, n)
for j := range rc {
    rc[j] = -x[j] * s[j]
}
L := Factor(lp.A, x, s)                        // one factorization for both solves
ax, _, as := Newton(lp.A, L, x, s, rp, rd, rc) // the affine step
ap, ad := maxStep(x, ax), maxStep(s, as)
muAff := convex.Dot(step(x, ap, ax), step(s, ad, as)) / float64(n)
sigma := math.Pow(muAff/mu, 3) // the centering parameter
for j := range rc {
    rc[j] = sigma*mu - x[j]*s[j] - ax[j]*as[j]
}
dx, dy, ds := Newton(lp.A, L, x, s, rp, rd, rc) // the corrector step
ap = math.Min(1, 0.99*maxStep2(x, dx))
ad = math.Min(1, 0.99*maxStep2(s, ds))
x, y, s = step(x, ap, dx), step(y, ad, dy), step(s, ad, ds)
```

Burada `maxStep`, $1$'i geçmeyen en büyük adımı, `maxStep2` ise üst sınırı olmayan en büyük adımı verir.

## Çalıştırmalar

Bölüm 5'teki diyet problemi standart biçimde, $n = 5$ ve $x = s = e$, $y = 0$ başlangıcıyla ele alındığında dualite ölçüleri şöyledir:
$$ \mu_0, \dots, \mu_6 = 1, \ 0.332, \ 4.89 \cdot 10^{-3}, \ 4.89 \cdot 10^{-5}, \ 4.89 \cdot 10^{-7}, \ 4.89 \cdot 10^{-9}, \ 4.89 \cdot 10^{-11} . $$
$x$'in ilk iki bileşeni $(1, 1)$'den $(0.963, 1.940)$'a, sonra $(0.998, 2.0016)$'ya gider ve sonda $\langle c, x \rangle - \langle b, y \rangle$ boşluğu $2.6 \cdot 10^{-10}$ olur. $y$ çarpanları, Bölüm 5'in dual çözümü olan $(1, 1, 0)$'a ulaşır (`TestDiet`). Üçüncü adımdan itibaren $\mu$ her adımda yüzde birine iner. Bu, sınıra kadar olan yolun $0.99$'unu almanın etkisidir: adım, $\mu$'yü neredeyse sıfır yapacak olan afin adıma yakındır ve $0.01$ çarpanı geriye kalır.

$5$ satırlı ve $10$ sütunlu $100$ rastgele problemde yöntem $8$ ile $14$ arasında adım atar. Optimal değerleri, Bölüm 5'teki kesin simpleks yönteminin değerleriyle $10^{-8}$'in altında bir bağıl hatayla uyuşur (`TestRandomLPs`). @fig:ipm-counts içindeki resim, adım sayısının büyüklükle nasıl arttığını gösterir.

::: figure fig:ipm-counts {fig=c4-ipm-counts width=0.8}
$m$ satırlı ve $2m$ sütunlu $10$ rastgele doğrusal programda Mehrotra yönteminin ortalama adım sayısı; $m = 10$, $20$, $50$, $100$, $200$ ve $400$ için $9.8$, $11.7$, $13.2$, $14.2$, $15.4$ ve $16.5$. Gri eğri $9.8 \sqrt{m/10}$, @thm:ipm-short-step sınırının biçimine sahiptir ve $m = 400$'de $62$'ye ulaşır.
:::

Sayı yavaş, yaklaşık büyüklüğün logaritması gibi artar; bu, sınırdaki $\sqrt n$'nin çok altındadır. Yukarıdaki biçimdeki yöntem için böyle bir sınır ispatlanmamıştır ve teorisi, kodların nadiren kullandığı güvenlik önlemleri gerektirir [@wright1997]. Yöntem bir köşe değil, optimal yüze yakın bir nokta döndürür. Köşe gerektiğinde simpleks yönteminin birkaç pivotu işi bitirir.

N. Karmarkar 1984'te bu türden bir yöntemi, problemin büyüklüğüne göre polinom olan bir sınırla yayımladığında [@karmarkar1984], simpleks yöntemi 1947'den beri standart pratik yöntemdi. Sonraki on yılda, yukarıdaki türden primal-dual yöntemler büyük problemlerde simpleks yöntemiyle rekabet eder hâle geldi.

::: check chk:ipm-primal-dual
“$x_1 + x_2 = 1$, $x \ge 0$ koşulları altında $x_1 + 2 x_2$ ifadesini minimize edin” problemi için $x = s = e$ ve $y = 0$ başlangıcından $r_p$ ve $r_d$ değerlerini ve afin adımı hesaplayın. Tam afin adımın çözüme indiğini gösterin ve $\sigma$'yı bulun. @alg:ipm-primal-dual algoritmasının 7. adımı bu durumda ne yapar?
:::
