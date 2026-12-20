---
title: Cebirsel bağımsızlık
source: content/A5-galois-theory/11-algebraic-closure/04-aclo-independence.md
source_hash: "2ded3bcc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$e$ sayısı aşkındır, $e^2$ de öyledir. Ama ikisi $y = x^2$ denklemiyle birbirine bağlıdır, bu yüzden birlikte $e$'den daha fazla aşkın değildir. Bu kısımda “birkaç bağımsız aşkın eleman” kavramının doğru tanımı verilir. Tanım, A1'deki doğrusal bağımsızlıktan alınır; doğrusal denklemlerin yerine polinom denklemleri konur.

## Bağımsız elemanlar

::: definition def:aclo-independent (Cebirsel bağımsız elemanlar)
$L/K$ bir genişleme olsun. $f(t_1, \dots, t_n) = 0$ koşulunu sağlayan tek $f \in K[x_1, \dots, x_n]$ polinomu $f = 0$ ise $t_1, \dots, t_n \in L$ elemanlarına $K$ üzerinde **cebirsel bağımsız** (algebraically independent) denir. Aksi hâlde cebirsel bağımlıdır. $S \subseteq L$ alt kümesi, $S$'nin farklı elemanlarından oluşan her sonlu liste cebirsel bağımsız ise cebirsel bağımsızdır.
:::

Eşdeğer olarak, $x_i \mapsto t_i$ ile tanımlanan $K[x_1, \dots, x_n] \to L$ homomorfizması bire birdir. O zaman bu, $K[t_1, \dots, t_n]$ üzerine bir izomorfizmadır ve kesirler cisimlerinin şu izomorfizmasına genişler:
$$ K(x_1, \dots, x_n) \cong K(t_1, \dots, t_n) . $$
Yani cebirsel bağımsız elemanlar tıpkı değişkenler gibi davranır. Tek bir eleman için cebirsel bağımsız olmak aşkın olmak demektir ve bu durumda izomorfizma @prop:fext-transcendental içinde verilmiştir.

::: example ex:aclo-independent (Bağımsız ve bağımlı elemanlar)
1. $K(x_1, \dots, x_n)$ içinde $x_1, \dots, x_n$ değişkenleri, polinom halkasının tanımı gereğince $K$ üzerinde cebirsel bağımsızdır.
2. $\mathbb{Q}(x)$ içinde $x$ ve $x^2$ elemanları cebirsel bağımlıdır, çünkü $f = x_1^2 - x_2$ sıfırdan farklı bir polinomdur ve $f(x, x^2) = 0$ olur. Aynı şekilde $e$ ve $e^2$ de $\mathbb{Q}$ üzerinde bağımlıdır.
3. $\mathbb{Q}(x, y)$'nin bir genişlemesinde $z = \sqrt{x^2 + y^2}$ olsun. O zaman $z^2 - x^2 - y^2 = 0$ olduğundan $x$, $y$ ve $z$ bağımlıdır. Ama $x$ ve $z$, @lem:aclo-adjoin sonrasındaki testle bağımsızdır.
4. $\mathbb{Q}(x, y)$ içindeki $x + y$ ve $xy$ elemanları bağımsızdır. Bunlar $(T - x)(T - y)$ polinomunun katsayılarıdır ve @exr:aclo-symmetric-independent bağımsızlıklarını aşkınlık derecelerini karşılaştırarak ispatlar.
5. $\mathbb{Q}$ üzerinde, bir cebirsel sayı içeren her liste bağımlıdır: $\alpha$, $m$'nin kökü ise ve $x_i$, $\alpha$'nın değişkeni ise $f = m(x_i)$ sıfırdan farklıdır ve listede sıfırlanır. Yani $\sqrt 2$ ve $\pi$ bağımlıdır.
:::

$e$ ve $\pi$ sayılarının $\mathbb{Q}$ üzerinde cebirsel bağımsız olup olmadığı bilinmemektedir. $e + \pi$ sayısının irrasyonel olup olmadığı bile bilinmemektedir. Nesterenko 1996'da $\pi$ ve $e^\pi$'nin bağımsız olduğunu ispatladı, ama böyle sonuçlar enderdir.

## Bir eleman eklemek

A1'in doğrusal cebiri tek bir olguya dayanır: bir liste, germesinin dışından bir vektör eklenince bağımsız kalır. Burada da aynısı geçerlidir; germenin yerini $K(S)$ üzerinde cebirsel olan elemanlar alır.

::: lemma lem:aclo-adjoin (Aşkın bir eleman eklemek)
$S \subseteq L$, $K$ üzerinde cebirsel bağımsız olsun ve $t \in L \setminus S$ olsun. O zaman ancak ve ancak $t$, $K(S)$ üzerinde aşkın ise $S \cup \{t\}$ kümesi $K$ üzerinde cebirsel bağımsızdır.
:::

::: proof
$t$, $K(S)$ üzerinde cebirsel olsun; sıfırdan farklı bir $h \in K(S)[x]$ için $h(t) = 0$ olsun. $h$'yi katsayılarının ortak paydasıyla çarpın. Katsayılar $K[S]$'nin elemanları olur, yani sonlu sayıda $s_1, \dots, s_m \in S$ içinde polinomlar olur ve $h$ sıfırdan farklı kalır. Bu, $f(s_1, \dots, s_m, t) = 0$ olan sıfırdan farklı bir $f(x_1, \dots, x_m, x)$ polinomu verir. Yani $S \cup \{t\}$ bağımlıdır.

Tersine, sıfırdan farklı bir $f$ ve farklı $s_i \in S$ için $f(s_1, \dots, s_m, t) = 0$ olsun. $f = \sum_j g_j(x_1, \dots, x_m)\,x^j$ yazın; burada bazı $g_j$ sıfırdan farklıdır. $S$ bağımsız olduğundan $g_j(s_1, \dots, s_m) \neq 0$ olur. Dolayısıyla $h = \sum_j g_j(s_1, \dots, s_m)\,x^j$, $K(S)[x]$ içinde sıfırdan farklı bir polinomdur ve $h(t) = 0$ olur. Yani $t$, $K(S)$ üzerinde cebirseldir.
:::

Lemma, her seferinde tek bir elemanla çalışan bir test verir. $x$, $x^2$ listesi ikinci adımda başarısız olur, çünkü $x^2$, $\mathbb{Q}(x)$ üzerinde cebirseldir. @ex:aclo-independent içindeki $x$, $\sqrt{x^2 + y^2}$ listesi testi geçer: $\sqrt{x^2 + y^2}$, $\mathbb{Q}(x)$ üzerinde aşkındır, çünkü aksi hâlde $y$, $\mathbb{Q}(x)$ üzerinde cebirsel olurdu.

## Değişim lemması

A1'de Steinitz değişimi (@thm:exchange sonrasındaki tartışmaya bakın) germe listesindeki bir vektörü yeni bir vektörle değiştirir. Cebirsel biçimi, $S$'nin bir elemanını yeni bir $t$ elemanıyla değiştirir.

::: proposition prop:aclo-exchange (Değişim lemması)
$S \subseteq L$ olsun, $s \in S$ olsun ve $S' = S \setminus \{s\}$ olsun. $t \in L$, $K(S)$ üzerinde cebirsel ve $K(S')$ üzerinde aşkın olsun. O zaman $s$, $K(S' \cup \{t\})$ üzerinde cebirseldir.
:::

::: proof
$t$, $K(S') (s)$ üzerinde cebirsel olduğundan, katsayıları $K(S')$ içinde olan ve $F(s, t) = 0$ koşulunu sağlayan sıfırdan farklı bir $F(y, x)$ polinomu vardır. $s$'nin rasyonel fonksiyonu olan katsayıların paydalarını temizleyin; böylece $F$, $K(S')$ üzerinde $y$ ve $x$ içinde bir polinom olur. Şunu yazın:
$$ F(y, x) = \sum_i h_i(x)\,y^i , \qquad h_i \in K(S')[x] . $$
$F$ içinde $y$ bulunmasaydı $F = h_0(x)$, $K(S')$ üzerinde sıfırdan farklı bir polinom olurdu ve $h_0(t) = 0$ olurdu; $t$ da $K(S')$ üzerinde cebirsel olurdu. Demek ki $i \geq 1$ olan bir $h_i$ sıfırdan farklıdır. $t$, $K(S')$ üzerinde aşkın olduğundan $h_i(t) \neq 0$ olur. Böylece $F(y, t)$, $K(S' \cup \{t\})$ üzerinde $y$ içinde sıfırdan farklı bir polinomdur ve $y = s$ için sıfırlanır.
:::

@fig:aclo-exchange içindeki resim, işe yarayan bir değişimi ve yaramayan bir değişimi gösterir.

::: figure fig:aclo-exchange {fig=a5-aclo-exchange width=0.95}
$\mathbb{Q}(x, y)$ içinde $S = \{x, y\}$ ve $t = x^2 + y^2$ ile değişim lemması. $t$ elemanı $\mathbb{Q}(y)$ üzerinde aşkındır, bu yüzden $x$ yerine $t$ konabilir: $x$, $\mathbb{Q}(y, t)$ üzerinde $X^2 - (t - y^2)$ polinomunun köküdür ve $\mathbb{Q}(x, y)$, $\mathbb{Q}(t, y)$ üzerinde cebirseldir. $y$ elemanı $x + 1$ ile değiştirilemez, çünkü $x + 1$, $\mathbb{Q}(x)$ üzerinde cebirseldir.
:::

İki sonuç, “$K(S)$ üzerinde cebirsel olma”nın “$S$'nin germesinde olma” gibi davrandığını söyler. $L$'nin $K(S)$ üzerinde cebirsel olan elemanlarının kümesini $\operatorname{cl}(S)$ ile gösterin. O zaman şunlar geçerlidir.

1. $S \subseteq \operatorname{cl}(S)$ ve $S \subseteq T$ ise $\operatorname{cl}(S) \subseteq \operatorname{cl}(T)$ olur.
2. @thm:fext-algebraic-tower gereğince $\operatorname{cl}(\operatorname{cl}(S)) = \operatorname{cl}(S)$ olur.
3. $t \in \operatorname{cl}(S)$ ise sonlu bir $S_0 \subseteq S$ için $t \in \operatorname{cl}(S_0)$ olur, çünkü bir polinomun katsayıları sonludur.
4. @prop:aclo-exchange içindeki değişim özelliği.

Bir vektör uzayındaki germenin de aynı dört özelliği vardır ve sonraki kısımdaki ispatlar yalnızca bunları kullanır. Bu yüzden sonraki kısım, bir vektör uzayının bütün tabanlarının aynı büyüklükte olduğunu gösteren ispatı (@thm:dimension-well-defined) aynı yöntemle izleyebilir.

::: check chk:aclo-independence
1. $x^2$ ve $y^3$'ün $\mathbb{Q}(x, y)$ içinde cebirsel bağımsız olduğunu, $x^2$, $y^3$ ve $xy$'nin ise olmadığını gösterin.
2. @lem:aclo-adjoin kullanarak $x$, $y$, $x + y$ listesinin $\mathbb{Q}(x, y)$ içinde bağımlı olduğunu gösterin ve bu listede sıfırlanan sıfırdan farklı bir polinom bulun.
3. @prop:aclo-exchange içinde $L = \mathbb{Q}(x, y)$, $S = \{x, y\}$, $s = y$ ve $t = xy$ alın. Varsayımları kontrol edin ve $\mathbb{Q}(x, t)$ üzerinde $y$'yi kök kabul eden bir polinom bulun.
:::
