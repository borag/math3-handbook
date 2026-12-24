---
title: Birimleri değiştirmek
source: content/S4-big-numbers/10-kilograms-litres-kilometres/04-kgl-change.md
source_hash: "f10acbdf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bağı aynı olan üç birim çifti biliyorsunuz: 1 km, 1000 m'dir; 1 kg, 1000 g'dır; 1 L de 1000 mL'dir. Bu yüzden tek bir kural üçünde de işe yarar. @fig:kgl-ladder bu çiftleri ve 10 sayısıyla bir çift daha gösteriyor: cm ve mm.

::: figure fig:kgl-ladder {fig=s4-kgl-ladder width=1}
Dört birim çifti. Büyük birimden küçük birime geçerken çarpın: km ve m, kg ve g, L ve mL için 1000 ile, cm ve mm için 10 ile. Küçük birimden büyük birime dönerken aynı sayıya bölün.
:::

## Büyükten küçüğe, küçükten büyüğe

Büyük bir birim birçok küçük birim içerir. Bu yüzden küçük birime geçtiğinizde daha çok birim elde edersiniz ve sayı büyür. Büyük birime geçtiğinizde daha az birim elde edersiniz ve sayı küçülür.

::: proposition prop:kgl-thousand (Binle çevirme)
Her $n$ doğal sayısı için: $n$ km, $n \times 1000$ m'dir; $n$ kg, $n \times 1000$ g'dır; $n$ L de $n \times 1000$ mL'dir. Ters yönde, metre, gram ya da mililitre cinsinden verilen ve 000 ile biten bir ölçü, o sayının $1000$'e bölümü kadar kilometre, kilogram ya da litredir.
:::

::: proof (Neden işe yarar)
Her kilometre 1000 m'lik bir gruptur. Bu yüzden $n$ km, 1000 m'lik $n$ gruptur, yani $n \times 1000$ m eder. Bölüm 4'te $\times 1000$ işleminin her rakamı üç basamak sola kaydırdığını gördünüz, bu yüzden 7 km, 7000 m'dir. Ters yönde, 7000 m, 1000 m'lik 7 gruptur, çünkü $7 \times 1000 = 7000$. Yani 7000 m, $7000 \div 1000 = 7$ km'dir. 1000'lik aynı gruplar, @fig:kgl-ladder içindeki oklarda görüldüğü gibi gram ve mililitre için de işler.
:::

::: example ex:kgl-change-four (Dört çevirme)
Her ölçüyü çevirin. (a) 6 kg'ı grama. (b) 9000 mL'yi litreye. (c) 40 km'yi metreye. (d) $12\,000$ g'ı kilograma.

*Cevap.* (a) Gram küçük birimdir, bu yüzden çarpın: $6 \times 1000 = 6000$ g. (b) Litre büyük birimdir, bu yüzden bölün: $9000 \div 1000 = 9$ L. (c) $40 \times 1000 = 40\,000$ m. (d) $12\,000 \div 1000 = 12$ kg.
:::

## Bir ölçüde iki birim

Her uzaklık tam kilometre olmaz. Eren'in evinden göle yürüyüş 2 km 350 m'dir. Bunu, S2'de 1 m 50 cm yazdığınız gibi iki birimle 2 km 350 m diye yazarız. Kaç metre eder? @fig:kgl-mixed içindeki resme bakın.

::: figure fig:kgl-mixed {fig=s4-kgl-mixed width=1}
2 km 350 m için iki resim. (a) 1000 m, 1000 m ve 350 m'lik parçalara ayrılmış 2350 m'lik bir şerit. (b) 2350 sayısının rakamları bir basamak tablosunda: binler basamağındaki rakam kilometreleri, son üç rakam metreleri sayar.
:::

2 km, $2 \times 1000 = 2000$ m'dir. 350 m ekleyin: $2000 + 350 = 2350$. Yani 2 km 350 m, 2350 m'dir. @fig:kgl-mixed (b) içindeki tabloda 2, binler basamağında durur ve 350 yüzler, onlar ve birler basamaklarını doldurur.

Tablo ters yönde de işe yarar. 4075 g'ı kilogram ve gram olarak yazmak için binler basamağındaki rakama bakın. Bu rakam 4'tür, yani 4 kg var. Diğer üç rakam 075'tir, yani 75 g daha var. Bu yüzden 4075 g, 4 kg 75 g'dır.

::: proposition prop:kgl-split (Binlerden ayırma)
Metre, gram ya da mililitre cinsinden bir ölçü iki parçaya ayrılır. Binler basamağından sola doğru olan rakamlar kilometreleri, kilogramları ya da litreleri sayar. Son üç rakam, geriye kalan metreleri, gramları ya da mililitreleri sayar ve bu 1000'den küçük bir sayıdır.
:::

::: proof (Neden işe yarar)
$5260$ m'yi alın. Binler basamağındaki rakamı 5'tir, yani içinde 5 bin vardır; bu $5 \times 1000 = 5000$ m, yani 5 km eder. Son üç rakam 260'ı verir, yani 260 m kalır ve $5000 + 260 = 5260$. Kalan parça her zaman 1000'den küçüktür, çünkü üç rakam en çok 999 yapar.
:::

::: example ex:kgl-split (İki yönde)
(a) 3 L 400 mL'yi mililitre olarak yazın. (b) 6090 m'yi kilometre ve metre olarak yazın. (c) 1 kg 5 g'ı gram olarak yazın.

*Cevap.* (a) $3 \times 1000 + 400 = 3400$ mL. (b) Binler basamağındaki rakam 6, son üç rakam 090'dır, yani 6090 m, 6 km 90 m'dir. (c) $1000 + 5 = 1005$ g.
:::

::: pitfall pit:kgl-three-places (Küçük birim üç basamak ister)
Eren 2 km 35 m'yi 235 m diye yazıyor. Ama 235 m, 1 km'den azdır. 2 km, 2000 m'dir, yani 2 km 35 m, $2000 + 35 = 2035$ m'dir. Tabloda 35 m üç basamağı doldurmalıdır, 035; yani yüzler basamağında bir 0 vardır. Cevabı kontrol edin: 2 km içeren bir ölçünün binler basamağında 2 olmalıdır.
:::

## Hangisi daha fazla?

İki ölçüyü karşılaştırmak için, S2'deki gibi önce onları aynı birime çevirin. 3 km mi daha uzun, 2900 m mi? 3 km, 3000 m'dir ve 3000, 2900'den büyüktür. Yani 3 km, 100 m daha uzundur.

::: example ex:kgl-order (Sıralama)
Bu kütleleri en hafiften en ağıra doğru sıralayın: 1 kg 50 g, 1500 g, 1 kg, 950 g.

*Cevap.* Hepsini grama çevirin: 1 kg 50 g, 1050 g'dır; 1500 g aynı kalır; 1 kg, 1000 g'dır; 950 g aynı kalır. Sıra: 950 g, 1 kg, 1 kg 50 g, 1500 g.
:::

::: check chk:kgl-change
1. 5 km 600 m'yi metre olarak, 7300 mL'yi de litre ve mililitre olarak yazın.
2. 8 kg 8 g'ı gram olarak yazın.
3. Hangisi daha fazla: 2 L mi, 1999 mL mi? Ne kadar fazla?
:::
