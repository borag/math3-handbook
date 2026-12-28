---
title: "Satranç tahtasında pirinç: ikiye katlanma"
source: content/S18-exponentials-and-logarithms/01-doubling/index.md
source_hash: "3fb7a75d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eski bir hikâye satrancın mucidini anlatır. Kral oyunu çok beğendi ve mucide bir ödül önerdi. Mucit pirinç istedi: tahtanın ilk karesine bir tane, ikinci karesine iki tane, üçüncü karesine dört tane, her kareye de kendinden önceki karenin iki katı kadar pirinç tanesi. Kral bu kadar küçük bir isteğe güldü. Tahtada ne kadar pirinç olur?

::: figure fig:dbl-opening {fig=s18-dbl-opening width=1}
Satranç tahtasındaki pirinç. (a) İlk 16 karedeki tane sayıları ve $2^{63}$ taneli son kare. Bir karenin rengi, sayısındaki rakam sayısıyla koyulaşır. (b) İlk on karedeki taneler, sütunlar hâlinde. Her sütun, kendinden önceki sütunun iki katı yüksekliğindedir.
:::

Tahtanın ilk satırında $1 + 2 + 4 + \dots + 128 = 255$ tane vardır, bu bir su bardağından azdır. İkinci satır 256 taneyle başlar ve 32 768 taneyle biter. Yalnızca son karedeki pirinç, bütün dünyanın iki yüzyılda yetiştirdiğinden fazladır. İkiye katlanma başta yavaş görünür, sonra hiçbir resme sığmayacak kadar büyür. Bu bölümde pirinç tanelerinin tam sayısını bulacağız ve her adımda aynı çarpanla büyüyen ya da küçülen nicelikleri inceleyeceğiz.

::: note {for=teachers}
@sec:dbl-chessboard pirinci sayar ve toplamı iki katına çıkararak $1 + 2 + \dots + 2^{n-1} = 2^n - 1$ eşitliğini ispatlar. @sec:dbl-growth-factor büyüme çarpanını ve başlangıç değerini tanımlar, eşit oranların $a \cdot b^n$ biçimini verdiğini ispatlar. @sec:dbl-halving aynı işi azalma için yapar ve her adımda yarıya inen pozitif bir niceliğin her pozitif düzeyin altına düştüğünü ama hiçbir zaman 0'a ulaşmadığını gösterir. @sec:dbl-linear toplamayı çarpmayla karşılaştırır ve Bernoulli eşitsizliğini ispatlar. @sec:dbl-back-in-time saati negatif üslerle geriye doğru çalıştırır ve Bölüm 2'nin cevapladığı bir soruyla biter. Bu bölümdeki bütün üsler doğal sayı ya da tam sayıdır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. ikiye katlanan bir niceliğin değerini ve $1 + 2 + 4 + \dots + 2^{n-1}$ toplamını hesaplamak;;
2. bir tabloda eşit oranlara bakarak üstel büyümeyi ve üstel azalmayı tanımak ve $a \cdot b^n$ kuralını yazmak;
3. bir yüzde artışı ya da yüzde azalışı bir büyüme çarpanına ya da bir azalma çarpanına dönüştürmek;
4. sabit bir $b > 1$ çarpanıyla büyüyen pozitif bir niceliğin, sabit bir miktarla büyüyen her niceliği eninde sonunda geçtiğini ispatlamak;;
5. geçmiş için negatif üsler kullanmak ve adımın uzunluğunu değiştirmek.

## Başlamadan önce

S15, Bölüm 1'den tam sayı üslü kuvvetleri ve kurallarını (@thm:exp-laws-integers) ve bilimsel gösterimi bilmeniz gerekir. S9, Bölüm 7 ve 8'den bir yüzde değişimin değişim çarpanını ve bileşik faizi bilmeniz gerekir. S14'ten doğrusal fonksiyonları ve grafiklerini bilmeniz gerekir.
