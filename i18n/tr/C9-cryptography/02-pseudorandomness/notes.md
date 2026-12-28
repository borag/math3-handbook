---
title: Notlar
source: content/C9-cryptography/02-pseudorandomness/notes.md
source_hash: "0038d77a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Yao 1982'de sözde rastgeleliği verimli testlerle tanımladı ve sonraki bit testinin yeterli olduğunu gösterdi [@yao1982]. Blum ve Micali, ayrık logaritmadan ve @exr:owfn-discrete-log alıştırmasındaki bitten, ilk öngörülemez üreteci kurdu [@blummicali1984]. Blum, Blum ve Shub kuvvetin yerine bir kare alma koydu [@blumblumshub1986]. Goldreich, Goldwasser ve Micali sözde rastgele fonksiyonları tanımladı ve onları @sec:owfn-functions kısmındaki ağaçla kurdu [@goldreichgoldwassermicali1986]. Feistel turlarını 1970'lerin başında IBM'de, DES'e yol açan Lucifer şifresi için tasarladı. Luby ve Rackoff, üç turun sözde rastgele bir permütasyon verdiğini ispatladı [@lubyrackoff1988]. Goldreich ve Levin her tek yönlü fonksiyon için bir çekirdek bit buldu [@goldreichlevin1989]. Håstad, Impagliazzo, Levin ve Luby, herhangi bir tek yönlü fonksiyondan elde edilen bir üreteçle halkayı kapattı [@hill1999].

## Buradan nereye

Bölüm 3, sözde rastgele bir fonksiyonla birçok mesajı şifreler ve saldırgana şifreli metin isteme gücünü verir. Bölüm 4 aynı fonksiyonlardan doğrulama kodları kurar. Bölüm 8, Lamport'un yalnızca tek yönlü bir fonksiyon gerektiren imzalarıyla başlar. P1, Bölüm 13'ün üreteçleri, kimsenin onlara saldırmadığı simülasyona hizmet eder. Hesaplamada sözde rastgelelik üzerine sonraki bir cilt olan D16, bu bölümün üreteçlerini kullanabilir.

## Başka kitaplar

[@katzlindell2020, Bölüm 8] aynı kurma zincirini bütün ayrıntılarıyla ispatlar. [@bonehshoup2023, Bölüm 3 ve 4] üreteçleri, sözde rastgele fonksiyonları ve blok şifreleri kesin sınırlar ve saldırılarla ele alır. [@goldreich2001, Bölüm 2 ve 3], @prop:owfn-weak-strong ispatıyla birlikte, tek yönlü fonksiyonlar, çekirdek yüklemler ve sözde rastgele üreteçler için standart kaynaktır.
