---
title: "Çarpanları bulma"
source: content/D5-coding-theory/13-list-decoding/07-ldec-roots.md
source_hash: "479d026e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Algoritmanın 4. adımı, $y - f(x)$'in $Q(x, y)$'yi böldüğü, derecesi $k$'den küçük bütün $f$'leri gerektirir. @thm:pring-division gereğince bu, $Q(x, f(x)) = 0$ demektir. Roth ve Ruckenstein, $f$'nin katsayılarını sabit terimden başlayarak birbiri ardına bulur.

$f = c_0 + c_1 x + \dots + c_{k-1}x^{k-1}$ ve $Q(x, f(x)) = 0$ olsun. $x = 0$ koyun. O zaman $Q(0, c_0) = 0$'dır, dolayısıyla $c_0$, bir değişkenli $Q(0, y)$ polinomunun bir köküdür. Bu, yalnızca $Q(0, y) \ne 0$ ise işe yarar. Bu yüzden önce $Q$'yu, onu bölen en yüksek $x$ kuvvetine böleriz. Sonra $f = c_0 + x f_1$ yazar ve $f_1$'i aynı biçimde, $Q(x, xy + c_0)$ polinomunda ararız.

::: algorithm alg:ldec-roth-ruckenstein (Roth ve Ruckenstein)
1. girdi: $\mathbb{F}_q[x, y]$'de bir $Q \ne 0$ polinomu ve $k \ge 1$; hiç katsayı olmadan $\operatorname{visit}(Q; \;)$ çağrısını çalıştırın
2. $\operatorname{visit}(P; c_0, \dots, c_{s-1})$:
3. $s = k$ ise: $P(x, 0) = 0$ ise $c_0 + \dots + c_{k-1}x^{k-1}$ polinomunu çıktı olarak verin; geri dönün
4. $P$'yi, onu bölen en yüksek $x$ kuvvetine bölün
5. $P(0, \gamma) = 0$ olan her $\gamma \in \mathbb{F}_q$ için: $\operatorname{visit}(P(x, xy + \gamma); c_0, \dots, c_{s-1}, \gamma)$ çağrısını çalıştırın
:::

```go file=examples/D5/listdecode/listdecode.go region=roots
var visit func(p Poly2, g gf.Poly)
visit = func(p Poly2, g gf.Poly) {
    nodes[len(g)]++
    if len(g) == k {
        if p[0].Deg() < 0 { // p(x, 0) = 0
            list = append(list, g)
        }
        return
    }
    p = divideX(p)
    for _, c := range f.Roots(atZero(p)) {
        visit(substitute(f, p, c), append(slices.Clone(g), c))
    }
}
visit(q, nil)
```

Burada `divideX` 4. adımdır, `atZero` $P(0, y)$'yi, `substitute` $P(x, xy + \gamma)$'yı döndürür, `nodes` ise çağrıları sayar.

::: theorem thm:ldec-roth-ruckenstein (Roth ve Ruckenstein) {lean="none: needs an invariant of the recursion over the coefficients of the roots and a count of its calls; the proof is long"}
$Q \ne 0$ olan bir $Q \in \mathbb{F}_q[x, y]$ alın ve $k \ge 1$ olsun. @alg:ldec-roth-ruckenstein, $\deg f < k$ olan ve $y - f(x)$'in $Q$'yu böldüğü $f$ polinomlarının hepsini, her birini bir kez döndürür, başka hiçbir şey döndürmez. $1 \le s \le k$ olan her $s$ için, $s$ katsayılı en çok $\deg_y Q$ çağrı vardır.
:::

::: proof
*Değişmez.* $s$ katsayılı her çağrıda, şu eşitliğin sağlandığı bir $a \ge 0$ sayısı vardır:
$$ x^a P(x, y) = Q(x, \, c_0 + c_1 x + \dots + c_{s-1}x^{s-1} + x^s y) . $$ {#eq:ldec-invariant}
$s = 0$ için bu, $a = 0$ ile geçerlidir. 4. adım $P$'yi, $x$'in bir kuvveti olan bir çarpanla değiştirir ve bu kuvvet $a$'ya geçer. Sonra iki tarafta $y$ yerine $xy + \gamma$ koymak, sonraki çağrının eşitliğini verir. Ayrıca $P \ne 0$'dır: $y$ yerine $g(x) + x^s y$ koymak, $y$'ye göre baş katsayıyı $x$'in bir kuvvetiyle çarpar.

*Yalnızca doğru yanıtlar.* $s = k$ için @eq:ldec-invariant eşitliğinde $y = 0$ koyun. Demek ki $g = c_0 + \dots + c_{k-1}x^{k-1}$ için, ancak ve ancak $Q(x, g(x)) = 0$ ise $P(x, 0) = 0$'dır. Bu, $y - g$'nin $Q$'yu böldüğü anlamına gelir. $k$ katsayılı farklı çağrıların $g$ polinomları farklıdır.

*Bütün yanıtlar.* $f = c_0 + \dots + c_{k-1}x^{k-1}$ ile $Q(x, f(x)) = 0$ olsun. $c_0, \dots, c_{s-1}$ ile çağrının yapıldığını $s$ üzerinde tümevarımla gösteriyoruz. $s = 0$ için bu doğrudur. $s < k$ için yapılmışsa @eq:ldec-invariant eşitliğinde $y = f_s(x) = c_s + c_{s+1}x + \dots + c_{k-1}x^{k-1-s}$ koyun. Sağ taraf $Q(x, f(x)) = 0$'dır, dolayısıyla $P(x, f_s(x)) = 0$'dır ve bu, 4. adımdan sonra da doğru kalır. $x = 0$'da $P(0, c_s) = 0$ elde ederiz. Demek ki 5. adım $\gamma = c_s$'yi dener.

*Çağrıların sayısı.* $P$, 4. adımdan sonraki polinom olsun ve $\gamma$'nın, $P(0, y)$'nin bir kökü olarak katlılığı $m$ olsun. $P(x, y + \gamma) = \sum_j p_j(x) y^j$ yazın. O zaman $j < m$ için $p_j(0) = 0$ ve $p_m(0) \ne 0$'dır. Sonraki çağrı $P(x, xy + \gamma) = \sum_j x^j p_j(x) y^j$'yi alır. $j = m$ olan terim, en çok $x^m$ ile bölünebileceğini gösterir. $j > m$ olan terimler $x^{m+1}$ ile bölünür. Demek ki sonraki çağrının 4. adımından sonra, $x = 0$'daki polinomun $y$'ye göre derecesi en çok $m$'dir.

Sabit bir $s < k$ için $\sigma_s$, 4. adımdan sonraki $P(0, y)$ derecelerinin, $s$ katsayılı bütün çağrılar üzerinden toplamı olsun. Bir polinomun köklerinin katlılıklarının toplamı en çok polinomun derecesidir. Demek ki $s + 1$ katsayılı en çok $\sigma_s$ çağrı vardır ve $s + 1 < k$ ise $\sigma_{s+1} \le \sigma_s$'dir. $\sigma_0 \le \deg_y Q$ olduğu için iddia çıkar.
:::

@fig:ldec-roots bir örnek gösterir.

::: figure fig:ldec-roots {fig=d5-ldec-roots width=0.85}
$\mathbb{F}_7$ üzerinde $k = 3$ için $Q = (y - 1 - 2x - 3x^2)(y - 1 - 2x)(y - 4 - x^2)(y - 5 - x^3)(y^2 - x)$'te arama. Her düğüm, eklenen katsayıyı gösterir. Üç yaprak çarpan verir.
:::

::: example ex:ldec-roots (Ağaç)
@fig:ldec-roots içinde $Q(0, y) = (y - 1)^2(y - 4)(y - 5)y^2$'nin kökleri 1, 4, 5 ve 0'dır. $\gamma = 0$ için $y^2 - x$ çarpanı $x^2 y^2 - x$ olur, $x$ ile bölündükten sonra da $x y^2 - 1$ olur. Demek ki sonraki polinomun $x = 0$'da kökü yoktur ve dal biter. 5 dalı, derecesi fazla büyük olan $5 + x^3$'ü izler ve son test onu atar. Liste $1 + 2x$, $1 + 2x + 3x^2$ ve $4 + x^2$'dir.
:::

## Maliyet

::: proposition prop:ldec-cost (Guruswami-Sudan algoritmasının maliyeti) {lean="none: the count of the operations of the algorithm; the module has no model of its cost"}
$2 \le k \le n \le q$ ve $r \ge 1$ olsun, $D$, @alg:ldec-parameters ile bulunan sayı ve $\ell = \lfloor D/(k - 1) \rfloor$ olsun. Algoritma $\mathbb{F}_q$'da interpolasyon için $O(n^3 r^6)$, çarpanları arama için $O(k\ell^2(\ell D + q))$ ve son test için $O(\ell n k)$ işlem gerektirir. Burada $D < rn$'dir, dolayısıyla $r \le n(k - 1)$ için toplam en çok, $n$ ve $q$'nun bir polinomudur.
:::

::: proof
*İnterpolasyon.* $N = nr(r + 1)/2$ denklem vardır. Yok etme, bilinmeyenlerin yalnızca $N + 1$ tanesini gerektirir, çünkü bilinmeyenleri denklemlerinden çok olan homojen bir sistemin sıfırdan farklı bir çözümü vardır. $O(N^3) = O(n^3 r^6)$ işlem gerektirir.

*Çarpanlar.* @eq:ldec-invariant eşitliğinde $Q$'nun $x^i y^j$ tek terimlisi, $v \le j$ olan $y^v$'li terimler verir ve bunların $x$'e göre derecesi, $s \le k$ olduğu için, en çok $i + (k - 1)(j - v) + sv \le D + v$'dir. Demek ki $P$'nin derecesi $y$'ye göre en çok $\ell$, $x$'e göre en çok $D + \ell \le 2D$'dir. $y \to xy + \gamma$ yerine koyması, $x$'in polinomlarının $O(\ell^2)$ tane katını toplar ve bunun maliyeti $O(\ell^2 D)$'dir. $P(0, y)$'nin köklerini bulmak için $q$ elemanın hepsini deneriz ve bunun maliyeti $O(q\ell)$'dir. @thm:ldec-roth-ruckenstein gereğince en çok $1 + k\ell$ çağrı vardır.

*Test.* En çok $\ell$ polinomun $n$ noktadaki değeri, her biri $O(k)$ işlemle hesaplanır. $r \le n(k - 1)$ için $D < rn$ ve $\ell \le D$ sayıları en çok $n$'nin polinomlarıdır.
:::

$n = q$ ya da $n = q - 1$ olan kodlar için bu, $n$'nin bir polinomudur. En çok maliyet interpolasyondadır. Daha hızlı yöntemler denklemlerin yapısını kullanır [@rothruckenstein2000]. İki değişkenli her polinomu çarpanlarına ayıran algoritmalar da vardır, ama bize yalnızca $y - f(x)$ çarpanları gerekir.

::: check chk:ldec-roots
1. $\mathbb{F}_5$ üzerinde $Q = y^2 - x^2$ için, $k = 2$ ile @alg:ldec-roth-ruckenstein algoritmasını çalıştırın. Her $s$ için kaç çağrı vardır?
2. Onu $Q = xy - x$ için $k = 1$ ile çalıştırın. 4. adım olmasaydı ne olurdu?
3. $\operatorname{RS}_{32}[32, 4]$ ve $r = 3$ için $D = 32$'dir. $s = 2$ olan en çok kaç çağrı olabilir?
:::
