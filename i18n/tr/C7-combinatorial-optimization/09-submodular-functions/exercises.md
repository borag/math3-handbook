---
title: "Alıştırmalar"
source: content/C7-combinatorial-optimization/09-submodular-functions/exercises.md
source_hash: "ea7d0f36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:subm-three-elements {level=1}
$\{1, 2, 3\}$'ün alt kümeleri üzerindeki iki fonksiyonun değerleri şunlardır. Hangisi alt modülerdir?

| $S$ | $\emptyset$ | 1 | 2 | 12 | 3 | 13 | 23 | 123 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $f(S)$ | 0 | 3 | 2 | 4 | 2 | 4 | 3 | 4 |
| $g(S)$ | 0 | 2 | 2 | 3 | 2 | 3 | 3 | 5 |
:::

::: exercise exr:subm-concave-size {level=1}
$n \ge 1$ olmak üzere $g(0), \dots, g(n)$ sayılar olsun ve $S \subseteq \{1, \dots, n\}$ için $f(S) = g(\lvert S \rvert)$ olsun. $f$'nin ancak ve ancak $g(i + 1) - g(i)$ farkları hiçbir zaman büyümüyorsa alt modüler olduğunu gösterin.
:::

::: exercise exr:subm-two-corners {level=1}
$f$'nin $\emptyset$, 1, 2, 12 üzerindeki değerleri, $a + b \ge c$ olmak üzere $0, a, b, c$ olsun. $B(f)$'nin köşelerini bulun ve $a = 2$, $b = 1$, $c = 0$ için $B(f)$'yi çizin. Ne zaman yalnızca bir köşe vardır?
:::

::: exercise exr:subm-extension-size {level=1}
$f(S) = \lvert S \rvert$'nin ve $f(S) = \min(1, \lvert S \rvert)$'nin Lovász genişlemelerini bulun.
:::

::: exercise exr:subm-minimizers {level=2}
$S$ ve $T$, alt modüler bir $f$ fonksiyonunun değeri en küçük olan kümeleri olsun. $S \cup T$ ve $S \cap T$'nin de değerinin en küçük olduğunu gösterin.
:::

::: exercise exr:subm-entropy {level=2}
$e \in E$ için $X_e$'ler, aynı olasılık uzayı üzerinde sonlu sayıda değer alan rastgele değişkenler olsun. @ex:subm-families içindeki $H(S)$ entropisinin, $H(\emptyset) = 0$ olan alt modüler bir fonksiyon olduğunu gösterin. $\log t \le t - 1$'i kullanın.
:::

::: exercise exr:subm-largest-entries {level=2}
$1 \le k \le n$ olsun ve $s_k(w)$, $w \in \mathbb{R}^n$'nin en büyük $k$ elemanının toplamı olsun. $s_k$'nin alt modüler bir fonksiyonun Lovász genişlemesi olduğunu gösterin. $s_k$'nin dışbükey olduğu sonucunu çıkarın ve onu doğrusal fonksiyonların bir maksimumu olarak yazın.
:::

::: exercise exr:subm-uniform {level=2}
$n$ elemanlı bir $E$ kümesi üzerinde $f(S) = \min(r, \lvert S \rvert)$ olsun; burada $1 \le r \le n$ tam sayılardır. $B(f)$'yi az sayıda eşitsizlikle betimleyin. Köşelerini ve en küçük normlu noktasını bulun.
:::

::: exercise exr:subm-matroid-base {level=2}
$r$, $E$ üzerindeki bir matroidin rank fonksiyonu olsun. $B(r)$'nin, $B$ tabanlarının $\chi^B$ vektörlerinin dışbükey örtüsü olduğunu gösterin.
:::

::: exercise exr:subm-symmetric {level=2}
Bütün $S$'ler için $f(S) = f(E \setminus S)$ ise bir fonksiyon *simetriktir*. Simetrik alt modüler bir $f$ için $f(S) \ge f(\emptyset)$ olduğunu gösterin. Böyle bir $f$ hakkındaki hangi soru yine de ilginçtir?
:::

::: exercise exr:subm-pair-order {level=2}
1, 2, 3, 4 köşeleri üzerindeki bir çizgenin 12, 23, 34, 14 ve 13 ayrıtları vardır; kapasiteleri sırasıyla 3, 2, 4, 1 ve 2'dir. $f(S)$, $S$'nin kesiminin kapasitesi olsun. Köşeleri şöyle sıralayın. $v_1 = 1$ ve $W_1 = \{v_1\}$ ile başlayın. $i \ge 2$ için $v_i$, $f(W_{i-1} + v) - f(\{v\})$ sayısı en küçük olan bir $v \notin W_{i-1}$ köşesi ve $W_i = W_{i-1} + v_i$ olsun. Sırayı bulun. $\{v_4\}$'ün $v_3$ ile $v_4$ arasında bir en küçük kesim olduğunu kontrol edin. Bu sıra Kısım 4.8'de nedir?
:::

::: exercise exr:subm-costs {level=2}
$f$, $f(\emptyset) = 0$ olan monoton ve alt modüler bir fonksiyon olsun. Her $e$'nin bir $c_e > 0$ maliyeti vardır ve en çok $b$ harcayabiliriz; burada bütün $c_e \le b$'dir. $S = \emptyset$ ile başlayın. Ek değerinin maliyetine oranı en büyük olan bir eleman alın, bütçe izin veriyorsa ekleyin, vermiyorsa eleyin ve kalan elemanlarla bunu yineleyin. Sonucu en iyi tek elemanla karşılaştırın ve daha iyi olanı döndürün. Bunun optimumun en az $\tfrac12 (1 - \tfrac1e)$ katına ulaştığını gösterin. Tek eleman neden gereklidir?
:::

::: exercise exr:subm-lattice {level=3}
$\mathcal{F}$, $E$'nin boş olmayan alt kümelerinden oluşan ve $S \cap T \neq \emptyset$ olan bütün $S, T \in \mathcal{F}$ için $S \cup T$ ve $S \cap T$'yi de içeren bir aile olsun. $f : \mathcal{F} \to \mathbb{R}$ bu ikililer için $f(S) + f(T) \ge f(S \cup T) + f(S \cap T)$ koşulunu sağlasın. $\mathcal{L}$, $\emptyset$'yi ve $\mathcal{F}$'nin ayrık üyelerinin bütün birleşimlerini içersin. $S \in \mathcal{L}$ için $g(S)$, $S$'nin, parçaları $\mathcal{F}$'nin $S_i$ üyeleri olan bütün bölüntüleri üzerinden en küçük $\sum_i f(S_i)$ ve $g(\emptyset) = 0$ olsun.

1. $\mathcal{L}$'nin birleşim ve kesişim altında kapalı olduğunu ve $g$'nin $\mathcal{L}$ üzerinde alt modüler olduğunu gösterin.
2. $E$ bir çizgenin ayrıt kümesi olsun ve $F \neq \emptyset$ için $f(F)$, $F$'deki ayrıtların uçlarının sayısı eksi 1 olsun. $g$ nedir?
:::

::: exercise exr:subm-random-quarter {level=3}
$f \ge 0$, monoton olması gerekmeyen alt modüler bir fonksiyon olsun. Rastgele bir $R$ kümesi her $e \in E$'yi $\tfrac12$ olasılıkla ve bağımsız olarak içerir.

1. $h$, $A$'nın alt kümeleri üzerinde alt modüler olsun ve $A(p)$, $A$'nın her elemanını $p$ olasılıkla ve bağımsız olarak içersin. $h(A(p))$'nin ortalamasının en az $(1 - p) h(\emptyset) + p \, h(A)$ olduğunu gösterin.
2. $f(R)$'nin ortalamasının en az $\tfrac14 \max f$ olduğunu ve $\tfrac14$'ün daha büyük olamayacağını gösterin.
:::

::: exercise exr:subm-orientation {level=3}
$G = (V, E)$ bir çizge ve $d(v) \ge 0$ her köşe için bir tam sayı olsun. Ayrıtların, her $v$'ye tam olarak $d(v)$ yay girecek biçimde yönlendirilebilmesinin ancak ve ancak $d(V) = \lvert E \rvert$ ve bütün $U \subseteq V$ için $d(U) \ge \lvert E[U] \rvert$ ise mümkün olduğunu gösterin; burada $E[U]$, iki ucu da $U$'da olan ayrıtlardan oluşur. Bu $d$ vektörleri hangi taban politopuna aittir?
:::

::: exercise exr:subm-queyranne {level=4 source=queyranne1998}
$f$, $n \ge 2$ elemanlı $E$'nin alt kümeleri üzerinde simetrik alt modüler bir fonksiyon olsun. $\emptyset \neq S \neq E$ olan ve değeri en küçük olan bir $S$ kümesi arıyoruz. Elemanları @exr:subm-pair-order alıştırmasındaki gibi sıralayın: $v_1$ keyfîdir ve $v_i$'nin $f(W_{i-1} + v) - f(\{v\})$ sayısı en küçüktür.

1. Ayrık kümeler için $h(S, T) = f(S) + f(T) - f(S \cup T)$ koyun. $T \subseteq T'$ için $h(S, T) \le h(S, T')$ olduğunu gösterin.
2. $W_0 = \emptyset$ olmak üzere, $1 \le i < n$, $u \notin W_i$ ve $X \subseteq W_{i-1}$ için $f(W_i) + f(\{u\}) \le f(W_i \setminus X) + f(X + u)$ olduğunu ispatlayın. $i$ üzerinden tümevarım kullanın.
3. $v_n$'yi içeren ve $v_{n-1}$'i içermeyen bütün kümeler arasında $\{v_n\}$'nin değerinin en küçük olduğu sonucunu çıkarın. En küçük değer için $O(n^3)$ soru soran bir algoritma betimleyin.
4. Onu Kısım 4.8'in algoritmasıyla karşılaştırın.
:::

::: exercise exr:subm-random-cuts {level=2 compute=true}
$n$ köşeli, her ayrıtın $4/n$ olasılıkla bulunduğu ve kapasitesinin 1 ile 9 arasında olduğu rastgele bir çizge alın. Kesim fonksiyonuna, elemanları $-15$ ile 15 arasında rastgele olan modüler bir fonksiyon ekleyin. $n = 10, 20, 40, 80$ için @alg:subm-minimum-norm ile bir en küçük küme bulun ve değeri bir en büyük akışla kontrol edin. Kaç tur ve kaç soru gerekir?
:::

::: exercise exr:subm-lean-forms {level=2 lean=true}
Bir `f : Finset α → ℝ` fonksiyonu için @prop:subm-diminishing önermesinin 1. ve 2. maddelerinin denk olduğunu Lean'de ifade edin ve ispatlayın.
:::

## Konuşalım

- *Öğretin.* Dükkânlar ve bloklarla bir çizim yaparak, dükkânlar çoksa bir dükkân daha açmanın neden daha az yardım ettiğini bir arkadaşınıza açıklayın. Sonra en büyük ve en küçük değeri sorun. Hangi soru daha kolaydır?
- Hayatınızda ikincisi birincisinden daha az veren şey nerede var? Daha çok verdiği bir örnek var mı?
- Hiçbir grup kendi maliyetinden fazlasını ödemiyorsa maliyetlerin paylaşımı adildir. Bu yeterli mi? Taban politopunun hangi köşesini ya da köşelerin arasındaki hangi noktayı seçerdiniz?
- Proje: Kasabanızın bir haritasını ve bir kütüphane için on olası yer alın. Açgözlü seçimle üç tanesini seçin, sonra en iyi üçünü bulun. Neyi saydınız ve bu sayım neyi dışarıda bıraktı?
