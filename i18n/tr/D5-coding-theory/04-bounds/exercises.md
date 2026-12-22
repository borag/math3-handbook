---
title: "Alıştırmalar"
source: content/D5-coding-theory/04-bounds/exercises.md
source_hash: "80fc81dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cbd-singleton-743 {level=1}
$[7, 4, 3]$ kodunu Singleton sınırıyla karşılaştırın. Sınırın $n = 7$ ve $k = 4$ için izin verdiği en büyük $d$ nedir? Hiçbir ikili doğrusal kodun ona ulaşmadığını gösterin.
:::

::: exercise exr:cbd-hamming-ten {level=1}
$A_2(10, 5)$, $A_2(11, 6)$ ve $A_3(10, 5)$ için Hamming sınırlarını hesaplayın. İlk ikisinden hangisi $A_2(10, 5)$ için daha iyi sınırdır?
:::

::: exercise exr:cbd-plotkin-eight {level=1}
$A_2(8, 5)$ için Plotkin sınırını hesaplayın. Onu uzunluğu değiştirerek iyileştirin ve yeni sınıra ulaşan bir kod bulun.
:::

::: exercise exr:cbd-exact-distance {level=2}
$1 \le d \le n$ olsun. $q$ harf üzerinde uzunluğu $n$, kelime sayısı $A_q(n, d)$ ve en küçük uzaklığı tam olarak $d$ olan bir kodun var olduğunu ispatlayın.
:::

::: exercise exr:cbd-singleton {level=2}
@thm:cbd-singleton teoremini @lem:cbd-change-length lemmasından yeniden ispatlayın. Doğrusal kodlar için bir denetim matrisiyle üçüncü bir ispat verin.
:::

::: exercise exr:cbd-hamming {level=2}
Bir $C$ kodu için Hamming sınırında eşitliğin, ancak ve ancak her kelime için, ona uzaklığı en çok $t$ olan tek bir kod kelimesi varsa sağlandığını ispatlayın. En az iki kelimesi olan böyle bir kodun en küçük uzaklığının $2t + 1$ olduğunu, dolayısıyla mükemmel bir kodun en küçük uzaklığının hiçbir zaman çift sayı olmadığını ispatlayın.
:::

::: exercise exr:cbd-mds-dual {level=2}
@prop:cbd-mds-dual önermesini matris kullanmadan ispatlayın. $C^{\perp}$'in, ağırlığı en çok $k$ olan sıfırdan farklı bir kelime içerdiğini varsayın ve $C$'nin, bu kelimenin desteğini içeren bir bilgi kümesini kullanın.
:::

::: exercise exr:cbd-binary-mds {level=2}
$3 \le d \le n - 1$ olsun. $A_2(n, d) \le 2^{n - d}$ olduğunu ispatlayın; demek ki burada, doğrusal olsun olmasın, hiçbir ikili kod Singleton sınırına ulaşmaz. Uzunluğu $d + 1$ olan üç kelimeyle başlayın.
:::

::: exercise exr:cbd-plotkin-even {level=2}
$d \le n < 2d$ olsun. $A_2(n, d) \le 2 \lfloor d/(2d - n) \rfloor$ olduğunu ispatlayın. Kelime sayısı $M$ tek sayıysa, bir sütunun en çok $(M^2 - 1)/4$ ikiliyi ayırdığını kullanın. $A_2(7, 5)$ ve $A_2(8, 6)$'yı bulun.
:::

::: exercise exr:cbd-clique {level=2 compute=true}
$3 \le n \le 7$ için $A_2(n, 3)$'ü `examples/D5/bounds` içindeki `LargestCode` ile hesaplayın. Değerleri Singleton, Hamming ve Plotkin sınırlarıyla karşılaştırın. Sonra beş üst sınırın hepsini $A_2(n, 3) = A_2(n + 1, 4)$, @exr:cbd-plotkin-even ve @prop:cbd-plotkin-2d ile elle ispatlayın.
:::

::: exercise exr:cbd-lean-singleton {level=2 lean=true}
Mathlib ile Lean 4'te Singleton sınırını ifade edin ve ispatlayın. Alfabe olarak `Fin q`'yu ve `hammingDist`'i kullanın ve ilk $n - d + 1$ koordinatı tutan dönüşüme `Fintype.card_le_of_injective` uygulayın.
:::

::: exercise exr:cbd-plotkin {level=3}
$C$, $M \ge 2$ kelimeli, bütün uzaklıkları en az $d > \theta n$ olan ve $M = d/(d - \theta n)$ eşitliğini sağlayan bir kod olsun. Farklı herhangi iki kelimenin uzaklığının tam olarak $d$ olduğunu ve her koordinatta her harfin tam olarak $M/q$ kod kelimesinde bulunduğunu ispatlayın.
:::

::: exercise exr:cbd-varshamov {level=3}
$d \ge 4$ çift sayı, $d \le n$ ve $1 \le k \le n - 2$ olsun. $V_2(n - 2, d - 3) < 2^{n - 1 - k}$ ise en küçük uzaklığı en az $d$ olan bir ikili $[n, k]$ kodunun var olduğunu ispatlayın. Bu koşulun @eq:cbd-varshamov koşulundan daha zayıf olduğunu gösterin ve ikisini $n = 8$, $k = 4$, $d = 4$ için karşılaştırın.
:::

::: exercise exr:cbd-random-linear {level=3}
$G$, $\mathbb{F}_q$ üzerinde düzgün dağılımlı rastgele bir $k \times n$ matris ve $1 \le d_0 \le n$ olsun. Bir $m \ne 0$ için $\operatorname{wt}(mG) < d_0$ olması olasılığını sınırlayın. Buradan, $(q^k - 1) V_q(n, d_0 - 1) < q^n$ ise en küçük uzaklığı en az $d_0$ olan bir $[n, k]_q$ kodunun var olduğu sonucunu çıkarın. Bu koşul @prop:cbd-random-linear önermesindekinden daha mı zayıf, daha mı güçlüdür?
:::

::: exercise exr:cbd-asymptotic {level=3}
$0 < \delta < 1$ ve her $q > 1/(1 - \delta)$ için @eq:cbd-large-q eşitsizliklerini ispatlayın ve $\lim_{q \to \infty} \alpha_q(\delta)$'yı bulun. $\theta \le \delta < 1$ için $\alpha_q(\delta) = 0$ olduğunu da ispatlayın.
:::

::: exercise exr:cbd-singleton-paper {level=4 source=singleton1964}
$C$, $q$ harf üzerinde uzunluğu $n$, kelime sayısı $q^k$ ve en küçük uzaklığı $n - k + 1$ olan, doğrusal olan ya da olmayan bir kod olsun.

1. Herhangi $k$ konumda, uzunluğu $k$ olan her kelimenin tek bir kod kelimesinde bulunduğunu ispatlayın.
2. $k = 2$ ise $n \le q + 1$, $k \ge 2$ ise $n \le q + k - 1$ olduğunu ispatlayın.
3. $C$, $\mathbb{F}_q$ üzerinde doğrusal ve $d = n - k + 1$ olsun. $C$'nin ağırlığı $d$ olan tam olarak $\binom{n}{d} (q - 1)$ kelimesi olduğunu ispatlayın. Bunu tetrakod için kontrol edin.
:::
