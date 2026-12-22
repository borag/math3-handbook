---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/09-young-tableaux/solutions.md
source_hash: "0d575d03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ytab-opening
1. Birinci sütun $1$'i ve iki sayı daha içerir; tablolar $12|34|5$, $12|35|4$, $13|24|5$, $13|25|4$ ve $14|25|3$'tür. Bunlardan $5$ tane vardır.
2. Satırlar $\{1, 3\}$ ve $\{2, 4\}$'tür, dolayısıyla $R_t = \{1, (1\ 3), (2\ 4), (1\ 3)(2\ 4)\}$ olur. Sütunlar $\{1, 2\}$ ve $\{3, 4\}$'tür, dolayısıyla $C_t = \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$ olur.
3. Yansıma, $t$'nin $j$ sütununu, aynı sayılarla, $t'$'nün $j$ satırına gönderir. Demek ki $t$'nin her sütununu koruyan permütasyonlar, $t'$'nün her satırını koruyan permütasyonlardır.
:::

::: answer chk:ytab-specht
1. Burada $C_t = \{1, (1\ 2)\}$ ve $(1\ 2)t = 23|1$'dir. Demek ki $e_t = \{13|2\} - \{23|1\}$ olur.
2. $q, q' \in C_t$ için $\{qt\} = \{q't\}$ ise $q^{-1}q' \in R_t \cap C_t = 1$ olur. Demek ki $e_t$'de $|C_t|$ tabloit vardır. $(3, 2)$'nin sütunlarının uzunlukları $2, 2, 1$'dir ve bu $2! \cdot 2! = 4$ verir. $(2, 2, 1)$ için uzunluklar $3, 2$'dir ve bu $3! \cdot 2! = 12$ verir.
3. $e_{12|3} = \{12|3\} - \{23|1\}$, $e_{23|1} = \{23|1\} - \{13|2\}$ ve $e_{31|2} = \{13|2\} - \{12|3\}$'tür. Toplam $0$'dır.
:::

::: answer chk:ytab-submodule
1. Burada $\kappa_t = 1 - (1\ 3)$'tür ve $(1\ 3)$, $\{13|2\}$'yi sabit bırakır. Demek ki $\kappa_t\{s\} = \{13|2\} - \{13|2\} = 0$ olur. $1$ ve $3$ sayıları, 1. maddenin öngördüğü gibi, $s$'nin bir satırında ve $t$'nin bir sütununda birlikte bulunur.
2. $M^{(2, 2)}$'nin $S^{(2, 1, 1)}$'e izomorf bir alt modülü, sıfırdan farklı bir $S^{(2, 1, 1)} \to M^{(2, 2)}$ homomorfizması verir. O zaman $(2, 1, 1) \trianglerighteq (2, 2)$ olur. Ama kısmi toplamlar $2, 4$'e karşı $2, 3$'tür, dolayısıyla bu geçersizdir.
3. $M^{(n - 1, 1)} = \mathbb{C}^n$'dir ve $S^{(n - 1, 1)}$, koordinatlarının toplamı $0$ olan vektörlerin uzayıdır. Ortogonal tümleyeni $(1, 1, \dots, 1)$'in gerdiği doğrudur.
:::

::: answer chk:ytab-basis
1. $k = 1, 2, 3, 4$ için $m_{1k}$ sayıları $\{13|24\}$ için $1, 1, 2, 2$, $\{14|23\}$ için $1, 1, 1, 2$ ve $\{23|14\}$ için $0, 1, 2, 2$'dir. Demek ki $\{13|24\} \trianglerighteq \{14|23\}$ olur. $k = 1$'de $1 > 0$ ve $k = 3$'te $1 < 2$ olduğundan $\{14|23\}$ ve $\{23|14\}$ tabloitleri karşılaştırılabilir değildir.
2. $21|3$'ün sütunu $\{2, 3\}$'tür, dolayısıyla $e_{21|3} = \{12|3\} - \{13|2\}$ olur. $e_{12|3} = \{12|3\} - \{23|1\}$ ve $e_{13|2} = \{13|2\} - \{23|1\}$ olduğundan $e_{21|3} = e_{12|3} - e_{13|2}$ elde ederiz.
3. Çarpım $\begin{pmatrix} 0 & 1 \\ -1 & -1 \end{pmatrix}$'dir, yani $(1\ 2)(2\ 3) = (1\ 2\ 3)$'ün matrisidir. İzi $-1$'dir ve $\chi^{(2, 1)}$'in bir $3$-devirdeki değeri $-1$'dir.
:::

::: answer chk:ytab-rules
1. $(3, 2)$'nin köşeleri $1$ ve $2$ satırlarındadır. Bunları çıkarınca $(2, 2)$ ve $(3, 1)$ kalır. Demek ki kısıtlama $\chi^{(2, 2)} + \chi^{(3, 1)}$'dir; dereceler $5 = 2 + 3$ verir.
2. İki $1$ birinci satırın başındadır. Doldurmalar $112|23$ ve $113|22$'dir, dolayısıyla $K_{(3, 2)(2, 2, 1)} = 2$ olur.
3. $K_{\lambda(2, 2)} \ne 0$ olması için $\lambda \trianglerighteq (2, 2)$ gerekir, dolayısıyla $\lambda = (4), (3, 1), (2, 2)$'dir. $1122$, $112|2$ ve $11|22$ doldurmaları $\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$ verir.
:::

::: answer chk:ytab-hooks
1. Kanca uzunlukları birinci satırda $4, 2$, ikinci satırda $3, 1$, üçüncü satırda $1$'dir. Demek ki $f^{(2, 2, 1)} = 120/24 = 5$ olur.
2. $(1, 1)$ kutusunun kanca uzunluğu $n$, birinci satırın öteki kutularınınkiler $n - 2, n - 3, \dots, 1$, $(2, 1)$ kutusununki $1$'dir. Demek ki $f^{(n - 1, 1)} = n!/(n \cdot (n - 2)!) = n - 1$ olur.
3. $(1, 1)$'in kancasında $7$ kutu vardır, dolayısıyla yürüyüş öteki $6$ kutunun her birine $1/6$ olasılıkla gider.
:::

::: answer chk:ytab-mn
1. Tek sınır şeridi ikinci satırdır; geriye $(3)$'ü bırakır ve yüksekliği $0$'dır. $(1, 3)$ ve $(2, 2)$ kutuları komşu değildir, öteki ikililer ise geriye bir diyagram bırakmaz.
2. Madde 1 gereğince $\chi^{(3, 2)}$'nin $(2, 2, 1)$'deki değeri $\chi^{(3)}$'ün $(2, 1)$'deki değerine eşittir, o da $1$'dir.
3. $(2, 1, 1) = (4 - 2, 1^2)$'dir, dolayısıyla $\chi^{(2, 1, 1)}$'in bir $4$-devirdeki değeri $(-1)^2 = 1$'dir. $(2, 2)$ bir kanca değildir, dolayısıyla $\chi^{(2, 2)}$'nin oradaki değeri $0$'dır.
:::

## Alıştırmalar

::: solution exr:ytab-small-shapes
$(2, 2)$ için tablolar $12|34$ ve $13|24$'tür. $(3, 1, 1)$ için birinci sütun $2 \le a < b \le 5$ olmak üzere $1, a, b$'dir ve öteki sayılar birinci satırı doldurur: $123|4|5$, $124|3|5$, $125|3|4$, $134|2|5$, $135|2|4$ ve $145|2|3$. Kanca uzunlukları $3, 2, 2, 1$ ve $5, 2, 1, 2, 1$'dir, dolayısıyla formül $24/12 = 2$ ve $120/20 = 6$ verir.
:::

::: solution exr:ytab-hook-lengths
$(3, 3)$ için kanca uzunlukları $4, 3, 2$ ve $3, 2, 1$, çarpımları $144$'tür, dolayısıyla $f^{(3, 3)} = 720/144 = 5$ olur. $(4, 2, 1)$ için $6, 4, 2, 1$, sonra $3, 1$, sonra $1$'dir ve çarpımları $144$'tür, dolayısıyla $f^{(4, 2, 1)} = 5040/144 = 35$ olur.
:::

::: solution exr:ytab-polytabloid-21
$t = 31|2$'nin sütunu $\{3, 2\}$'dir ve $(2\ 3)t = 21|3$'tür. Demek ki $e_t = \{13|2\} - \{12|3\}$ olur. $e_{12|3} = \{12|3\} - \{23|1\}$ ve $e_{13|2} = \{13|2\} - \{23|1\}$ ile bu, $e_t = e_{13|2} - e_{12|3}$'tür.
:::

::: solution exr:ytab-kostka-four
Bölüntüleri $(4), (3, 1), (2, 2), (2, 1, 1), (1^4)$ sırasıyla yazın. $\lambda$ ve $\mu$ bu sırayla alındığında $(K_{\lambda\mu})$ matrisinin satırları şunlardır: $1, 1, 1, 1, 1$; sonra $0, 1, 1, 2, 3$; sonra $0, 0, 1, 1, 2$; sonra $0, 0, 0, 1, 3$; sonra $0, 0, 0, 0, 1$. Örneğin $K_{(3, 1)(1^4)} = 3$; $123|4$, $124|3$ ve $134|2$'yi sayar. Sütunları okuyunca, @sec:symr-tables kısmındaki gibi, $\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$, $\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$ ve $\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$ olur. Son sütun, $\chi^{(4)} + 3\chi^{(3, 1)} + 2\chi^{(2, 2)} + 3\chi^{(2, 1, 1)} + \chi^{(1^4)}$ düzenli karakterini verir.
:::

::: solution exr:ytab-lean-transpose
```lean
import Mathlib.Combinatorics.Young.YoungDiagram

example (μ ν : YoungDiagram) (h : μ.transpose = ν.transpose) : μ = ν := by
  rw [← YoungDiagram.transpose_transpose μ, h, YoungDiagram.transpose_transpose]
```
Birinci yeniden yazma hedefi `μ.transpose.transpose = ν` yapar. Varsayım onu `ν.transpose.transpose = ν` yapar ve lemma onu kapatır.
:::

::: solution exr:ytab-n-cycle-mn
$\lambda \vdash n$'nin büyüklüğü $n$ olan bir sınır şeridi $\lambda/\emptyset$, yani diyagramın tamamıdır. Diyagram bağlantılıdır, dolayısıyla ancak ve ancak $2 \times 2$ kare içermiyorsa, yani $\lambda_2 \le 1$ ve $\lambda = (n - k, 1^k)$ ise bir sınır şerididir. $k + 1$ satıra yayılır, dolayısıyla yüksekliği $k$'dir. $\rho = (n)$ ile kural, bu $\lambda$ için $\chi^\lambda(c) = (-1)^k\chi^\emptyset = (-1)^k$, öteki $\lambda$'lar için boş toplamı, yani $0$'ı verir.
:::

::: solution exr:ytab-sum-squares-lattice
$\lambda \vdash n + 1$ için karşılıklılık ve dallanma kuralı $\langle \operatorname{Ind}\chi^\mu, \chi^\lambda \rangle = \langle \chi^\mu, \operatorname{Res}\chi^\lambda \rangle$ verir; bu, $\lambda$ $\mu$'yü örtüyorsa $1$, değilse $0$'dır. $\operatorname{Ind}\chi^\mu$'nün derecesi $[S_{n + 1} : S_n]f^\mu = (n + 1)f^\mu$'dür, dolayısıyla $\sum_{\lambda \text{ örter } \mu} f^\lambda = (n + 1)f^\mu$ olur. O zaman
$$ \sum_{\lambda \vdash n + 1}(f^\lambda)^2 = \sum_\lambda f^\lambda\sum_{\lambda \text{ örter } \mu} f^\mu = \sum_{\mu \vdash n} f^\mu\sum_{\lambda \text{ örter } \mu} f^\lambda = (n + 1)\sum_\mu (f^\mu)^2 , $$
olur ve $(f^{(1)})^2 = 1$'den başlayan tümevarım $n!$ verir.
:::

::: solution exr:ytab-standard-rep
Şekli $(n - 1, 1)$ olan standart bir tablonun birinci sütunu $2 \le k \le n$ olmak üzere $1, k$'dir, dolayısıyla @sec:ytab-specht kısmına göre $e_t = v_k - v_1 = b_k$ olur. $c = (1\ 2\ \cdots\ n)$ olsun. O zaman $v_{n + 1} = v_1$ olmak üzere $cv_k = v_{k + 1}$ olur. Demek ki $k < n$ için $cb_k = v_{k + 1} - v_2 = b_{k + 1} - b_2$ ve $cb_n = v_1 - v_2 = -b_2$'dir. $b_k$'nin sütununda, $b_2$'nin satırında $-1$ ve $k < n$ için $b_{k + 1}$'in satırında $1$ vardır. $0$ olmayan tek köşegen elemanı $b_2$'deki $-1$'dir. Demek ki iz $-1$'dir ve bu, $k = 1$ ile @prop:ytab-n-cycle gereğince $\chi^{(n - 1, 1)}(c)$'dir.
:::

::: solution exr:ytab-straighten
$t = 123|54$ olsun. İkinci satırının $1$ sütununda bir iniş vardır, dolayısıyla $A = \{5\}$ ve $B = \{2, 4\}$ alın. Garnir bağıntısı $e_t = e_{(2\ 5)t} + e_{(4\ 5)t} = e_{153|24} + e_{123|45}$'tir. İkinci sütunu sıralayınca $e_{153|24} = -e_{143|25}$ olur. Şimdi $143|25$'in birinci satırında, $2$ sütununda $4 > 3$ inişi vardır. $A = \{4, 5\}$ ve $B = \{3\}$ alın: $e_{143|25} = e_{134|25} + e_{145|23}$ ve $e_{145|23} = -e_{135|24}$ olur. Hepsi birlikte
$$ e_{123|54} = e_{123|45} - e_{134|25} + e_{135|24} . $$
:::

::: solution exr:ytab-conjugate
Şekli $\lambda$ olan standart bir tabloyu köşegene göre yansıtmak, $\lambda'$'nün, satırları eski sütunlar ve sütunları eski satırlar olan bir doldurmasını verir, dolayısıyla bu doldurma standarttır. İki kez yansıtmak tabloyu geri verir, dolayısıyla bu birebir örten bir eşlemedir. Formül için: $(i, j)$'nin $\lambda$'daki kancası $(j, i)$'nin $\lambda'$'deki kancasına yansır, dolayısıyla kanca uzunluklarının çarpımları eşittir. @prop:symr-conjugate gereğince $\chi^{\lambda'}(1) = \varepsilon(1)\chi^\lambda(1) = \chi^\lambda(1)$ olur ve bu aynı olgudur.
:::

::: solution exr:ytab-dominance-tabloids
1. $\{t\}$ tabloidinin satırları $\{1, 3\}$ ve $\{2\}$'dir; $s = (2\ 3)t$, satırları $\{1, 2\}$ ve $\{3\}$ olan $\{s\}$'yi verir. $r = 1, 2, 3$ için birinci satırdaki en çok $r$ olan sayıların sayısı sırasıyla $m_{1r}(t) = 1, 1, 2$ ve $m_{1r}(s) = 1, 2, 2$'dir. İki tabloda da $m_{2r} = r$'dir. Demek ki bütün $i$ ve $r$ için $m_{ir}(s) \ge m_{ir}(t)$ olur ve eşitsizlik yalnızca $i = 1$, $r = 2$'de kesindir. Bu, ispattaki $a = 1$, $b = 2$ ve $k \le r < l$ durumudur, dolayısıyla $\{s\} \triangleright \{t\}$ olur.
2. $t$'nin satırları $3\ 1$ ve $2$ olsun. Birinci sütununda $3$, $2$'nin üstündedir, dolayısıyla $t$ standart değildir. O zaman $q = (2\ 3)$, $C_t$'dedir ve $qt$'nin satırları $2\ 1$ ve $3$'tür. Demek ki $\{t\}$'nin satırları $\{1, 3\}$ ve $\{2\}$, $\{qt\}$'nin satırları $\{1, 2\}$ ve $\{3\}$'tür. Bunlar madde 1'deki tabloitlerdir, dolayısıyla $\{qt\} \triangleright \{t\}$ olur. Lemmanın ispatında $qt$'nin inversiyonlarını gidermek, sütunları artan tabloda biter; bu tablo ancak $t$ standart ise $t$'dir.
:::

::: solution exr:ytab-hooks-ten
`examples/A8/young/young_test.go` içindeki `TestHooks` testi, $10$'un $42$ bölüntüsünü `symmetric.Partitions(10)` ile listeler, `Dim` değerlerinin karelerini toplar ve $10! = 3\,628\,800$ ile karşılaştırır. En büyük değer $f^{(4, 3, 2, 1)} = 768$'dir ve $10$'un başka hiçbir bölüntüsü bu değere ulaşmaz. Test yalnızca karelerin toplamını kontrol eder; en büyük iki değer aynı listeyi sıralayarak bulunur. Sonraki değer, $(5, 3, 1, 1)$'deki ve onun eşleniği $(4, 2, 2, 1, 1)$'deki $567$'dir.
:::

::: solution exr:ytab-submodule-field
$u = \{1|2\}$ ve $w = \{2|1\}$ olsun; o zaman $M^{(1, 1)} = \mathbb{F}_2u \oplus \mathbb{F}_2w$'dir ve $(1\ 2)$, $u$ ile $w$'nin yerlerini değiştirir.

1. $t = 1|2$ için $e_t = u - w = u + w$'dir ve $S^{(1, 1)}$, $u + w$'nin gerdiği doğrudur. O zaman $\langle u + w, u + w \rangle = 1 + 1 = 0$ olur.
2. Boyutu $1$ olan bir alt modül, $(1\ 2)$'nin sabit bıraktığı bir $au + bw$ vektörü tarafından gerilir, dolayısıyla $a = b$'dir ve böyle tek doğru $S^{(1, 1)}$'dir. Demek ki tümleyen yoktur.
3. Madde 1, $S^\lambda \cap (S^\lambda)^\perp = 0$'ı, madde 2 ise $M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$'i kullanır. Form pozitif tanımlı olmadığından ikisi de geçersizdir. Burada $S^{(1, 1)}$ yine indirgenemezdir, ama $S^{(2)}$ gibi o da aşikâr modüldür.
:::

::: solution exr:ytab-branching-young
1. $\lambda$'nın, içeriği $(\mu, 1)$ olan bir doldurmasında en büyük eleman olan $l + 1$ bir kez geçer. Satırlar zayıf biçimde arttığından satırının sonundadır, sütunlar kesin biçimde arttığından sütununun da sonundadır. Demek ki bir köşededir ve onu çıkarmak, $\lambda$'nın örttüğü bir $\nu$'nün, içeriği $\mu$ olan bir doldurmasını verir. Bu birebir örten bir eşlemedir.
2. $S_{(\mu, 1)} = S_\mu \times S_1$ Young alt grubu $S_{n - 1}$'in içindedir. @prop:indr-transitivity gereğince $\operatorname{Ind}_{S_\mu \times 1}^{S_n}1 = \operatorname{Ind}_{S_{n - 1}}^{S_n}\operatorname{Ind}_{S_\mu}^{S_{n - 1}}1$ olur.
3. Young kuralı ve madde 1 gereğince $\sum_\nu K_{\nu\mu}\operatorname{Ind}\chi^\nu = \xi^{(\mu, 1)} = \sum_\nu K_{\nu\mu}\sum_{\lambda \text{ örter } \nu}\chi^\lambda$ olur. $S_{n - 1}$'in Kostka matrisi tersinirdir, dolayısıyla $\operatorname{Ind}\chi^\nu = \sum_{\lambda \text{ örter } \nu}\chi^\lambda$ olur. Karşılıklılık gereğince $\langle \operatorname{Res}\chi^\lambda, \chi^\nu \rangle$, $\lambda$ $\nu$'yü örtüyorsa $1$, değilse $0$'dır; bu, karakterler için @thm:ytab-branching teoremidir.
:::

::: solution exr:ytab-hook-frobenius
$i$ satırında $h(i, c)$ kanca uzunlukları $c$'ye göre kesin biçimde azalır ve $h(i, 1) = \lambda_i + k - i = l_i$'dir. $j > i$ için $l_i - l_j$ sayıları birbirinden farklıdır ve $1, \dots, l_i$ arasındadır. Hepsi birlikte $\lambda_i + (k - i) = l_i$ sayı vardır. $j > i$ ile $h(i, c) = l_i - l_j$ olduğunu varsayın. O zaman $\lambda'_c - j = c - 1 - \lambda_j$ olur. $\lambda_j \ge c$ ise $(j, c)$ kutusu $\lambda$'dadır, dolayısıyla sol taraf $\ge 0$, sağ taraf $< 0$'dır. $\lambda_j < c$ ise sol taraf $< 0$, sağ taraf $\ge 0$'dır. Demek ki bu $l_i$ sayı birbirinden farklıdır ve bunlar $1, \dots, l_i$'dir. $i$ satırının kanca uzunluklarının çarpımı $l_i!/\prod_{j > i}(l_i - l_j)$'dir ve @thm:ytab-hook-length formülü verir.
:::

::: solution exr:ytab-basis-count
1. $\mu$'nün parçalarının $d$ farklı büyüklüğü olsun. Her büyüklüğün son satırı çıkarılabilen bir kutuyla biter, dolayısıyla bunlardan $d$ tane vardır. Her büyüklüğün ilk satırının sonuna ve son satırın altına bir kutu eklenebilir, dolayısıyla bunlardan $d + 1$ tane vardır. $\mu$'nün $DU\mu$'deki katsayısı eklenebilen kutuların, $UD\mu$'deki katsayısı çıkarılabilen kutuların sayısıdır. Aynı büyüklükte bir $\kappa \ne \mu$ için $DU\mu$'deki katsayı, ikisini de örten $\lambda$'ların sayısıdır. Bu, $\kappa$ ve $\mu$ karşılıklı birer kutuyla farklıysa $1$, değilse $0$'dır. $\mu \cup \kappa$ yerine $\mu \cap \kappa$ ile, aynısı $UD\mu$ için de geçerlidir. Demek ki $DU - UD = 1$ olur.
2. $\lambda$'nın $U^n\emptyset$'deki katsayısı, $\emptyset$'den $\lambda$'ya giden yolları sayar. Madde 1 ve tümevarımla $DU^m = U^mD + mU^{m - 1}$ olur. $D\emptyset = 0$ olduğundan $D^nU^n\emptyset = nD^{n - 1}U^{n - 1}\emptyset = \dots = n!\,\emptyset$ olur.
3. Bölüntüler ortonormal alındığında $D$, $U$'nun eşlenik operatörüdür. Demek ki $\sum_\lambda (f^\lambda)^2 = \langle U^n\emptyset, U^n\emptyset \rangle = \langle D^nU^n\emptyset, \emptyset \rangle = n!$ olur. Bağımsızlık $\dim S^\lambda \ge f^\lambda$ verir. @thm:ytab-irreducible ve @cor:chor-sum-squares gereğince $\sum_\lambda (\dim S^\lambda)^2 = n! = \sum_\lambda (f^\lambda)^2$ olur. Demek ki her $\lambda$ için $\dim S^\lambda = f^\lambda$'dır ve standart politabloitler $S^\lambda$'yı gerer.
:::

::: solution exr:ytab-mn-proof
Bu ispat [@sagan2001, Bölüm 4] kaynağını izler.

1. $\lambda$'nın sağ alt kenarı boyunca, birinci sütunun altından son sütunun üstüne, $0, 1, 2, \dots$ diye numaralanmış, $k$ tanesi yukarı ve $\lambda_1$ tanesi sağa doğru olan birim adımlarla yürüyün. $i$ satırının yukarı adımından önce $\lambda_i$ sağa adım ve daha aşağıdaki satırların $k - i$ yukarı adımı gelir, dolayısıyla bu adımın yeri $l_i$'dir. Büyüklüğü $r$ olan bir sınır şeridi, bir yukarı adımı $l$ yerinden boş bir $l - r$ yerine, oradaki sağa adımı da $l$'ye taşıyarak kesilip alınır. Şeridin satırları, iki yer arasındaki yukarı adımlar ile taşınan adımdır, dolayısıyla yükseklik, $L$'nin $l - r$ ile $l$ arasında kesin olarak kalan elemanlarını sayar.
2. @exr:symr-frobenius-formula gereğince $\chi^\lambda(\rho) = \sum_w \varepsilon(w)\xi^{\lambda + \delta - w(\delta)}(\rho)$'dur ve $p_r = x_1^r + \dots + x_k^r$ olmak üzere $\xi^\alpha(\rho)$, $P = \prod_m p_{\rho_m}$ içindeki $x^\alpha$ katsayısıdır. Demek ki $\chi^\lambda(\rho)$, $\sum_w \varepsilon(w)x^{w(\delta)}P = \det(x_i^{k - j})P = \prod_{i < j}(x_i - x_j)P$ içindeki $x^{\lambda + \delta}$ katsayısıdır ve $\lambda + \delta = (l_1, \dots, l_k)$'dir.
3. $P = p_{\rho_1}P'$ ve $F = \prod_{i < j}(x_i - x_j)P'$ yazın. $p_{\rho_1}F$ içindeki $x^L$ katsayısı, $F$ içindeki $x^{L - \rho_1e_i}$ katsayılarının $i$ üzerinden toplamıdır. $F$ polinomu alternedir. Demek ki bu katsayı, $l_i - \rho_1 < 0$ ya da $l_i - \rho_1 \in L$ ise $0$'dır; değilse, $m$ geçilen $l_j$'lerin sayısı olmak üzere, sıralanmış üsteki katsayının $(-1)^m$ katıdır. Madde 1 gereğince sıralanmış üs $\lambda \setminus \gamma$'ya aittir ve $m = \operatorname{ht}(\gamma)$'dır. $n - \rho_1$ için madde 2 gereğince bu katsayı $\chi^{\lambda \setminus \gamma}(\rho_2, \dots)$'dir.
:::

::: solution exr:ytab-jucys-murphy
Bu çözüm [@okounkovvershik1996] kaynağını izler.

1. $\sigma \in S_{k - 1}$ için $\sigma(i\ k)\sigma^{-1} = (\sigma(i)\ k)$ olur, dolayısıyla $\sigma$, $X_k$ ile değişmelidir. $j < k$ için $X_j \in \mathbb{C}[S_{k - 1}]$ olduğundan $X_k$'ler birbiriyle değişmelidir. Eşleme $S_k$'nin transpozisyonlarını permüte eder, dolayısıyla toplamları olan $T_k$ merkezîdir.
2. @sec:ytab-submodule kısmındaki iç çarpımla bu katsayı $\langle \tau e_t, \{t\} \rangle = \langle e_t, \tau\{t\} \rangle$, yani $\tau\{t\}$'nin $e_t$'deki katsayısıdır. $\tau$, $R_t$'de ise $\tau\{t\} = \{t\}$'dir ve katsayı $1$'dir. $\tau$, $C_t$'de ise katsayı $\varepsilon(\tau) = -1$'dir. Bunların dışında $\tau = (a\ b)$'dir; $a$ $(i, j)$ kutusunda, $b$ $(i', j')$ kutusundadır, $i \ne i'$ ve $j \ne j'$'dür. $e_t$'nin bir $\{qt\}$ tabloidinin her satırı, $t$'nin o satırla kesişen sütunlarının her birinden bir sayı içerir. $\tau\{t\}$'nin $i$ satırı ise, $i$ satırıyla kesişen $j$ sütunundan hiçbir sayı içermez, dolayısıyla katsayı $0$'dır. $T_n$ her $\sigma \in S_n$ ile değişmeli olduğundan indirgenemez $S^\lambda$ modülünün bir örgüleyen dönüşümüdür, dolayısıyla Schur lemması (A6, @prop:ssm-schur-closed) gereğince bir skaler olarak etki eder. Bu skaler, $\{t\}$'nin $T_ne_t$'deki katsayısıdır. Bu da aynı satırdaki ikililerin sayısı eksi aynı sütundaki ikililerin sayısıdır: $\sum_i\binom{\lambda_i}{2} - \sum_j\binom{\lambda'_j}{2} = \sum_{(i, j)}(j - i)$.
3. $\lambda^{(k)}$, $t$'deki $\le k$ olan sayıların şekli olsun. $t$'nin doğrusu, $S_k$ için $S^{\lambda^{(k)}}$'ye izomorf bir alt modülün ve $S_{k - 1}$ için $S^{\lambda^{(k - 1)}}$'e izomorf bir alt modülün içindedir. Madde 2 gereğince $T_k$ ve $T_{k - 1}$ onun üzerinde bu şekillerin içerik toplamları olarak etki eder. Demek ki $X_k = T_k - T_{k - 1}$, $\lambda^{(k)}/\lambda^{(k - 1)}$ kutusunun, yani $k$'nin kutusunun, içeriği olarak etki eder.
:::
