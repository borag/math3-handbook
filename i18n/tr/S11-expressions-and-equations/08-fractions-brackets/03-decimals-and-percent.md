---
title: Ondalık gösterimler ve yüzdeler
source: content/S11-expressions-and-equations/08-fractions-brackets/03-decimals-and-percent.md
source_hash: "c82c924b"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Paydası 10, 100 veya 1000 olan bir kesir, ondalık gösterimle de yazılabilir. Bu yüzden bir önceki kısmın yöntemi ondalık gösterimler için de işe yarar. $0.4x + 1.5 = 3.1$ denklemindeki her sayıda ondalık noktadan sonra bir basamak vardır. Her terimi 10 ile çarpın; @fig:fra-times10 içinde gösterildiği gibi bütün sayılar tam sayı olur.

::: figure fig:fra-times10 {fig=s11-fra-times10 width=0.6}
$0.4x + 1.5 = 3.1$ denkleminin her terimini 10 ile çarpın. Her ondalık nokta bir basamak sağa kayar ve denklem $4x + 15 = 31$ olur.
:::

::: example ex:fra-decimal (Bir ondalık basamak)
$0.4x + 1.5 = 3.1$ denklemini çözün.

$$
\begin{aligned} 0.4x + 1.5 &= 3.1 && \text{denklem} \\ 4x + 15 &= 31 && \text{her terimi } 10 \text{ ile çarpın} \\ 4x &= 16 && \text{iki taraftan da } 15 \text{ çıkarın} \\ x &= 4 && \text{iki tarafı da } 4\text{'e bölün} \end{aligned}
$$

Kontrol: $0.4 \cdot 4 + 1.5 = 1.6 + 1.5 = 3.1$.
:::

Denklemdeki en fazla ondalık basamak sayısını temel alın. Bir sayının iki ondalık basamağı varsa her terimi 100 ile çarpın.

::: example ex:fra-decimal-two (İki ondalık basamak)
$0.25x - 0.5 = 1$ denklemini çözün. $0.25$ sayısının iki ondalık basamağı vardır, bu yüzden her terimi 100 ile çarpın: $25x - 50 = 100$. Sonra $25x = 150$ ve $x = 6$ elde edilir. Kontrol: $0.25 \cdot 6 - 0.5 = 1.5 - 0.5 = 1$.
:::

Ondalık gösterimlerden her zaman kurtulmanız gerekmez. $0.5x = 3$ denkleminde doğrudan $0.5$'e bölebilir ve $x = 6$ bulabilirsiniz. Ondalık gösterimlerden kurtulmak, çok sayıda ondalık gösterim olduğunda ya da hesap makinesi olmadan çalıştığınızda yardımcı olur.

## Yüzdeler

“Yüzde” sözcüğü “her yüz için” anlamına gelir. Böylece bir $x$ sayısının $\%20$'si $\frac{20}{100} \cdot x = 0.2x$ olur. Yüzde içeren bir denklem, kesirler ya da ondalık gösterimler içeren bir denklemdir.

Bir palto indirimde $\%20$ daha ucuzdur ve indirimli fiyatı 64 liradır. Eski fiyatı neydi? @fig:fra-percent, eski fiyat $x$'i her biri $\%20$ olan beş parçalı bir şerit olarak gösteriyor. İndirim bir parçayı götürür ve kalan dört parça 64 liradır.

::: figure fig:fra-percent {fig=s11-fra-percent width=0.75}
Eski fiyat $x$, $\%20$'lik beş parçaya bölünmüştür. İndirim bir parçayı götürür. Kalan dört parça $x$'in $\%80$'idir ve 64 lira tutar. Böylece bir parça 16 liradır ve $x = 80$ olur.
:::

::: example ex:fra-sale (İndirimdeki bir fiyat)
Eski fiyat $x$ liradır. İndirimli fiyat $x - 0.2x = 0.8x$ olur.

$$
\begin{aligned} 0.8x &= 64 && \text{denklem} \\ 8x &= 640 && \text{iki tarafı da } 10 \text{ ile çarpın} \\ x &= 80 && \text{iki tarafı da } 8\text{'e bölün} \end{aligned}
$$

Kontrol: 80'in $\%20$'si 16'dır ve $80 - 16 = 64$.
:::

Bir fiyat artabilir de. Bir dükkân, $x$ lira olan bir fiyata $\%15$ vergi ekliyor ve yeni fiyat 46 lira oluyor. Yeni fiyat $x + 0.15x = 1.15x$ olur. $1.15x = 46$ denkleminde her terimi 100 ile çarpın: $115x = 4600$, buradan $x = 40$ bulunur. Kontrol: 40'ın $\%15$'i 6'dır ve $40 + 6 = 46$.

::: pitfall pit:fra-percent-of-what (Hangi sayının yüzdesi)
İndirimdeki $\%20$, eski fiyatın bir parçasıdır, indirimli fiyatın değil. Bazı öğrenciler 64'ün $\%20$'sini 64'e ekleyip $64 + 12.8 = 76.8$ bulur. Kontrol: $76.8$ sayısının $\%20$'si $15.36$'dır ve $76.8 - 15.36 = 61.44$ olur, 64 değil. Denklemi eski fiyat için seçtiğiniz harfle yazın. Yüzde, bu harfin bir parçasıdır.
:::

::: check chk:fra-decimal
1. $0.6x - 0.2 = 1$ denklemini çözün.
2. Bir sayının $\%40$'ı 26'dır. Sayıyı bulun.
3. Bir kira $\%25$ artarak 750 lira oluyor. Önceki kira neydi?
:::
