---
title: Harflerle ispatlar
source: content/S11-expressions-and-equations/04-same-expressions/04-proofs-with-letters.md
source_hash: "94324e11"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

İki öğrenci, yan yana duran $n$ karedeki kibritleri sayıyor. Sara her kare için 4 kibrit sayar, bu da $4n$ verir. Sonra her paylaşılan kenarın iki kez sayıldığını fark eder. $n - 1$ paylaşılan kenar vardır, bu yüzden bunları bir kez çıkarır ve $4n - (n - 1)$ elde eder. Tom sol kenar için 1 kibrit ve her kare için 3 kibrit daha sayar, bu da $3n + 1$ verir. @fig:sam-shared, $n = 4$ durumunu gösteriyor.

::: figure fig:sam-shared {fig=s11-sam-shared width=0.45}
Yan yana 4 kare. $4 \cdot 4$ sayımı her paylaşılan kibriti iki kez sayar. Paylaşılan $4 - 1 = 3$ kibrit bir kez çıkarılınca 13 elde edilir; bu, sıradaki kibritlerin sayısıdır.
:::

İki sayım da $n = 4$ için 13 verir. Bu iki ifade denk midir? İkisi de birinci dereceden ifadedir, bu yüzden iki değer testi işe yarar. Harflerle yapılan bir ispat ise birinci dereceden olsun ya da olmasın her ifade için geçerlidir, bu yüzden burada onu kullanırız.

## Eşit ifadeler zinciri

Bir ifadeden başlarız ve onu adım adım değiştiririz. Her adım sayıların bir özelliğini kullanır, bu yüzden her yeni ifade bir öncekine denktir. Böylece son ifade ilk ifadeye denk olur.

$$
\begin{aligned} 4n - (n - 1) &= 4n - n + 1 && \text{parantezin önündeki eksi her iki işareti de değiştirir} \\ &= 3n + 1 && \text{benzer terimleri toplama} \end{aligned}
$$

Demek ki $4n - (n - 1)$ ve $3n + 1$ denktir ve Sara ile Tom her sıra için aynı kibrit sayısını bulur.

::: example ex:sam-chain (İki adımlı bir ispat)
$3(x + 2) + 2(x - 1)$ ifadesinin $5x + 4$ ifadesine denk olduğunu ispatlayın.

Adım 1. Dağılma özelliğini kullanarak iki parantezi de [[expand|açın]]: $3x + 6 + 2x - 2$.

Adım 2. [[like-terms|Benzer terimleri]] toplayın: $3x + 2x = 5x$ ve $6 - 2 = 4$. Böylece $5x + 4$ elde edilir.

@fig:sam-chain, zinciri iki sayıyla kontrol ediyor. Zincirin her satırı, olması gerektiği gibi, aynı değere sahiptir.
:::

::: figure fig:sam-chain {fig=s11-sam-chain width=0.65}
Zincirin her satırı, adımı ve $x = 5$ ile $x = -1$ için değerleriyle birlikte. Boyalı her sütundaki değerler eşittir.
:::

Değerlerle yapılan bir kontrol zinciri ispatlamaz ama zincirdeki hataların çoğunu bulur. Bir zincirin iki satırı tek bir sayı için bile farklı değerler alıyorsa bir adım yanlıştır.

## Bir toplamın karesi

Artık $(a + b)^2$ için doğru kuralı bulabiliriz.

::: proposition prop:sam-square-of-sum (Bir toplamın karesi)
Bütün $a$ ve $b$ sayıları için, $(a + b)^2 = a^2 + 2ab + b^2$.
:::

::: proof
$(a + b)^2$, $(a + b)(a + b)$ demektir. İlk parantez için dağılma özelliğini kullanalım: $(a + b)(a + b) = a(a + b) + b(a + b)$. Her parça için yeniden kullanalım: $a(a + b) = a^2 + ab$ ve $b(a + b) = ba + b^2$. $ba = ab$ olduğundan toplam $a^2 + ab + ab + b^2$ olur. $ab + ab = 2ab$ benzer terimlerini toplarız ve $a^2 + 2ab + b^2$ elde ederiz. Her adım bütün sayılar için geçerlidir, bu yüzden sonuç da bütün sayılar için geçerlidir.
:::

::: lean prop:sam-square-of-sum
:::

@fig:sam-area-letters, ispatı $a$ ve $b$ uzunlukları için gösteriyor. Bu, @fig:sam-square-sum şeklinin sayılar yerine harfler kullanılan biçimidir.

::: figure fig:sam-area-letters {fig=s11-sam-area-letters width=0.4}
Kenarı $a + b$ olan bir karenin alan modeli. Dört parçası vardır: $a^2$, iki $ab$ dikdörtgeni ve $b^2$.
:::

Bölüm 1'deki oyun da bir zincirdir. $n$ tutun, iki katını alın, 6 ekleyin, 2'ye bölün ve $n$'yi çıkarın. Harflerle bu, $\frac{2n + 6}{2} - n$ olur. $2n + 6$ ifadesini 2'ye bölmek $n + 3$ verir ve $n + 3 - n = 3$ olur. Demek ki ifade, her $n$ sayısı için $3$'e denktir.

::: pitfall pit:sam-minus-bracket (Parantezin önünde eksi)
Bir öğrenci $4n - (n - 1) = 4n - n - 1 = 3n - 1$ yazar. $n = 1$ için kontrol edin: ilk ifade $4 - 0 = 4$ eder ama $3n - 1$ ifadesi $2$ eder. Parantezin önündeki eksi işareti, $n - 1$ ifadesinin tamamını çıkarır. $-1$ çıkarmak $1$ eklemekle aynıdır, bu yüzden doğru satır $4n - n + 1$ olur.
:::

Bilgisayarlar bu tür ispatları kontrol edebilir. Lean ispat asistanında Mathlib kütüphanesi, $(a + b)^2 = a^2 + 2ab + b^2$ gibi bir denkliği sayıların özelliklerini kullanarak ispatlayan `ring` adlı bir komut içerir [@mathlib2026].

::: check chk:sam-proofs
1. $2(x + 4) + 3x$ ifadesinin $5x + 8$ ifadesine denk olduğunu ispatlayın. Her adımı adlandırın.
2. $(x + 1)^2 = x^2 + 2x + 1$ olduğunu ispatlayın ve sonucunuzu $x = 3$ için kontrol edin.
3. Hatayı bulun: $10 - (x + 2) = 10 - x + 2 = 12 - x$.
:::
