---
title: "Kuvvetleri karşılaştırmak"
source: content/S18-exponentials-and-logarithms/03-real-exponents/05-rexp-compare.md
source_hash: "8ae26ae8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2^{100}$ mü daha büyük, $3^{60}$ mı? $2^{\sqrt{3}}$ mü daha büyük, $3^{\sqrt{2}}$ mi? İkinci soruyu hesap makinesiyle cevaplayabiliriz ama çok büyük sayılarda makine hata verir. Bu bölümün kuralları her iki soruyu da hesap makinesi olmadan cevaplar. İki araç var: tabanları aynı olan kuvvetleri üslerine göre karşılaştırın, üsleri aynı olan kuvvetleri tabanlarına göre karşılaştırın.

## Taban aynı olduğunda

Taban aynı olduğunda gerçek üsler için sıralama kuralı karar verir: $b > 1$ için @prop:rexp-order-real, $0 < b < 1$ için Kısım 3.4'teki ters sıralama. Taban 1'den büyükse büyük üs kazanır, taban 1'den küçükse küçük üs kazanır.

::: example ex:rexp-same-base
(a) $2^{\sqrt{3}}$ mü, $2^{1.8}$ mi? $1.8^2 = 3.24 > 3$ olduğu için $\sqrt{3} < 1.8$ olur. Taban 2, 1'den büyüktür, bu yüzden $2^{\sqrt{3}} < 2^{1.8}$ olur.

(b) $0.9^{\pi}$ mü, $0.9^{3}$ mü? $\pi > 3$ ve taban 1'den küçük olduğu için $0.9^{\pi} < 0.9^{3}$ olur.
:::

## Üs aynı olduğunda

::: proposition prop:rexp-base-order (Büyük taban, büyük kuvvet)
$0 < a < c$ olsun ve $x$ bir gerçek sayı olsun. $x > 0$ ise $a^x < c^x$ olur. $x < 0$ ise $a^x > c^x$ olur.
:::

::: proof
$\frac{c}{a}$ sayısı 1'den büyüktür. Tabanların çarpımı kuralına göre $c^x = \left(\frac{c}{a}\right)^x a^x$ olur. $x > 0$ ise sıralama kuralına göre $\left(\frac{c}{a}\right)^x > \left(\frac{c}{a}\right)^0 = 1$ olur. $a^x > 0$ olduğu için $c^x > a^x$ bulunur. $x < 0$ ise aynı şekilde $\left(\frac{c}{a}\right)^x < 1$ olur, bu yüzden $c^x < a^x$ bulunur.
:::

@fig:rexp-cross içindeki resim, önermeyi $y = 2^x$ ve $y = 3^x$ grafikleri üzerinde gösterir. Grafikler $(0, 1)$ noktasında kesişir. Sağ tarafta büyük taban daha yüksek grafiği verir, sol tarafta daha alçak grafiği verir.

::: figure fig:rexp-cross {fig=s18-rexp-cross width=0.75}
$y = 2^x$ ve $y = 3^x$ grafikleri $(0, 1)$ noktasında kesişir. $x = 1.5$ için $3^x$ grafiği $2^x$ grafiğinin yukarısındadır. $x = -1.5$ için aşağısındadır.
:::

::: pitfall pit:rexp-larger-base (Büyük taban her zaman büyük kuvvet verir)
Eren şöyle diyor: “3, 2'den büyük olduğu için $3^{-2}$, $2^{-2}$'den büyüktür.” Oysa $3^{-2} = \frac{1}{9}$ ve $2^{-2} = \frac{1}{4}$. Üs negatif olduğunda büyük taban daha küçük kuvveti verir. Karşılaştırmadan önce üssün işaretine bakın.
:::

## Tabanları ya da üsleri eşitlemek

Ne tabanlar ne de üsler aynı olduğunda, üs kuralları çoğu zaman birini eşit yapabilir.

::: example ex:rexp-race
$2^{100}$ ile $3^{60}$ sayılarını karşılaştırın. İki üs de 20'nin katıdır:
$$2^{100} = \left(2^5\right)^{20} = 32^{20}, \qquad 3^{60} = \left(3^3\right)^{20} = 27^{20}.$$
$32 > 27$ ve 20 üssü pozitif olduğu için $2^{100} > 3^{60}$ olur. @fig:rexp-race iki çarpımı gösterir.
:::

::: figure fig:rexp-race {fig=s18-rexp-race width=1}
@ex:rexp-race örneğindeki yarış. $2^{100}$ sayısı 20 tane 32 çarpanının çarpımıdır, $3^{60}$ ise 20 tane 27 çarpanının çarpımıdır. Çarpan çarpan bakınca üst satır kazanır.
:::

::: example ex:rexp-roots-race
$2^{\sqrt{3}}$ ile $3^{\sqrt{2}}$ sayılarını karşılaştırın. İki sayının da $\sqrt{3}$ üslü kuvvetini alın. $\sqrt{3} > 0$ olduğu için @prop:rexp-base-order önermesine göre sıralama değişmez. Kuvvetin kuvveti kuralına göre şunu buluruz:
$$\left(2^{\sqrt{3}}\right)^{\sqrt{3}} = 2^3 = 8, \qquad \left(3^{\sqrt{2}}\right)^{\sqrt{3}} = 3^{\sqrt{6}}.$$
$6 > 4$ olduğu için $\sqrt{6} > 2$ olur, bu yüzden $3^{\sqrt{6}} > 3^2 = 9 > 8$ bulunur. Demek ki $3^{\sqrt{2}} > 2^{\sqrt{3}}$ olur. Hesap makinesi de aynı sonucu verir: $3^{\sqrt{2}} \approx 4.73$ ve $2^{\sqrt{3}} \approx 3.32$.
:::

Son adımda yararlı bir bilgi kullandık: $x > 0$ için $u, v > 0$ olmak üzere $u^x < v^x$ ise $u < v$ olur. Gerçekten de $u = v$ olsaydı kuvvetler eşit olurdu, $u > v$ olsaydı @prop:rexp-base-order gereği $u^x > v^x$ olurdu.

## Bir kuvveti tahmin etmek

Üssü kullanışsız olan bir kuvvet, üsleri basit olan iki kuvvetin arasında yer alır. Kuvvetlerini bildiğiniz üsleri kullanın, örneğin yarımları ve tam sayıları.

::: example ex:rexp-estimate
$5^{1.3}$ sayısını tahmin edin. $1 < 1.3 < 1.5$ olduğu için $5 < 5^{1.3} < 5^{1.5} = 5\sqrt{5} \approx 11.2$ bulunur. Daha yakın bir sınır için $1.3 > \frac{5}{4}$ ve $5^{5/4} = 5 \cdot \sqrt[4]{5} \approx 5 \cdot 1.495 \approx 7.48$ olur. Böylece $7.4 < 5^{1.3} < 11.2$ olur. Hesap makinesi $5^{1.3} \approx 8.10$ verir.
:::

::: check chk:rexp-compare
1. $5^{30}$ ile $2^{70}$ sayılarını ikisini de 10 üssüyle yazarak karşılaştırın.
2. $0.5^{-\sqrt{2}}$ mi daha büyük, $0.5^{-1.5}$ mi?
3. $2^{\sqrt{2}}$ ile $\sqrt{2}^{\,2}$ sayılarını karşılaştırın.
4. $3^{\sqrt{5}}$ sayısının 9 ile 27 arasında olduğunu gösterin.
:::
