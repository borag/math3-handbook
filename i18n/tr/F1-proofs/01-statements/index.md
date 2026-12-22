---
title: Önermeler ve bağlaçlar
source: content/F1-proofs/01-statements/index.md
source_hash: "a52c4a0d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Masanın üzerinde, @fig:stmt-cards içindeki gibi dört kart duruyor. Her kartın bir yüzünde bir harf, öbür yüzünde bir tam sayı var. Biri size bir kural söylüyor: bir kartın bir yüzünde ünlü harf varsa, öbür yüzünde çift sayı vardır. Kuralın bu dört kart için doğru olup olmadığını test etmek için bazı kartları çevirebilirsiniz. Hangi kartları çevirmelisiniz, hangilerini bırakabilirsiniz? Okumaya devam etmeden önce karar verin ve cevabınızı yazın.

::: figure fig:stmt-cards {fig=f1-statements-opening width=0.9}
Bilmecenin dört kartı. Her kartın bir yüzünde bir harf, öbür yüzünde bir sayı var. Test edilecek kural şudur: “Bir kartın bir yüzünde ünlü harf varsa, öbür yüzünde çift sayı vardır.”
:::

1968'de psikolog Peter Wason, insanların bu türden bilmeceleri nasıl çözdüğünü anlattı [@wason1968]. Çoğu kişi E kartını ya da E ve 4 kartlarını seçti. Çok azı doğru ikiliyi seçti. Bu bölüm doğru ikiliyi @sec:tautologies kısmında bulacak. Bilmece zordur, çünkü “ise” sözcüğü zordur. Günlük konuşmada “ise”, “ve”, “veya” ve “değil” sözcüklerini gevşek kullanırız ve dinleyen, ne demek istediğimizi kendi kendine tamamlar. Bir ispat böyle çalışamaz. İspatın her adımı kendinden önceki adımlardan çıkmalıdır ve okuyucu bunu, yazarın ne demek istediğini tahmin etmeden kontrol edebilmelidir.

Bu yüzden bu bölüm küçük sözcüklerin anlamını sabitler. Önerme, doğru ya da yanlış olan bir cümledir. “Değil”, “ve”, “veya”, “ise” ve “ancak ve ancak” sözcükleri eski önermelerden yeni önermeler kurar ve yeni önermenin doğruluğu yalnızca parçalarının doğruluğuna bağlıdır. Bütün durumların yazıldığı bir tablo, yani doğruluk tablosu, her sözcüğü kaydeder. Bu tablolarla iki cümlenin ne zaman aynı şeyi söylediğine ve bir çıkarımın ne zaman geçerli olduğuna karar verebiliriz. Bölümün sonunda Lean programının bir önermeyi nasıl yazdığını ve ispatını nasıl kontrol ettiğini görürüz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cümlenin önerme olup olmadığına karar vermek ve bağlaçlarla kurulmuş bir önermenin doğruluk değerini bulmak;
- en çok dört harfli bir formülün doğruluk tablosunu yazmak;
- Türkçe cümleleri formüllere, formülleri cümlelere çevirmek ve “ancak ... ise”, “olmadıkça” ve “gerekli” ifadelerini doğru okumak;
- iki formülün mantıksal olarak denk olduğunu doğruluk tablosuyla ve yasalar zinciriyle ispatlamak;
- bir koşullu önermenin değillemesini, karşıtını ve karşıt tersini kurmak ve hangilerinin ona denk olduğunu söylemek;
- bir çıkarımın geçerli olup olmadığına karar vermek ve modus ponens ile modus tollens biçimlerini adlandırmak;
- `theorem name : statement := proof` biçimindeki bir Lean satırını okumak.

## Ön koşullar

Okul cebirini bilmeniz gerekir: denklemler, eşitsizlikler ve tam sayılar için çift, tek ve asal gibi sözcüklerin anlamı. Önceki bir bölüm gerekmez. Örneklerde $\mathbb{Z}$ tam sayıları, yani $\dots, -2, -1, 0, 1, 2, \dots$ sayılarını, $\mathbb{R}$ ise okul sayı doğrusundaki gerçek sayıları gösterir.
