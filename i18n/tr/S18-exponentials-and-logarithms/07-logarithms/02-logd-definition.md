---
title: "Logaritma: adı olan bir üs"
source: content/S18-exponentials-and-logarithms/07-logarithms/02-logd-definition.md
source_hash: "0307944c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2^x = 10$ eşitliğini sağlayan $x$ sayısı vardır ve tektir; @thm:logd-exists teoremi bunu gösterir. Bu sayıyı kökler ve kesirlerle yazamayız, bu yüzden ona bir ad vereceğiz. Adı, 10'un 2 tabanına göre logaritmasıdır.

## Tanım

::: definition def:logd-log (Logaritma)
$b > 0$ ve $b \ne 1$ olsun, $y > 0$ olsun. $y$'nin $b$ tabanına göre **logaritma**sı, $b^x = y$ eşitliğini sağlayan tek gerçek sayı $x$'tir. Bunu $\log_b y$ diye yazarız. Yani şu iki eşitlik aynı şeyi söyler:
$$\log_b y = x \quad \text{ile} \quad b^x = y.$$
:::

$b$ sayısı, kuvvetin tabanı olduğu gibi aynı zamanda **logaritmanın tabanı**dır. Logaritmanın kendisi bir üstür: $\log_b y$, $b$'yi $y$ yapan üstür. $\log_2 10$ ifadesini “10'un 2 tabanına göre logaritması” ya da “logaritma 2 tabanında 10” diye okuyun.

@fig:logd-scales tanımı iki ölçek olarak gösteriyor. Üst ölçekte $2^x$ kuvvetleri durur. Alt ölçekte bunların üsleri durur. 2 tabanına göre logaritma, üst ölçekteki bir sayıyı okur ve onun altındaki sayıyı verir.

::: figure fig:logd-scales {fig=s18-logd-scales width=1}
İki ölçek. Üst ölçek $\frac{1}{4}, \frac{1}{2}, 1, 2, 4, 8, 16$ kuvvetlerini, alt ölçek de bunların üslerini, yani $-2, -1, 0, 1, 2, 3, 4$ sayılarını gösterir. 2 tabanına göre logaritma aşağı iner: $\log_2 8 = 3$ ve $\log_2 \frac{1}{4} = -2$. 10 sayısının tam altında $\log_2 10 \approx 3.32$ değeri bulunur.
:::

::: example ex:logd-compute
Her logaritmayı hesaplayın. Her durumda sayıyı tabanın bir kuvveti olarak yazın.

(a) $\log_2 32 = 5$, çünkü $2^5 = 32$.

(b) $\log_3 \frac{1}{9} = -2$, çünkü $3^{-2} = \frac{1}{9}$.

(c) $\log_{10} 0.001 = -3$, çünkü $10^{-3} = 0.001$.

(d) $\log_4 8 = \frac{3}{2}$, çünkü $4^{3/2} = \left(\sqrt{4}\right)^3 = 8$.

(e) $\log_{1/2} 8 = -3$, çünkü $\left(\frac{1}{2}\right)^{-3} = 2^3 = 8$.

(f) $\log_5 \sqrt{5} = \frac{1}{2}$, çünkü $5^{1/2} = \sqrt{5}$.
:::

Logaritma, bir kuvvet hakkındaki cümleyi bir üs hakkındaki cümleye çevirir: $2^5 = 32$ ile $\log_2 32 = 5$ aynı şeyi söyler. $b^0 = 1$ ve $b^1 = b$ olduğundan her taban için $\log_b 1 = 0$ ve $\log_b b = 1$ olur.

## Üs alma ile logaritma birbirinin tersidir: iki kural

Tanım, hemen iki kural verir. Bu kurallar, üstel fonksiyon ile logaritma fonksiyonunun birbirinin tersi olduğunu söyler.

::: proposition prop:logd-cancel (Üstel fonksiyon ile logaritma fonksiyonu birbirinin tersidir)
$b > 0$ ve $b \ne 1$ olsun.

(a) Her $y > 0$ için $b^{\log_b y} = y$.

(b) Her gerçek sayı $x$ için $\log_b b^x = x$.
:::

::: proof
(a) @def:logd-log gereğince $\log_b y$, $b$ tabanlı kuvveti $y$ olan sayıdır. Yani $b^{\log_b y} = y$.

(b) $b^x$ sayısı pozitiftir, bu yüzden logaritması vardır. @def:logd-log gereğince $\log_b b^x$, $b^t = b^x$ eşitliğini sağlayan tek $t$ üssüdür. $t = x$ sayısı bu özelliğe sahiptir ve @thm:logd-exists gereğince böyle tek bir sayı vardır. Yani $\log_b b^x = x$.
:::

@fig:logd-machines iki kuralı arka arkaya iki makine olarak gösteriyor. İlk makine, $b$'nin üssüne girdiyi yazar: $x$ girerse $b^x$ çıkar. İkincisi $b$ tabanına göre logaritma alır. İkisi birlikte, hangi sırayla olursa olsun, girdiyi geri verir.

::: figure fig:logd-machines {fig=s18-logd-machines width=1}
Üstel fonksiyon ile logaritma fonksiyonu birbirinin tersidir. (a) 3 girdisi “2 üzeri” makinesine girer ve 8 çıkar. “$\log_2$” makinesi 8'i yeniden 3'e çevirir. (b) Öbür sırayla, 10 sayısı $\log_2 10 \approx 3.32$ olur ve $2^{3.32\ldots}$ yine 10'dur.
:::

::: example ex:logd-cancel
(a) (a) maddesine göre $5^{\log_5 7} = 7$ olur.

(b) (b) maddesine göre $\log_3 3^{\sqrt{2}} = \sqrt{2}$ olur.

(c) $\log_2 \sqrt[5]{2} = \log_2 2^{1/5} = \frac{1}{5}$.

(d) $\log_{10} 10^{2.5} = 2.5$. Burada $10^{2.5} = 316.2\ldots$ olduğundan $\log_{10} 316.2 \approx 2.5$.
:::

## Logaritmalar ve denklemler

Tanımla, $y > 0$ olan her $b^x = y$ denklemini tek satırda çözebiliriz: $x = \log_b y$. Baştaki sorunun cevabı $x = \log_2 10 = 3.3219\ldots$ sayısıdır.

::: example ex:logd-solve
(a) $2^x = 10$ denklemini çözün. Çözüm $x = \log_2 10$'dur.

(b) $\log_3 x = 4$ denklemini çözün. Tanıma göre $x = 3^4 = 81$.

(c) $x > 0$ ve $x \ne 1$ olan bir taban için $\log_x 49 = 2$ denklemini çözün. Tanıma göre $x^2 = 49$. Taban pozitif olmalıdır, bu yüzden $x = 7$.

(d) $\log_2 (x - 1) = 3$ denklemini çözün. Tanıma göre $x - 1 = 2^3 = 8$, yani $x = 9$. Kontrol edin: $\log_2 8 = 3$.
:::

::: pitfall pit:logd-divide
Bir öğrenci şöyle yazar: “$\log_2 8 = 4$, çünkü $8 \div 2 = 4$.” Bu, logaritmayı bir bölme olarak okumaktır. Oysa logaritma, 8 etmek için kaç tane 2 çarpanı gerektiğini sorar ve $2 \cdot 2 \cdot 2 = 8$'dir. Yani $\log_2 8 = 3$. Aynı biçimde $\log_3 81 = 4$'tür, 27 değil.
:::

::: pitfall pit:logd-no-log
Bir öğrenci şöyle yazar: “$\log_2 0 = 0$ ve $\log_2 (-8) = -3$.” İki sayı da yoktur. 2'nin hiçbir kuvveti 0 değildir ve 2'nin hiçbir kuvveti negatif değildir (@thm:logd-exists). $\log_b y$ logaritması yalnızca $y > 0$ için vardır. Ama bir logaritmanın kendisi, $\log_2 \frac{1}{8} = -3$ örneğindeki gibi, negatif olabilir.
:::

::: check chk:logd-definition
1. $\log_7 49$, $\log_2 \frac{1}{16}$, $\log_{10} 1$ ve $\log_{27} 3$ değerlerini hesaplayın.
2. $6^3 = 216$ eşitliğini logaritma biçiminde, $\log_4 2 = \frac{1}{2}$ eşitliğini kuvvet biçiminde yazın.
3. $7^{\log_7 12}$ ve $\log_6 6^{-4}$ ifadelerini sadeleştirin.
4. $\log_5 x = -1$ ve $\log_x 16 = 4$ denklemlerini çözün.
:::
