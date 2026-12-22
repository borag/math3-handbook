---
title: Weil eşleşmesi ve Tate modülü
source: content/T4-elliptic-curves/09-isogenies/06-isog-weil.md
source_hash: "57455e7c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $n \geq 2$ ve $p \nmid n$ olsun. Bu durumda @prop:isog-deg-n gereğince $E[n] \cong (\mathbb{Z}/n)^2$ olur. @thm:ecff-structure ispatı, $E[n]$ üzerinde değerlerini birim köklerden alan bir eşleşmeyi ispatsız kabul etmişti. Şimdi onu tanımlıyoruz ama çift doğrusallığını ve dejenere olmamasını kaynaktan alıyoruz.

## Miller fonksiyonları

$E$ üzerindeki $R$ ve $S$ noktaları için $\ell_{R,S}$, $R$ ve $S$ noktalarından geçen doğru olsun. $R = S$ ise teğet doğrudur. Doğruyu $y - \lambda x - c$ biçiminde yazarız. $R = -S \neq O$ ise doğru düşeydir ve $\ell_{R,S} = x - x_R$ alırız. $R \neq O$ için $v_R = x - x_R$ olsun, ayrıca $v_O = 1$ olsun. Mertebesi $n$ olan bir $P \in E[n]$ seçin. *Miller fonksiyonları* şunlardır:
$$ f_{1,P} = 1 , \qquad f_{i+1,P} = f_{i,P} \, \frac{\ell_{iP,P}}{v_{(i+1)P}} \quad (1 \leq i < n) . $$ {#eq:isog-miller}
$\ell_{iP,P}$ doğrusu $E$ ile $iP$, $P$ ve $-(i+1)P$ noktalarında kesişir, $v_{(i+1)P}$ ise $\pm(i+1)P$ noktalarında kesişir. Bu yüzden yeni çarpanın sıfırları $iP$ ve $P$ noktalarında, kutupları $(i + 1)P$ ve $O$ noktalarındadır. Tümevarımla $f_{i,P}$ fonksiyonunun $P$'de $i$ mertebeli bir sıfırı, $iP$'de bir kutbu ve $O$'da $i - 1$ mertebeli bir kutbu vardır. $i = n$ için $nP = O$ olduğundan $f_{n,P}$ fonksiyonunun $P$'de $n$ mertebeli bir sıfırı, $O$'da $n$ mertebeli bir kutbu vardır ve başka sıfırı ya da kutbu yoktur.

::: definition def:isog-weil-pairing (Weil eşleşmesi)
$P, Q \in E[n]$ noktalarının ikisinin de mertebesi $n$ olsun ve $Q \notin \langle P \rangle$ olsun. $P$ ve $Q$ noktalarının **Weil eşleşmesi** (Weil pairing) şudur:
$$ e_n(P, Q) = (-1)^n \frac{f_{n,P}(Q)}{f_{n,Q}(P)} . $$ {#eq:isog-weil}
:::

$Q \notin \langle P \rangle$ olduğundan $Q$ noktası, @eq:isog-miller içindeki hiçbir çarpanın sıfırı ya da kutbu değildir. Ayrıca $P \notin \langle Q \rangle$ olduğundan bu kesir tanımlıdır. Sonraki teoremin 1. maddesi $e_n$ dönüşümünü bütün $E[n]$ kümesine genişletir.

::: theorem thm:isog-weil-properties (Weil eşleşmesinin özellikleri)
$E$, $K$ üzerinde bir eliptik eğri olsun ve $p \nmid n$ olsun. $\mu_n \subseteq \overline{K}^{\times}$, 1'in $n$. dereceden kökleri grubu olsun.

1. $e_n$, $P$ ve $Q$ değişkenlerinde çift doğrusal olan bir $E[n] \times E[n] \to \mu_n$ dönüşümüne genişler. $P \in E[mn]$ ve $Q \in E[n]$ için $e_{mn}(P, Q) = e_n(mP, Q)$ olur.
2. $e_n(P, P) = 1$ olur, dolayısıyla $e_n(Q, P) = e_n(P, Q)^{-1}$ olur.
3. Her $Q \in E[n]$ için $e_n(P, Q) = 1$ ise $P = O$ olur. Değerler $\mu_n$ kümesini doldurur.
4. $\overline{K}$'nin $K$ üzerindeki her $\sigma$ otomorfizması için $e_n(\sigma P, \sigma Q) = \sigma(e_n(P, Q))$ olur.
5. $\phi : E \to E'$ bir izojeni, $P \in E[n]$ ve $Q' \in E'[n]$ ise $e'_n(\phi P, Q') = e_n(P, \hat{\phi}Q')$ olur. Özel olarak $\alpha \in \operatorname{End}(E)$ için $e_n(\alpha P, \alpha Q) = e_n(P, Q)^{\deg \alpha}$ olur.
:::

::: proof
4\. madde tanımdan çıkar. $E$'nin katsayıları $K$ içindedir, bu yüzden $\sigma$, $P$ için kullanılan doğruları $\sigma P$ için kullanılan doğrulara götürür. Dolayısıyla $f_{n,\sigma P}(\sigma Q) = \sigma(f_{n,P}(Q))$ olur. $P$ ile $Q$ yer değiştirince de aynısı geçerlidir.

5\. maddenin ikinci iddiası birincisinden çıkar: çift doğrusallık gereğince $e_n(\alpha P, \alpha Q) = e_n(P, \hat{\alpha}\alpha Q) = e_n(P, Q)^{\deg \alpha}$ olur. 3. maddenin ikinci iddiası birincisinden çıkar. $E[n]$ için bir $P_1, Q_1$ tabanı alın ve $\zeta = e_n(P_1, Q_1)$ olsun. 1. ve 2. maddelere göre her değer, bazı $a, b, c, d$ tam sayıları için $\zeta^{ad - bc}$ biçimindedir. Böylece görüntü $\langle \zeta \rangle$ olur; bu grubun mertebesine $m$ diyelim. O zaman her $Q$ için $e_n(mP, Q) = e_n(P, Q)^m = 1$ olur. Dolayısıyla her $P \in E[n]$ için $mP = O$ olur ve $m = n$ çıkar. 2. maddede ikinci iddia, $e_n(P + Q, P + Q) = 1$ eşitliğini açarak birinciden çıkar.

1\. maddeyi ve 2., 3. ve 5. maddelerin ilk iddialarını [@silverman2009, Önerme III.8.1 ve III.8.2] ve [@washington2008, Teorem 11.7] kaynaklarından alıyoruz. Orada $S$ ve $T$ noktalarının eşleşmesi, $g(X)^n = f_{n,T}(nX)$ olan bir $g$ fonksiyonu için $g(X + S)/g(X)$ olarak tanımlanır. Bu, @eq:isog-weil eşitliğidir ya da onun tersidir [@miller2004], ve alıntılanan iddialar ikisi için de geçerlidir.
:::

$\mathbb{F}_q$ üzerindeki bir eğrinin Frobenius endomorfizması için 5. madde $e_n(\varphi P, \varphi Q) = e_n(P, Q)^{\deg \varphi} = e_n(P, Q)^q$ verir. Çift doğrusallık ve 3. maddeyle birlikte @thm:ecff-structure ispatında kullanılan şey budur.

::: algorithm alg:isog-miller (Miller fonksiyonlarıyla Weil eşleşmesi)
Girdi: $Q \notin \langle P \rangle$ olan, mertebesi $n$ olan $P, Q \in E[n]$.
1. $(P, Q)$ ve $(Q, P)$ içindeki her $(A, B)$ için:
2. | $h \gets 1$; $R \gets A$
3. | $i = 1, \dots, n - 1$ için: $h \gets h \cdot \ell_{R,A}(B)/v_{R + A}(B)$; $R \gets R + A$
4. | $h$ değerini $f_{n,A}(B)$ olarak kaydedin
5. $(-1)^n f_{n,P}(Q)/f_{n,Q}(P)$ değerini döndürün
:::

Döngü $n - 1$ adım sürer. Miller'in kendi algoritması $n$'nin ikili basamaklarını izler ve $O(\log n)$ adım sürer [@miller2004]. Bu, Bölüm 7'deki MOV saldırısını uygulanabilir kılar.

```go file=examples/T4/isogeny/miller.go region=miller
// MillerF returns f_{n,P}(Q), where f_{1,P} = 1 and f_{i+1,P} =
// f_{i,P} l_{iP,P}/v_{(i+1)P}. The divisor of f_{n,P} is n(P) - n(O)
// when nP = O.
func MillerF[E any](c *ellcurve.Curve[E], n int, P, Q ellcurve.Point[E]) (E, error) {
    F := c.F
    val, R := F.One(), P
    for i := 1; i < n; i++ {
        if R.Inf {
            return val, ErrOrder
        }
        s, err := step(c, R, P, Q)
        if err != nil {
            return val, err
        }
        if F.Equal(s, F.Zero()) {
            return val, ErrDependent
        }
        val = F.Mul(val, s)
        if R, err = c.Add(R, P); err != nil {
            return val, err
        }
    }
    if !R.Inf {
        return val, ErrOrder
    }
    return val, nil
}

```

$\mathbb{F}_7$ üzerinde $y^2 = x^3 + 2$ eğrisini alın. Eğrinin 9 noktası vardır: $O$, $(0, 3)$, $(0, 4)$, $(3, 1)$, $(3, 6)$, $(5, 1)$, $(5, 6)$, $(6, 1)$ ve $(6, 6)$. Her birinin mertebesi 3'ü böler, dolayısıyla $E(\mathbb{F}_7) = E[3]$ olur. $P = (0, 3)$ ve $Q = (3, 1)$ olsun, böylece $P + Q = (6, 1)$ olur. $2P = -P$ olduğundan $\ell_{2P,P} = v_{2P}$ olur, dolayısıyla $f_{3,P} = \ell_{P,P}$, yani $P$'deki teğettir. Oradaki eğim $3x_P^2/(2y_P) = 0$ olduğundan $f_{3,P} = y - 3$ olur. $Q$'daki teğetin eğimi $27/2 = 3$ olduğundan $f_{3,Q} = y - 3x + 1$ olur. O zaman şunu buluruz:
$$ e_3(P, Q) = - \frac{f_{3,P}(Q)}{f_{3,Q}(P)} = - \frac{1 - 3}{3 - 0 + 1} = \frac{2}{4} = 4 , $$
bu da $\mathbb{F}_7$ içinde ilkel bir üçüncü dereceden birim köktür. Çift doğrusallık gereğince $e_3(aP + bQ, cP + dQ) = 4^{ad - bc}$ olur ve @fig:isog-weil üç nokta üzerindeki değerleri gösterir.

::: figure fig:isog-weil {fig=t4-isog-weil width=0.55}
$\mathbb{F}_7$ üzerinde $y^2 = x^3 + 2$ eğrisinde, $S$ ve $T$ noktaları $P = (0, 3)$, $Q = (3, 1)$ ve $P + Q = (6, 1)$ arasından alındığında $e_3(S, T)$ değerleri. Köşegende 1 vardır, diğer altı eleman ise üçer tane $4$ ve $2$'dir.
:::

::: proposition prop:isog-roots-of-unity (Burulma birim kökleri zorlar)
$p \nmid n$ olmak üzere $E[n] \subseteq E(K)$ ise $\mu_n \subseteq K$ olur. Dolayısıyla $n \geq 3$ için $E[n] \not\subseteq E(\mathbb{Q})$ olur. $E[n] \subseteq E(\mathbb{F}_q)$ ve $p \nmid n$ ise $n \mid q - 1$ olur.
:::

İspat @exr:isog-roots-of-unity alıştırmasındadır. Yukarıdaki örnekte $3 \mid 7 - 1$ olur.

## Tate modülü

$\ell \neq p$ bir asal olsun. $E[\ell^{k+1}] \cong (\mathbb{Z}/\ell^{k+1})^2$ olduğundan $\ell : E[\ell^{k+1}] \to E[\ell^k]$ dönüşümü örtendir.

::: definition def:isog-tate-module (Tate modülü)
$E$'nin $\ell$'deki **Tate modülü** (Tate module) şu ters limittir:
$$ T_\ell(E) = \varprojlim E[\ell^k] = \{ (P_1, P_2, \dots) : P_k \in E[\ell^k], \ \ell P_{k+1} = P_k \} , $$
toplama işlemi koordinatlara göre yapılır. Bu bir $\mathbb{Z}_\ell$-modüldür: $\mathbb{Z}_\ell = \varprojlim \mathbb{Z}/\ell^k$ içindeki $c = (c_k)$ için $c(P_k) = (c_kP_k)$ koyarız.
:::

$E[\ell]$ için bir $P_1, Q_1$ tabanı seçin. $E[\ell^k]$ için bir $P_k, Q_k$ tabanı verildiğinde, $\ell P_{k+1} = P_k$ ve $\ell Q_{k+1} = Q_k$ olacak biçimde $P_{k+1}, Q_{k+1}$ seçin. Böylece $\ell^kP_{k+1} = P_1$ ve $\ell^kQ_{k+1} = Q_1$ olur. $\ell$ ile çarpma, bunların ürettiği $H$ grubunu $E[\ell^k]$ üzerine götürür ve $H$, bu dönüşümün çekirdeği olan $E[\ell]$ grubunu içerir. Dolayısıyla $\#H = \ell^{2k + 2}$ ve $H = E[\ell^{k+1}]$ olur. Bu uyumlu tabanlarla $(c_k, d_k) \mapsto (c_kP_k + d_kQ_k)$ bir $\mathbb{Z}_\ell^2 \to T_\ell(E)$ izomorfizmasıdır. @fig:isog-tate-tower, $\ell = 2$ için ilk üç grubu çiziyor.

::: figure fig:isog-tate-tower {fig=t4-isog-tate-tower width=0.9}
$T_2(E)$'nin arkasındaki $E[2]$, $E[4]$ ve $E[8]$ grupları; 4, 16 ve 64 noktalık ızgaralar olarak gösterilmiştir ve $(a, b)$, $aP_k + bQ_k$ anlamına gelir. İki ok 2 ile çarpmadır. Her ızgarada boyalı 4 nokta $E[2]$ kümesini oluşturur.
:::

Şimdi $E$, $\mathbb{Q}$ üzerinde tanımlı olsun ve $\sigma$, @sec:igal-absolute kısmındaki mutlak Galois grubu $G_{\mathbb{Q}}$ içinden olsun. $\sigma$ grup işlemiyle değişmelidir, dolayısıyla $T_\ell(E)$ üzerinde $\mathbb{Z}_\ell$-doğrusal dönüşümlerle etki eder. Bu etkinin yukarıdaki tabana göre, görüntüleri sütun olarak yazılan matrisi $\rho_\ell(\sigma) \in \operatorname{GL}_2(\mathbb{Z}_\ell)$ olur.

::: proposition prop:isog-galois-gl2 (Tate modülü üzerindeki Galois temsili)
$\rho_\ell : G_{\mathbb{Q}} \to \operatorname{GL}_2(\mathbb{Z}_\ell)$ dönüşümü bir homomorfizmadır. @def:igal-krull tanımındaki Krull topolojisi ve $\ell$-adik topoloji için süreklidir ve $\det \rho_\ell = \chi_\ell$ olur. Burada siklotomik karakter $\chi_\ell$, $G_{\mathbb{Q}} \to \operatorname{Gal}(\mathbb{Q}(\zeta_{\ell^\infty})/\mathbb{Q})$ kısıtlamasının ardından @thm:igal-cyclotomic teoremindeki $\mathbb{Z}_\ell^{\times}$ üzerine izomorfizmanın uygulanmasıyla elde edilen dönüşümdür.
:::

::: proof
Etki grup otomorfizmalarıyladır, bu yüzden $\rho_\ell$ bir homomorfizmadır. $\operatorname{GL}_2(\mathbb{Z}_\ell)$ içindeki temel açık alt gruplar, $\ell^k$ modülünde $I$'ya denk olan matrislerdir. Bunların ters görüntüsü $\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}(E[\ell^k]))$ grubudur. $\mathbb{Q}(E[\ell^k])$, @prop:ctor-galois-torsion gereğince sonlu ve Galois olduğundan bu grup @def:igal-krull anlamında açıktır.

$\zeta_k = e_{\ell^k}(P_k, Q_k)$ olsun. @thm:isog-weil-properties teoreminin 3. maddesine göre bu, 1'in ilkel bir $\ell^k$. dereceden köküdür. $\sigma P_k = aP_k + cQ_k$ ve $\sigma Q_k = bP_k + dQ_k$ ise 1, 2 ve 4. maddeler şunu verir:
$$ \sigma(\zeta_k) = e_{\ell^k}(aP_k + cQ_k, \ bP_k + dQ_k) = \zeta_k^{ad - bc} . $$
1\. maddenin iki iddiasına göre $\zeta_{k+1}^\ell = e_{\ell^{k+1}}(P_{k+1}, Q_k) = e_{\ell^k}(P_k, Q_k) = \zeta_k$ olur. Dolayısıyla $\det \rho_\ell(\sigma)$, $\sigma$'nın, mertebesi $\ell$'nin bir kuvveti olan bütün birim köklere etki ettiği $\mathbb{Z}_\ell^{\times}$ elemanıdır ve bu $\chi_\ell(\sigma)$'dır.
:::

::: check chk:isog-weil
1. $\mathbb{F}_7$ üzerindeki örnekte $e_3(2P, Q)$ ve $e_3(P + Q, P - Q)$ değerlerini bulun.
2. $E[4] \subseteq E(\mathbb{F}_{13})$ olabilir mi? $E[4] \subseteq E(\mathbb{F}_{11})$ olabilir mi?
3. Karmaşık eşlenik alma $c$ için $\det \rho_\ell(c)$ nedir?
:::
