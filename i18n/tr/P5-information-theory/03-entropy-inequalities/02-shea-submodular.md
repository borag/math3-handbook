---
title: Bir kümenin fonksiyonu olarak entropi
source: content/P5-information-theory/03-entropy-inequalities/02-shea-submodular.md
source_hash: "4310a0ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X_1, \ldots, X_n$, değerleri sonlu alfabelerde olan rastgele değişkenler olsun. $[n] = \{1, \ldots, n\}$ yazarız. Bir $S \subseteq [n]$ kümesi için $X_S$, $i \in S$ olan $X_i$ değişkenlerinin, artan indis sırasıyla yazılmış listesi olsun. Buna göre $X_{\{1, 3\}} = (X_1, X_3)$ ve $X_{[n]} = X^n$ olur. Boş küme için $X_\emptyset$ bir sabittir: tek bir değeri vardır, o da boş listedir.

Artık her $S$ kümesinin bir $H(X_S)$ sayısı vardır. $n$ değişken için bunlar $2^n$ sayıdır ve bu bölüm, bunların arasında hangi bağıntıların geçerli olduğunu sorar.

::: example ex:shea-table (Üç bit)
$(X_1, X_2, X_3)$, her biri $\frac14$ olasılıklı $000$, $001$, $011$ ve $111$ kelimelerinden biri olsun. O zaman $X_2$ hilesiz bir bittir. $X_1$ ve $X_3$ bitlerinin 1 değerini alma olasılıkları $\frac14$ ve $\frac34$'tür. Çiftlerin üçer değeri vardır ve bunların olasılıkları, uygun bir sırayla, $\frac12, \frac14, \frac14$'tür. Buna göre entropiler şunlardır:

| $S$ | $\emptyset$ | $\{1\}$ | $\{2\}$ | $\{3\}$ | $\{1, 2\}$ | $\{1, 3\}$ | $\{2, 3\}$ | $\{1, 2, 3\}$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $H(X_S)$ | 0 | 0.811 | 1 | 0.811 | 1.5 | 1.5 | 1.5 | 2 |

Daha büyük bir kümenin entropisi daha büyüktür. Ayrıca $\{1, 2\}$ ve $\{1, 3\}$ çiftlerinin toplamı $1.5 + 1.5 = 3$'tür. Birleşimleriyle kesişimlerinin toplamı ise $2 + 0.811 = 2.811$'dir ve bu daha azdır.
:::

Örneğin son satırı genel bir yasadır.

::: theorem thm:shea-submodular (Entropinin altmodülerliği) {lean="none: not in Mathlib"}
$X_1, \ldots, X_n$ sonlu alfabelerde değer alsın ve $S, T \subseteq [n]$ olsun.

1. $H(X_\emptyset) = 0$ olur ve $S \subseteq T$ ise $H(X_S) \le H(X_T)$ olur.
2. $H(X_S) + H(X_T) \ge H(X_{S \cup T}) + H(X_{S \cap T})$.
3. Madde 2'nin sol tarafı ile sağ tarafının farkı $H(X_{S \setminus T} \mid X_{S \cap T}) - H(X_{S \setminus T} \mid X_T)$ olur.
:::

Madde 2'ye **entropinin altmodülerliği** (submodularity of entropy) denir. @fig:shea-lattice bunu yukarıdaki tablo için gösteriyor.

::: proof
*Madde 1.* Bir sabitin entropisi 0'dır. $S \subseteq T$ ise $X_S$, $X_T$'nin bir fonksiyonudur ve @prop:entr-functions bize $H(X_S) \le H(X_T)$ verir.

*Madde 3.* $X_S$ listesi ile $(X_{S \cap T}, X_{S \setminus T})$ çifti birbirini belirler, bu yüzden entropileri aynıdır. Aynısı $X_{S \cup T}$ ile $(X_T, X_{S \setminus T})$ çifti için de geçerlidir. Zincir kuralı (@thm:entr-chain-rule) şunu verir:
$$ H(X_S) = H(X_{S \cap T}) + H(X_{S \setminus T} \mid X_{S \cap T}) , \qquad H(X_{S \cup T}) = H(X_T) + H(X_{S \setminus T} \mid X_T) . $$
İkinci denklemi birincisinden çıkarın ve $H(X_T)$ ile $H(X_{S \cap T})$'yi öteki tarafa geçirin.

*Madde 2.* $S \cap T$ kümesi $T$'nin bir parçasıdır, bu yüzden $X_T$, $(X_{S \cap T}, X_{T \setminus S})$ çiftidir. @thm:entr-conditioning içindeki madde 2 gereğince daha uzun olan koşul daha küçük entropiyi verir. Dolayısıyla madde 3'teki fark en az 0'dır.
:::

::: figure fig:shea-lattice {fig=p5-shea-lattice width=0.8}
$S = \{1, 2\}$ ve $T = \{1, 3\}$ kümeleri, birleşimleri ve kesişimleri ile @ex:shea-table içindeki entropiler. Orta sıradaki iki kümenin toplamı 3'tür. En üsttekiyle en alttakinin toplamı 2.811'dir.
:::

Üç durum teoremin neler içerdiğini gösterir.

- $S \subseteq T$ ise $S \setminus T$ boştur. Madde 3'teki iki terim de bir sabitin entropisidir ve madde 2, $H(X_S) + H(X_T) = H(X_T) + H(X_S)$ denklemidir. $S = T$ durumu buraya girer.
- $S \cap T = \emptyset$ ise $X_{S \cap T}$ koşulu bir sabittir ve hiçbir şeyi değiştirmez. Madde 2 alt toplamsallıktır: $H(X_S) + H(X_T) \ge H(X_S, X_T)$.
- $K$'nin dışındaki $i \ne j$ için $S = K \cup \{i\}$ ve $T = K \cup \{j\}$ ise madde 3, $H(X_i \mid X_K) - H(X_i \mid X_K, X_j)$ olur. Yeni $X_i$ değişkeni bir kümeye, o kümenin bir parçasına eklediğinden daha fazlasını eklemez.

Madde 3'teki farkın Kısım 2.3'te bir adı vardır. @eq:mutu-conditional-forms gereğince bu, $I(X_{S \setminus T}; X_{T \setminus S} \mid X_{S \cap T})$ koşullu bilgisidir. Demek ki madde 2'de eşitlik ancak ve ancak $X_{S \cap T}$'nin olasılığı pozitif olan her değeri verildiğinde $X_{S \setminus T}$ ile $X_{T \setminus S}$ bağımsız ise geçerlidir. @ex:shea-table içinde $\{1, 2\}$ ve $\{2, 3\}$ çiftleri $1.5 + 1.5 = 2 + 1$ verir. Burada $X_2$ verildiğinde $X_1$ ile $X_3$ bağımsızdır, çünkü o zaman ikisinden biri kesindir.

## Shannon eşitsizlikleri

Bütün $S$ ve $T$ kümeleri için madde 1 ve madde 2'yi alın, bunları negatif olmayan sayılarla çarpın ve toplayın. Bu yolla ortaya çıkan her eşitsizliğe *Shannon eşitsizlikleri*nden biri deriz. Üç değişken için bir örnek şudur:
$$ H(X_1, X_2) + H(X_1, X_3) + H(X_2, X_3) \ge 2 H(X_1, X_2, X_3) , $$
Bu, açılıştaki @eq:shea-three eşitsizliğidir. Onu elde etmek için madde 2'yi önce $\{1, 2\}$ ve $\{1, 3\}$ için, sonra $\{1\}$ ve $\{2, 3\}$ için kullanın:
$$ H(X_{12}) + H(X_{13}) \ge H(X_{123}) + H(X_1) , \qquad H(X_1) + H(X_{23}) \ge H(X_{123}) . $$
İki satırı toplayın ve $H(X_1)$'i sadeleştirin. Burada $X_{12}$, $X_{\{1, 2\}}$'nin kısa yazılışıdır.

Bu yolla ortaya çıkmayan doğru eşitsizlikler var mıdır? Cevabı @sec:shea-beyond verir. O zamana kadar başka bir şeye ihtiyacımız yoktur.

::: pitfall pit:shea-supermodular (Geri kalanlar koşul olunca eşitsizlik tersine döner)
Altmodülerlik, yeni bir değişkenin bir kümeye, o kümenin bir parçasına eklediğinden daha fazlasını eklemediğini söyler. Değişkenlerin *geri kalanını* içeren bir koşul ise tersi yönde davranır. $H(X_1) = 1$ olan iki $X_1 = X_2$ biti için $H(X_1 \mid X_2) = 0$ ve $H(X_2 \mid X_1) = 0$ olur, ama $H(X_1, X_2) = 1$'dir. Demek ki $S \mapsto H(X_S \mid X_{[n] \setminus S})$ alt toplamsal değildir. Bu fonksiyon $H(X_{[n]}) - H(X_{[n] \setminus S})$'ye eşittir ve onun için madde 2'deki bütün işaretler tersine döner.
:::

::: check chk:shea-submodular
1. $X_1$ ve $X_2$ bağımsız hilesiz bitler ve 2 modülüne göre $X_3 = X_1 + X_2$ olsun. Sekiz $H(X_S)$ sayısını listeleyin. Hangi $S$ ve $T$ için madde 2'deki fark 1'e eşittir?
2. Madde 2 ile $H(X_1, X_2, X_3) + H(X_2) \le H(X_1, X_2) + H(X_2, X_3)$ olduğunu gösterin.
3. $S \ne T$ olan $S \subseteq T$ için $H(X_S) = H(X_T)$ geçerli olabilir mi?
:::
