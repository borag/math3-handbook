---
title: "Notlar"
source: content/T3-analytic-number-theory/06-zero-free-regions/notes.md
source_hash: "42039a11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

De la Vallée Poussin asal sayı teoremini 1896'da ispatladı [@vallee1896]. 1899'da @thm:anzr-zeta teoremindeki bölgeyi ve onunla Bölüm 7'deki hata terimini verdi [@vallee1899]. İspatı, bütün sıfırlar üzerinden çarpımı kullanır [@davenport2000, Bölüm 13]. $\zeta(s)$ için bir diskteki bir sınırdan geçen yol Landau'nundur [@titchmarsh1986, Bölüm 3].

Landau, @thm:anzr-landau teoremini 1918'de, $\zeta(s)$ ile üç L-fonksiyonunun çarpımıyla ispatladı [@landau1918b]. Page bu fikri 1935'te $Q$'ya kadar bütün modüller için kullandı [@page1935]. Aynı yıl Siegel, Bölüm 8'in konusu olan teoremini ispatladı [@siegel1935].

Littlewood 1922'de $\log\log t$ çarpanını kazandı [@ford2002b]. Korobov [@korobov1958] ve Vinogradov [@vinogradov1958], Kısım 6.8'deki son satırın bölgesini 1958'de birbirinden bağımsız olarak buldu. @eq:anzr-kadiri ve @eq:anzr-vinogradov-korobov içindeki sayılar Kadiri [@kadiri2005] ve Ford'undur [@ford2002b].

## Buradan nereye

Bölüm 7, klasik bölgeyi hata terimli asal sayı teoremine çevirir. Bölüm 8 aynısını dizilerdeki asallar için yapar. Bölüm 9, Littlewood'un bölgesinin gerektirdiği sınırı ispatlar ve Bölüm 12 bu bölgeyi kısa aralıklardaki asallar için kullanır. Riemann zeta fonksiyonu üzerine olan cilt Kısım 6.8'den devam eder.

## Başka kitaplar

Davenport'ta bölgeler, sıfırlar üzerinden çarpımla bulunur [@davenport2000, Bölüm 13 ve 14]. Montgomery ve Vaughan bizim gibi yerel formülü kullanır ve birçok alıştırma verir [@montgomeryvaughan2007, Bölüm 6 ve 11]. Titchmarsh'ta genel teorem ve Vinogradov'un yöntemi vardır [@titchmarsh1986, Bölüm 3 ve 6]. Iwaniec ve Kowalski bütün L-fonksiyonlarını birlikte ele alır [@iwanieckowalski2004, Bölüm 5].

Mathlib'de @lem:anzr-borel-caratheodory, `Complex.borelCaratheodory_zero` ve `Complex.borelCaratheodory` adlarıyla vardır [@mathlib2026]. $\sigma \ge 1$ olan sıfır bulunmadığı `riemannZeta_ne_zero_of_one_le_re`, karakterler için de `DirichletCharacter.LFunction_ne_zero_of_one_le_re` adını taşır. Bu bölüm için bir Lean modülü `Math3/T3/Ch06ZeroFree.lean` olurdu.
