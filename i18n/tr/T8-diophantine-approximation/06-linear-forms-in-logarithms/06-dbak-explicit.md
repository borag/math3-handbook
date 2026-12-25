---
title: Açık sınırlar
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/06-dbak-explicit.md
source_hash: "cf14c6c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:dbak-quantitative bir $C$ sabiti vadeder. Bir denklemi çözmek için bu sabitin değerine ihtiyacımız vardır. Üç teorem her gün kullanılır. Bunları ispatsız ifade ediyoruz. Genel olan ikisi aynı biçimdedir:
$$ \log\lvert\Lambda\rvert > -C(n, d) \cdot h_1 \cdots h_n \cdot \log B . $$ {#eq:dbak-shape}
Burada $d$ cismin derecesidir, $h_i$ sayısı $\alpha_i$'nin değiştirilmiş bir yüksekliğidir ve $B$ tam sayı katsayıları sınırlar. Yükseklikler çarpan olarak girer. Katsayılar yalnızca $\log B$ üzerinden girer ve bu sayede bilinmeyen bir üs sınırlanabilir.

::: theorem thm:dbak-baker-wustholz (Baker ve Wüstholz, ispatsız) {lean="none: not in the pinned Mathlib"}
$\alpha_1, \dots, \alpha_n$, $0$ ve $1$'den farklı, logaritmaları sabitlenmiş cebirsel sayılar olsun ve $d$, $\mathbb{Q}(\alpha_1, \dots, \alpha_n)$ cisminin derecesi olsun. $b_1, \dots, b_n$, $\lvert b_i\rvert \leq B$ koşulunu sağlayan tam sayılar olsun; burada $B \geq 3$'tür. $\Lambda = b_1\log\alpha_1 + \dots + b_n\log\alpha_n$ sayısı $0$ değilse
$$ \log\lvert\Lambda\rvert > -18(n+1)!\,n^{n+1}(32d)^{n+2}\log(2nd) \cdot h'(\alpha_1)\cdots h'(\alpha_n) \cdot \log B , $$ {#eq:dbak-baker-wustholz}
olur; burada $h'(\alpha) = \max\bigl(h(\alpha), \frac1d\lvert\log\alpha\rvert, \frac1d\bigr)$.
:::

Bu, 1993 tarihli **Baker-Wüstholz teoremi**dir (Baker-Wüstholz theorem) [@bakerwustholz1993], biraz sadeleştirilmiş hâliyle. $h'$ içindeki $\log\alpha$ sayısı, sabitlenmiş logaritmadır.

::: theorem thm:dbak-matveev (Matveev, ispatsız) {lean="none: not in the pinned Mathlib"}
$K \subset \mathbb{R}$, derecesi $d$ olan bir gerçek sayı cismi olsun ve $\alpha_1, \dots, \alpha_n \in K$ pozitif olsun. $b_1, \dots, b_n$, hepsi birden $0$ olmayan ve $\lvert b_i\rvert \leq B$ koşulunu sağlayan tam sayılar olsun ve $\Gamma = \alpha_1^{b_1}\cdots\alpha_n^{b_n} - 1$ olsun. Gerçek logaritmayla $A_i \geq \max\bigl(d\,h(\alpha_i), \lvert\log\alpha_i\rvert, 0.16\bigr)$ olan gerçek sayılar alın. $\Gamma \neq 0$ ise
$$ \log\lvert\Gamma\rvert > -1.4 \cdot 30^{n+3} \cdot n^{4.5} \cdot d^2(1 + \log d)(1 + \log B) \cdot A_1 \cdots A_n . $$ {#eq:dbak-matveev}
:::

Bu, 2000 tarihli **Matveev teoremi**dir (Matveev's theorem) [@matveev2000]. Yukarıdaki biçim, Bugeaud, Mignotte ve Siksek'in Fibonacci sayıları üzerine çalışmaları için onun makalesinden aldıkları bir sonuçtur [@bugeaudmignottesiksek2006, Teorem 9.4]. $A_i$ sayıları $d$ çarpanını içerir, $h'$ ise içermez. $0$'a yakın $\Gamma$ için $\Lambda = b_1\log\alpha_1 + \dots + b_n\log\alpha_n$ sayısı $e^\Lambda = 1 + \Gamma$ eşitliğini sağlar. Bu yüzden $\Gamma$ ve $\Lambda$ için sınırlar, $1$'e yakın bir çarpan farkıyla aynıdır. Karmaşık bir cisim için daha büyük bir sabitle benzer bir sınır vardır.

İki logaritma için, Bölüm 5'teki interpolasyon determinantlarını kullanan farklı bir yöntem çok daha küçük bir sabit verir. Bunun bedeli $\log B$'nin karesidir.

::: theorem thm:dbak-two-logs (Laurent, Mignotte ve Nesterenko, ispatsız) {lean="none: not in the pinned Mathlib"}
$\alpha_1, \alpha_2$ çarpımsal olarak bağımsız olan gerçek pozitif cebirsel sayılar olsun ve $d = [\mathbb{Q}(\alpha_1, \alpha_2) : \mathbb{Q}]$ olsun. $a_i \geq \max\bigl(h(\alpha_i), \frac1d\lvert\log\alpha_i\rvert, \frac1d\bigr)$ koşulu $i = 1, 2$ için sağlansın, $b_1, b_2$ pozitif tam sayılar, $b' = \frac{b_1}{d\,a_2} + \frac{b_2}{d\,a_1}$ ve $\Lambda = b_2\log\alpha_2 - b_1\log\alpha_1$ olsun. O zaman
$$ \log\lvert\Lambda\rvert \geq -24.34\,d^4\Bigl(\max\bigl(\log b' + 0.14, \tfrac{21}d, \tfrac12\bigr)\Bigr)^2a_1a_2 . $$ {#eq:dbak-two-logs}
:::

Bu, makaledeki Sonuç 2'dir [@laurentmignottenesterenko1995]. Bağımsızlık, ikisi birden $0$ olmayan tam sayılar için $\alpha_1^{b_1} \neq \alpha_2^{b_2}$ olması demektir, bu yüzden $\Lambda \neq 0$ kendiliğinden sağlanır.

::: example ex:dbak-three-constants (Yeniden 2 ve 3'ün kuvvetleri)
Pozitif tam sayılarla $\Lambda = a\log2 - b\log3$ ve $B = \max(a, b)$ olsun. Burada $n = 2$ ve $d = 1$'dir. Yükseklikler $\log2$ ve $\log3$'tür. @eq:dbak-baker-wustholz ve @eq:dbak-two-logs sınırlarında birincisinin yerine $1$ konmalıdır. Şunları elde ederiz:
$$ \begin{aligned} \log\lvert\Lambda\rvert &> -1.38 \cdot 10^9 \cdot \log B &&\text{(Baker ve Wüstholz)}, \\ \log\lvert\Gamma\rvert &> -5.87 \cdot 10^8 \cdot (1 + \log B) &&\text{(Matveev)}, \\ \log\lvert\Lambda\rvert &\geq -26.8\max(\log b' + 0.14, 21)^2 &&\text{(iki logaritma)} . \end{aligned} $$
Üçüncüsü, uygulamada karşılaşılan bütün $B$ değerleri için daha iyidir. Bunlar gerçek değerden ne kadar uzaktır? $(1054, 665)$ için üçüncü sınır $\lvert\Lambda\rvert \geq e^{-11\,793}$'tür, değer ise $e^{-10.04}$'tür. @sec:dbak-opening kısmındaki ilk sınır orada $e^{-731}$'dir, yani daha iyidir. Her $b$ için en iyi $a$ alındığında, bu sınır $b = 10\,734$'ten itibaren daha kötü olur.
:::

Demek ki teoremler küçük sayılar için yararlı bir şey söylemez. Bir denklemin çözümlerini açık ve çok büyük bir sayıyla sınırlarlar ve bu sayının altındaki çözümleri bir hesaplama bulmalıdır. Sonraki kısım bunu yapar. Sabitlerin tarihi için bkz. [@bakerwustholz2007] ve [@bugeaud2018]. Yu'nun aynı türden $p$-sel teoremleri vardır [@yu2007].

::: pitfall pit:dbak-hypotheses (Bir sınırı kullanmadan önce)
$\Lambda \neq 0$ ya da $\Gamma \neq 0$ olduğunu ayrıca ispatlayın. $d$ olarak *bütün* $\alpha_i$ sayılarını içeren bir cismin derecesini, $B$ olarak da *her* üs için geçerli bir sınır alın.
:::

::: check chk:dbak-explicit
1. @thm:dbak-matveev içinde $n$ ve $d$'yi sabit tutalım. $B$ yerine $B^2$ konursa $\log\lvert\Gamma\rvert$ için sınır hangi çarpanla değişir?
2. $K = \mathbb{Q}$ içinde $\alpha = 1.1$ sayısına hangi $A_i$ karşılık gelir?
3. @thm:dbak-two-logs neden $\alpha_1 = 2$ ve $\alpha_2 = 8$ ile kullanılamaz?
:::
