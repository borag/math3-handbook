---
title: "Küp üzerinde dışbükey bir fonksiyon"
source: content/C7-combinatorial-optimization/09-submodular-functions/04-subm-lovasz-extension.md
source_hash: "5678d765"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E$'nin bir alt kümesi, $[0, 1]^E$ küpünün bir köşesidir: $\chi^S$ vektörünün elemanı $e \in S$ için 1, öbür elemanlar için 0'dır. Demek ki kümeler üzerindeki bir $f$ fonksiyonu küpün köşelerinde değerler verir. Analiz ve dışbükeylik yardım edebilsin diye, köşelerin arasındaki noktalara da değerler verebilir miyiz?

Köşeleri 1, 2, 3 olan ve kapasitesi 1 olan iki ayrıtı bulunan yolu alın ve $f(U)$, $U$'nun kesiminin kapasitesi olsun. $\emptyset$, 1, 2, 3 için değerler 0, 1, 2, 1'dir; 12, 13, 23, 123 için ise 1, 2, 1, 0'dır. $w = (0.5, 0.2, 0.9)$'daki değer ne olmalıdır? Bir $t$ sayısı 0'dan 1'e yükselsin ve $w_e \ge t$ olan elemanların kümesine bakın. @fig:subm-level-sets bu kümenin nasıl küçüldüğünü gösterir.

::: figure fig:subm-level-sets {fig=c7-subm-level-sets width=0.75}
$w = (0.5, 0.2, 0.9)$'un elemanları sütunlar olarak. Kesikli çizgiler 0.2, 0.5 ve 0.9 düzeyleridir. İki çizgi arasında, bu düzeye ulaşan elemanlar bir küme oluşturur ve $\{1, 2, 3\}$, $\{1, 3\}$, $\{3\}$ kümeleri bir zincir oluşturur. Sağda yol için $f$'nin değerleri vardır.
:::

$t$'yi $[0, 1]$'den, eşit uzunluklara eşit şans vererek rastgele seçin. $t$, 0.2 olasılıkla en alttaki şeritte, 0.3 olasılıkla bir sonrakinde, 0.4 olasılıkla üçüncüdedir. 0.9'un üstünde küme boştur. Demek ki $f$'nin bütün düzeyler üzerinden ortalaması şudur:
$$ 0.2 \cdot f(\{1, 2, 3\}) + 0.3 \cdot f(\{1, 3\}) + 0.4 \cdot f(\{3\}) = 0 + 0.6 + 0.4 = 1.0 . $$ {#eq:subm-path-value}
İstediğimiz değer bu ortalamadır. Aynı sayı açgözlü algoritmada ortaya çıkar ve tanım için o biçimi kullanırız, çünkü bütün vektörler için işe yarar.

::: definition def:subm-lovasz-extension (Lovász genişlemesi)
$f$, sonlu bir $E$ kümesinin alt kümelerinden $\mathbb{R}$'ye, $f(\emptyset) = 0$ olan bir fonksiyon ve $n = \lvert E \rvert \ge 1$ olsun. $w \in \mathbb{R}^E$ için elemanları $w_{e_1} \ge \dots \ge w_{e_n}$ olacak biçimde sıralayın ve $E_i = \{e_1, \dots, e_i\}$ olsun. $f$'nin **Lovász genişlemesi** (Lovász extension), şu $\hat f \colon \mathbb{R}^E \to \mathbb{R}$ fonksiyonudur:
$$ \hat f(w) = \sum_{i=1}^{n-1} (w_{e_i} - w_{e_{i+1}}) f(E_i) + w_{e_n} f(E) = \sum_{i=1}^{n} w_{e_i} \bigl( f(E_i) - f(E_{i-1}) \bigr) . $$ {#eq:subm-extension}
:::

İki toplam, açgözlü vektörle okunan @eq:subm-abel gereğince eşittir. $f$ fonksiyonunun alt modüler olması gerekmez. $w$'nin eşit elemanları birden çok sıraya izin verir. Ama o zaman eşit elemanları bölen her kümenin $w_{e_i} - w_{e_{i+1}}$ çarpanı 0'dır. Öbür $E_i$ kümeleri, bir $t$ sayısı için $w_e \ge t$ olan bütün elemanlardan oluşur ve sıraya bağlı değildir. Demek ki $\hat f$ iyi tanımlıdır. $f(\emptyset) \neq 0$ için $f - f(\emptyset)$'yi genişletin.

::: example ex:subm-path-extension (Bir yolun kesim fonksiyonu)
$w = (0.5, 0.2, 0.9)$ için sıra 3, 1, 2'dir. Ek değerler $f(\{3\}) = 1$, sonra $f(\{1, 3\}) - f(\{3\}) = 1$, sonra $0 - 2 = -2$'dir. Demek ki @eq:subm-path-value eşitliğindeki gibi $\hat f(w) = 0.9 \cdot 1 + 0.5 \cdot 1 - 0.2 \cdot 2 = 1.0$'dır.

Kesimler için daha kısa bir biçim vardır. $u$ ile $v$ arasındaki bir ayrıt, ancak ve ancak $t$, $w_u$ ile $w_v$ arasındaysa $t$ düzeyinin kesimindedir. Demek ki kapasitesinin $\lvert w_u - w_v \rvert$ katını ekler ve burada $\lvert 0.5 - 0.2 \rvert + \lvert 0.2 - 0.9 \rvert = 0.3 + 0.7 = 1.0$ elde ederiz.
:::

## Dört özellik

Bunlar $f(\emptyset) = 0$ olan her $f$ fonksiyonu için geçerlidir.

1. Her $S$ için $\hat f(\chi^S) = f(S)$'dir. Azalan bir sırada $S$'nin elemanları önce gelir. $\emptyset \neq S \neq E$ için 0 olmayan tek çarpan $S$'ye aittir ve 1'dir. $S = E$ için geriye yalnızca $w_{e_n} = 1$ kalır, $S = \emptyset$ için ise bütün terimler 0'dır.
2. Her $\lambda \ge 0$ sayısı için $\hat f(\lambda w) = \lambda \hat f(w)$'dir, çünkü sıra aynı kalır ve bütün çarpanlar $\lambda$ ile çarpılır.
3. $w \in [0, 1]^E$ için
$$ \hat f(w) = \int_0^1 f(\{e : w_e \ge t\}) \, dt . $$ {#eq:subm-level-sets}
İntegralin altındaki küme $t \le w_{e_n}$ için $E$, $w_{e_{i+1}} < t \le w_{e_i}$ için $E_i$, daha büyük $t$ için ise $\emptyset$'dir. Bu aralıkların uzunlukları @eq:subm-extension içindeki çarpanlardır.
4. *$\hat f$'nin küp üzerindeki en küçük değeri $f$'nin en küçük değeridir.* Madde 3 gereğince $\hat f(w)$, $f$'nin değerlerinin bir ortalamasıdır, dolayısıyla en az en küçük değer kadardır. Madde 1 gereğince en küçük değere bir köşede ulaşılır.

Madde 4 kümeyi bile verir. Küpün bir $w$ noktası için $\emptyset, E_1, \dots, E_n$ kümelerinden birinin değeri en çok $\hat f(w)$'dir. Demek ki küpün iyi bir noktası, hiçbir kayıp olmadan bir kümeye yuvarlanır.

Peki küp üzerindeki en küçük değeri hangi $f$ için bulabiliriz? Alt modülerlik burada devreye girer. @fig:subm-extension iki eleman üzerindeki iki fonksiyonu gösterir.

::: figure fig:subm-extension {fig=c7-subm-extension width=0.95}
Birim kare üzerinde iki Lovász genişlemesi. Her grafiğin, noktalı köşegenin üzerinde birleşen iki düz parçası vardır. (a) Alt modüler bir fonksiyon için parçalar bir vadi oluşturur ve genişleme dışbükeydir. (b) Burada $f(\{1\}) + f(\{2\}) < f(\{1, 2\})$'dir. Parçalar bir sırt oluşturur ve genişleme dışbükey değildir.
:::

::: theorem thm:subm-convex (Lovász: alt modüler olmak dışbükey olmak demektir) {lean="none: Mathlib has no Lovász extension; checked by the Go tests"}
$f$, sonlu bir $E \neq \emptyset$ kümesinin alt kümelerinden $\mathbb{R}$'ye, $f(\emptyset) = 0$ olan bir fonksiyon olsun. $\hat f$ Lovász genişlemesi ancak ve ancak $f$ alt modüler ise dışbükeydir. Bu durumda
$$ \hat f(w) = \max \{wx : x \in B(f)\} \qquad \text{her vektör için: } w \in \mathbb{R}^E . $$ {#eq:subm-support}
:::

::: proof
$f$ alt modüler olsun. @thm:subm-greedy içindeki @eq:subm-greedy-value sayısı $\hat f(w)$'dir. Bu, @eq:subm-support eşitliğidir. Sabit her $x$ için $w \mapsto wx$ fonksiyonu doğrusaldır ve doğrusal fonksiyonların bir maksimumu dışbükeydir (@prop:cvxf-supremum).

Tersine, $\hat f$ dışbükey olsun ve $A, B \subseteq E$ olsun. $w = \chi^A + \chi^B$ vektörünün elemanı $A \cap B$ üzerinde 2, kümelerin tam olarak birinde bulunan elemanlarda 1, geri kalan yerde 0'dır. Demek ki azalan bir sıra önce $A \cap B$'yi, sonra $A \cup B$'nin geri kalanını alır. $A \cap B$ ve $A \cup B$ kümeleri farklıysa ve boş değilse her birinin çarpanı 1'dir. Eşitlerse bu kümenin çarpanı 2'dir ve $f(\emptyset) = 0$ olduğundan $\emptyset$ hiçbir şey eklemez. Bütün durumlarda $\hat f(w) = f(A \cap B) + f(A \cup B)$'dir. Özellik 2 ve dışbükeylik gereğince
$$ f(A \cap B) + f(A \cup B) = \hat f(\chi^A + \chi^B) = 2 \hat f \bigl( \tfrac12 \chi^A + \tfrac12 \chi^B \bigr) \le \hat f(\chi^A) + \hat f(\chi^B) = f(A) + f(B) . $$
:::

Demek ki alt modüler bir fonksiyonu $2^n$ küme üzerinde minimize etmek, dışbükey bir fonksiyonu bir küp üzerinde minimize etmektir; değer aynıdır ve yuvarlama hiçbir şey kaybettirmez. Sonraki kısım bunu sertifikalı bir teoreme dönüştürür. @eq:subm-support formülü ise daha fazlasını söyler: taban politopu ile genişleme birbirini belirler. $B(f)$ üzerindeki doğrusal bir fonksiyon açgözlü algoritmayla maksimize edilir ve en iyi değerleri $\hat f$'nin değerleridir.

::: pitfall pit:subm-extension-convex (Genişleme her fonksiyon için vardır)
Kümeler üzerindeki her fonksiyonun dışbükey bir genişleme verdiği doğru değildir. $f(\{1\}) = f(\{2\}) = 1$ ve $f(\{1, 2\}) = 3$ alın. $(\tfrac12, \tfrac12)$'de genişleme $\tfrac32$'dir. Ama bu nokta, değerlerin 1 olduğu $(1, 0)$ ile $(0, 1)$'in ortalamasıdır. @eq:subm-support formülü de geçersizdir: hiçbir $x$, $x_1 \le 1$, $x_2 \le 1$ ve $x_1 + x_2 = 3$ koşullarını birlikte sağlamaz, dolayısıyla $B(f)$ boştur.
:::

::: check chk:subm-lovasz-extension
1. Yol için $\hat f(0.2, 0.9, 0.5)$ ve $\hat f(-1, 2, 0)$'ı hesaplayın.
2. Modüler bir $f(S) = x(S)$ fonksiyonunun Lovász genişlemesi nedir?
3. $f$, $f(\emptyset) = 0$ olan alt modüler bir fonksiyon olsun. $\hat f(w + w') \le \hat f(w) + \hat f(w')$ olduğunu gösterin.
4. $w = (0.5, 0.2, 0.9)$ noktasının yol için değeri 1.0'dır. Hangi düzey kümelerinin değeri en çok 1.0'dır?
:::
