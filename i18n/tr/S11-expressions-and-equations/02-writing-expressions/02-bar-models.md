---
title: Şerit modelleri
source: content/S11-expressions-and-equations/02-writing-expressions/02-bar-models.md
source_hash: "3bdcec40"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Ayşe'nin bir miktar bilyesi var. Eren'in bilye sayısı Ayşe'ninkinin üç katı, Cara'nın bilye sayısı ise Ayşe'ninkinden 5 fazla. Üç arkadaşın toplam kaç bilyesi var? Ayşe'nin bilye sayısına $n$ deyin. Sonra @fig:wri-bar-parts içindeki gibi her sayıyı bir şerit olarak çizebilirsiniz.

::: figure fig:wri-bar-parts {fig=s11-wri-bar-parts width=0.7}
Ayşe'nin $n$, Eren'in $3n$, Cara'nın $n + 5$ bilyesi var. Eren'in şeridi, Ayşe'nin şeridinin üç kopyasıdır. Cara'nın şeridi, Ayşe'nin şeridi ve uzunluğu 5 olan bir parçadan oluşur. Şeritler birlikte $n$'nin beş kopyasını ve 5 uzunluğundaki parçayı içerir.
:::

Resimdeki parçaları sayın. Uzunluğu $n$ olan beş şerit ve uzunluğu 5 olan bir parça var. Böylece arkadaşların toplam $5n + 5$ bilyesi vardır. Ayşe'nin 6 bilyesi varsa, toplam $5 \cdot 6 + 5 = 35$ bilyeleri olur. Bunu hikâyedeki sayılarla kontrol edin: $6 + 18 + 11 = 35$.

## Sayılar için şeritler

::: definition def:wri-bar-model (Şerit modeli) {lean="none: a school picture for numbers; Lean states the expressions that the picture gives"}
Bir **şerit modeli**, bir hikâyedeki her sayının uzun bir dikdörtgen, yani bir şerit olduğu resimdir. Daha büyük bir sayının şeridi daha uzundur ve eşit sayılara eşit şeritler verilir. Toplam, uç uca dizilmiş şeritlerden oluşan bir sıradır. Şerit modeline **şerit diyagramı** da denir.
:::

Bir şerit modelinde uzunlukların tam olması gerekmez. Önemli olan parçaların doğru olmasıdır: aynı şeridin kopyaları aynı görünmeli, daha büyük bir sayının şeridi daha uzun olmalıdır.

::: example ex:wri-bar-steps (Şerit modeli nasıl çizilir)
Leo'nun $n$ kartı var. Mia'nın Leo'dan 7 kartı eksik. Birlikte sahip oldukları kart sayısını yazın.

Adım 1. $n$ dediğiniz sayı için bir şerit çizin. Burada bu, Leo'nun şerididir.

Adım 2. Diğer her sayıyı ilk şeritten yola çıkarak çizin. Mia'nın şeridi, @fig:wri-bar-compare içindeki gibi, Leo'nun şeridinden 7'lik bir parça çıkarılmış hâlidir. Mia'nın $n - 7$ kartı vardır.

Adım 3. Şeritleri bir araya getirin ve ifadeyi okuyun. Birlikte $n + (n - 7)$ kartları vardır, bu da $2n - 7$ eder.

Adım 4. Bir sayıyla deneyin. Leo'nun 15 kartı varsa Mia'nın $15 - 7 = 8$ kartı olur ve birlikte $23$ kartları olur. İfade $2 \cdot 15 - 7 = 23$ verir.
:::

::: figure fig:wri-bar-compare {fig=s11-wri-bar-compare width=0.6}
Leo'nun $n$ kartı var. Mia'nın şeridi, Leo'nun şeridinden 7'lik bir parça çıkarılmış hâlidir, bu yüzden Mia'nın $n - 7$ kartı vardır. Kesikli parça, Mia'da olmayan kartları gösterir.
:::

## Mısır'dan bir problem

İnsanlar, harfleri kullanmaya başlamadan çok önce bilinmeyen sayılarla ilgili problemleri sözcüklerle yazıyordu. Bir Mısır tomarı olan Rhind papirüsünün 24. problemi şöyledir: “Bir miktar ile o miktarın dörtte biri toplanınca 15 ediyor. Miktar kaçtır?” [@oconnor2000c]. Bir şerit modeli, @fig:wri-rhind içindeki gibi bu sözcükleri bir resme dönüştürür.

::: figure fig:wri-rhind {fig=s11-wri-rhind width=0.6}
Rhind papirüsünün 24. problemi şerit modeli olarak. $x$ miktarı dört eşit parçadan oluşur ve $x$'in dörtte biri, aynı büyüklükte bir parça daha eder. Beş parça toplam $15$ eder.
:::

::: example ex:wri-rhind (Şeritle 24. problem)
Adım 1. İfade. Miktara $x$ deyin. Sözcükler $x + \frac{x}{4}$ ifadesini verir ve bu ifade 15'e eşittir.

Adım 2. Şerit. $x$ şeridini dört eşit parçaya bölün. $x$'in dörtte biri bir parça daha demektir. Böylece bütün sırada beş eşit parça olur.

Adım 3. Bir parça. Beş parça 15 ettiğine göre bir parça $15 \div 5 = 3$ olur.

Adım 4. Miktar. $x$ miktarı dört parçadır, yani $4 \cdot 3 = 12$. Kontrol: $12 + \frac{12}{4} = 12 + 3 = 15$.
:::

## Şeride uymayan bir hikâye

Öğle vakti sıcaklık $t$ derecedir. Gece 10 derece daha düşüktür. İfade $t - 10$ olur. $t = 4$ ise gece sıcaklığı $4 - 10 = -6$ derecedir. Bir şerit bunu gösteremez, çünkü $-6$ için bir şeridin uzunluğunun negatif olması gerekirdi. Şerit modelleri bilye, kart ve uzunluk gibi miktarlar için işe yarar. Sıfırın altındaki sayılar için @fig:wri-less-than içindeki gibi bir sayı doğrusu kullanın.

::: pitfall pit:wri-bar-copies (Bir sayının üç katı için şerit)
Bazı öğrenciler $3n$'yi herhangi bir uzunlukta tek bir uzun şerit olarak çizer. O zaman resim saymanıza yardımcı olamaz. $3n$'yi, @fig:wri-bar-parts içindeki Eren'in şeridi gibi, $n$ şeridinin yan yana üç kopyası olarak çizin. Aynı şekilde, $n - 7$ için bir şerit $n$ şeridinden daha kısa, $n + 5$ için bir şerit ise daha uzun olmalıdır.
:::

::: check chk:wri-bars
1. Sara'nın $s$ lirası var. Tim'in parası Sara'nınkinin iki katı, Uma'nın parası ise Sara'nınkinden 4 lira eksik. Şeritleri çizin ve üç arkadaşın toplam parasını yazın.
2. @fig:wri-bar-compare içinde Leo'nun 20 kartı var. Mia'nın kaç kartı var?
3. Şerit modeli kullanın: bir sayı ile onun üçte biri 20 ediyor. Sayıyı bulun.
:::
