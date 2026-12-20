---
title: Para ve yüzde
source: content/S11-expressions-and-equations/09-word-problems/05-money-and-percent.md
source_hash: "0766bee1"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Fiyatlar, indirimler ve para biriktirme birçok sözel probleme konu olur. Sayılarda çoğu zaman ondalık sayılar ya da yüzdeler bulunur, bu yüzden Bölüm 8'deki denklemler devreye girer.

## Ondalık sayılar içeren fiyatlar

::: example ex:wor-notebooks (Defterler ve bir kalem)
Aynı fiyatlı 3 defter ve 1.60 avroluk bir kalem alıyorsunuz. 9.40 avro ödüyorsunuz. Bir defter kaç avrodur?

Adım 1. Bir defterin avro cinsinden fiyatına $n$ deyin.

Adım 2. Model $3n + 1.60 = 9.40$ denklemidir.

Adım 3. 1.60 çıkarın: $3n = 7.80$. 3'e bölün: $n = 2.60$.

Adım 4. Bir defter 2.60 avrodur. Kontrol: $3 \cdot 2.60 + 1.60 = 7.80 + 1.60 = 9.40$.
:::

Ondalık sayılarla çalışmak istemiyorsanız sent cinsinden hesaplayın. O zaman model $3m + 160 = 940$ olur. Burada $m$, sent cinsinden fiyattır ve $m = 260$ olur. Bu, [[clearing-fractions|paydalardan kurtulma]] ile aynı fikirdir: iki tarafı da 100 ile çarparsınız.

## İndirimler

Bir indirimde ceketin fiyatı öncekinden yüzde 20 daha azdır. İndirimli fiyat 48 avrodur. Tam fiyat neydi? @fig:wor-discount tam fiyatı her biri yüzde 20 olan 5 eşit parçaya ayırır.

::: figure fig:wor-discount {fig=s11-wor-discount width=0.8}
Tam fiyat $p$ yüzde 100'dür ve her biri yüzde 20 olan 5 parçaya ayrılmıştır. İndirim bir parçayı götürür, kalan 4 parça 48 avroluk indirimli fiyatı verir. Böylece bir parça 12 avrodur.
:::

::: example ex:wor-discount (İndirimli fiyattan tam fiyat)
Adım 1. Avro cinsinden tam fiyata $p$ deyin.

Adım 2. İndirimli fiyat, tam fiyatın yüzde 80'idir, bu yüzden $0.8p = 48$ olur.

Adım 3. 0.8'e bölün: $p = \frac{48}{0.8} = 60$.

Adım 4. Tam fiyat 60 avroydu. Kontrol: 60'ın yüzde 20'si 12'dir ve $60 - 12 = 48$.
:::

Modeli $\frac{48}{p} = \frac{80}{100}$ orantısıyla da yazabilirsiniz. [[cross-multiplication|İçler dışlar çarpımı]] $80p = 4800$ verir, böylece yine $p = 60$ olur. Şeritler de aynı sonucu verir: 4 parça 48'dir, bu yüzden bir parça 12 ve 5 parça 60'tır.

$p - 20 = 48$ denklemi indirimin modeli değildir. Bu denklemde fiyattan yüzde 20 değil, 20 avro düşülür. Çözümü olan $p = 68$ kontrolden geçemez, çünkü 68'in yüzde 20'si 13.60'tır ve $68 - 13.60 = 54.40$ olur.

::: pitfall pit:wor-percent-base (Hangi miktarın yüzdesi?)
Bazı öğrenciler 48'in yüzde 20'sini indirimli fiyata ekler: $48 + 9.60 = 57.60$. Bu yanlıştır, çünkü indirim, indirimli fiyatın değil, tam fiyatın yüzde 20'sidir. 57.60 sayısını hikâyeyle kontrol edin: 57.60 sayısının yüzde 20'si 11.52 olur ve $57.60 - 11.52 = 46.08$ eder, 48 değil. Her zaman şunu sorun: hangi miktarın yüzdesi?
:::

Fiyat artışı da aynı şekilde işler. Yüzde 10'luk bir artıştan sonra bir bilet 33 avro olur. Eski fiyat $p$ ise yeni fiyat bunun yüzde 110'udur. Bu yüzden $1.1p = 33$ ve $p = 30$ olur. Eski fiyat 30 avroydu.

## Para biriktirme

Ana'nın 40 avrosu var ve her hafta 6 avro biriktiriyor. Ben'in 70 avrosu var ve her hafta 4 avro harcıyor. Kaç hafta sonra paraları eşit olur? @fig:wor-savings ilk haftalar için bir değer tablosu gösteriyor.

::: figure fig:wor-savings {fig=s11-wor-savings width=0.8}
0'dan 6'ya kadar olan haftalarda Ana'nın ve Ben'in parası. İki satırın değeri yalnızca 3. haftada aynıdır; bu haftada ikisinin de 58 avrosu vardır.
:::

::: example ex:wor-savings (Ana ve Ben'in birikimleri)
Adım 1. Hafta sayısına $w$ deyin.

Adım 2. $w$ hafta sonra Ana'nın $40 + 6w$ avrosu, Ben'in $70 - 4w$ avrosu olur. Model $40 + 6w = 70 - 4w$ denklemidir.

Adım 3. İki tarafa da $4w$ ekleyin: $40 + 10w = 70$. 40 çıkarın: $10w = 30$. 10'a bölün: $w = 3$.

Adım 4. 3 hafta sonra paraları eşit olur. Kontrol: $40 + 18 = 58$ ve $70 - 12 = 58$.
:::

[[table-of-values|Değer tablosu]] haftayı deneyerek bulur. Denklem ise cevap tablonun çok dışında kaldığında ya da doğal sayı olmadığında da haftayı hemen bulur.

::: check chk:wor-money
1. Bir oyunun fiyatı yüzde 25 indirimden sonra 30 avro oluyor. Tam fiyatı neydi?
2. Bir fiyat yüzde 20 artarak 54 avro oluyor. Eski fiyat neydi?
3. Lea'nın 25 avrosu var ve her hafta 5 avro biriktiriyor. Max'ın 60 avrosu var ve her hafta 2 avro harcıyor. Kaç hafta sonra paraları eşit olur?
:::
