---
title: Shannon eşitsizliklerinin ötesi
source: content/P5-information-theory/03-entropy-inequalities/09-shea-beyond.md
source_hash: "a2385908"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün bütün sonuçları @thm:shea-submodular teoreminden gelir. Entropi hakkında bilinecek daha fazla şey var mıdır? Bunu kesin biçimde soralım. $f$, $[n]$'nin her alt kümesine bir sayı veren ve $f(\emptyset) = 0$ olan bir fonksiyon olsun. $f$'nin, @thm:shea-submodular içindeki gibi, azalmadığını ve altmodüler olduğunu varsayalım. Bütün $S$'ler için $H(X_S) = f(S)$ olan $X_1, \ldots, X_n$ değişkenleri var mıdır?

*Bir değişken.* Burada $f$ bir $a \ge 0$ sayısıdır. Kesin bir dağılım ile düzgün dağılım arasındaki doğru parçası üzerinde @thm:intermediate-value gereğince, $k$ harf üzerindeki bir dağılımın entropisi 0'dan $\log k$'ye kadar bütün değerleri alır. Demek ki her $a \ge 0$ bir entropidir.

*İki değişken.* Burada $f$'nin üç sayısı vardır: $a \le c$, $b \le c$ ve $c \le a + b$ olmak üzere $a = f(\{1\})$, $b = f(\{2\})$ ve $c = f(\{1, 2\})$. Entropileri $c - b$, $c - a$ ve $a + b - c$ olan bağımsız $U$, $V$, $W$ değişkenlerini alın. Üç sayı da en az 0'dır. O zaman $X_1 = (U, W)$ ve $X_2 = (V, W)$'nin entropileri $a$ ve $b$, ikisinin birlikte entropisi $c$ olur. Demek ki $n \le 2$ için bütün fonksiyonlar ortaya çıkar.

*Üç değişken.* Şimdi yeni bir etki ortaya çıkar. Bu etki kesin değerlerle ilgilidir.

::: example ex:shea-three-equal (Üçünden ikisi üçüncüyü belirler)
$a > 0$ olsun; $f$, bir elemanlı üç kümede $a$, çiftlerde ve $\{1, 2, 3\}$'te $2a$ olsun. Bu $f$ bütün koşulları sağlar. $a = 1$ için, iki hilesiz bit ile bunların 2 modülüne göre toplamına aittir. $X_1, X_2, X_3$'ün $f$'ye ait olduğunu varsayalım. O zaman bunların herhangi ikisi bağımsızdır ve herhangi ikisi üçüncüyü belirler.

$y$ ve $z$, $X_2$ ve $X_3$'ün olasılığı pozitif olan değerleri olsun. $X_2$ ve $X_3$ bağımsız olduğundan $(y, z)$ çiftinin olasılığı pozitiftir ve bu çift $X_1$'in $x$ değerini belirler. Demek ki $(X_1, X_2) = (x, y)$ ve $(X_1, X_3) = (x, z)$ olayları ile $(x, y, z)$ üçlüsünün olasılıkları aynıdır:
$$ \mathbb{P}(X_1 = x) \, \mathbb{P}(X_2 = y) = \mathbb{P}(X_1 = x) \, \mathbb{P}(X_3 = z) . $$
Buradan bütün $y$ ve $z$ değerleri için $\mathbb{P}(X_2 = y) = \mathbb{P}(X_3 = z)$ olur. Demek ki $X_3$ düzgün dağılımlıdır ve bir $k$ doğal sayısı için $a = \log k$ olur. $a = 0.5$ için hiçbir değişken üçlüsü $f$'ye ait değildir.
:::

Ama $a = 0.5$ için $f$ yine de $S \mapsto H(X_S)$ fonksiyonlarının bir limitidir. Bunun nereye kadar gittiğini ispatsız ifade ediyoruz. Her $n$ için böyle fonksiyonların limitleri kapalı bir dışbükey koni oluşturur ve böyle bir koniyi doğrusal eşitsizlikleri tamamen betimler. Üç değişkenin, yukarıdaki koşullardan çıkanlar dışında hiçbir doğrusal eşitsizliği yoktur [@dougherty2011]. Demek ki $n = 3$ için bu koşulları sağlayan her fonksiyon böyle bir limittir. Zhang ve Yeung bunun $n \ge 4$ için yanlış olduğunu gösterdi [@zhangyeung1998]. Bunun nedeni yeni bir eşitsizliktir.

## Dört değişken

Entropiler arasında olan, bütün değişkenler için geçerli olan ve @thm:shea-submodular içindeki eşitsizliklerden çıkmayan bir eşitsizliğe **Shannon tipi olmayan eşitsizlik** (non-Shannon inequality) denir. Dört değişkenin bütün dağılımları için geçerli olan ilki 1998'de bulundu.

::: theorem thm:shea-zhang-yeung (Zhang ve Yeung eşitsizliği, yalnızca ifade) {lean="none: not in Mathlib"}
$A, B, C, D$, değerleri sonlu alfabelerde olan değişkenler olsun. O zaman
$$ 2 I(C; D) \le I(A; B) + I(A; C, D) + 3 I(C; D \mid A) + I(C; D \mid B) . $$ {#eq:shea-zhang-yeung}
:::

Zhang ve Yeung'un ispatı iki değişkenin kopyalarını ekler, sonra bütün değişkenler için Shannon eşitsizliklerini kullanır [@zhangyeung1998]. Bir kopya yeter [@dougherty2011]. Burada, yalnızca dört değişken için Shannon eşitsizliklerini kullanan bir ispatın olamayacağını ispatlıyoruz. @eq:shea-zhang-yeung içindeki her bilgi, işaretli entropilerin bir toplamıdır; örneğin $I(C; D \mid A) = H(A, C) + H(A, D) - H(A, C, D) - H(A)$. Demek ki eşitsizliği, $H(X_S)$ yerine $f(S)$ koyarak, $\{A, B, C, D\}$'nin alt kümeleri üzerindeki her $f$ fonksiyonu için yazabiliriz.

::: proposition prop:shea-not-entropic (Entropi olmayan bir fonksiyon) {lean="none: not in Mathlib"}
$f(\emptyset) = 0$ olsun; $f$, bir elemanlı kümelerde 2, $\{A, B\}$'de 4, öteki beş çiftte 3, üç ya da dört elemanlı kümelerde 4 olsun. O zaman $f$ azalmaz ve altmodülerdir, ama @eq:shea-zhang-yeung eşitsizliğini bozar. Demek ki $f$, hiçbir dört değişken için $S \mapsto H(X_S)$ değildir ve @eq:shea-zhang-yeung Shannon eşitsizliklerinden çıkmaz.
:::

::: proof
*Azalmaz.* Bir eleman fazlası olan bir kümenin değeri daha küçük değildir: değerler sırayla 0, sonra 2, sonra 3 ya da 4, sonra 4, sonra 4'tür.

*Koşulların daha kısa bir listesi.* Bütün $K$ kümeleri ve $K$'nin dışındaki bütün $i \ne j$ için
$$ f(K \cup \{i\}) + f(K \cup \{j\}) \ge f(K \cup \{i, j\}) + f(K) $$ {#eq:shea-elemental}
eşitsizliğini kontrol etmenin yettiğini iddia ediyoruz. Bu eşitsizlik, $K$ bir $j$ elemanı daha alırsa $f(K \cup \{i\}) - f(K)$ artışının büyümediğini söyler. Demek ki $K$ birbiri ardına daha çok eleman alırsa da artış büyümez. Şimdi $S$ ve $T$ herhangi kümeler olsun ve $S \setminus T$'nin elemanlarını birer birer, önce $S \cap T$'ye, sonra $T$'ye ekleyin. Her adımda küçük küme için artış, büyük küme için artıştan küçük değildir. Artışların toplamları $f(S) - f(S \cap T)$ ve $f(S \cup T) - f(T)$ olur. Dolayısıyla $f(S) - f(S \cap T) \ge f(S \cup T) - f(T)$ olur ve bu altmodülerliktir.

*Kontrol.* $K$ boş olsun. @eq:shea-elemental eşitsizliğinin sol tarafı $2 + 2 = 4$, sağ tarafı 4 ya da 3'tür. $K$'nin bir elemanı olsun. Sol taraf iki farklı çiftin değerlerinin toplamıdır, bu yüzden en az $3 + 3 = 6$'dır. Sağ taraf $4 + 2 = 6$'dır. $K$'nin iki elemanı olsun. Sol taraf $4 + 4 = 8$, sağ taraf $4 + f(K) \le 8$'dir. O zaman $i$ ve $j$ son iki elemandır, bu yüzden başka durum yoktur.

*Bozulma.* Entropinin yerine $f$ konunca $I(C; D) = 2 + 2 - 3 = 1$ olur, bu yüzden @eq:shea-zhang-yeung eşitsizliğinin sol tarafı 2'dir. Sağ tarafta
$$ \begin{aligned} I(A; B) &= 2 + 2 - 4 = 0 , & I(A; C, D) &= 2 + 3 - 4 = 1 , \\ I(C; D \mid A) &= 3 + 3 - 4 - 2 = 0 , & I(C; D \mid B) &= 3 + 3 - 4 - 2 = 0 . \end{aligned} $$
Sağ taraf 1'dir ve $2 \le 1$ yanlıştır. Eşitsizlik Shannon eşitsizliklerinden çıksaydı $f$ için geçerli olurdu. $f$ dört değişkene ait olsaydı @thm:shea-zhang-yeung gereğince geçerli olurdu.
:::

::: example ex:shea-program-check (Programla kontrol)
Dört eleman için @eq:shea-elemental eşitsizliğinin 24 durumu vardır: 6 tane $\{i, j\}$ çifti ve her çift için 4 tane $K$ kümesi. Program bu 24 durumu ve ayrıca bütün $16 \cdot 16$ tane $S, T$ küme çiftini kontrol eder. İki liste de geçerlidir ve @eq:shea-zhang-yeung eşitsizliğinin iki tarafı 2 ve 1 çıkar.
:::

Demek ki altmodülerlik sayma problemleri için üst sınırlar verir, ama entropi hakkındaki gerçeğin tamamı değildir. @sec:shea-han kısmından @sec:shea-sums kısmına kadarki sonuçlar için yeterliydi.

::: check chk:shea-beyond
1. $H(X_1) = 1$, $H(X_2) = 2$ ve $H(X_1, X_2) = 2.5$ olan değişkenleri metindeki yolla bulun. $U$, $V$ ve $W$'nin entropileri nedir?
2. @prop:shea-not-entropic içindeki $f$ fonksiyonunun değerleri 2'ye bölünürse @eq:shea-zhang-yeung yine bozulur mu?
3. Biri, dört değişken için bir eşitsizliği altmodülerliğin durumlarını toplayarak ispatlıyor. Bundan $f$ için ne çıkar?
:::
