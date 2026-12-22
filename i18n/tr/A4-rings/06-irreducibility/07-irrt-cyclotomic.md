---
title: T1'de siklotomik polinomlar
source: content/A4-rings/06-irreducibility/07-irrt-cyclotomic.md
source_hash: "740ad009"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## T1'de siklotomik polinomlar {#sec:irrt-cyclotomic-link link=T1}

Bu kısım bölümü sayı teorisi cildine bağlar ve kitabın geri kalanı ona bağlı değildir. T1, Bölüm 10, [[cyclotomic-polynomial|siklotomik polinom]] $\Phi_n$'yi, $x - \zeta$ çarpanlarının ilkel $n$. dereceden birim kökler $\zeta$ üzerindeki çarpımı olarak tanımlar (@def:cheb-cyclotomic). Orada $x^n - 1 = \prod_{d \mid n} \Phi_d$ olduğu ve $\Phi_n$'nin tam sayı katsayılı olduğu gösterilir. Sonra $\Phi_n(a)$ değerlerinin asal bölenleri kullanılarak $p \equiv 1 \pmod n$ olan sonsuz sayıda asal $p$ bulunduğu ispatlanır (@thm:cheb-primes-one-mod-n). T1, $\Phi_n$'nin indirgenemez olup olmadığını hiç sormaz ve sormasına gerek de yoktur.

Bu bölüm, $n = p$ için indirgenemezliği, $x \mapsto x + 1$ kaydırmasından sonra Eisenstein ölçütüyle ispatlar (@prop:irrt-cyclotomic-prime). Aynı kaydırma $n = p^k$ için de işe yarar, çünkü $\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$ olur (@exr:irrt-phi9). Genel $n$ için $\Phi_n$ yine $\mathbb{Q}$ üzerinde indirgenemezdir ama ispat başka araçlar ister. $n$'nin tek sayı olan iki farklı asal çarpanı olduğunda Eisenstein ölçütü bunu yapamaz. O durumda $\Phi_n$, hiçbir asal modülünde $(x - a)^{\varphi(n)}$ ile bir sabitin çarpımı olmaz. Oysa kaydırmadan sonra Eisenstein polinomu olan bir polinom böyle olmak zorundadır (@sec:irrt-eisenstein). A5, her $\Phi_n$'nin indirgenemez olduğunu ispatlar.

Bir asal modülünde indirgeme, T1'deki argümana temiz bir bakış sağlar. $q$, $n$'yi bölmeyen bir asal olsun ve $e$, $q$'nun $n$ modülündeki [[multiplicative-order|mertebesi]] olsun. Yani $e$, $q^e \equiv 1 \pmod n$ koşulunu sağlayan en küçük $e \geq 1$ sayısıdır.

::: proposition prop:irrt-cyclotomic-mod-q (q modülünde siklotomik polinomlar)
$q$, $q \nmid n$ olan bir asal olsun ve $e$, $q$'nun $n$ modülündeki mertebesi olsun. O zaman $\Phi_n$'nin $q$ modülündeki her indirgenemez çarpanının derecesi $e$'dir.
:::

::: proof
Önce, $x^n - 1$ polinomunun $\mathbb{F}_q[x]$ içinde kare çarpanı yoktur. Türevi $n x^{n-1}$'dir ve $\mathbb{F}_q$ içinde $n \neq 0$'dır. Onu yalnızca $x$'in kuvvetleri böler, oysa $x$, $x^n - 1$'i bölmez. Dolayısıyla @lem:irrt-squarefree uygulanır.

$g$, $\Phi_n$'nin $q$ modülündeki, derecesi $d$ olan monik bir indirgenemez çarpanı olsun ve $\alpha$, $K = \mathbb{F}_q[x]/(g)$ cismindeki $x$'in sınıfı olsun. O zaman $\alpha^n = 1$ olur. $n$'nin bir $m < n$ böleni için $\alpha^m = 1$ olduğunu varsayalım. O zaman $g$, $x^m - 1$'i böler ve bu polinom $c \mid m$ olan $\Phi_c$'lerin çarpımıdır. Böylece $g$, hem $\Phi_n$'yi hem de $c \neq n$ olan bir $\Phi_c$'yi böler ve $g^2$, $x^n - 1$'i böler. Bu imkânsızdır. Demek ki $\alpha$'nın, $q^d - 1$ elemanlı $K^\times$ grubundaki mertebesi tam olarak $n$'dir ve Lagrange teoremi gereğince $n \mid q^d - 1$ olur. Böylece $e \mid d$ olur.

Tersine, $q^e \equiv 1 \pmod n$ ve $\alpha^n = 1$ olduğundan $\alpha^{q^e} = \alpha$ elde edilir. Yani $g$, $x^{q^e} - x$'i böler ve @prop:irrt-frobenius-product gereğince $d \mid e$ olur. Böylece $d = e$ olur.
:::

Paketin testleri, aramanın hızlı olduğu yerlerde, önermeyi $n \leq 30$ olan tüm $n$ ve $q < 50$ olan asallar için kontrol eder. Örneğin $\Phi_5 = x^4 + x^3 + x^2 + x + 1$ polinomu 2 modülünde indirgenemezdir, çünkü 2'nin 5 modülündeki mertebesi 4'tür. 19 modülünde ikinci dereceden iki polinomun çarpımıdır, çünkü $19 \equiv -1$ olup mertebesi 2'dir. 11 modülünde ise dört doğrusal çarpanın çarpımıdır, çünkü $11 \equiv 1$'dir.

Şimdi T1'in ana adımının ikinci yarısının (@prop:cheb-cyclotomic-divisors) kısa bir ispatı vardır. $q \mid \Phi_n(a)$ ve $q \nmid n$ ise $\Phi_n$'nin $q$ modülünde $a$ kökü vardır. Bu yüzden birinci dereceden bir çarpanı vardır ve $e = 1$ olur. Yani $q \equiv 1 \pmod n$ olur. Önerme ayrıca @sec:irrt-x4-plus-1 kısmını da açıklar, çünkü $x^4 + 1 = \Phi_8$'dir. Tek sayı olan her $q$ için $q^2 \equiv 1 \pmod 8$ olduğundan $e$, 1 ya da 2'dir ve $\Phi_8$ hiçbir $q$ modülünde indirgenemez değildir. $e = 1$ durumu $q \equiv 1 \pmod 8$ demektir ve bu, @prop:irrt-x4-plus-1-roots ile uyuşur. Genel olarak $\Phi_n$, $q$ modülünde ancak ve ancak $e = \varphi(n)$ ise, yani $q$, $n$ modülünde bir ilkel kök ise indirgenemezdir. Bu yalnızca $n$ modülündeki tersinir elemanlar grubu devirli olduğunda olabilir.

T1 ayrıca $n < 105$ için $\Phi_n$'nin katsayılarının $0$ ve $\pm 1$ olduğunu, $\Phi_{105}$'in ise bir katsayısının $-2$ olduğunu kaydeder. @fig:irrt-cyclotomic-coeffs içindeki resim bunu gösteriyor. Bu bölümün testleri, $\Phi_n$'yi `zpoly` paketiyle, $x^n - 1$ polinomunu $d \mid n$, $d < n$ olan $\Phi_d$'lere tam bölerek yeniden hesaplar ve iki olguyu da doğrular.

::: figure fig:irrt-cyclotomic-coeffs {fig=a4-irrt-cyclotomic-coeffs width=0.95}
Siklotomik polinomların katsayıları. Solda: $n = 1, \dots, 105$ için $\Phi_n$'nin bir katsayısının en büyük mutlak değeri. Bu değer, her $n < 105$ için 1'dir ve $n = 105 = 3 \cdot 5 \cdot 7$ için 2'dir. Sağda: derecesi 48 olan $\Phi_{105}$'in 49 katsayısı, sütunlar olarak. İki $-2$ katsayısı $x^7$ ve $x^{41}$ üzerinde durur.
:::
