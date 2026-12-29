---
title: Bir ispatın içindeki program
source: content/F13-proof-theory/07-dialectica/01-dial-opening.md
source_hash: "ef5de308"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayılardan sayılara giden herhangi bir $f$ fonksiyonu alın ve $f(0), f(1), f(2), \dots$ değerlerine birbiri ardına bakın. Bunlar sonsuza kadar azalamaz. Demek ki bir yerde, bir sonraki değer daha küçük değildir:
$$ \text{her } f \colon \mathbb{N} \to \mathbb{N} \text{ için, şunu sağlayan bir } i \text{ vardır: } f(i) \le f(i + 1) . $$ {#eq:dial-no-descent}
Burada bu ifadenin iki ispatı vardır. İkisi de doğru, ikisi de kısadır. Yalnızca biri size nereye bakacağınızı söyler.

## İki ispat

*Birinci ispat.* $f$'nin değerlerinin kümesi boş değildir, dolayısıyla bir en küçük $m$ elemanı vardır. $f(i) = m$ olan bir $i$ yeri alın. $f(i + 1)$ sayısı da bir değerdir, bu yüzden $f(i) = m \le f(i + 1)$.

*İkinci ispat.* Sırayla $i = 0, 1, 2, \dots$ sayılarına bakın ve $f(i) \le f(i + 1)$ olan ilk $i$'de durun. Durmadığımız sürece değer her adımda en az 1 düşer. $j$ adımdan sonra en çok $f(0) - j$'dir. Bir değer hiçbir zaman 0'ın altında değildir, bu yüzden $0, 1, \dots, f(0)$ yerlerinden birinde dururuz.

::: example ex:dial-two-proofs (5, 3, 2, 2 değerleri)
$f$, $5, 3, 2, 2$ değerleriyle başlasın. İkinci ispat önce $5 \le 3$, sonra $3 \le 2$, sonra $2 \le 2$ karşılaştırmasını yapar. Son karşılaştırma doğrudur, bu yüzden üç karşılaştırmadan sonra $i = 2$ ile durur. $f(0) = 5$ olduğundan altı karşılaştırmanın yettiğini başlamadan önce biliyordu.

Birinci ispat ne der? Sonraki bütün değerler 2 ya da daha büyükse en küçük değer 2'dir ve $i = 2$ olası bir cevaptır. Ama dört değer bunu göstermez. $f(1000) = 0$ ve öbür bütün $n \ge 2$ için $f(n) = 2$ olduğunu varsayalım. O zaman en küçük değer 0'dır ve birinci ispatın verdiği tek yer $i = 1000$'dir (@fig:dial-opening). Onu bulmak için bin değere bakmanız gerekir ve o zaman bile daha sonraki hiçbir değerin daha küçük olmadığından emin olamazsınız.
:::

Birinci ispatın sorunu aramanın uzun sürmesi değildir. Bu arama için hiçbir program yoktur.

::: proposition prop:dial-no-minimum (Hiçbir program en küçük değeri bulmaz) {lean="none: planned in math3-lean on Nat.Partrec.Code"}
Tam bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonunun bir programını alıp $f$'nin en küçük değerini aldığı bir yeri veren bir program yoktur.
:::

::: proof
Bir $e$ programı için, $e$, $e$ girdisinde en çok $s$ adım sonra durmuşsa $f_e(s) = 0$, durmamışsa $f_e(s) = 1$ olsun. $f_e$ için bir program $e$'den hesaplanabilir. $i$, $f_e$'nin en küçük değerini aldığı bir yerse, ancak ve ancak $f_e(i) = 0$ ise $e$, $e$ girdisinde durur. Demek ki $i$'yi bulan bir program durma problemine karar verirdi ve @thm:halt-halting bunun olanaksız olduğunu söyler.
:::

## Ne kaybolur, ne kalır

Demek ki birinci ispat, hiçbir makinenin bulamadığı bir şey kullanır. Ama onunla ne yaptığına bakın. Bütün $k$'ler için $f(i) \le f(k)$ olan bir $i$ yeri alır, sonra bunu yalnızca bir tek $k$ için, $i + 1$ sayısı için kullanır. Bu kullanım için, sorulacak o bir soruyu geçen bir yer yeterince iyidir. Soru, $i$'ye bakıp bir $k = K(i)$ sayısıyla cevap veren bir $K$ fonksiyonuysa, bize gereken yalnızca şudur:
$$ \text{her } K \text{ için, şunu sağlayan bir } i \text{ vardır: } f(i) \le f(K(i)) . $$ {#eq:dial-weak-minimum}
Böyle bir $i$ bulunabilir. $i = 0$ ile başlayın. $f(K(i)) < f(i)$ ise $i$'den $K(i)$'ye gidin ve bunu tekrarlayın. Değer her seferinde düşer, bu yüzden en çok $f(0)$ hamleden sonra testi geçen bir $i$'de dururuz. $K(i) = i + 1$ için bu, ikinci ispatın programıdır.

Bölümün örüntüsü budur. Klasik bir ispat, hiçbir programın bulmadığı bir nesne kullanır. “Bütün $k$'ler için iyi olan bir $i$ vardır” yerine “sormanın her $K$ yolu için, $K$'nin sorusu için iyi olan bir $i$ vardır” koyarız. @sec:dial-computing kısmında bir makine bunu, yukarıda yazıldığı biçimiyle birinci ispat için, adım adım yapar. Bulduğu program, az önce gördüğünüz yürüyüştür.

Bu, Peano aritmetiğindeki her ispat için işleyebilir mi? Cevap evettir ve iki fikir gerektirir.

- *Delil.* F7'nin Kısım 3.1'i Brouwer, Heyting ve Kolmogorov'un okumasını açıkladı (@sec:cuho-bhk). “Her $x$ için bir $y$ vardır” için delil, her $x$'i bir $y$'ye çeviren bir yöntemdir. $A \rightarrow B$ için delil, $A$ için delili $B$ için delile çeviren bir yöntemdir. Bu bölümde “yöntem” sözcüğü üç kez kesin bir anlam kazanır. Yöntem önce bir programdır (@sec:dial-realizability), sonra T sisteminin bir terimidir (@sec:dial-modified), sonra da karşı örnekler üreten ikinci bir terimle birlikte bir terimdir (@sec:dial-interpretation).
- *Çeviri.* Klasik ispatlar, örneğin çelişkiyle ispatlar, bu anlamda delil vermez. Bu yüzden onları önce sezgici ispatlara çeviririz (@sec:dial-heyting). $P$'yi bir programın kontrol edebildiği “her $x$ için, $P(x, y)$ olan bir $y$ vardır” cümlelerinde yolda hiçbir şey kaybolmaz (@sec:dial-friedman).

::: check chk:dial-opening

1. $f(n)$, $n \le 4$ için $(n - 4)^2$ sayısı, $n > 4$ için $0$ olsun. İkinci ispat hangi $i$'yi bulur? Birinci ispattan hangi $i$'ler çıkabilir?
2. @eq:dial-weak-minimum için yürüyüşü $K(i) = 2i + 1$ ve $f = 7, 6, 9, 4, 8, 8, 8, 4, 4, \dots$ değerleriyle yapın.
3. @prop:dial-no-minimum ispatındaki $f_e$ programı neden her zaman, $e$, $e$ girdisinde durmasa da, durur?
:::
