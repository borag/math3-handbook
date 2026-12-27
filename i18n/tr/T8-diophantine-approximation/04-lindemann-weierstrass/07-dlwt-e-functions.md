---
title: Üstel fonksiyona benzeyen fonksiyonlar
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/07-dlwt-e-functions.md
source_hash: "2cef9f9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İspat, üstel fonksiyonun hangi özelliklerini kullandı? $\sum z^n/n!$ serisinde paydalar faktöriyellerdir, paylar ise büyümeyen tam sayılardır. Ayrıca $e^z$'nin türevi yeni bir fonksiyon vermez. 1929'da Siegel bu özellikleri taşıyan geniş bir fonksiyon sınıfını betimledi [@siegel1929]. Bir $K$ sayı cismi ve $a \in K$ için $\operatorname{house}(a)$, $a$'nın eşleniklerinin mutlak değerlerinin en büyüğü olsun (@def:nfld-house).

::: definition def:dlwt-e-function ($E$-fonksiyonu)
$K$ bir sayı cismi ve $n \geq 0$ için $a_n \in K$ olsun. Aşağıdaki koşullar sağlanıyorsa $f(z) = \sum_{n \geq 0}a_n\frac{z^n}{n!}$ serisine **E-fonksiyonu** (E-function) denir.

1. $f$, $\overline{\mathbb{Q}}$ üzerinde hepsi birden sıfır olmayan $q_j$ polinomlarıyla bir $q_mf^{(m)} + \dots + q_1f' + q_0f = 0$ doğrusal diferansiyel denklemini sağlar.
2. Her $\varepsilon > 0$ için, bütün büyük $n$'ler için $\operatorname{house}(a_n) \leq n^{\varepsilon n}$ olur.
3. Her $\varepsilon > 0$ ve bütün büyük $n$'ler için $1 \leq d \leq n^{\varepsilon n}$ olan öyle bir $d$ tam sayısı vardır ki $da_0, \dots, da_n$ cebirsel tam sayılardır.
:::

Koşul 2, $\varepsilon = \frac12$ ile, serinin bütün $z \in \mathbb{C}$ için yakınsadığını gösterir. Koşul 2 ve 3'te her $C^n$ sınırına izin vardır, çünkü büyük $n$ için $C \leq n^\varepsilon$ olur.

::: example ex:dlwt-bessel (Üstel fonksiyon ve bir Bessel fonksiyonu)
Cebirsel $\alpha$ için $e^{\alpha z}$ fonksiyonu bir $E$-fonksiyonudur: $a_n = \alpha^n$ olur ve $l\alpha$ bir cebirsel tam sayı ise $d = l^n$ bir ortak paydadır. Şu Bessel fonksiyonu
$$ J_0(z) = \sum_{k=0}^\infty\frac{(-1)^k}{(k!)^2}\Bigl(\frac z2\Bigr)^{2k} = \sum_{k=0}^\infty(-1)^k\,4^{-k}\binom{2k}{k}\,\frac{z^{2k}}{(2k)!} $$
bir $E$-fonksiyonudur. $4^{-k}\binom{2k}{k}$ sayıları $0$ ile $1$ arasındadır ve $4^k$, $2k$ indisine kadar bir ortak paydadır. Denklem $zJ_0'' + J_0' + zJ_0 = 0$ denklemidir. $\sum_{n \geq 1}z^n/n = \sum_{n \geq 1}(n-1)!\,z^n/n!$ serisi bir $E$-fonksiyonu değildir, çünkü $a_n$'leri fazla hızlı büyür.
:::

::: theorem thm:dlwt-siegel-shidlovskii (Siegel ve Shidlovskii, ispatsız) {lean="none: far from Mathlib; T22 proves the theorem"}
$f_1, \dots, f_n$, $1 \leq i \leq n$ için $f_i' = \sum_{j=1}^nq_{ij}f_j$ eşitliğini sağlayan $E$-fonksiyonları olsun; burada $q_{ij}$'ler $\overline{\mathbb{Q}}$ üzerinde rasyonel fonksiyonlardır. $f_1, \dots, f_n$ fonksiyonlarının, rasyonel fonksiyonların $\mathbb{C}(z)$ cismi üzerinde cebirsel bağımsız olduğunu varsayalım. $\alpha \neq 0$, hiçbir $q_{ij}$'nin kutbu olmayan bir cebirsel sayı olsun. O zaman $f_1(\alpha), \dots, f_n(\alpha)$ sayıları $\mathbb{Q}$ üzerinde cebirsel bağımsızdır.
:::

Bu teoreme **Siegel-Shidlovskii teoremi** (Siegel-Shidlovskii theorem) denir. İspatlar [@shidlovskii1989] ve [@baker1975b, Bölüm 11] kaynaklarındadır, T22 de bir ispat verir. Böylece sayılar üzerine bir soru, fonksiyonlar üzerine bir soruya dönüşür ve bu çoğu zaman daha kolaydır.

$\mathbb{Q}$ üzerinde doğrusal bağımsız olan $\alpha_i$ cebirsel sayılarını alın. O zaman $e^{\alpha_1z}, \dots, e^{\alpha_nz}$ fonksiyonları $\mathbb{C}(z)$ üzerinde cebirsel bağımsızdır ve teorem $1$ noktasında yeniden @thm:dlwt-independence sonucunu verir. $f_1 = J_0$ ve $f_2 = J_0'$ için sistem $f_1' = f_2$ ve $f_2' = -f_1 - f_2/z$ olur; kutbu yalnızca $0$'dadır. Siegel bu iki fonksiyonun cebirsel bağımsız olduğunu ispatladı. Dolayısıyla $J_0(1) = 0.76519\ldots$ aşkındır ve $J_0$'ın bütün sıfırları aşkındır.

## Yöntemin durduğu yer

$e^\pi$ sayısı, $e^z$'nin $\pi$ noktasındaki değeridir ve bu nokta cebirsel değildir. Aynı sayı $e^{\pi z}$'nin $1$ noktasındaki değeridir de, ama bu fonksiyonun $\pi^n$ katsayıları hiçbir sayı cisminde bulunmaz. $e^{z\log2}$'nin $\sqrt2$'deki değeri olan $2^{\sqrt2}$ için de kötü bir nokta ile kötü katsayılar arasında aynı seçim karşımıza çıkar. Her iki durumda da $F_i(\alpha_k)$ sayıları cebirsel değildir ve @sec:dlwt-opening kısmındaki planın 3. adımında yer alan alt sınır onlar için geçerli olmaz.

Bölüm 5 başka bir olguyu kullanır: $2^{\sqrt2}$ cebirsel olsaydı, $2^z$ ve $2^{\sqrt2z}$ fonksiyonlarının her ikisi de $a$ ve $b$ tam sayı olmak üzere bütün $a + b\sqrt2$ noktalarında cebirsel değerler alırdı. Bunun için hiç kimsenin açıkça yazamadığı bir yardımcı fonksiyon gerekir.

::: check chk:dlwt-e-functions
1. $\cos z$'nin bir $E$-fonksiyonu olduğunu gösterin.
2. $J_0$ için $a_4$'ü hesaplayın.
3. Teorem $\alpha = 0$ durumunu neden dışlar?
:::
