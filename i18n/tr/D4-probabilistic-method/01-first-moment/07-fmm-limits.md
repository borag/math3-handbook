---
title: "Hamilton yolları ve beklenen değerin sınırları"
source: content/D4-probabilistic-method/01-first-moment/07-fmm-limits.md
source_hash: "01ac2a8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Son uygulama beklenen değeri öbür yönde kullanır: bir sayım, en az bir yerde beklenen değerinden küçük değildir. Sonra beklenen değerin bize söyleyemediği şeylere bakarız.

## Szele teoremi

Bir turnuvanın [[hamiltonian-path|Hamilton yolu]], bütün oyuncuların, her $i$ için $v_i$'nin $v_{i+1}$'i yendiği bir $v_1, \dots, v_n$ sırasıdır. Rédei her turnuvanın bir Hamilton yolu olduğunu (@thm:dig-redei), üstelik bunların sayısının tek sayı olduğunu ispatladı. Bir turnuvanın kaç Hamilton yolu olabilir? Geçişli turnuvanın tam olarak bir tane vardır. 1943'te Szele en büyük sayıyı sordu ve ilk alt sınırı rastgele bir turnuvayla buldu [@szele1943].

::: proposition prop:fmm-szele (Szele) {lean="none: a double count of Hamiltonian paths over all tournaments; the proof is long"}
Her $n \ge 1$ için, $n$ oyunculu ve en az $n!/2^{n-1}$ Hamilton yolu olan bir turnuva vardır.
:::

::: proof
$1, \dots, n$ oyuncuları üzerinde, her oyunun sonucu hilesiz bir parayla belirlenen rastgele bir turnuva seçin. Oyuncuların $n!$ sırasından her $\sigma = (v_1, \dots, v_n)$ için $A_\sigma$, $i = 1, \dots, n - 1$ için $v_i$'nin $v_{i+1}$'i yenmesi olayı olsun. Bunlar $n - 1$ farklı oyundur, dolayısıyla $\mathbb{P}(A_\sigma) = 2^{-(n-1)}$. Hamilton yollarının sayısı $X$, gerçekleşen $A_\sigma$ olaylarının sayısıdır. @eq:fmm-mean-count gereğince
$$
\mathbb{E} X = \sum_\sigma \mathbb{P}(A_\sigma) = \frac{n!}{2^{n-1}},
$$
olur ve @prop:dp-first-moment gereğince $X \ge n!/2^{n-1}$ olan bir turnuva vardır.
:::

`examples/D4/tournament` paketinin `HamPaths` fonksiyonu, Hamilton yollarını oyuncu kümeleri üzerinde dinamik programlamayla sayar. $n = 3, 4, 5, 6$ için sınır $1.5$, $3$, $7.5$ ve $22.5$, gerçek en büyük değerler ise $3$, $5$, $15$ ve $45$'tir. @fig:fmm-opening ile gösterilen $Q_7$ turnuvasının 189 Hamilton yolu vardır; sınır ise $7!/2^6 = 78.75$'tir. Alon, bir $c$ sabiti için, $n$ oyunculu hiçbir turnuvanın $c \, n^{3/2} \, n!/2^{n-1}$'den çok Hamilton yolu olmadığını ispatladı. Demek ki rastgele turnuva, $n$'ye göre polinom bir çarpan farkıyla en iyisidir.

## Büyük bir beklenen değer ve sıfır olan bir sayım

Birinci moment yönteminin iki yarısı vardır ve bunlar eşdeğer değildir. $\mathbb{E} X < 1$ ise $\mathbb{P}(X = 0) > 0$ olur. $\mathbb{E} X$ büyükse $\mathbb{P}(X > 0)$'ın 1'e yakın olmasını isteyebiliriz, ama beklenen değer bunu vermez. Bir sayımın beklenen değeri, seyrek bir olay üzerinde devasa olduğu için de büyük olabilir.

İşte doğal bir örnek. $G$, $n$ köşeli ve $\binom{n}{2}$ ikilinin her birinin birbirinden bağımsız olarak $p$ olasılıkla ayrıt olduğu rastgele bir çizge olsun. $H$, $K_4$'e, $K_4$'ün bir köşesine bağlı bir köşe daha eklenerek elde edilen çizge olsun. 5 köşesi ve 7 ayrıtı vardır. $X$, $H$'nin $G$ içindeki kopyalarının sayısı, $Y$ ise $K_4$ kopyalarının sayısı olsun. $H$'nin bir kopyası 5 köşe kaplar ve 7 ayrıt gerektirir, dolayısıyla
$$
\mathbb{E} X \ge c_1 n^5 p^7, \qquad \mathbb{E} Y \le n^4 p^6,
$$
olur; burada $c_1 > 0$ bir sabittir ve $n \ge 5$'tir. $p = n^{-0.7}$ alın. O zaman $\mathbb{E} X \ge c_1 n^{0.1} \to \infty$, buna karşılık $\mathbb{E} Y \le n^{-0.2} \to 0$ olur. $H$'nin her kopyası bir $K_4$ kopyası içerir, bu yüzden @eq:fmm-first-moment gereğince
$$
\mathbb{P}(X > 0) \le \mathbb{P}(Y > 0) \le \mathbb{E} Y \le n^{-0.2} \to 0.
$$
Demek ki $X$'in beklenen değeri sonsuza ıraksar, $X = 0$ olma olasılığı ise 1'e yakınsar. Beklenen değer büyüktür, çünkü $G$'nin bir $K_4$ içerdiği seyrek olay üzerinde o $K_4$'ün birçok sarkan köşesi vardır.

@fig:fmm-mean içinde aynı şey ters yönde olur: tek renkli $K_4$ sayısının beklenen değeri $74.375$'tir, ama sayı $0$ olabilir.

Bir sayımın yüksek olasılıkla pozitif olduğunu ispatlamak için beklenen değerinden fazlası gerekir. Bölüm 3, $\mathbb{P}(X = 0)$'ı varyansla sınırlar: $\mathbb{P}(X = 0) \le \operatorname{Var} X / (\mathbb{E} X)^2$; bu, ikinci moment yöntemidir. Bu yöntem, bir yapının kopyaları neredeyse bağımsız olduğunda uygulanır; yukarıdaki $H$ için bu geçerli değildir. Bölüm 2 birinci momentte kalır ama rastgele nesneyi onarır: hiç kusur olmamasını istemek yerine kusurları siler.

## Bölümün ele almadıkları

Bölüm 5'in yerel lemması, ayrıtları az sayıda başka ayrıtla kesişen hiperçizgeleri boyar; Bölüm 11 de bu bölümün birkaç ispatını deterministik algoritmalara dönüştürür. @rem:fmm-paley içindekiler gibi açık inşalar karakter toplamları gerektirir; bu cilt bunları geliştirmez. Olimpiyat kombinatoriği cildinin Bölüm 6'sı bu tür ortalama argümanlarını iki kez sayma olarak yazar.

::: check chk:fmm-limits
1. 4 oyunculu rastgele bir turnuvada Hamilton yollarının beklenen sayısı kaçtır?
2. Bir $X$ sayımı için $\mathbb{E} X = 100$'dür. $\mathbb{P}(X = 0)$ olasılığı $0.99$ olabilir mi? Bir örnek verin.
3. Yukarıdaki $H$'nin her kopyası neden bir $K_4$ kopyası içerir ve bu neden $\mathbb{P}(X > 0) \le \mathbb{P}(Y > 0)$ verir?
:::
