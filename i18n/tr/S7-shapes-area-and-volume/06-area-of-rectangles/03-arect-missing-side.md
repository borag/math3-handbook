---
title: Eksik bir kenarı bulun
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/03-arect-missing-side.md
source_hash: "0c3d9119"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın sınıfı okul bahçesinde bir sebze tarhı planlıyor. Tarhın alanı $24\ \text{m}^2$ olmalı ve duvarın yanına sığması için 6 m uzunluğunda olmalı. Tarh ne kadar geniş olmalı? Bu kısımda tersten gideceksiniz: alandan ve bir kenardan öbür kenarı bulacaksınız.

## Alanı kenara bölün

@fig:arect-missing içindeki (a) resmine bakın. Uzunluk çarpı genişliğin alan olduğunu biliyoruz: $6 \times \text{genişlik} = 24$. Hangi sayı ile 6'nın çarpımı 24 eder? Bu sayı 4'tür, çünkü $6 \times 4 = 24$. Demek ki tarhın genişliği 4 m olmalı. Genişliği bir [[division|bölme]] işlemiyle bulduk: $24 \div 6 = 4$.

::: figure fig:arect-missing {fig=s7-arect-missing width=0.75}
(a) Uzunluğu 6 m ve alanı $24\ \text{m}^2$ olan bir dikdörtgen. (b) Alanı $49\ \text{cm}^2$ olan bir kare.
:::

::: proposition prop:arect-missing (Eksik bir kenar)
Bir dikdörtgenin alanını ve kenarlarından birini biliyorsanız öbür kenar şudur:
$$\text{genişlik} = \text{alan} \div \text{uzunluk}.$$
Alan ve uzunluk, metrekare ve metre gibi birbirine uygun birimlerle verilmelidir.
:::

::: proof (Neden işe yarar)
@prop:arect-area gereğince alan = uzunluk $\times$ genişlik. Bölme, çarpmanın ters işlemidir: genişliği uzunlukla çarpıp sonra uzunluğa bölersek genişliği geri buluruz. Yani alanın uzunluğa bölümü genişliktir.
:::

::: example ex:arect-decimal-side (Ondalık bir kenar)
Bir halının alanı $7.5\ \text{m}^2$ ve uzunluğu 3 m. Genişliği $7.5 \div 3 = 2.5$ m'dir. Kontrol edin: $3 \times 2.5 = 7.5$.
:::

::: example ex:arect-units-side (Önce birimleri dönüştürün)
Bir dikdörtgen kâğıdın alanı $600\ \text{cm}^2$ ve uzunluğu 0.3 m. Alan santimetrekare cinsinden verilmiş, bu yüzden uzunluğu santimetreye çevirin: 0.3 m = 30 cm. Genişlik $600 \div 30 = 20$ cm'dir.
:::

## Karenin kenarı

Şimdi @fig:arect-missing içindeki (b) resmine bakın. Karenin alanı $49\ \text{cm}^2$'dir. İki kenarı eşittir, bu yüzden kendisiyle çarpımı 49 eden bir sayı arıyoruz. Bazı sayıları deneyin: $6 \times 6 = 36$ çok küçük, $8 \times 8 = 64$ çok büyük. $7 \times 7 = 49$, yani her kenar 7 cm'dir.

1, 4, 9, 16, 25, 36, 49, 64, 81 ve 100 alanları, kenarları doğal sayı olan karelerden gelir. Bunları öğrenin: bir karenin kenarını hemen bulmanıza yardım ederler. Alanı $2.25\ \text{m}^2$ olan karenin kenarı 1.5 m'dir, çünkü $1.5 \times 1.5 = 2.25$.

## Birçok dikdörtgen, tek alan

Sebze tarhı, alanı aynı kalarak başka biçimlerde de olabilirdi. @fig:arect-area-24 içindeki resim, alanı $24\ \text{cm}^2$ olan ve kenarları tam santimetre olan bütün dikdörtgenleri gösteriyor. Onları bulmak için çarpımı 24 olan sayı çiftlerini sıralayın: 24 ile 1, 12 ile 2, 8 ile 3, 6 ile 4. Sonra liste durur, çünkü bir sonraki genişlik olan 5, 24'ü bölmez. Ondan sonra çiftler ters sırayla geri gelir.

::: figure fig:arect-area-24 {fig=s7-arect-area-24 width=0.95}
Kenarları tam santimetre olan ve alanı $24\ \text{cm}^2$ olan dört dikdörtgen.
:::

Bu dört dikdörtgenin alanı aynıdır ama biçimleri aynı değildir. 24'e 1'lik dikdörtgen uzun ve incedir. 6'ya 4'lük dikdörtgen kareye yakındır. Kısım 5'te bunların her birinin çevresinin uzunluğunu karşılaştıracaksınız.

::: check chk:arect-missing
1. Bir dikdörtgenin alanı $56\ \text{cm}^2$ ve uzunluğu 8 cm. Genişliğini bulun.
2. Bir karenin alanı $81\ \text{m}^2$'dir. Her kenarı kaç metredir?
3. Bir bahçe tarhının alanı $4.5\ \text{m}^2$ ve genişliği 1.5 m. Uzunluğu kaç metredir?
4. Kenarları tam santimetre olan ve alanı $36\ \text{cm}^2$ olan bütün dikdörtgenleri sıralayın. Hangisi karedir?
:::
