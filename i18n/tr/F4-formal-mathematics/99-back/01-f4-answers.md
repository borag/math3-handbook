---
title: Testin cevapları
source: content/F4-formal-mathematics/99-back/01-f4-answers.md
source_hash: "3081fc04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:f4-are-you-ready testinin cevaplarıdır. Her cevabın ardından parantez içinde, o beceriyi öğreten F1 ya da A1 kısmı yazılıdır. Bir soruyu kaçırdıysanız o kısmı okuyun, sonra soruyu yeniden yapın.

1. Evet. $\neg q \to \neg p$ önermesi $p \to q$ önermesinin karşıt tersidir ve ikisi mantıksal olarak denktir. Bu yüzden $p \to q$ doğru olduğunda $\neg q \to \neg p$ de doğrudur ve aralarındaki koşullu önerme doğruluk tablosunun dört satırında da doğrudur. (F1, Kısım 1.4 ve 1.5.)
2. Öyle bir $\varepsilon > 0$ vardır ki her $N$ için $|a_n| \ge \varepsilon$ olan bir $n \ge N$ vardır. (F1, Kısım 2.3.)
3. $n$ tek sayı olsun, yani bir $k$ tam sayısı için $n = 2k + 1$ olsun. O zaman $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$ olur ve $2k^2 + 2k$ bir tam sayıdır, dolayısıyla $n^2$ tek sayıdır. (F1, Kısım 3.2.)
4. $n = 1$ için iki taraf da 1'dir. Bir $n \ge 1$ için $1 + 3 + \dots + (2n - 1) = n^2$ olduğunu varsayın. İki tarafa bir sonraki tek sayıyı, $2(n + 1) - 1 = 2n + 1$ sayısını ekleyin. Sağ taraf $n^2 + 2n + 1 = (n + 1)^2$ olur ve bu, $n + 1$ için istenen eşitliktir. Tümevarımla, eşitlik her $n \ge 1$ için doğrudur. (F1, Kısım 7.2.)
5. $1! = 1 \cdot 0! = 1$, $2! = 2 \cdot 1! = 2$, $3! = 3 \cdot 2! = 6$ ve $4! = 4 \cdot 3! = 24$. Özyineleme teoremi, bir başlangıç değeri ile bir sonraki değer için bir kuralın doğal sayılar üzerinde tek bir fonksiyon verdiğini söyler. (F1, Kısım 7.5 ve 11.1.)
6. $x \in A \cap (B \cup C)$ olsun. O zaman $x \in A$ ve $x \in B$ ya da $x \in C$ olur. Birinci durumda $x \in A \cap B$, ikinci durumda $x \in A \cap C$ olur, yani $x$ bu ikisinin birleşimindedir. Diğer kapsama için $x \in (A \cap B) \cup (A \cap C)$ olsun. Her iki durumda da $x \in A$ olur ve $x$, $B$'de ya da $C$'dedir, yani $x \in A \cap (B \cup C)$ olur. İki kümenin elemanları aynıdır, dolayısıyla kümeler eşittir. (F1, Kısım 4.2 ve 4.4.)
7. Görüntü $f([-1, 2]) = [0, 4]$'tür, çünkü $x^2$ bu aralıkta 0'dan ($x = 0$'da) 4'e kadar ($x = 2$'de) bütün değerleri alır. Ters görüntü $f^{-1}([1, 4]) = [-2, -1] \cup [1, 2]$'dir. Fonksiyon birebir değildir, çünkü $f(-1) = f(1)$. (F1, Kısım 5.2 ve 5.4.)
8. $f : A \to B$ ve $g : B \to C$ birebir olsun ve $g(f(x)) = g(f(y))$ olduğunu varsayın. $g$ birebir olduğundan $f(x) = f(y)$ olur. $f$ birebir olduğundan $x = y$ olur. Dolayısıyla $g \circ f$ birebirdir. (F1, Kısım 5.3 ve 5.4.)
9. Yansıyan: 3, $a - a = 0$ sayısını böler. Simetrik: $a - b = 3k$ ise $b - a = 3(-k)$ olur. Geçişken: $a - b = 3k$ ve $b - c = 3l$ ise $a - c = 3(k + l)$ olur. Üç sınıf; 3'ün katları, $3k + 1$ biçimindeki tam sayılar ve $3k + 2$ biçimindeki tam sayılardır. (F1, Kısım 6.2 ve 6.3 ile Kısım 9.4.)
10. Başlangıçtaki hedef $p \land q$'dur. `constructor` taktiği onu $p$ ve $q$ olmak üzere iki hedefe ayırır, çünkü $p \land q$ ispatı, $p$ ispatı ile $q$ ispatının bir araya gelmesidir. `· exact hp` satırı birinci hedefi `hp : p` hipoteziyle kapatır, `· exact hq` satırı ise ikinci hedefi `hq : q` ile kapatır. (F1, Kısım 12.4.)
11. Dosya derlenir ve bildirimin `sorry` kullandığını söyleyen bir uyarı verilir. `#print axioms` komutu, yanlış olanlar da dahil her önermeyi ispatlayan `sorryAx` aksiyomunu listeler. Yani teorem ispatlanmış değildir. (F1, Kısım 12.6.)
12. $(0, 0, 0)$ vektörü kümededir. $x + y + z = 0$ ve $x' + y' + z' = 0$ ise toplamın koordinatlarının toplamı $0 + 0 = 0$ olur ve bir $c$ skaleri için $c(x, y, z)$ vektörünün koordinatlarının toplamı $c \cdot 0 = 0$ olur. Dolayısıyla küme bir alt uzaydır. $y$ ve $z$ serbest değişkenlerdir ve $x = -y - z$ olur, bu yüzden $(-1, 1, 0)$ ve $(-1, 0, 1)$ bir taban oluşturur ve boyut 2'dir. (A1, Kısım 4.3, 5.3 ve 5.4.)
13. $T$'nin çekirdeği, $T(v) = 0$ olan $v \in V$ vektörlerinin kümesidir ve görüntü, $v \in V$ için bütün $T(v)$ değerlerinin kümesidir. $T(0) = 0$ olduğundan çekirdek 0'ı içerir. $T(u) = 0$ ve $T(v) = 0$ ise $T(u + v) = T(u) + T(v) = 0$ ve $T(cu) = cT(u) = 0$ olur. Dolayısıyla çekirdek bir alt uzaydır. (A1, Kısım 6.2.)
14. $V$ sonlu boyutlu olmak üzere $T : V \to W$ doğrusal dönüşümü için $\dim V = \dim \ker T + \dim \operatorname{im} T$ olur. Burada $T(1, 0, 0, 0) = (1, 0)$ ve $T(0, 0, 1, 0) = (0, 1)$ olduğundan görüntü $\mathbb{R}^2$'dir ve boyutu 2'dir. O zaman çekirdeğin boyutu $4 - 2 = 2$ olur ve $(1, -1, 0, 0)$ ile $(0, 0, 1, -1)$ vektörleri onun bir tabanını oluşturur. (A1, Kısım 6.3.)
15. Sütunlar $T(1, 0) = (1, 3)$ ve $T(0, 1) = (2, 0)$ olduğundan matris $A = \begin{bmatrix} 1 & 2 \\ 3 & 0 \end{bmatrix}$ olur. $T \circ T$ dönüşümünün matrisi $A^2 = \begin{bmatrix} 7 & 2 \\ 3 & 6 \end{bmatrix}$ olur. (A1, Kısım 6.4.)
