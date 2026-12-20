---
title: Testin cevapları
source: content/F3-set-theory/99-back/01-f3-answers.md
source_hash: "e1399169"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:f3-are-you-ready sorularının cevaplarıdır. Her cevabın sonunda, parantez içinde, o beceriyi öğreten F1 kısmı yazılıdır. Bir soruyu yapamadıysanız o kısmı okuyun ve soruyu yeniden çözün.

1. $A \cup B = \{1, 2, 3, 4, 5\}$, $A \cap B = \{3, 4\}$, $A \setminus B = \{1, 2\}$ ve $X \setminus (A \cup B) = \{6\}$. Kural için, $x \in (X \setminus A) \cap (X \setminus B)$ ifadesi $x \in X$, $x \notin A$ ve $x \notin B$ demektir. Bu, $x \in X$ ve ($x \in A$ ya da $x \in B$) olmaması ile aynıdır, yani $x \in X \setminus (A \cup B)$. İki kümenin elemanları aynıdır, bu yüzden eşittirler. Bu, De Morgan kurallarından biridir. (F1, Kısım 4.3 ve 4.4.)
2. $\mathcal{P}(\{0, 1\}) = \{\emptyset, \{0\}, \{1\}, \{0, 1\}\}$ ve $\{0, 1\} \times \{a, b, c\}$ kümesinin altı ikilisi vardır: $(0, a)$, $(0, b)$, $(0, c)$, $(1, a)$, $(1, b)$ ve $(1, c)$. $A$ kümesinin $n$ elemanı varsa $\mathcal{P}(A)$ kümesinin $2^n$ elemanı vardır. Bir $S$ kümesi ancak ve ancak $S \subseteq A$ ve $S \subseteq B$ ise, yani $S \subseteq A \cap B$ ise $\mathcal{P}(A) \cap \mathcal{P}(B)$ içindedir. İkinci eşitlik yanlış olabilir: $A = \{0\}$ ve $B = \{1\}$ için $\{0, 1\}$ kümesi $\mathcal{P}(A \cup B)$ içindedir ama $\mathcal{P}(A) \cup \mathcal{P}(B)$ içinde değildir. (F1, Kısım 4.2 ve 4.6.)
3. $f$ bire birdir, çünkü $2m = 2n$ ise $m = n$ olur. $f$ örten değildir, çünkü 1 bir değer değildir. $g$ örtendir, çünkü $g(2n) = n$. $g$ bire bir değildir, çünkü $g(0) = g(1) = 0$. $g \circ f$, $\mathbb{N}$ üzerindeki özdeşlik fonksiyonudur. $f \circ g$, çift $n$ için $n$'yi $n$'ye, tek $n$ için $n - 1$'e gönderir. $f$ ve $g$ bire bir ise ve $g(f(a)) = g(f(b))$ ise, $g$ bire bir olduğu için $f(a) = f(b)$ olur, sonra $f$ bire bir olduğu için $a = b$ olur. (F1, Kısım 5.3 ve 5.4.)
4. $\mathbb{N}$'den $\mathbb{Z}$'ye giden $h_1(n) = n$ ve $h_2(n) = -n$ fonksiyonları birer sağ terstir, çünkü $f(h_1(n)) = f(h_2(n)) = n$. Sol tersi olan bir fonksiyon bire birdir ve $f$ bire bir değildir, çünkü $f(1) = f(-1)$. Aksiyom, seçim aksiyomudur. (F1, Kısım 5.5 ve 10.8.)
5. Bağıntının $2^2 + 3^2 + 1^2 = 14$ ikilisi vardır: $k$ elemanlı her blok $k^2$ ikili verir. Geçişkenlik için $a + d = b + c$ ve $c + f = d + e$ olsun. İki denklemi toplamak $a + d + c + f = b + c + d + e$ verir ve $c + d$ sadeleşince $a + f = b + e$ kalır, yani $(a, b) \sim (e, f)$. (F1, Kısım 6.2, 6.4 ve 11.3.)
6. $\{\{1\}, \{2\}\}$ ailesinin üst sınırları 1'i ve 2'yi içeren kümelerdir: $\{1, 2\}$ ve $\{1, 2, 3\}$. Bunların en küçüğü $\{1, 2\}$'dir. $\{1, 2, 3\}$ çıkarılınca maksimal elemanlar $\{1, 2\}$, $\{1, 3\}$ ve $\{2, 3\}$ olur. En büyük eleman yoktur, çünkü kalan kümelerin hiçbiri üçünü birden içermez. (F1, Kısım 6.6 ve 6.7.)
7. $n = 0$ için $2^0 = 1 > 0$. $2^n > n$ ise $2^{n+1} = 2^n + 2^n > n + 1$ olur, çünkü $2^n \ge 1$. İkinci iddia için $12 = 4 + 4 + 4$, $13 = 4 + 4 + 5$, $14 = 4 + 5 + 5$ ve $15 = 5 + 5 + 5$. $n \ge 16$ için $n - 4 \ge 12$ sayısı, tümevarım hipotezi gereğince 4'lerin ve 5'lerin toplamıdır ve bir 4 daha eklemek $n$'yi verir. (F1, Kısım 7.2 ve 7.3.)
8. Boş olmayan her doğal sayı kümesinin bir en küçük elemanı vardır. $n_0 > n_1 > n_2 > \dots$ doğal sayılardan oluşan bir dizi olsaydı, $\{n_0, n_1, n_2, \dots\}$ kümesinin bir en küçük elemanı $n_k$ olurdu, ama $n_{k+1} < n_k$ olurdu. $\mathbb{Z}$ içinde $-1 > -2 > -3 > \dots$ dizisi sonsuza kadar azalır. $q \ge 0$ olan rasyonel sayılarda $1 > 1/2 > 1/4 > \dots$ dizisi de öyledir. (F1, Kısım 7.4.)
9. $B_1 = \{\emptyset\}$, $B_2 = \{\emptyset, \{\emptyset\}\}$ ve $B_3 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ olur ve $B_3$'ün 3 elemanı vardır. Her $n$ için $B_{n+1} = B_n \cup \{B_n\}$ kümesi, birleşimin tanımı gereğince $B_n$'yi alt küme olarak içerir ve tümevarım gerekmez. Özyineleme teoremi, iki denklemin tek bir dizi tanımladığını söyler. (F1, Kısım 7.5 ve 11.1.)
10. Her $n$ için $F_n = \mathcal{P}(\{0, 1, \dots, n\})$ olsun. Her $F_n$ sonludur ve $2^{n+1}$ elemanı vardır. $\mathbb{N}$'nin her sonlu alt kümesinin bir en büyük elemanı $n$ vardır ya da küme boştur, bu yüzden küme bir $F_n$ içinde yer alır. Böylece sonlu alt kümelerin kümesi, sayılabilir çoklukta sonlu $F_n$ kümesinin birleşimidir ve sayılabilirdir. Kümeyi şöyle de sıralayabilirsiniz: önce $F_0$'ı, sonra $F_1$'in yeni kümelerini, sonra $F_2$'nin yeni kümelerini sıralayın ve böyle devam edin. (F1, Kısım 10.3 ve 10.4.)
11. $n \in f(n)$ ifadesi $n + 1$'in $n$'yi böldüğünü söyler ve bu yalnızca $n = 0$ için doğrudur. Böylece $D = \{1, 2, 3, \dots\}$. $n = 0$ için $f(0) = \mathbb{N}$ kümesi 0'ı içerir, $D$ ise içermez. $n \ge 1$ için $n$, $D$ içindedir ama $f(n)$ içinde değildir. İkinci kısım için $s_0, s_1, s_2, \dots$ 0'lardan ve 1'lerden oluşan dizilerin bir listesi olsun ve $t(n) = 1 - s_n(n)$ tanımlansın. O zaman $t$, her $s_n$'den $n$ yerinde ayrılır, bu yüzden liste $t$'yi kaçırır. Hiçbir liste bütün dizileri içermez. (F1, Kısım 10.5 ve 10.6.)
12. Cantor teoremi, her $A$ kümesi için $A$'dan $\mathcal{P}(A)$ üzerine bir örten fonksiyon olmadığını söyler. $U$ sorudaki gibi olsun. $U$ içinde $U$'nun alt kümesi olan her $x$'i $x$'e, diğer her $x \in U$'yu $\emptyset$'e gönderin. $U$'nun her $S$ alt kümesi $U$'nun bir elemanıdır ve kendisine gönderilir, bu yüzden dönüşüm $U$'dan $\mathcal{P}(U)$ üzerine örtendir. Bu, Cantor teoremiyle çelişir. Bölüm 1 bu argümanı, bütün kümelerin kümesinin olmadığını göstermek için kullanır. (F1, Kısım 4.7 ve 10.6.)
13. $A \preceq B$ ve $B \preceq A$ ise $A \approx B$ olur. $n \mapsto (n, 0)$ dönüşümü $\mathbb{N}$'den $\mathbb{N} \times \mathbb{N}$'ye bire bir bir fonksiyondur. $(m, n) \mapsto 2^m 3^n$ dönüşümü $\mathbb{N} \times \mathbb{N}$'den $\mathbb{N}$'ye bire bir bir fonksiyondur, çünkü asal çarpanlara ayırma tek türlüdür. Böylece $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$. (F1, Kısım 9.3 ve 10.7.)
14. Evet. $z = 1$ sayısı $s$'nin bir değeri değildir, çünkü her $2x$ değeri en az 2'dir. $s$ dönüşümü bire birdir. $P$'nin 1'i içeren ve $s$ altında kapalı olan bir alt kümesi, tümevarımla her $n$ için $2^n$'yi içerir, yani $P$'nin tamamıdır. Fonksiyon $g(n) = 2^n$'dir ve $\mathbb{N}$'den $P$'ye bire bir örtendir. (F1, Kısım 11.1.)
15. Bir ispat aşağıdadır.

    ```lean
    example {α : Type} (A B C : Set α) : A ∩ B ⊆ A ∪ C := by
      intro x hx
      left
      exact hx.1
    ```

    `intro x hx` satırı “$x \in A \cap B$ olsun” der ve `hx`, $x \in A \cap B$ olgusudur. Hedef o zaman $x \in A \cup C$ olur. `left` taktiği birleşimin sol tarafını seçer, böylece hedef $x \in A$ olur. `hx.1` terimi, $x \in A \cap B$ olgusunun ilk parçasıdır, yani $x \in A$'dır ve `exact` hedefi onunla kapatır. (F1, Kısım 12.2 ve 12.4.)
