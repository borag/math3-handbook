---
title: Her denklem için bir plan
source: content/S11-expressions-and-equations/08-fractions-brackets/05-a-plan-for-any-equation.md
source_hash: "869e9516"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Artık bir denklemi zorlaştırabilecek her durum için bir aracınız var: kesirler, ondalık gösterimler, parantezler ve harfin iki tarafta da bulunması. Araçları sabit bir sıraya dizin. Böylece tek bir plan elde edersiniz. @fig:fra-plan, planı bir adım zinciri olarak gösteriyor. Yanında uzun bir örnek de var.

::: figure fig:fra-plan {fig=s11-fra-plan width=0.8}
Plan, beş adımlık bir zincir ve bir kontrol olarak gösterilmiştir. Her adımın yanında, $\frac{x - 1}{2} - \frac{x - 3}{3} = 2 - \frac{x}{6}$ örneği için o adımdan sonraki denklem vardır. Kontrolde $x = \frac{9}{2}$ ilk denklemde yerine konur ve iki taraf da $\frac{5}{4}$ olur.
:::

::: algorithm alg:fra-plan (Birinci dereceden denklem için bir plan)
Kesir, ondalık gösterim ya da parantez içeren birinci dereceden bir denklemi çözmek için:

1. Paydalardan ve ondalık gösterimlerden kurtulun: her terimi paydaların ortak bir katıyla çarpın.
2. Parantezleri açın. Her parantezin önündeki işarete dikkat edin.
3. Her taraftaki benzer terimleri toplayın.
4. $x$ içeren terimleri bir tarafa, sayıları öbür tarafa geçirin.
5. İki tarafı da $x$'in katsayısına bölün.
6. Cevabı sonraki denklemlerden birinde değil, ilk denklemde kontrol edin.
:::

İlk beş adımın her biri denk bir denklem verir. Bu yüzden son denklemin çözümleri, ilk denklemin çözümleriyle aynıdır. Kontrol, hesaplamadaki bir hatayı bulur. Bunu ilk denklemde yapın, çünkü 2. adımdaki bir hata sonraki her denklemde de gizli kalır.

::: example ex:fra-plan-long (Planın her adımı)
$\frac{x - 1}{2} - \frac{x - 3}{3} = 2 - \frac{x}{6}$ denklemini çözün.

Paydalar 2, 3 ve 6'dır. En küçük ortak katları 6'dır.

$$
\begin{aligned} \frac{x - 1}{2} - \frac{x - 3}{3} &= 2 - \frac{x}{6} && \text{denklem} \\ 3(x - 1) - 2(x - 3) &= 12 - x && \text{1. adım: her terimi } 6 \text{ ile çarpın} \\ 3x - 3 - 2x + 6 &= 12 - x && \text{2. adım: açın, } -2 \cdot (-3) = 6 \\ x + 3 &= 12 - x && \text{3. adım: benzer terimleri toplayın} \\ 2x &= 9 && \text{4. adım: iki tarafa da } x \text{ ekleyin, iki taraftan da } 3 \text{ çıkarın} \\ x &= \tfrac{9}{2} && \text{5. adım: iki tarafı da } 2\text{'ye bölün} \end{aligned}
$$

6\. adım, kontrol. $x = \frac{9}{2}$ için sol taraf $\frac{7/2}{2} - \frac{3/2}{3} = \frac{7}{4} - \frac{1}{2} = \frac{5}{4}$ olur. Sağ taraf $2 - \frac{9}{12} = 2 - \frac{3}{4} = \frac{5}{4}$ olur. İki taraf da aynı değeri verdiği için çözüm $x = \frac{9}{2}$ olur.

Her satırın sağ tarafını kapatın ve adımları kâğıt üzerinde yeniden yapın. 1. adımda, sağdaki 2'nin de çarpıldığını ve payların parantez içinde kaldığını görün.
:::

Denklemde hem ondalık gösterim hem kesir olduğunda da plan işe yarar. Her ikisinden de tek adımda, tek bir kat kullanarak kurtulun.

::: example ex:fra-plan-mixed (Ondalık gösterimler ve kesirler birlikte)
$0.5(x + 4) = \frac{x + 14}{4}$ denklemini çözün. $0.5$ sayısı $\frac{1}{2}$ olduğu için paydalar 2 ve 4'tür ve 4 ile çarparsınız.

$$
\begin{aligned} 0.5(x + 4) &= \frac{x + 14}{4} && \text{denklem} \\ 2(x + 4) &= x + 14 && \text{1. adım: iki tarafı da } 4 \text{ ile çarpın} \\ 2x + 8 &= x + 14 && \text{2. adım: açın} \\ x &= 6 && \text{4. adım: iki taraftan da } x \text{ ve } 8 \text{ çıkarın} \end{aligned}
$$

Kontrol: $0.5 \cdot 10 = 5$ ve $\frac{20}{4} = 5$.
:::

::: remark rem:fra-skip (İhtiyacınız olmayan adımı atlayın)
Plan bir araç listesidir; her aracı kullanmanızı isteyen bir kural değildir. $3x + 4 = 19$ denkleminde giderilecek, açılacak ya da toplanacak bir şey yoktur. Bu yüzden 4. adımdan başlarsınız. $4(x + 1) = 20$ denkleminde önce bölmek daha hızlıdır. Bazen bütün harfler 4. adımda yok olur. O zaman denklem her sayı için doğru olur ya da hiçbir sayı için doğru olmaz. Bölüm 12 bu denklemleri inceler; [[identity>|özdeşlikler]] de bunların arasındadır.
:::

::: check chk:fra-plan
1. $\frac{2(x - 1)}{3} = \frac{x + 4}{2}$ denklemini planla çözün. Her adımı adlandırın.
2. $3x + 4 = 19$ için planın hangi adımlarına ihtiyacınız var?
3. $0.2(x - 5) = \frac{x}{10}$ denklemini çözün.
:::
