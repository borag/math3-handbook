---
title: Çıkarma, ters işaretli sayıyı eklemektir
source: content/S10-integers-and-rational-numbers/04-subtracting-integers/index.md
source_hash: "74d96ad4"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir kış sabahı saat 7'de Mai'nin kasabasında hava $-3$ °C. Öğleden sonra saat 2'de hava 5 °C. Öğleden sonra hava kaç derece daha sıcak? Mai termometrede sayıyor: 0'a kadar 3 derece, 5'e kadar 5 derece daha. Demek ki öğleden sonra hava 8 derece daha sıcak. Leo “ne kadar fazla” sorusunun bir çıkarma olduğunu biliyor, bu yüzden $5 - (-3)$ yazıyor. Ama negatif bir sayı nasıl çıkarılır? Cevap neden 5'ten büyük olan 8 olsun? @fig:isb-opening Mai'nin sayımını sayı doğrusunda tek bir hareket olarak gösteriyor.

::: figure fig:isb-opening {fig=s10-isb-opening width=1}
Sıcaklık $-3$ °C'den 5 °C'ye 8 derece yükselir. Sayı doğrusunda $-3$'ten 5'e hareket $+8$'dir, bu yüzden $5 - (-3) = 8$.
:::

Mai haklı ve bu bölümde nedenini göreceksiniz. Önce çıkarmanın ne sorduğuna yeniden bakacaksınız: bir sayıyı elde etmek için başka bir sayıya ne eklemelisiniz? Bu sorunun herhangi iki sayı için bir cevabı vardır, bu yüzden artık $2 - 5$ farkını da bulabilirsiniz. Sonra her çıkarmayı bir toplamaya dönüştüren tek bir kuralı ispatlayacaksınız: bir sayıyı çıkarmak için onun ters işaretli sayısını ekleyin. Bu kural sayesinde Bölüm 3'te toplama hakkında öğrendiğiniz her şey çıkarma için de işe yarar. Son olarak sayı doğrusunda iki sayı arasındaki uzaklığı ölçmek için çıkarmayı kullanacaksınız.

::: note {for=teachers}
Bu bölüm $a - b$ ifadesini verilmeyen toplanan olarak tanımlar: $a$'yı elde etmek için $b$'ye eklediğiniz sayı. Sayı doğrusunda bu, $b$'den $a$'ya harekettir. Bu anlam, doğal sayılar için kullanıldığı önceki kitaplardaki anlamla aynıdır ve işaretler için yeni bir kural gerektirmez. Ana sonuç, tanımdan, sıfır çiftlerinden ve toplama işleminin özelliklerinden yola çıkılarak ispatlanan $a - b = a + (-b)$ teoremidir. Bu teorem çıkarmayı toplamaya dönüştürür, böylece bütün işi Bölüm 3'teki kurallar yapar. Pul modeli de aynı teoremi gösterir: elinizdekinden daha fazla pulu çıkarmak için önce sıfır çiftleri ekleyin. Tipik hatalar şunlardır: $-3 - 5 = 2$ ya da $-2$ yazmak, ilk sayının işaretini değiştirmek ve “iki eksi bir artı eder” sözünü dikkatsizce kullanmak. Öğrencilerden her eksi işaretini sesli olarak “eksi” ya da “negatif” diye okumalarını isteyin. Son kısım, iki sayı arasındaki uzaklığı $\lvert a - b \rvert$ olarak tanımlar. Sonraki kitaplar bunu sıkça kullanır. Wu [@wu2020] da çıkarmayı aynı biçimde tanımlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- herhangi iki sayı için $a - b$ ifadesinin ne anlama geldiğini verilmeyen toplanan olarak ve sayı doğrusunda bir hareket olarak söylemek;
- bir sayıyı çıkarmanın neden onun ters işaretli sayısını eklemekle aynı olduğunu açıklamak ve bu kuralı kullanmak;
- negatif bir sayı çıkarmak ve $5 - (-3) = 8$ eşitliğinin nedenini pullar, hareketler ve hikâyelerle açıklamak;
- sayı doğrusunda iki sayı arasındaki uzaklığı bulmak;
- sıcaklıklar, yükseklikler, para ve katlarla ilgili problemleri tam sayıların farklarıyla çözmek.

## Başlamadan önce

Bölüm 1'deki [[integer-on-number-line|tam sayılar]] konusunu ve sayı doğrusundaki sıralamayı bilmeniz gerekir. Bölüm 2'den bir sayının [[opposite-number|ters işaretli sayısını]] $-(-a) = a$ eşitliğiyle birlikte ve [[absolute-value-as-distance|mutlak değeri]] bilmeniz gerekir. Bölüm 3'ten hareketleri, [[zero-pair|sıfır çiftlerini]] ve toplama kurallarını bilmeniz gerekir. Ayrıca önceki kitaplardan doğal sayılar, kesirler ve ondalık gösterimlerle çıkarma yapmayı bilmeniz gerekir.
