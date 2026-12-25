---
title: Notlar
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/notes.md
source_hash: "39381723"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

## Tarihçe

Brahmagupta, 628 tarihli kitabında servetlerin ve borçların çarpımları için kurallar verdi [@smith1925]. Bugünkü dille, iki servetin ya da iki borcun çarpımı bir servet, bir servetle bir borcun çarpımı ise bir borçtur. Bu kuralları söyledi, ama bu bölümde yapıldığı gibi işlem özelliklerinden yola çıkarak ispatlamadı.

Leonhard Euler, yeni başlayanlar için *Cebirin Elemanları* adlı bir kitap yazdı [@euler1984]. Kitapta iki negatif sayının çarpımını, bu bölümdekine yakın bir akıl yürütmeyle açıklar. $(-a) \times (-b)$ çarpımı ya $a \times b$ ya da $-(a \times b)$ olmalıdır. Ama $(-a) \times b$ zaten $-(a \times b)$'dir. Bu yüzden $(-a) \times (-b)$ de $-(a \times b)$ olamaz ve $a \times b$ olmalıdır [@euler1984]. @thm:imu-minus-one-squared için verilen ispat bu akıl yürütmedeki boşluğu doldurur: iki çarpımın neden farklı olması gerektiğini dağılma özelliğinden yola çıkarak gösterir.

::: note {for=history}
Biliyor musunuz? Birçok bilimsel hesap makinesinde üzerinde eksi işareti olan iki farklı tuş vardır. Biri çıkarma işlemi için eksi tuşudur. Genellikle $(-)$ ile gösterilen diğer tuş ise negatif bir sayının işaretini verir. Yanlış olanına basarsanız hesap makinesi hata gösterebilir. Bunlar, eksi işaretinin Bölüm 2'deki üç görevinden ikisidir.
:::

## Buradan nereye

Bölüm 6, bölme kurallarını bulmak için bu bölümün kurallarını kullanır. Bölüm 9'da aynı kurallarla negatif kesirler ve ondalık gösterimle yazılmış negatif sayılar çarpılır. Bölüm 10'da, $(-2) \times (-2) \times (-2)$ örneğindeki gibi, birbirine eşit birçok negatif çarpanın çarpımı bir kuvvettir ve işareti @prop:imu-count ile belirlenir. S11 ve S15'te bu kurallar, $-3 \times (x - 5) = -3x + 15$ ve $(x - 2) \times (x - 3)$ gibi ifadelerde parantezleri açmanızı sağlar. $0 \times b = 0$ kuralı, S15'teki sıfır çarpım özelliğine giden ilk adımdır.

## Başka kitaplar

Wu [@wu2020], işaret kurallarını bu bölümle aynı adımları izleyerek işlem özelliklerinden ispatlar. Rusczyk ve ortak yazarları [@rusczyk2011], negatif sayıların çarpımları üzerine birçok problem sunar. Kodaira [@kodaira1992], kuralları doğal kılmak için su deposu örneğinde olduğu gibi değişim hızlarını kullanır. Lang [@lang1971], $(-a) \times (-b) = a \times b$ eşitliğini birkaç satırda ispatlar. Van de Walle ve diğerleri [@vandewalle2019], negatif sayıların çarpımına ilişkin modelleri ve bu modellerin sınırlarını tartışır. Euler [@euler1984] hâlâ keyifle okunur.
