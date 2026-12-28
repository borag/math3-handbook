---
title: Üst limit ve alt limit
source: content/N1-calculus/03-completeness/05-cpl-limsup.md
source_hash: "58601340"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınırlı bir dizinin limiti olmayabilir ama alt dizilerinin limitleri arasında her zaman bir en büyük ve bir en küçük vardır. Bu iki sayı, $n$ büyürken dizinin hâlâ ne kadar salındığını ölçer. Her sınırlı dizi için vardırlar ve bu yüzden bir limitin var olup olmadığını henüz bilmediğinizde iyi bir araçtır.

## Kuyrukların supremumu

$(a_n)$ sınırlı olsun. Her $n$ için, $n$'den başlayan kuyruğun supremumunu ve infimumunu alın:
$$ S_n = \sup \{ a_k : k \ge n \} , \qquad I_n = \inf \{ a_k : k \ge n \} . $$
Bunlar tamlık nedeniyle vardır. $n + 1$'den başlayan kuyruk, $n$'den başlayan kuyruğun bir parçasıdır. Bu yüzden onun supremumu daha büyük, infimumu da daha küçük değildir:
$$ I_1 \le I_2 \le I_3 \le \dots \le S_3 \le S_2 \le S_1 . $$
Böylece $(S_n)$ azalandır ve $I_1$ ile alttan sınırlıdır. $(I_n)$ ise artandır ve $S_1$ ile üstten sınırlıdır. İkisi de @thm:monotone-convergence gereğince yakınsar.

::: definition def:limsup (Üst limit)
Sınırlı bir $(a_n)$ dizisinin **üst limit**i (limit superior) şudur:
$$ \limsup_{n \to \infty} a_n = \lim_{n \to \infty} \sup \{ a_k : k \ge n \} = \inf_{n \ge 1} \sup \{ a_k : k \ge n \} . $$
:::

::: lean def:limsup
:::

::: definition def:liminf (Alt limit)
Sınırlı bir $(a_n)$ dizisinin **alt limit**i (limit inferior) şudur:
$$ \liminf_{n \to \infty} a_n = \lim_{n \to \infty} \inf \{ a_k : k \ge n \} = \sup_{n \ge 1} \inf \{ a_k : k \ge n \} . $$
:::

::: lean def:liminf
:::

Her tanımdaki ikinci biçim @thm:monotone-convergence ile elde edilir: azalan bir dizi infimumuna, artan bir dizi supremumuna yakınsar. Her $n$ için $I_n \le S_n$ olduğundan @prop:limit-preserves-le, $\liminf a_n \le \limsup a_n$ eşitsizliğini verir.

::: example ex:cpl-limsup-alternating (İki değer arasında salınan bir dizi)
$a_n = (-1)^n (1 + 1/n)$ olsun. $n$'den başlayan kuyruğun en büyük terimi, kuyruktaki ilk çift terimdir. Bu yüzden $S_n = 1 + 1/m$ olur. Burada $m$, $m \ge n$ olan en küçük çift sayıdır. Örneğin $S_1 = S_2 = \tfrac32$ ve $S_3 = S_4 = \tfrac54$. Aynı biçimde $I_n = -(1 + 1/m')$ olur. Burada $m'$, $m' \ge n$ olan en küçük tek sayıdır. Böylece şu bulunur:
$$ \limsup_{n \to \infty} a_n = 1 , \qquad \liminf_{n \to \infty} a_n = -1 . $$
@fig:cpl-limsup-liminf iki basamak eğrisini çiziyor.
:::

::: figure fig:cpl-limsup-liminf {fig=n1-limsup-liminf width=1}
$n = 1, \dots, 24$ için $a_n = (-1)^n (1 + 1/n)$ dizisi. Üstteki basamaklar $S_n = \sup \{ a_k : k \ge n \}$ değerleridir ve $\limsup a_n = 1$ değerine doğru iner. Alttaki basamaklar $I_n = \inf \{ a_k : k \ge n \}$ değerleridir ve $\liminf a_n = -1$ değerine doğru çıkar. Basamaklar yalnızca kuyruğun en büyük ya da en küçük elemanını kaybettiği terimlerde değişir.
:::

Başka örnekler:

1. $a_n = 1/n$: $S_n = 1/n$ ve $I_n = 0$ olur, bu yüzden ikisi de 0'dır.
2. $a_n = (-1)^n$: her $n$ için $S_n = 1$ ve $I_n = -1$ olur. Bu yüzden $\limsup a_n = 1$ ve $\liminf a_n = -1$ olur.
3. $a_n = \cos(n \pi / 3)$: değerler 6 periyotla tekrar eder ve $\tfrac12, -\tfrac12, -1, -\tfrac12, \tfrac12, 1$ olur. Bu yüzden $\limsup a_n = 1$ ve $\liminf a_n = -1$ olur.

$\limsup a_n$ değerinin dizinin bir terimi olması gerekmediğine ve $\sup_n a_n$ değerinin daha büyük olabileceğine dikkat edin. $a_n = (-1)^n (1 + 1/n)$ için bütün terimlerin supremumu $\tfrac32$'dir ama üst limit 1'dir. Sonlu sayıda terim supremumu değiştirir ama üst limiti değiştirmez.

## Epsilonla bir test

Tanım bir supremumlar limitidir ve bir ispatta kullanılması zordur. Aşağıdaki önerme, $\limsup a_n = L$ eşitliğinin terimlerin kendisi için ne anlama geldiğini söyler.

::: proposition prop:limsup-characterization (Epsilonla üst limit)
$(a_n)$ sınırlı ve $L \in \mathbb{R}$ olsun. Ancak ve ancak her $\varepsilon > 0$ için aşağıdaki iki koşul sağlanıyorsa $L = \limsup a_n$ olur:

1. bir $N$ indisinden itibaren bütün $n$ için $a_n < L + \varepsilon$ olur ve
2. sonsuz sayıda $n$ için $a_n > L - \varepsilon$ olur.
:::

::: proof
$L = \limsup a_n$ olsun ve $\varepsilon > 0$ alalım. $S_n$ dizisi $L$'ye azalarak yakınsadığından $S_N < L + \varepsilon$ olan bir $N$ vardır. O zaman $n \ge N$ için $a_n \le S_N < L + \varepsilon$ olur. Bu, koşul 1'dir. Ayrıca $L$, $S_n$ değerlerinin infimumu olduğundan her $n$ için $S_n \ge L$ olur. Böylece $L - \varepsilon$, $n$'den başlayan kuyruğun supremumu olan $S_n$'den küçüktür ve @prop:reals-sup-approx gereğince $a_k > L - \varepsilon$ olan bir $k \ge n$ vardır. Bu her $n$ için geçerlidir, bu yüzden sonsuz sayıda $k$ için geçerlidir. Bu, koşul 2'dir.

Şimdi koşul 1 ve 2'nin sağlandığını varsayalım ve $\varepsilon > 0$ alalım. Koşul 1'e göre $n \ge N$ için $S_n \le L + \varepsilon$ olur, bu yüzden $\limsup a_n \le L + \varepsilon$ olur. Koşul 2'ye göre her kuyruk $L - \varepsilon$'dan büyük bir terim içerir. Bu yüzden her $n$ için $S_n > L - \varepsilon$ olur ve $\limsup a_n \ge L - \varepsilon$ olur. Bu her $\varepsilon > 0$ için geçerlidir, dolayısıyla $\limsup a_n = L$ olur.
:::

::: lean prop:limsup-characterization
:::

Sözle söylersek: yalnızca sonlu sayıda terim $L + \varepsilon$'un üstündedir ama sonsuz sayıda terim $L - \varepsilon$'un üstündedir. Alt limit için de eşitsizlikler ters çevrilerek aynısı geçerlidir.

## Alt dizi limitlerinin en büyüğü

::: proposition prop:cpl-limsup-subsequence (Alt dizilerin en büyük ve en küçük limiti)
$(a_n)$ sınırlı olsun. O zaman bir alt dizi $\limsup a_n$ değerine, bir alt dizi de $\liminf a_n$ değerine yakınsar. Bir alt dizi $x$ değerine yakınsıyorsa $\liminf a_n \le x \le \limsup a_n$ olur.
:::

::: proof
$L = \limsup a_n$ olsun. $n_1 < n_2 < \dots$ indislerini adım adım seçeriz. $\varepsilon = 1/k$ için @prop:limsup-characterization içindeki koşul 1 bir $N_k$ verir. Koşul 2 ise $a_{n_k} > L - 1/k$ olan bir $n_k > \max\{ n_{k-1}, N_k \}$ indisi verir. O zaman $L - 1/k < a_{n_k} < L + 1/k$ olur, dolayısıyla $a_{n_k} \to L$ olur. $\liminf a_n$ için ispat aynıdır.

$a_{n_k} \to x$ ise her $k$ için $I_{n_k} \le a_{n_k} \le S_{n_k}$ olur. $(S_{n_k})$ ve $(I_{n_k})$ alt dizileri, @prop:cpl-subsequence-limit gereğince sırasıyla $\limsup a_n$ ve $\liminf a_n$ değerlerine yakınsar. Eşitsizlikleri @prop:limit-preserves-le verir.
:::

::: lean prop:cpl-limsup-subsequence
:::

Böylece $\limsup a_n$, yakınsak alt dizilerin limitlerinin en büyüğüdür, $\liminf a_n$ ise en küçüğüdür. Bu önerme @thm:bolzano-weierstrass için üçüncü bir ispat verir ve bu ispat limiti adlandırır.

::: proposition prop:cpl-converges-iff-equal (Üst limit ve alt limit ile yakınsaklık)
Sınırlı bir $(a_n)$ dizisi ancak ve ancak $\limsup a_n = \liminf a_n$ ise yakınsar. O zaman ortak değer dizinin limitidir.
:::

::: proof
$\limsup a_n = \liminf a_n = L$ ise $I_n \le a_n \le S_n$ olur ve dıştaki iki dizi de $L$'ye yakınsar. Böylece @thm:squeeze gereğince $a_n \to L$ olur. $a_n \to L$ ise bütün dizi, kendisinin $L$'ye yakınsayan bir alt dizisidir ve @prop:cpl-subsequence-limit gereğince her alt dizi $L$'ye yakınsar. @prop:cpl-limsup-subsequence gereğince $\limsup a_n$ ve $\liminf a_n$ sayıları alt dizilerin limitleridir, dolayısıyla ikisi de $L$'ye eşittir.
:::

::: lean prop:cpl-converges-iff-equal
:::

Üstten sınırlı olmayan bir dizi için $\limsup a_n = \infty$, alttan sınırlı olmayan bir dizi için $\liminf a_n = -\infty$ yazarız. Bu uzlaşımlarla her dizinin bir üst limiti ve bir alt limiti vardır. Bölüm 4'teki kök testi (@prop:ser-root-test), $\sqrt[n]{a_n}$ dizisinin limitini ister. Test, bu limitin yerine $\limsup \sqrt[n]{a_n}$ konduğunda da geçerlidir, bu yüzden köklerin limiti olmadığında da karar verir. İspat @exr:cpl-root-test-limsup alıştırmasında istenir.

::: check chk:cpl-limsup
1. $a_n = (-1)^n + 1/n$ için $\limsup a_n$ ve $\liminf a_n$ değerlerini bulun.
2. $a_n = 1 + (-1)^n / n$ için $\sup_n a_n$ ve $\limsup a_n$ değerlerini bulun.
3. Sınırlı bir dizide $\limsup a_n = 3$ olsun. Sonsuz sayıda terim $3.01$'den büyük olabilir mi? Sonsuz sayıda terim $2.99$'dan büyük olabilir mi? Olmak zorunda mı?
:::
