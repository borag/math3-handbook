---
title: Açık bir aile
source: content/D14-computational-complexity/05-randomized-classes/08-bppr-gabber-galil.md
source_hash: "b07496e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir algoritmanın, komşularını hesaplayabildiği bir çizgeye ihtiyacı vardır. G. A. Margulis ilk açık aileyi 1973'te verdi [@margulis1973]. O. Gabber ve Z. Galil, açık bir sabitle bu türden çizgeler verdi [@gabbergalil1981].

::: definition def:bppr-gabber-galil (Gabber-Galil çizgesi) {lean="none: Mathlib has no explicit family of expanders"}
$n \geq 1$ olsun. Köşeleri $n$ modülüne göre tam sayılardan oluşan $n^2$ tane $(x, y)$ ikilisi olan aşağıdaki $G_n$ çizgesine **Gabber-Galil çizgesi** (Gabber-Galil graph) denir. $(x, y)$'deki sekiz ayrıt şu köşelere gider:
$$ (x \pm 2y, \, y), \quad (x \pm (2y + 1), \, y), \quad (x, \, y \pm 2x), \quad (x, \, y \pm (2x + 1)) , $$
hepsi $n$ modülüne göre alınır. Komşuluk matrisinin $(z, w)$ yerinde, sekiz dönüşümden $z$'yi $w$'ye gönderenlerin sayısı bulunur.
:::

Sekiz dönüşüm, birbirinin tersi olan dönüşümlerden oluşan dört çift hâlinde gelir: sabit $y$ için $x \mapsto x + 2y$ ile $x \mapsto x - 2y$ ve benzerleri. Bu yüzden matris simetriktir ve $G_n$, @sec:bppr-walks kısmındaki anlamda $8$-düzenlidir. Komşular çakışabilir ve bir dönüşümün sabit noktaları olabilir; bunlar ilmek verir. Örneğin $2y$ ve $2x$ içeren dört dönüşümün hepsi $(0, 0)$ köşesini sabit bırakır. Bir komşuyu bulmak için bir makine $n$'den küçük sayıları toplar ve iki katına çıkarır (@fig:bppr-gabber-galil).

::: figure fig:bppr-gabber-galil {fig=d14-bppr-gabber-galil width=0.6}
$G_{13}$ çizgesinde $(4, 2)$ köşesinin sekiz komşusu. Karenin karşılıklı kenarları yapıştırılmıştır. Dört komşu köşenin satırında, dördü de sütunundadır.
:::

::: theorem thm:bppr-gabber-galil (Gabber-Galil, Jimbo-Maruoka) {lean="none: Mathlib has no explicit family of expanders"}
Her $n \geq 1$ için $\lambda(G_n) \leq 5 \sqrt 2 = 7.071\ldots < 8$ olur.
:::

Demek ki $G_n$ çizgeleri, spektral genişlemesi en çok $\frac{5 \sqrt 2}{8} < 0.884$ olan bir genişletici çizge ailesidir. $d = 8$ ile @cor:bppr-expander-every-size gereğince *her* $N$ köşe sayısı için $\lambda \leq 24 + 5 \sqrt 2 < 31.08$ olan $32$-düzenli bir çizge vardır.

İspat, iki adımında da S. Jimbo ve A. Maruoka'yı izler [@jimboamaruoka1987]. Önce bir dönüşüm, ayrıtları frekans ikilileri üzerinde basit dönüşümlere çevirir. Sonra ağırlıklı bir eşitsizlik, bu dönüşümlerin bir fonksiyonun kütlesini bir yerde tutamayacağını gösterir.

## Dönüşüm

$g$, köşeler üzerinde $\sum_z g(z) = 0$ olan gerçek bir fonksiyon olsun. $\omega = e^{2 \pi i / n}$ koyun ve şöyle tanımlayın:
$$ \hat g(a, b) = \sum_{x, y} g(x, y) \, \omega^{ax + by} \qquad (a, b \text{ için modül: } n) . $$
$\omega^{a(x - x') + b(y - y')}$ değerinin bütün $(a, b)$'ler üzerinden toplamı, $(x, y) = (x', y')$ ise $n^2$, aksi hâlde $0$'dır. Demek ki iki $g$ ve $h$ fonksiyonu için
$$ \sum_{x, y} g(x, y) \, h(x, y) = \frac{1}{n^2} \sum_{a, b} \hat g(a, b) \, \overline{\hat h(a, b)} , \qquad \sum_{x, y} g(x, y)^2 = \frac{1}{n^2} \sum_{a, b} |\hat g(a, b)|^2 . $$ {#eq:bppr-parseval}

::: lemma lem:bppr-transform (Dönüşümden sonra ayrıtlar) {lean="none: part of a proof that is not in Mathlib"}
$F = |\hat g|$ olsun ve $A$, $G_n$'nin komşuluk matrisi olsun. O zaman $F(0, 0) = 0$ olur ve
$$ |\langle A g, g \rangle| \leq \frac{2}{n^2} \sum_{a, b} F(a, b) \Bigl( 2 \Bigl| \cos \frac{\pi a}{n} \Bigr| \, F(a, b - 2a) + 2 \Bigl| \cos \frac{\pi b}{n} \Bigr| \, F(a - 2b, b) \Bigr) . $$
:::

::: proof
$\hat g(0, 0)$, $g$'nin toplamıdır, bu da $0$'dır. Bir $\varphi$ dönüşümü ile tersi aynı $\sum_z g(z) g(\varphi(z))$ toplamını verir. Böylece şu elde edilir:
$$ \langle A g, g \rangle = 2 \sum_{x, y} g(x, y) \, h(x, y) , $$
burada $h(x, y) = g(x + 2y, y) + g(x + 2y + 1, y) + g(x, y + 2x) + g(x, y + 2x + 1)$'dir.

Birinci terimin dönüşümünde $x' = x + 2y$ koyun. O zaman $ax + by = ax' + (b - 2a) y$ olur ve dönüşüm $\hat g(a, b - 2a)$'dır. $x' = x + 2y + 1$ ile ikinci terimin dönüşümü $\omega^{-a} \hat g(a, b - 2a)$'dır. Birlikte $(1 + \omega^{-a}) \, \hat g(a, b - 2a)$ verirler ve $|1 + \omega^{-a}| = 2 \bigl| \cos \frac{\pi a}{n} \bigr|$ olur. Aynı biçimde son iki terim $(1 + \omega^{-b}) \, \hat g(a - 2b, b)$ verir. Şimdi @eq:bppr-parseval eşitliğini $g$ ve $h$ için kullanın ve mutlak değer alın.
:::

Demek ki bir ayrıt artık $(a, b)$'yi $(a, b - 2a)$ ile ya da $(a - 2b, b)$ ile birleştirir. $(0, 0)$ noktasını bu dönüşümler sabit bırakır, ama orada $F$, $0$'dır. $z \mapsto (a, b \pm 2a)$ ve $z \mapsto (a \pm 2b, b)$ dönüşümleri birebir örtendir, dolayısıyla öbür noktaları öbür noktalara gönderirler.

## Ağırlıklar

$n$ modülüne göre bir $a$ kalanı için $|a|$, $a$'nın $n$'nin en yakın katına uzaklığı olsun; böylece $0 \leq |a| \leq \frac n2$ olur. $z = (a, b)$ ve $z' = (a', b')$ için $|a'| \leq |a|$ ve $|b'| \leq |b|$ ise ve ikisi birden eşitlik değilse, $z'$ noktasının $z$'den *küçük*, $z$ noktasının $z'$'den *büyük* olduğunu söyleriz. Yukarıdaki dönüşümlerde yalnızca bir koordinat değişir. Bu yüzden ya $z'$, $z$'den küçüktür, ya büyüktür ya da her iki koordinatın uzaklıkları aynıdır; son durumda iki nokta *aynı düzeydedir*.

Bir $(a, b)$ noktası $|a| + |b| < \frac n2$ ise *içeride*, aksi hâlde *dışarıdadır*. $z$ içerideyse ve $z'$ daha küçükse $z'$ içeridedir.

Biri öbüründen küçük olan ya da aynı düzeyde olan her nokta ikilisine bir $\gamma(z, z')$ ağırlığı veririz. $z'$, $z$'den küçük olsun.

| | $\gamma(z, z')$ | $\gamma(z', z)$ |
|---|---|---|
| ikisi de içeride | $\sqrt 2$ | $\frac{1}{\sqrt 2}$ |
| $z'$ içeride, $z$ dışarıda | $\frac54$ | $\frac45$ |
| ikisi de dışarıda | $1$ | $1$ |

Aynı düzeydeki noktalar için ağırlık $1$'dir. Bütün durumlarda $\gamma(z, z') \, \gamma(z', z) = 1$ olur. $F, F' \geq 0$ ve $\gamma > 0$ gerçek sayıları için $2 F F' \leq \gamma F^2 + \frac1\gamma F'^2$ olur. Böylece
$$ 2 F(z) F(z') \leq \gamma(z, z') F(z)^2 + \gamma(z', z) F(z')^2 . $$ {#eq:bppr-weights}

::: lemma lem:bppr-bracket (Ağırlıklı eşitsizlik) {lean="none: part of a proof that is not in Mathlib"}
$z = (a, b) \neq (0, 0)$ için $z_1^\pm = (a, b \pm 2a)$ ve $z_2^\pm = (a \pm 2b, b)$ olsun. O zaman
$$ K(z) = \Bigl| \cos \frac{\pi a}{n} \Bigr| \bigl( \gamma(z, z_1^+) + \gamma(z, z_1^-) \bigr) + \Bigl| \cos \frac{\pi b}{n} \Bigr| \bigl( \gamma(z, z_2^+) + \gamma(z, z_2^-) \bigr) \leq \frac{5}{\sqrt 2} . $$
:::

Önce teoremin bundan nasıl çıktığını görelim.

::: proof (@thm:bppr-gabber-galil teoreminin ispatı)
@lem:bppr-transform içinde, $z = (a, b)$ ve $z' = z_1^-$ ya da $z_2^-$ için @eq:bppr-weights eşitsizliğini kullanın. $F(z')^2$ içeren terimlerde $z'$'yi yeni değişken olarak alın. $z' = z_1^-$ ise $z' = (a, b')$ için $z = (a, b' + 2a)$ olur ve $\cos \frac{\pi a}{n}$ çarpanı aynıdır. Böylece bu terimler $\gamma(z, z_1^+)$ ağırlıklarını ve aynı biçimde $\gamma(z, z_2^+)$ ağırlıklarını verir. $F(0, 0) = 0$ olduğundan
$$ |\langle A g, g \rangle| \leq \frac{2}{n^2} \sum_{z \neq 0} K(z) F(z)^2 \leq \frac{2}{n^2} \cdot \frac{5}{\sqrt 2} \sum_z F(z)^2 = 5 \sqrt 2 \sum_{x, y} g(x, y)^2 . $$
Son adım @eq:bppr-parseval eşitliğidir. $g$, birinci dışındaki bir $\mu$ özdeğerinin sabitlere ortogonal bir özvektörüyse sol taraf $|\mu| \sum g^2$'dir. Demek ki $|\mu| \leq 5 \sqrt 2$ olur. $n = 1$ için başka özdeğer yoktur.
:::

Lemmayı ispatlamak kalır. Fikir: kosinüsler $0$'dan uzakta küçüktür ve $0$ yakınında dört komşudan en çok biri noktadan küçüktür.

::: proof (@lem:bppr-bracket lemmasının ispatı)
$\alpha = \frac{\pi |a|}{n}$ ve $\beta = \frac{\pi |b|}{n}$ koyun. İkisi de $[0, \frac \pi 2]$ içindedir ve $K(z)$'deki iki çarpan $\cos \alpha$ ile $\cos \beta$'dır.

*Dışarıdaki noktalar.* O zaman $\alpha + \beta \geq \frac \pi 2$ olur. Daha büyük ya da aynı düzeydeki bir komşunun ağırlığı $1$'dir. Daha küçük bir komşunun ağırlığı $\frac54$ ya da $1$'dir. Böylece
$$ K(z) \leq \tfrac52 (\cos \alpha + \cos \beta) = 5 \cos \tfrac{\alpha + \beta}{2} \cos \tfrac{\alpha - \beta}{2} \leq 5 \cos \tfrac \pi 4 = \tfrac{5}{\sqrt 2} . $$

*İçerideki noktalar.* Şimdi $|a| + |b| < \frac n2$'dir. Tanımlar iki koordinata göre simetriktir, dolayısıyla $|a| \leq |b|$ olsun. O zaman $b \neq 0$ olur. Daha küçük bir komşunun ağırlığı $\sqrt 2$, aynı düzeydekinin $1$, daha büyük bir komşunun ağırlığı ise içerideyse $\frac{1}{\sqrt 2}$, dışarıdaysa $\frac45$'tir.

*Hangi komşular daha küçüktür?* $z_1^\pm$'deki yeni ikinci koordinatlar, işaret farkıyla, $|b| + 2|a|$ ve $|b| - 2|a|$'dır. $a \neq 0$ olsun.

- $|b| + 2|a| \leq \frac n2$ ise bu, koordinatın uzaklığıdır ve $|b|$'den büyüktür. $\frac n2$'den büyükse uzaklık $n - |b| - 2|a| > |b|$ olur, çünkü $2|a| + 2|b| < n$'dir. Demek ki bu komşu daha büyüktür.
- $|b| - 2|a|$'nın uzaklığı $\bigl| |b| - 2|a| \bigr|$'dır. Bu, $|a| < |b|$ ise $|b|$'den küçük, $|a| = |b|$ ise $|b|$'ye eşittir. Demek ki bu komşu daha küçüktür ya da aynı düzeydedir.

$z_2^\pm$'deki yeni birinci koordinatlar, işaret farkıyla, $2|b| + |a|$ ve $2|b| - |a|$'dır.

- Birincisi, $a$ ile $b$'nin rolleri yer değiştirmek üzere önceki gibi, daha büyük bir komşu verir; burada yalnızca $b \neq 0$ gerekir.
- $2|b| - |a| \leq \frac n2$ ise bu, ikincisinin uzaklığıdır. $|a| < |b|$ ise $|a|$'dan büyük, $|a| = |b|$ ise $|a|$'ya eşittir. $2|b| - |a| > \frac n2$ ise uzaklık $n - 2|b| + |a| > |a|$ olur. Demek ki $|a| < |b|$ ise komşu daha büyüktür. $|a| = |b|$ için aynı düzeydedir, çünkü o zaman $2|b| - |a| = |b| < \frac n2$ olur.

*Daha büyük komşular ne zaman dışarıdadır?* $(a, |b| + 2|a|)$ dışarıdaysa $3|a| + |b| \geq \frac n2$ olur. Bu, $n$ modülüne göre indirgeme yapılmadan geçerlidir ve $|b| + 2|a| > \frac n2$ olduğunda da geçerlidir. Aynı biçimde öbürleri için şunları elde ederiz: $2|b| + |a|$ dışarıda bir nokta veriyorsa $|a| + 3|b| \geq \frac n2$ olur; $2|b| - |a|$ böyle bir nokta veriyorsa $3|b| - |a| \geq \frac n2$ olur. Açılarla, $\frac \pi 2$ için $90^\circ$ yazarak:
$$ 3\alpha + \beta \geq 90^\circ , \qquad \alpha + 3\beta \geq 90^\circ , \qquad 3\beta - \alpha \geq 90^\circ . $$ {#eq:bppr-outside}

*$a = 0$ durumu.* $z_1^\pm$ komşuları $z$'nin kendisidir ve ağırlıkları $1$'dir. $z_2^\pm = (\pm 2b, b)$ noktalarının uzaklıkları aynıdır. İçeridelerse $K(z) \leq 2 + \sqrt 2 \cos \beta < 3.42$ olur. Dışarıdalarsa $\beta \geq 30^\circ$ ve $K(z) \leq 2 + \frac85 \cos 30^\circ < 3.39$ olur.

*$0 < |a| = |b|$ durumu.* İki komşu aynı düzeydedir, ikisi ise daha büyüktür ve bunların uzaklıkları sıra farkıyla aynıdır. Bunlar içerideyse $K(z) \leq (2 + \sqrt 2) \cos \alpha < 3.42$ olur. Dışarıdalarsa $4 \alpha \geq 90^\circ$ ve $K(z) \leq \frac{18}{5} \cos 22.5^\circ < 3.33$ olur.

*$0 < |a| < |b|$ durumu.* Bir komşu daha küçüktür. $z_1^\pm$'deki öbür komşunun ağırlığı $w_1$ olsun; $2|b| - |a|$ ve $2|b| + |a|$ için ağırlıklar $w_2, w_3$ olsun. O zaman
$$ K(z) = \cos \alpha \, (\sqrt 2 + w_1) + \cos \beta \, (w_2 + w_3) , \qquad w_1, w_2, w_3 \in \bigl\{ \tfrac{1}{\sqrt 2}, \tfrac45 \bigr\} . $$

1. Üçü de $\frac{1}{\sqrt 2}$ ise $K(z) \leq \frac{3}{\sqrt 2} + \frac{2}{\sqrt 2} = \frac{5}{\sqrt 2}$ olur.
2. $w_1 = \frac{1}{\sqrt 2}$ ve $w_2 = \frac45$ olsun. @eq:bppr-outside gereğince $3 \beta \geq 90^\circ + \alpha$, dolayısıyla $\beta \geq 30^\circ$ ve $K(z) \leq \frac{3}{\sqrt 2} + \frac85 \cos 30^\circ < 3.508$ olur.
3. $w_1 = w_2 = \frac{1}{\sqrt 2}$ ve $w_3 = \frac45$ olsun. O zaman $\alpha < \beta$ ile $\alpha + 3 \beta \geq 90^\circ$, dolayısıyla $\beta > 22.5^\circ$ ve $K(z) \leq \frac{3}{\sqrt 2} + \bigl( \frac45 + \frac{1}{\sqrt 2} \bigr) \cos 22.5^\circ < 3.515$ olur.
4. $w_1 = \frac45$ olsun. O zaman $3 \alpha + \beta \geq 90^\circ$ ve $K(z) \leq \bigl( \sqrt 2 + \frac45 \bigr) \cos \alpha + \frac85 \cos \beta$ olur. $\alpha \geq 22.5^\circ$ ise $\beta \geq 22.5^\circ$ de olur ve $K(z) \leq \bigl( \sqrt 2 + \frac{12}{5} \bigr) \cos 22.5^\circ < 3.525$ elde edilir. $\alpha < 22.5^\circ$ ise $\beta \geq 90^\circ - 3\alpha$ olur ve
$$ K(z) \leq \bigl( \sqrt 2 + \tfrac45 \bigr) \cos \alpha + \tfrac85 \sin 3\alpha . $$
Sağ tarafın türevi $- \bigl( \sqrt 2 + \frac45 \bigr) \sin \alpha + \frac{24}{5} \cos 3 \alpha$'dır. Türev $[0^\circ, 22.5^\circ]$ üzerinde azalır ve $22.5^\circ$'de hâlâ $0.9$'dan büyüktür. Demek ki sağ taraf en büyük değerini $22.5^\circ$'de alır; bu, $3.525$'in altındaki aynı değerdir.

Bütün bu sayılar $\frac{5}{\sqrt 2} = 3.5355\ldots$'ten küçüktür.
:::

## Gerçek değerler

Sınır, küçük $n$ için keskin değildir. Program, toplamı $0$ olan rastgele bir vektörü tekrar tekrar matrisle çarpar. $|\mu|$'sü en büyük olan özvektör yönündeki parça baskın çıkar. Tablo ve @fig:bppr-eigenvalues sonuçları gösterir.

```go file=examples/D14/random/random.go region=eigenvalue
// OtherEigenvalue is the largest absolute value of an eigenvalue of the Gabber-Galil
// graph other than the first. It multiplies a vector with the sum 0 by the matrix.
func OtherEigenvalue(n, steps int, rng *rand.Rand) float64 {
    f, length := make([]float64, n*n), 0.0
    for i := range f {
        f[i] = rng.Float64()
    }
    for range steps {
        mean := 0.0
        for _, x := range f {
            mean += x / float64(n*n)
        }
        norm := 0.0
        for i := range f {
            f[i] -= mean
            norm += f[i] * f[i]
        }
        g := make([]float64, n*n)
        for i := range g {
            for _, w := range Neighbours(i/n, i%n, n) {
                g[i] += f[w[0]*n+w[1]] / math.Sqrt(norm)
            }
        }
        length = 0
        for _, x := range g {
            length += x * x
        }
        f = g
    }
    return math.Sqrt(length)
}
```

| $n$ | $2$ | $3$ | $5$ | $10$ | $20$ | $40$ |
|---|---|---|---|---|---|---|
| $\lambda(G_n)$ | $4$ | $4.606$ | $5.325$ | $5.894$ | $6.145$ | $6.356$ |

::: figure fig:bppr-eigenvalues {fig=d14-bppr-eigenvalues width=0.9}
$n = 2, \dots, 40$ için $\lambda(G_n)$ sayısı. Üstteki çizgi $8$ derecesidir, kesikli çizgi teoremin $5 \sqrt 2$ sınırıdır, noktalı çizgi ise büyük $8$-düzenli çizgeler için asimptotik bir alt sınır olan $2 \sqrt 7$'dir.
:::

Değerler $n$ ile yavaşça büyür. Sabit bir derece için $0$'a yaklaşamazlar: köşe sayısı büyürken $\lambda(G) \geq 2 \sqrt{d - 1} \, (1 - o(1))$ olur (@exr:bppr-lower-bound). $d = 8$ için bu $5.29$'dur. $\pm d$ dışındaki her $\mu$ özdeğeri için $|\mu| \leq 2 \sqrt{d - 1}$ olan çizgelere Ramanujan çizgeleri denir. A. Lubotzky, R. Phillips ve P. Sarnak bazı dereceler için böyle aileler kurdu [@lubotzky1988].

::: check chk:bppr-gabber-galil
1. $G_3$'te $(1, 1)$'in sekiz komşusu hangileridir?
2. İspat, $g$'nin toplamının $0$ olduğunu nerede kullanır?
3. $0 < |a| < |b|$ ve $|a| + |b| < \frac n2$ olsun. Bu noktalardan hangileri için $K(z)$, $\frac{5}{\sqrt 2}$'ye yaklaşır?
:::
