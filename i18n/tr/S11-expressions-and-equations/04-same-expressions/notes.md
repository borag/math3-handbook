---
title: Notlar
source: content/S11-expressions-and-equations/04-same-expressions/notes.md
source_hash: "132a3f8c"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

## Tarihçe

Bir toplamın karesine ilişkin kural, sayıların yerine harf kullanılmasından daha eskidir. Öklid'in *Elemanlar* adlı Yunan eseri yaklaşık 24 yüzyıldır inceleniyor. Eserin II. Kitabı bu kuralı, kareler ve dikdörtgenler hakkında bir olgu olarak verir. 4. Önerme bir doğru parçasını iki parçaya ayırır. Bütün doğru parçası üzerine kurulan karenin; iki parça üzerine kurulan kareler ile iki parça üzerine kurulan dikdörtgenin iki katının toplamına eşit olduğunu söyler [@joyce1996]. Bu, @fig:sam-area-letters içindeki şeklin sözle anlatımıdır.

Leonhard Euler *Elements of Algebra* kitabını Almanca yazdı ve kitap 1770'de basıldı. Bileşik büyüklüklerin kareleriyle ilgili bölümde $a + b$ ifadesini $a + b$ ile satır satır çarpar ve $a^2 + 2ab + b^2$ sonucunu elde eder [@euler1984, Part I, Section II, Chapter VI]. İşte bu, @prop:sam-square-of-sum ile verilen önermenin ispatıdır.

::: note {for=history}
Biliyor musunuz? Euler bu kuralı sayıların karesini zihninden hesaplamak için kullandı. 13 sayısını $10 + 3$ biçiminde yazdı, böylece $13^2 = 100 + 60 + 9 = 169$ oldu [@euler1984, Part I, Section II, Chapter VI]. Bunu $21^2$ ve $32^2$ için deneyin.
:::

## Buradan nereye

Bölüm 5'te “$=$” işareti denk olmayan iki ifadenin arasında durur ve biz onları eşit yapan sayıları ararız. Bu cümleler denklemdir. Bir denklemi çözmek için onu adım adım daha basit bir denkleme dönüştürürsünüz ve her adımda bu bölümün kurallarını kullanırsınız. Sonraki bölümlerde, $(a - b)^2$ ve $(a + b)(a - b)$ için @prop:sam-square-of-sum ile verilen kurala benzer başka kurallar da ispatlanır. Sonraki ciltler, @prop:sam-two-values içindeki iki değer testinin $x^2$, $x^3$ ve daha yüksek kuvvetler içeren ifadeler için bir kurala dönüştüğünü gösterir. Lean ispat asistanında, Mathlib kütüphanesinin `ring` komutu bu tür denklikleri sayıların kurallarını kullanarak kontrol eder [@mathlib2026].

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], bir toplamın karesi gibi pek çok kuralı kısa adım zincirleriyle ispatlar ve okuyucudan karşı örnekler bulmasını ister. Wu [@wu2020] öğretmenler için yazar. Bir zincirin her adımının neden bir işlem kuralından gelmesi gerektiğini ve bir değer tablosunun neden ispat olmadığını açıklar.
