---
title: Notlar
source: content/F1-proofs/08-integers/notes.md
source_hash: "87b68194"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Öklid algoritması, MÖ 300 civarında yazılan Elemanlar'ın VII. kitabını açar. 1. ve 2. önermeler iki sayının en büyük ortak ölçüsünü bulur: büyük sayıdan küçük sayıyı tekrar tekrar çıkarın. Öklid, bir önceki sayıyı ölçen son sayının en büyük ortak ölçü olduğunu ispatlar [@joyce1996d]. $a$ sayısından $b$ sayısını tekrar tekrar çıkarmak, bizim kalanlı bölmemizin her adımı ayrı ayrı yapılmış hâlidir. Yunanlılar aynı süreci uzunluklara uyguladı ve bu durumda süreç sonsuza kadar sürebilir. Bir karenin kenarı ile köşegeni için süreç hiç durmaz ve bu, $\sqrt{2}$ sayısının irrasyonel olduğunu görmenin yollarından biridir.

Bu algoritmanın hız çözümlemesi, bir algoritmanın yapılmış ilk çözümlemelerinden biridir. Gabriel Lamé 1844'te bölme sayısının, küçük sayının ondalık basamak sayısının en çok beş katı olduğunu ispatladı. Jeffrey Shallit bu sonucun ve öncüllerinin izini sürer. Bu öncüller arasında, ardışık Fibonacci sayılarının en kötü durum olduğu gözlemi de vardır [@shallit1994]. Knuth'un Öklid algoritmasını, genişletilmiş algoritmayı ve bunların maliyetlerini ele alan anlatımı, standart başvuru kaynağıdır [@knuth1997, Kısım 4.5.2 ve 4.5.3].

Bézout özdeşliği, on sekizinci yüzyılın Fransız ders kitabı yazarlarından Étienne Bézout'nun adını taşır. Bézout bunun polinomlar için bir sürümünü ispatladı. Bir tabanda gösterim bu sonuçların hepsinden eskidir: Babilliler sayıları 60 tabanında yazdı ve dakikalarımız ve saniyelerimiz hâlâ öyle yazılır. @exr:div-frobenius sorusu, yani iki değerli madenî paralarla hangi tutarların ödenebileceği sorusu, 1884'te James Joseph Sylvester tarafından ortaya atıldı. Ramírez Alfonsín'in kitabı bu sorunun sonraki birçok biçimini anlatır [@ramirezalfonsin2005].

## Buradan nereye

Bölüm 9 bu bölümün her sonucunu kullanır. Asal çarpanlara ayırmanın tekliği @lem:div-coprime-divides lemmasına dayanır. $n$ modülünde terslerin varlığı Bézout özdeşliğinden ve genişletilmiş algoritmadan gelir. Çin kalan teoremi de aynı algoritmayla çözülür. Bölüm 9'un sonundaki oyuncak RSA sürümü, Öklid algoritmasına ve hızlı kuvvet almaya ihtiyaç duyar. Hızı da @prop:div-euclid-halving önermesine dayanır. Bölüm 11, $\mathbb{Z}$ kümesini doğal sayı ikilileri olarak $\mathbb{N}$ kümesinden kurar ve bu bölümün verilmiş kabul ettiği @def:integers kurallarını ispatlar.

Bu cildin dışında, @def:integers kuralları bir değişmeli halkanın aksiyomlarıdır ve bu, cebir ciltlerinin konusudur. Tam sayılarda olduğu gibi daha küçük kalanlı bir bölmenin işlediği halkaya Öklid bölgesi denir. Tek değişkenli polinomlar bir Öklid bölgesi oluşturur: Öklid algoritması iki polinomun en büyük ortak bölenini hesaplar ve aynı ispat onlar için Bézout özdeşliğini verir. Taban gösterimleri D1 Ayrık Matematik'te ve bilgisayarların sayıları nasıl sakladığını inceleyen her çalışmada yeniden karşımıza çıkar.

## Başka kitaplar

Hardy ve Wright'ın “An Introduction to the Theory of Numbers” kitabı, bu bölümün ve sonraki bölümün sonuçları için klasik başvuru kaynağıdır [@hardy2008]. Hammack'in ücretsiz “Book of Proof” kitabı, bölünebilmeyi ve bölme algoritmasını bu bölümün düzeyinde birçok alıştırmayla işler [@hammack2018]. Velleman'ın “How to Prove It” kitabında en büyük ortak bölen ve genişletilmiş algoritma üzerine özenli bir kısım vardır [@velleman2019]. Algoritmalar için Knuth'u okuyun [@knuth1997]. Mathlib'de tam sayılar `Int` ile gösterilir. @thm:division-algorithm teoremindeki bölme `Int.ediv` ve `Int.emod` ile, ayrıca `Int.emod_nonneg` ve `Int.emod_lt_of_pos` ile ifade edilir. En büyük ortak bölen `Nat.gcd` ve `Nat.gcd_rec` ile gösterilir, Bézout özdeşliği `Nat.gcd_eq_gcd_ab` ile ifade edilir, bir tabandaki basamaklar ise `Nat.digits` ile verilir [@mathlib2026].
