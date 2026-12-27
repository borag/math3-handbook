---
title: "Witt polinomları"
source: content/T5-local-fields/09-witt-vectors/02-lwit-polynomials.md
source_hash: "c13d05e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:lwit-witt-polynomial (Witt polinomu)
$n \geq 0$ için, $p$ asalına ait $n$-inci **Witt polinomu** (Witt polynomial) şudur:
$$ w_n(X_0, \dots, X_n) = \sum_{i = 0}^{n} p^iX_i^{p^{n - i}} . $$ {#eq:lwit-witt-polynomial}
:::

::: lean def:lwit-witt-polynomial
:::

İlkleri $w_0 = X_0$, $w_1 = X_0^p + pX_1$ ve $w_2 = X_0^{p^2} + pX_1^p + p^2X_2$'dir. $n \geq 1$ için şu geçerlidir:
$$ w_n(X_0, \dots, X_n) = w_{n - 1}(X_0^p, \dots, X_{n - 1}^p) + p^nX_n . $$ {#eq:lwit-recursion}

Bölüm 4'ün denkliği her halkada geçerlidir. Onu, $p$'yi içeren bir $J$ ideali için ifade ediyoruz. $J = pR$ ve $m = 1$ durumu, $p$ modülünde $x \equiv y$ olmasının $p^{n + 1}$ modülünde $x^{p^n} \equiv y^{p^n}$ olmasını gerektirdiğini söyler.

::: lemma lem:lwit-congruence ($p$-inci kuvvet bir denkliği iyileştirir)
$R$ bir halka ve $J$, $R$'nin $p \in J$ olan bir ideali olsun. $m \geq 1$ ve $x, y \in R$ için $x \equiv y \pmod{J^m}$ olsun. O zaman bütün $n \geq 0$ için $x^{p^n} \equiv y^{p^n} \pmod{J^{m + n}}$'dir.
:::

::: proof
$n = 1$'i ele almak yeterlidir. $z \in J^m$ ile $x = y + z$ yazın. O zaman şu geçerlidir:
$$ x^p - y^p = \sum_{i = 1}^{p - 1} \binom pi y^{p - i}z^i + z^p . $$
Toplamdaki binom katsayıları $p \in J$'ye bölünür ve $z^i \in J^m$'dir. Demek ki bu terimler $J^{m + 1}$'dedir. Son terim $J^{pm}$'dedir ve $pm \geq m + 1$'dir.
:::

::: lean lem:lwit-congruence
:::

Hangi $u_0, u_1, \ldots$ dizileri, $w_0, w_1, \ldots$ polinomlarının aynı bir $x_0, x_1, \ldots$ dizisindeki değerleridir? $p$'ye bölmemize izin varsa her dizi böyledir. Sıradaki lemma soruyu, bölmemize izin olmayan bir halkada cevaplar. Lemma Dwork'a aittir.

::: lemma lem:lwit-dwork (Hangi diziler değerdir?) {lean="none: Mathlib has no Dwork lemma for ghost components"}
$R$, $p$'nin bir sıfır bölen olmadığı bir halka olsun. $\varphi: R \to R$, bütün $x \in R$ için $\varphi(x) \equiv x^p \pmod{pR}$ olan bir halka homomorfizması olsun. $R$'deki bir $u_0, u_1, \ldots$ dizisi, ancak ve ancak şu geçerliyse $x_i \in R$ ile $u_n = w_n(x_0, \dots, x_n)$ biçimindedir:
$$ u_n \equiv \varphi(u_{n - 1}) \pmod{p^nR} \qquad \text{bütün değerler için: } n \geq 1 . $$ {#eq:lwit-dwork}
Bu durumda $x_0, x_1, \ldots$ dizisi biriciktir.
:::

::: proof
Önce bütün $x_0, \dots, x_{n - 1} \in R$ için şunu gösteriyoruz:
$$ w_{n - 1}(x_0^p, \dots, x_{n - 1}^p) \equiv \varphi(w_{n - 1}(x_0, \dots, x_{n - 1})) \pmod{p^nR} . $$ {#eq:lwit-dwork-step}
$\varphi$ bir homomorfizma olduğundan sağ taraf $\sum p^i\varphi(x_i)^{p^{n - 1 - i}}$'dir. Sol taraf $\sum p^i(x_i^p)^{p^{n - 1 - i}}$'dir. $J = pR$ ile @lem:lwit-congruence gereğince iki kuvvet $p^{n - i}$ modülünde aynıdır ve $p^i$ çarpanı iddiayı verir.

Bütün $n$'ler için $u_n = w_n(x_0, \dots, x_n)$ olsun. @eq:lwit-recursion gereğince $p^n$ modülünde $u_n \equiv w_{n - 1}(x_0^p, \dots, x_{n - 1}^p)$'dir ve bu, @eq:lwit-dwork-step gereğince $p^n$ modülünde $\varphi(u_{n - 1})$'dir.

Tersine, @eq:lwit-dwork geçerli olsun. $x_0 = u_0$ almak zorundayız. $x_0, \dots, x_{n - 1}$ bulunmuş olsun. @eq:lwit-recursion gereğince şunu sağlayan bir $x_n$ elemanı gerekir:
$$ p^nx_n = u_n - w_{n - 1}(x_0^p, \dots, x_{n - 1}^p) . $$
@eq:lwit-dwork-step gereğince sağ taraf $p^n$ modülünde $u_n - \varphi(u_{n - 1})$'e denktir, dolayısıyla $p^n$'ye bölünür. $p$ bir sıfır bölen olmadığından tam olarak bir $x_n$ vardır.
:::

## Tam sayı katsayılar

::: theorem thm:lwit-integral ($\Phi_n$ polinomlarının varlığı)
$\Phi \in \mathbb{Z}[X, Y]$ olsun. Şunu sağlayan tam olarak bir $\Phi_n \in \mathbb{Z}[X_0, \dots, X_n, Y_0, \dots, Y_n]$, $n = 0, 1, 2, \ldots$, polinom dizisi vardır:
$$ w_n(\Phi_0, \dots, \Phi_n) = \Phi\big(w_n(X_0, \dots, X_n), \, w_n(Y_0, \dots, Y_n)\big) \qquad \text{bütün değerler için: } n \geq 0 . $$ {#eq:lwit-integral}
Aynısı, bir bilinmeyenli ya da ikiden çok bilinmeyenli $\Phi$ için de geçerlidir.
:::

::: lean thm:lwit-integral
:::

Rasyonel katsayılarla teorem aşikârdır: @eq:lwit-integral eşitliğini birbiri ardına $\Phi_n$ için çözer ve $p^n$'ye böleriz. İçerik, bölmelerin kalan bırakmamasıdır.

::: proof
Sayılabilir sonsuzlukta değişkenle $R = \mathbb{Z}[X_0, X_1, \ldots, Y_0, Y_1, \ldots]$ olsun. $p$ asalı $R$'de bir sıfır bölen değildir. $\varphi: R \to R$, bütün $i$'ler için $\varphi(X_i) = X_i^p$ ve $\varphi(Y_i) = Y_i^p$ olan homomorfizma olsun.

$\varphi$ üzerindeki varsayımı kontrol ediyoruz. $R/pR = \mathbb{F}_p[X_0, \ldots, Y_0, \ldots]$'da $g \mapsto g^p$ dönüşümü bir homomorfizmadır ve $\mathbb{F}_p$'yi sabit bırakır. Değişkenlerdeki değerleri $X_i^p$, $Y_i^p$'dir, dolayısıyla $\varphi$'nin indirgemesidir. Buradan bütün $g \in R$ için $\varphi(g) \equiv g^p \pmod{pR}$ çıkar.

Şimdi $u_n$, @eq:lwit-integral eşitliğinin sağ tarafı olsun. @eq:lwit-recursion gereğince şu geçerlidir:
$$ w_n(X_0, \dots, X_n) \equiv w_{n - 1}(X_0^p, \dots, X_{n - 1}^p) = \varphi(w_{n - 1}(X_0, \dots, X_{n - 1})) \pmod{p^n} , $$
ve aynısı $Y_i$'ler için de geçerlidir. Bunu, katsayıları tam sayı olan ve $\varphi$ ile değişmeli olan $\Phi$'nin içine koyuyoruz. Demek ki $n \geq 1$ için $p^n$ modülünde $u_n \equiv \varphi(u_{n - 1})$'dir. @lem:lwit-dwork gereğince $R$'de $w_n(\Phi_0, \dots, \Phi_n) = u_n$ olan tam olarak bir $\Phi_0, \Phi_1, \ldots$ dizisi vardır.

Kuruluş, $p^n\Phi_n$'yi $u_n$ ve $\Phi_0, \dots, \Phi_{n - 1}$'den verir. Tümevarımla, $\Phi_n$'de indisi $n$'den büyük hiçbir değişken bulunmaz. Bilinmeyenlerin sayısı başka olduğunda ispat aynıdır.
:::

Bir halkanın üç işlemi, gereken polinomları verir:

- toplam için $S_n \in \mathbb{Z}[X_0, \dots, X_n, Y_0, \dots, Y_n]$, $\Phi = X + Y$;
- çarpım için $P_n \in \mathbb{Z}[X_0, \dots, X_n, Y_0, \dots, Y_n]$, $\Phi = XY$;
- toplamaya göre ters için $I_n \in \mathbb{Z}[X_0, \dots, X_n]$, $\Phi = -X$.

$n = 0$ için $S_0 = X_0 + Y_0$, $P_0 = X_0Y_0$ ve $I_0 = -X_0$'dır, çünkü $w_0 = X_0$'dır.

::: example ex:lwit-s-one ($S_1$ polinomu)
$n = 1$ için denklem $S_0^p + pS_1 = X_0^p + pX_1 + Y_0^p + pY_1$'dir. Demek ki şu geçerlidir:
$$ S_1 = X_1 + Y_1 + \frac{X_0^p + Y_0^p - (X_0 + Y_0)^p}p = X_1 + Y_1 - \sum_{i = 1}^{p - 1} \frac1p\binom pi X_0^iY_0^{p - i} . $$ {#eq:lwit-s-one}
Son toplam, @eq:lwit-carry-power eşitliğinin sağ tarafıdır. $p = 2$ ve $p = 3$ için bu, sırasıyla şudur:
$$ S_1 = X_1 + Y_1 - X_0Y_0 , \qquad S_1 = X_1 + Y_1 - X_0^2Y_0 - X_0Y_0^2 . $$
Genel olarak $S_n = X_n + Y_n + Q_n$'dir; burada $Q_n$'nin katsayıları tam sayıdır ve $Q_n$ yalnızca $i < n$ olan $X_i, Y_i$'leri içerir. Gerçekten, @eq:lwit-integral içinde $X_n$ ve $Y_n$ değişkenleri sağ tarafta yalnızca $p^nX_n + p^nY_n$'de bulunur.
:::

::: example ex:lwit-negative (Toplamaya göre ters ve 2 asalı)
$p$ tek sayı olsun. O zaman $w_n(-X_0, \dots, -X_n) = -w_n(X_0, \dots, X_n)$'dir, çünkü bütün $p^{n - i}$ üsleri tek sayıdır. Demek ki bütün $n$'ler için $I_n = -X_n$'dir.

$p = 2$ olsun. O zaman $I_0 = -X_0$'dır ve $I_0^2 + 2I_1 = -X_0^2 - 2X_1$ şunu verir:
$$ I_1 = -X_1 - X_0^2 . $$ {#eq:lwit-negative-two}
$w_1$'deki kare, $X_0$'ın işaretini yitirir ve bunu bir sonraki bileşen onarmak zorundadır.
:::

::: check chk:lwit-polynomials
1. $p = 2$ için $w_3$'ü yazın.
2. $R = \mathbb{Z}$ ve $\varphi = \operatorname{id}$ olsun. $\varphi$ neden @lem:lwit-dwork lemmasının varsayımını sağlar? $p = 2$ ve $n = 0, 1, 2$ için $w_n(x_0, \dots, x_n) = 3$ olan $x_0, x_1, x_2 \in \mathbb{Z}$'yi bulun.
3. $\mathbb{Z}$'deki $1, 3, 3^2, 3^3, \ldots$ ve $3, 3^2, 3^4, 3^8, \ldots$ dizilerinden hangileri $p = 2$ ve $\varphi = \operatorname{id}$ için @eq:lwit-dwork koşulunu sağlar?
:::
