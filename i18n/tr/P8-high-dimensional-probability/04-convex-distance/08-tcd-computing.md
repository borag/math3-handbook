---
title: Hesaplama
source: content/P8-high-dimensional-probability/04-convex-distance/08-tcd-computing.md
source_hash: "e69031f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$d_T(x, A)$'nın tanımı bütün fiyatlar üzerinden bir supremumdur. @prop:tcd-hull bunu geometrik bir probleme dönüştürür: sonlu bir $U \subseteq \{0, 1\}^n$ kümesinin dışbükey örtüsü $V$ içinde $0$'a en yakın noktayı bulun. Örtünün bir $v = \sum_j w_j u_j$ noktasını ağırlıklarıyla birlikte tutar ve onu iyileştiririz.

Örtünün her noktası iki sınır verir ve bu sınırlar bize ne zaman duracağımızı söyler.

::: proposition prop:tcd-certify (Her nokta için bir hata sınırı) {lean="none: it uses the convex distance"}
$U = U(x, A)$ ve $V = V(x, A)$ olsun, ayrıca $v \in V$ ve $v \ne 0$ olsun. O zaman şu geçerlidir:
$$ \frac{\min_{u \in U} \langle v, u \rangle}{\lvert v \rvert} \le d_T(x, A) \le \lvert v \rvert . $$ {#eq:tcd-certify}
:::

::: proof
Üst sınır @prop:tcd-hull ile verilir. $v$'nin koordinatları negatif değildir, bu yüzden @eq:tcd-convex-distance içinde $\alpha = v/\lvert v \rvert$ almaya izin vardır. Bu da alt sınırı verir.
:::

İki sınır eşitse $v$ en yakın noktadır.

::: algorithm alg:tcd-least-norm (Bir dışbükey örtüde en küçük norm)
Girdi: hiçbir koordinatı negatif olmayan $u_1, \ldots, u_N$ vektörleri ve bir $\tau > 0$ toleransı.

1. $v$, vektörlerin en kısası olsun. Ona $1$ ağırlığını, ötekilere $0$ ağırlığını verin.
2. $\lvert v \rvert \le \tau$ ise $0$ ve $\lvert v \rvert$ sınırlarını döndürün.
3. $u_p$, bütün $j$'ler üzerinden $\langle v, u_j \rangle$ değeri en küçük olan vektör olsun; $u_q$ ise ağırlığı $w_j$ pozitif olan bütün $j$'ler üzerinden bu değeri en büyük olan vektör olsun.
4. $\lvert v \rvert - \langle v, u_p \rangle / \lvert v \rvert \le \tau$ ise $\langle v, u_p \rangle / \lvert v \rvert$ ve $\lvert v \rvert$ sınırlarını döndürün.
5. $s = \min\big( w_q, \langle v, u_q - u_p \rangle / \lvert u_q - u_p \rvert^2 \big)$ olsun. $s$ ağırlığını $u_q$'dan $u_p$'ye taşıyın; böylece $v$, $v + s(u_p - u_q)$ olur. Adım 2'ye gidin.
:::

`examples/P8/convexdist/convexdist.go` içindeki `LeastNorm` fonksiyonu bu algoritmadır, `Distance` ise onu bir nokta ile bir kümenin örüntülerine uygular.

*Neden işe yarar.* Döndürülen sınırlar @prop:tcd-certify gereğince doğrudur. Adım 5'te $\langle v, u_q \rangle \ge \lvert v \rvert^2 > \langle v, u_p \rangle$ olur, çünkü $\lvert v \rvert^2$, pozitif ağırlıklı $\langle v, u_j \rangle$ değerlerinin bir ortalamasıdır. Bu yüzden $s$, $0$'dan $\langle v, u_q - u_p \rangle / \lvert u_q - u_p \rvert^2$ değerine kadar artarken $\lvert v + s(u_p - u_q) \rvert$ azalır ve her adım $v$'yi kısaltır. $v$ noktaları en yakın noktaya yakınsar, bu yüzden döngü her $\tau > 0$ için sona erer [@mitchell1974].

@ex:tcd-two-points için bir adım yeterlidir. Başlangıç $v = (0, 0, 1)$ noktasıdır; burada $u_p = (1, 1, 0)$ ve $u_q = v$ olur. O zaman $s = \min(1, \frac13)$ olur ve yeni nokta $(\frac13, \frac13, \frac23)$ noktasıdır. Artık her iki sınır da $\sqrt{2/3}$'tür.

Testler @eq:tcd-talagrand eşitsizliğini $\{0, 1\}^3$ kümesinin boş olmayan $255$ alt kümesinin tümü ve bitlerin üç dağılımı için kontrol eder.

::: check chk:tcd-computing
1. $x \in A$ ise algoritma ne döndürür?
2. $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ örüntülerinin örtüsünde en yakın nokta $\frac13 (1, 1, 1)$ noktasıdır. @eq:tcd-certify, $v = (\frac12, \frac12, 0)$ için hangi sınırları verir?
:::
