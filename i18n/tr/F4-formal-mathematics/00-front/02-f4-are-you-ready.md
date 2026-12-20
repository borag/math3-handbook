---
title: Hazır mısınız?
source: content/F4-formal-mathematics/00-front/02-f4-are-you-ready.md
source_hash: "bc892180"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F1 İspatlar ve A1 Doğrusal Cebir kitaplarından kullandığı becerileri kontrol eder. 15 soru vardır. Soru 1 ile 9 arasını ve 12 ile 15 arasını kalemle, Soru 10 ve 11'i okuyarak yapın. Çoğu kişinin yaklaşık 40 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:f4-answers içindedir ve her cevap, o beceriyi öğreten F1 ya da A1 kısmının adını verir.

12 ya da daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu kaçırırsanız, bu kitabın ona ihtiyaç duyan bölümüne gelmeden önce cevabının adını verdiği kısmı okuyun. Soru 1 ile 11 arası Bölüm 1'den itibaren gerekir. Soru 12 ile 15 arası Bölüm 9 için gerekir.

## Önermeler ve niceleyiciler

1. $(p \to q) \to (\neg q \to \neg p)$ bir totoloji midir? Nedenini söyleyin.
2. “Her $\varepsilon > 0$ için, her $n \ge N$ için $|a_n| < \varepsilon$ olacak biçimde bir $N$ vardır” önermesinin değillemesini, hiçbir niceleyicinin önünde “değil” olmayacak biçimde yazın.

## İspatlar ve tümevarım

3. Bir tek tam sayının karesinin tek olduğunu ispatlayın.
4. Her $n \ge 1$ doğal sayısı için $1 + 3 + 5 + \dots + (2n - 1) = n^2$ olduğunu tümevarımla ispatlayın.
5. Faktöriyel, $0! = 1$ ve $(n + 1)! = (n + 1) \cdot n!$ ile tanımlanır. Bu tanımdan $4!$ değerini adım adım hesaplayın. F1'in hangi teoremi, böyle bir tanımın doğal sayılar üzerinde tek bir fonksiyon verdiğini söyler?

## Kümeler, fonksiyonlar ve bağıntılar

6. Her $A$, $B$ ve $C$ kümesi için $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ olduğunu ispatlayın.
7. $f : \mathbb{R} \to \mathbb{R}$ ve $f(x) = x^2$ olsun. $f([-1, 2])$ görüntüsünü ve $f^{-1}([1, 4])$ ters görüntüsünü bulun. $f$ bire bir midir?
8. İki bire bir fonksiyonun bileşkesinin bire bir olduğunu ispatlayın.
9. Tam sayılar üzerinde, 3 sayısı $a - b$ farkını böldüğünde $a \sim b$ olsun. $\sim$ bağıntısının bir denklik bağıntısı olduğunu ispatlayın ve denklik sınıflarını sıralayın.

## Lean

10. Bu ispatı okuyun. Üç taktik satırının her birinin ne yaptığını sözle anlatın ve `constructor` satırından sonra hedefin ne olduğunu söyleyin.

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  · exact hp
  · exact hq
```

11. Bir Lean dosyasında ispatı `sorry` olan bir teorem var. Dosya derlenir mi? `#print axioms` komutu bu teorem için ne yazdırır?

## Doğrusal cebir

12. $\mathbb{R}^3$ içinde $x + y + z = 0$ koşulunu sağlayan $(x, y, z)$ vektörlerinin kümesinin bir alt uzay olduğunu gösterin. Bu alt uzayın bir tabanını ve boyutunu bulun.
13. $T : V \to W$ doğrusal dönüşümünün çekirdeğini ve görüntüsünü tanımlayın. Çekirdeğin $V$'nin bir alt uzayı olduğunu ispatlayın.
14. Rank-sıfırlık teoremini ifade edin. $T : \mathbb{R}^4 \to \mathbb{R}^2$ doğrusal dönüşümü $T(x_1, x_2, x_3, x_4) = (x_1 + x_2, x_3 + x_4)$ ile veriliyor. Çekirdeğinin ve görüntüsünün boyutlarını bulun.
15. $T(x, y) = (x + 2y, 3x)$ doğrusal dönüşümünün $\mathbb{R}^2$'nin standart tabanındaki matrisini yazın. Sonra $T \circ T$ dönüşümünün matrisini yazın.
