---
title: Hazır mısınız?
source: content/F3-set-theory/00-front/02-f3-are-you-ready.md
source_hash: "ca6cfde9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F1 İspatlar kitabından kullandığı becerileri yoklar. 15 soru içerir. Soruları kalemle ve bilgisayar kullanmadan çözün. Çoğu kişi için yaklaşık 40 dakika yeter. Cevaplar kitabın sonunda, @sec:f3-answers içinde yer alır ve her cevap, becerinin öğretildiği F1 kısmını belirtir. Sorularda F1 gösterimi kullanılır: $A$'dan $B$'ye bire bir bir fonksiyon olduğunda $A \preceq B$, bire bir örten bir fonksiyon olduğunda $A \approx B$ yazılır.

12 ya da daha fazla soruyu doğru yaparsanız Bölüm 1'den başlayın. Bir soruyu yanlış yaparsanız, bu kitabın o beceriyi gerektiren bölümüne gelmeden önce cevabın belirttiği kısmı okuyun. 1 ile 6 arasındaki sorulara Bölüm 1'den itibaren ihtiyaç vardır. 7 ile 9 arasındaki sorulara ve 14. soruya Bölüm 2 ile 5 arası için, 10 ile 13 arasındaki sorulara Bölüm 6 ile 8 arası için ihtiyaç vardır. 15. soruya yalnızca bölümlerin sonundaki Lean kısımları için ihtiyaç vardır.

## Kümeler

1. $X = \{1, 2, 3, 4, 5, 6\}$, $A = \{1, 2, 3, 4\}$ ve $B = \{3, 4, 5\}$ olsun. $A \cup B$, $A \cap B$, $A \setminus B$ ve $X \setminus (A \cup B)$ kümelerini bulun. Sonra bütün $X$, $A$ ve $B$ kümeleri için $(X \setminus A) \cap (X \setminus B) = X \setminus (A \cup B)$ olduğunu ispatlayın.
2. $\mathcal{P}(\{0, 1\})$ ve $\{0, 1\} \times \{a, b, c\}$ kümelerini yazın. $A$'nın $n$ elemanı varsa $\mathcal{P}(A)$'nın kaç elemanı vardır? Bütün $A$ ve $B$ kümeleri için $\mathcal{P}(A) \cap \mathcal{P}(B) = \mathcal{P}(A \cap B)$ olduğunu ispatlayın. $\mathcal{P}(A) \cup \mathcal{P}(B) = \mathcal{P}(A \cup B)$ her zaman doğru mudur?

## Fonksiyonlar

3. $f, g \colon \mathbb{N} \to \mathbb{N}$ olsun; $f(n) = 2n$, çift $n$ için $g(n) = n/2$ ve tek $n$ için $g(n) = (n - 1)/2$ olsun. $f$ ve $g$ fonksiyonlarından hangileri bire birdir, hangileri örtendir? $g \circ f$ ve $f \circ g$ fonksiyonlarını bulun. Sonra iki bire bir fonksiyonun bileşkesinin bire bir olduğunu ispatlayın.
4. $f \colon \mathbb{Z} \to \mathbb{N}$ olsun ve $f(n) = |n|$ olsun. $f$ için iki farklı sağ ters bulun. $f$'nin neden sol tersi yoktur? F1, sonsuz kümeler arasındaki her örten fonksiyon için bir sağ ters veren bir aksiyomu adlandırır. Bu aksiyom hangisidir?

## Bağıntılar

5. $A = \{1, 2, 3, 4, 5, 6\}$ kümesi ve $\{\{1, 4\}, \{2, 5, 6\}, \{3\}\}$ bölüntüsü verilsin. Bu bölüntünün denklik bağıntısında kaç sıralı ikili vardır? Sonra $\mathbb{N} \times \mathbb{N}$ üzerinde $a + d = b + c$ olduğunda $(a, b) \sim (c, d)$ olsun. $\sim$ bağıntısının geçişken olduğunu ispatlayın.
6. $\mathcal{P}(\{1, 2, 3\})$ kümesini $\subseteq$ ile sıralayın. $\{\{1\}, \{2\}\}$ kümesinin bütün üst sınırlarını ve en küçük üst sınırını bulun. Sonra $\{1, 2, 3\}$ kümesini çıkarın. Geriye kalan kümenin hangi elemanları maksimaldir? Bu kümenin bir en büyük elemanı var mıdır?

## Tümevarım ve özyineleme

7. Her $n \in \mathbb{N}$ için $2^n > n$ olduğunu tümevarımla ispatlayın. Sonra $n \ge 12$ olan her doğal sayının 4'lerin ve 5'lerin toplamı olduğunu güçlü tümevarımla ispatlayın.
8. $\mathbb{N}$ için iyi sıralama ilkesini yazın. Bunu kullanarak, sonsuza kadar azalan $n_0 > n_1 > n_2 > \dots$ biçiminde bir doğal sayı dizisinin olmadığını ispatlayın. Aynısı $\mathbb{Z}$ içinde doğru mudur? $q \ge 0$ olan rasyonel sayılar kümesinde doğru mudur?
9. $B_0 = \emptyset$ olsun ve her $n \in \mathbb{N}$ için $B_{n+1} = B_n \cup \{B_n\}$ olsun. $B_1$, $B_2$ ve $B_3$ kümelerini yazın ve $B_3$'ün elemanlarını sayın. Her $n$ için $B_n \subseteq B_{n+1}$ olduğunu ispatlayın. F1'in hangi teoremi, bu iki denklemin tek bir dizi tanımladığını söyler?

## Kardinalite

10. $\mathbb{N}$'nin bütün sonlu alt kümelerinin kümesinin sayılabilir olduğunu ispatlayın.
11. $f \colon \mathbb{N} \to \mathcal{P}(\mathbb{N})$ olsun ve $f(n) = \{k(n + 1) : k \in \mathbb{N}\}$, yani $n + 1$'in katları kümesi olsun. $D = \{n \in \mathbb{N} : n \notin f(n)\}$ kümesini bulun ve her $n$ için $D \ne f(n)$ olduğunu kontrol edin. Sonra 0 ve 1'lerden oluşan bütün dizilerin kümesinin sayılamaz olduğunu ispatlayın.
12. Kuvvet kümesi için Cantor teoremini yazın. Sonra $U$, her alt kümesi $U$'nun bir elemanı olan bir küme olsun. $U$'dan $\mathcal{P}(U)$'ya örten bir fonksiyon olduğunu gösterin ve böyle bir $U$ kümesinin olmadığı sonucuna varın.
13. Schröder-Bernstein teoremini yazın. $n \mapsto (n, 0)$ ve $(m, n) \mapsto 2^m 3^n$ fonksiyonlarını kullanarak $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$ olduğunu ispatlayın.

## Doğal sayılar

14. $P = \{1, 2, 4, 8, \dots\}$, 2'nin kuvvetlerinin kümesi olsun; $z = 1$ ve $s(x) = 2x$ olsun. $(P, z, s)$ bir Peano sistemi midir? Özyineleme teoremine göre, $g(0) = 1$ ve $g(n + 1) = 2g(n)$ koşullarını sağlayan tek bir $g \colon \mathbb{N} \to P$ fonksiyonu vardır. $g$ nedir ve bire bir örten midir?

## Lean

15. `example {α : Type} (A B C : Set α) : A ∩ B ⊆ A ∪ C` önermesi için F1, Kısım 12.4'teki tarzda bir Lean ispatı yazın. İspatınızın her satırının ne yaptığını sözle açıklayın.
