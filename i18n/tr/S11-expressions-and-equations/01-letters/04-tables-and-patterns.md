---
title: Tablolar ve örüntüler
source: content/S11-expressions-and-equations/01-letters/04-tables-and-patterns.md
source_hash: "032f1463"
translator: agent:tr-claude-2026-12
reviewed_by: "Bora Gonul"
---

@fig:let-matches içindeki gibi, kibritleri bir masanın üzerine dizerek yan yana kareler yapın. Bir kare için 4 kibrit gerekir. İki kare için 7 kibrit gerekir, çünkü ikinci kare bir kenarını birinciyle paylaşır. Üç kare için 10 kibrit gerekir. 100 kare için kaç kibrite ihtiyacınız var?

::: figure fig:let-matches {fig=s11-let-matches width=0.85}
Yan yana kibritten kareler. Renkli çizilen her yeni kare 3 yeni kibrit ister, çünkü bir kenarını kendinden önceki kareyle paylaşır.
:::

100 kare dizip sayabilirsiniz ama daha kısa bir yol var. Resmin nasıl büyüdüğüne bakın. İlk karenin bir sol kenarı vardır, ondan sonra her kare 3 kibrit ekler: bir üst, bir alt ve bir sağ kenar. Böylece $n$ kare için $1 + 3n$ kibrit gerekir ve bunu $3n + 1$ diye yazarız. $n = 100$ için $301$ kibrite ihtiyacınız olur.

::: definition def:let-table (Değer tablosu) {lean="none: a way to show values, not a statement"}
Bir ifadenin **değer tablosu**, üst satırda harf için bazı sayıları, her sayının altında da ifadenin o sayı için değerini gösterir.
:::

@fig:let-match-table, $3n + 1$ ifadesinin $n = 1$ ile $6$ arasındaki değer tablosudur. Her değerin @fig:let-matches içindeki kibrit sayısı olduğunu kontrol edin. Bir sütundan sonrakine geçerken değer 3 artar. Bu da her yeni karenin eklediği kibrit sayısıdır.

::: figure fig:let-match-table {fig=s11-let-match-table width=0.75}
$3n + 1$ ifadesinin değer tablosu. $n$ 1 artınca değer 3 artar. $n$'nin önündeki 3, tablonun adımıdır.
:::

## Tablodan resme

Bir tablonun her sütunu bir sıralı ikilidir: $n$ ve değer. Her ikiliyi, $n$ sağa doğru ve değer yukarı doğru olacak şekilde bir nokta olarak çizerseniz @fig:let-points ortaya çıkar. Noktalar bir doğru üzerinde durur. Bunun nedeni tablonun adımıdır: sağa doğru atılan her 1 birimlik adım 3 birim yukarı çıkar ve bu her noktada aynıdır.

::: figure fig:let-points {fig=s11-let-points width=0.6}
$n$ sağa doğru, $3n + 1$ yukarı doğru alınarak $n = 0$ ile $6$ arasında çizilen noktalar. Sağa doğru her $1$ birimlik adım $3$ birim yukarı çıkar, bu yüzden noktalar tek bir doğru üzerinde durur.
:::

## Tablodan ifadeye

Bir tablonun değerleri her seferinde aynı adımla artıyorsa, bu değerler için bir ifade bulabilirsiniz.

::: example ex:let-find-rule (Bir tablonun kuralını bulun)
Bir tabloda $n = 1, 2, 3, 4$ sayıları ve $5, 9, 13, 17$ değerleri var. Bu değerler için bir ifade bulun.

Adım 1. Artış miktarını bulun. Değerler her seferinde $4$ artıyor, bu yüzden ifade $4n$ ile başlar.

Adım 2. Karşılaştırın. $n = 1$ için $4n$ ifadesi $4$ eder ama değer $5$'tir. Değer, $4n$'den $1$ fazladır.

Adım 3. İfadeyi yazın: $4n + 1$.

Adım 4. Başka bir sütunu kontrol edin. $n = 4$ için $4 \cdot 4 + 1 = 17$. Tutuyor.
:::

Kare biçiminde bir havuzun kenarı $n$ metredir. @fig:let-border içindeki gibi, her biri 1 metre genişliğinde kare karolardan bir yol havuzun çevresini dolanır.

::: figure fig:let-border {fig=s11-let-border width=0.3}
Kenarı $n = 4$ olan kare bir havuz ve çevresindeki karolar. Sayın: $20$ karo var ve $4n + 4 = 20$.
:::

::: example ex:let-border (Havuzun çevresindeki karolar)
@fig:let-border içindeki havuzun çevresinde kaç karo var?

Havuzun her kenarının yanında $n$ karo vardır, bu da $4n$ karo eder. Dört köşe $4$ karo daha ekler. Böylece çevrede $4n + 4$ karo vardır. $n = 4$ için bu sayı $20$'dir, şekilde sayılan sayı da budur. Kenarı $10$ olan bir havuz için $44$'tür.
:::

::: pitfall pit:let-pattern-guess (Tablo bir örüntü gösterir ama onu ispatlamaz)
Bir tablo yalnızca içindeki sayıları denetler. $n^2 - n + 41$ ifadesi $n = 1, 2, 3$ için ve $40$'a kadar her $n$ için bir asal sayı verir. Ama $n = 41$ için değeri $41^2$'dir ve bu bir asal sayı değildir. Bir kuralın her $n$ için geçerli olduğundan emin olmak için, kibritlerde yaptığımız gibi resimden ya da harflerden bir gerekçe gösterin.
:::

::: check chk:let-tables
1. $2n + 5$ ifadesinin $n = 0$ ile $5$ arasındaki değer tablosunu yapın. Adım kaçtır?
2. Bir tabloda $n = 1, 2, 3$ sayıları ve $3, 8, 13$ değerleri var. Bu değerler için bir ifade bulun.
3. Yan yana 20 kare için kaç kibrit gerekir?
:::
