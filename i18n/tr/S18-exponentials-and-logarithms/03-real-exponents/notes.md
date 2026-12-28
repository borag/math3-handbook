---
title: Notlar
source: content/S18-exponentials-and-logarithms/03-real-exponents/notes.md
source_hash: "08fe0333"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Doğal sayı üsler için $a^3$ gösterimi, Descartes'ın 1637 tarihli Geometri kitabında görülür. Doğal sayı olmayan üsler kısa süre sonra geldi. Wallis, 1656 tarihli Arithmetica Infinitorum kitabında negatif ve kesirli “indislerle” çalıştı [@wallis1656]. Newton ise 1676 tarihli bir mektupta bu gösterimi açıkladı: $aa$ ve $aaa$ yerine $a^2$ ve $a^3$ yazıldığı gibi, o da $\sqrt{a}$ yerine $a^{1/2}$, $\frac{1}{a}$ yerine $a^{-1}$ yazdığını söyledi. Cajori bu adımları gösterim tarihinde izler [@cajori1928].

Uzun süre kimse $2^{\sqrt{2}}$ ifadesinin ne anlama geldiğini sormadı. Matematikçiler gerçek sayıları verilmiş kabul ettiler ve irrasyonel üslü bir kuvvetin, yakın kesirlerle alınan kuvvetlerin yaklaştığı değer olduğunu varsaydılar. Gerçek sayının ne olduğu sorusu ancak on dokuzuncu yüzyılda geldi. 1872'de Dedekind gerçek sayıları rasyonel sayıların kesitleriyle tanımladı ve @rem:rexp-complete açıklamasında ispatsız kabul edilen tamlığı ispatladı [@dedekind1872].

Hilbert, 1900'de Paris'te yeni yüzyılın problemleri üzerine bir konuşma yaptı; konuşmanın yayımlanan metninde 23 problem vardır. Yedinci problem, örneğin $2^{\sqrt{2}}$ sayısının aşkın olup olmadığını sorar. Aşkın sayı, tam sayı katsayılı ve sıfırdan farklı hiçbir polinomun kökü olmayan sayıdır. [@hilbert1902b]. $2^{\sqrt{2}}$ için cevabı 1930'da Kuzmin verdi: evet. 1934'te Gelfond ve Schneider, birbirlerinden bağımsız olarak, Hilbert'in genel sorusunu çözdüler.

## Buradan nereye

Bu bölüm, $x \mapsto b^x$ eşlemesini sıralama kuralı ve üs kurallarıyla birlikte bütün gerçek sayılar üzerinde bir fonksiyon yapar. Bölüm 4 onun grafiğini çizer ve onu bir fonksiyon olarak inceler. Sıralama kuralı, fonksiyonun birebir olduğunu söyler. Bu yüzden $b \ne 1$ için bir tersi vardır: Bölüm 7'deki logaritma. Bölüm 6'da en önemli tabanla, $e$ sayısıyla tanışacaksınız.

N1 Analiz, aynı fonksiyona başka bir yoldan gider. $e^x$ fonksiyonunu bir seriyle, doğal logaritmayı onun tersi olarak tanımlar, sonra $b^x = e^{x \ln b}$ yazar. Orada gerçek sayıların tamlığı bir aksiyomdur ve Kısım 2'deki sıkıştırma, $b^x$ fonksiyonunun sürekli olduğu önermesine dönüşür.

## Başka kitaplar

Axler [@axler2012], rasyonel ve gerçek sayı üsleri, üstel fonksiyonlara ve logaritmalara bir adım olarak, bütün gerekçeleriyle ele alır. Simmons [@simmons1981], üsleri ve kurallarını kısaca anlatır. Abbott [@abbott2015], analiz dersine $\sqrt{2}$ sayısının irrasyonelliğinden ve gerçek sayıların tamlığından başlar. Bu bölüm bu ikisine dayanır.
