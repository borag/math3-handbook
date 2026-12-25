---
title: İki adımlı denklemler
source: content/S11-expressions-and-equations/06-undo-it/02-two-step-equations.md
source_hash: "2661d5cf"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

$3x + 5 = 20$ denkleminde $x$'e iki adım uygulanmıştır. Önce $x$ 3 ile çarpılmış, sonra 5 eklenmiştir. Sonuç 20'dir. @fig:und-machine bu iki adımı makinelerle gösterir. Üst satır ileri doğru çalışır. Alt satır 20'den $x$'e doğru geri çalışır.

::: figure fig:und-machine {fig=s11-und-machine width=0.6}
(a) İleri doğru: $x$ önce “3 ile çarp”, sonra “5 ekle” makinesinden geçer; sonuç 20'dir. (b) Geri doğru: 20 önce “5 çıkar”, sonra “3'e böl” makinesinden geçer; sonuç 5'tir. (c) Aynı işlemin tek satır olarak gösterimi.
:::

Geri dönmek için önce son adımın ters işlemini yaparsınız. Ayakkabıları ve çorapları düşünün. Sabah önce çorapları, sonra ayakkabıları giyersiniz. Akşam önce ayakkabıları, sonra çorapları çıkarırsınız. Denklem de aynı şekilde işler: önce, en son yapılan adımın ters işlemini yaparsınız.

::: algorithm alg:und-two-step (İki adımlı bir denklemi çözün)
1. Bilinmeyene yapılan adımları sıralarıyla bulun. İşlem önceliğini kullanın.
2. Son adımdan başlayın: onun ters işlemini iki tarafa da uygulayın.
3. Ondan önceki adımın ters işlemini de aynı şekilde uygulayın.
4. Cevabı ilk denklemde kontrol edin.
:::

Algoritmanın her adımı iki tarafa da aynı sayıyı ekler ya da iki tarafı da 0'dan farklı aynı sayıyla çarpar. @thm:bal-moves uyarınca her adım çözüm kümesini korur. Böylece son satır olan $x = 5$, ilk denklemle aynı çözüme sahiptir.

::: example ex:und-two-step (3x + 5 = 20 denklemini çözün)
İleri doğru adımlar “3 ile çarp”, ardından “5 ekle” şeklindedir. Önce “5 ekle” adımının ters işlemini yapın.

$$
\begin{aligned} 3x + 5 &= 20 && \text{denklem} \\ 3x &= 15 && \text{her iki taraftan 5 çıkarın} \\ x &= 5 && \text{her iki tarafı 3'e bölün} \end{aligned}
$$

Kontrol: $3 \cdot 5 + 5 = 15 + 5 = 20$.
:::

Şerit modeli aynı iki adımı gösterir. @fig:und-bar-two içinde üç eşit parça ve 5'lik bir parça 20 eder. 5'i çıkarınca üç parça 15 eder. 15'i üç eşit parçaya ayırınca her parça 5 olur.

::: figure fig:und-bar-two {fig=s11-und-bar-two width=0.55}
(a) Üç $x$ parçası ve bir $5$ parçası $20$ eder. (b) $5$ olmadan üç parça $15$ eder. (c) $15$'in üç eşit parçasından biri $5$'tir.
:::

::: example ex:und-two-step-minus (2x - 7 = 15 denklemini çözün)
İleri doğru adımlar “2 ile çarp”, ardından “7 çıkar” şeklindedir. Önce “7 çıkar” adımının ters işlemini yapın.

$$
\begin{aligned} 2x - 7 &= 15 && \text{denklem} \\ 2x &= 22 && \text{her iki tarafa 7 ekleyin} \\ x &= 11 && \text{her iki tarafı 2'ye bölün} \end{aligned}
$$

Kontrol: $2 \cdot 11 - 7 = 22 - 7 = 15$.
:::

::: example ex:und-two-step-divide (x/4 + 3 = 8 denklemini çözün)
İleri doğru adımlar “4'e böl”, ardından “3 ekle” şeklindedir. Önce “3 ekle” adımının ters işlemini yapın.

$$
\begin{aligned} \frac{x}{4} + 3 &= 8 && \text{denklem} \\ \frac{x}{4} &= 5 && \text{her iki taraftan 3 çıkarın} \\ x &= 20 && \text{her iki tarafı 4 ile çarpın} \end{aligned}
$$

Kontrol: $20 \div 4 + 3 = 5 + 3 = 8$.
:::

## Parantezler sırayı değiştirir

Parantezler hangi adımın önce geldiğini söyler. $\frac{x + 3}{2} = 9$ denkleminde kesir çizgisi, $x + 3$ çevresindeki bir parantez gibi işlev görür. Bu yüzden ileri doğru adımlar önce “3 ekle”, sonra “2'ye böl” şeklindedir. Şimdi bölme son adımdır ve önce onun ters işlemini yaparsınız.

::: example ex:und-brackets ((x + 3)/2 = 9 denklemini çözün)
$$
\begin{aligned} \frac{x + 3}{2} &= 9 && \text{denklem} \\ x + 3 &= 18 && \text{her iki tarafı 2 ile çarpın} \\ x &= 15 && \text{her iki taraftan 3 çıkarın} \end{aligned}
$$

Kontrol: $(15 + 3) \div 2 = 18 \div 2 = 9$.
:::

::: example ex:und-not-two-step (İki adımlı olmayan bir denklem: iki tarafta da x)
$3x + 5 = x + 9$ denkleminde bilinmeyen iki tarafta da vardır. $x$'i bilinen bir sayıya götüren tek bir makine sırası yoktur. Bu yüzden bir sayıdan başlayıp ters işlemlerle adım adım $x$'e ulaşamazsınız. Bunu nasıl çözeceğinizi Bölüm 7 gösterir.
:::

::: pitfall pit:und-order (Ters işlemleri yanlış sırayla yapma)
Bazı öğrenciler $3x + 5 = 20$ denklemini çözerken önce 3'e böler: $20 \div 3 = \frac{20}{3}$, sonra $\frac{20}{3} - 5 = \frac{5}{3}$. Burada ilk adımın ters işlemi, son adımın ters işleminden önce yapılmıştır. @fig:und-order iki sırayı karşılaştırır. Kontrolden yalnızca doğru sıra geçer.
:::

::: figure fig:und-order {fig=s11-und-order width=0.75}
(a) Önce 5 çıkarın, sonra 3'e bölün: 5 cevabı kontrolde 20 verir. (b) Önce 3'e bölün, sonra 5 çıkarın: $\frac{5}{3}$ cevabı kontrolde 20 değil, 10 verir.
:::

::: check chk:und-two-step
1. $4x + 1 = 29$ denklemini çözün.
2. $5x - 12 = 23$ denklemini çözün.
3. $\frac{x}{3} - 2 = 4$ denklemini çözün.
4. $\frac{x - 6}{5} = 2$ denkleminde önce hangi adımın ters işlemini yaparsınız? Denklemi çözün.
:::
