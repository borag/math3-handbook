---
title: Çözümler
source: content/F2-logic/01-propositional-formulas/solutions.md
source_hash: "217cdf0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:plf-formulas
1. $p$, $q$, $(p \vee q)$, $\neg (p \vee q)$, $\neg p$, $\neg q$, $(\neg p \wedge \neg q)$, $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$.
2. $\neg \neg p$ ve $(p \to (q \to p))$ birer formüldür. $(\neg p)$ bir parantezle başlar ama ikili bağlacı yoktur. $((p \vee q)$ ifadesinde iki sol parantez ve bir sağ parantez vardır, oysa her formülde ikisinin sayısı eşittir (@lem:plf-parenthesis-count).
3. Bu, $(p \to q)$ dizgisi hakkında üst dilde kurulmuş bir önermedir. Doğrudur.
:::

::: answer chk:plf-unique-readability
1. Kök, ana bağlaç olan $\leftrightarrow$ bağlacıdır. Sol çocuğu $\neg$ bağlacıdır; onun altında $\vee$, onun altında $p$ ve $q$ yaprakları vardır. Sağ çocuğu $\wedge$ bağlacıdır; onun altında $p$ üzerindeki $\neg$ ve $q$ üzerindeki $\neg$ vardır.
2. $(\neg (p \to q) \vee p)$ boyunca her sembolden sonraki sayımlar $1, 1, 2, 2, 2, 2, 1, 1, 1, 0$ olur.
3. $\to \wedge p q \neg r$. $\leftrightarrow \neg p \vee q \neg r$ dizgisi $\neg p \leftrightarrow (q \vee \neg r)$ olarak okunur.
:::

::: answer chk:plf-induction
1. Alt formüller $((p \to q) \to (\neg p \vee r))$, $(p \to q)$, $(\neg p \vee r)$, $\neg p$, $p$, $q$ ve $r$ olup toplam yedi tanedir. Derinlik 3, uzunluk 14'tür.
2. $b = 3$ ikili bağlaç ve $m = 3$ değilleme vardır, bu yüzden uzunluk $4 \cdot 3 + 3 + 1 = 16$ olur ve değişkenlerin 4 bulunuşu vardır. Sembolleri saymak aynı sonucu verir.
3. Atomik $\alpha$ için $n(\alpha) = 0$, $n(\neg \psi) = n(\psi) + 1$ ve $n((\psi \circ \chi)) = n(\psi) + n(\chi)$.
:::

::: answer chk:plf-valuations
1. $p \to q$ değeri 0, $\neg p$ değeri 0, $\neg p \vee r$ değeri 0 olur ve kök $0 \to 0 = 1$ değerini alır.
2. Değişkenler $p_1$, $p_2$ ve $p_3$'tür, bu yüzden tabloda 8 satır vardır.
3. $\varphi = p$ için $\overline{v}(\varphi) = 1 \neq 0 = \overline{w}(\varphi)$. $p \vee q$ formülü $p$'yi içerir ve ikisi altında da 1 değerini alır.
:::

::: answer chk:plf-consequence
1. Hiçbiri sağlanabilir değildir. Birincide $\neg p$ ve $\neg q$, $p = q = 0$ olmasını gerektirir ve o zaman $p \vee q$ değeri 0 olur. İkincide $\neg r$, $r = 0$ olmasını gerektirir, sonra $p \to r$ ve $q \to r$, $p = q = 0$ olmasını gerektirir ve $p \vee q$ değeri 0 olur.
2. $p \vee q, \neg p \models q$ geçerlidir: $p \vee q$ değeri 1 ve $p$ değeri 0 ise $q$ değeri 1'dir. $p \to q \models q \to p$ geçerli değildir: $p = 0$, $q = 1$ ataması $p \to q$ formülünü sağlar ve $q \to p$ formülüne 0 değerini verir.
3. Her $v$, $p \vee \neg p$ formülüne 1 değerini, dolayısıyla $\neg (p \vee \neg p)$ formülüne 0 değerini verir. Yani $\{\neg (p \vee \neg p)\}$ sağlanabilir değildir ve @prop:plf-consequence-unsat, $\Gamma = \varnothing$ ile $\models p \vee \neg p$ sonucunu verir.
:::

::: answer chk:plf-substitution
1. $((\neg q \to q) \vee \neg \neg q)$ ve $((q \to p) \vee \neg q)$.
2. $(p \to (r \wedge s)) \vee ((r \wedge s) \to p)$.
3. $\neg (p \to q) \equiv \neg (\neg p \vee q) \equiv \neg \neg p \wedge \neg q \equiv p \wedge \neg q$. Bunlar sırasıyla @prop:implication-as-or, De Morgan yasası (@prop:de-morgan-logic) ve çift değilleme (@prop:stmt-laws) ile elde edilir ve her birinde @prop:plf-replacement kullanılır.
:::

::: answer chk:plf-counting
1. $2^{2^3} = 256$. Tek bir satırda 1 değerini alan bir fonksiyon o satırla belirlenir, bu yüzden bunlardan 8 tane vardır.
2. $T_4 = T_0 T_3 + T_1 T_2 + T_2 T_1 + T_3 T_0 = 5 + 2 + 2 + 5 = 14$. $T_3$'ün beş formülü $(((p \wedge p) \wedge p) \wedge p)$, $((p \wedge (p \wedge p)) \wedge p)$, $((p \wedge p) \wedge (p \wedge p))$, $(p \wedge ((p \wedge p) \wedge p))$ ve $(p \wedge (p \wedge (p \wedge p)))$ formülleridir.
3. Her biri bir mikrosaniye süren $2^{20} = 1\,048\,576$ satır: yaklaşık bir saniye.
:::

## Alıştırmalar

::: solution exr:plf-is-formula
1. Bir formüldür: $p, q, r, (q \vee r), (p \wedge (q \vee r))$.
2. Formül değildir. $\neg$ ile başlar, bu yüzden $\neg \psi$ olmalıdır ve $\psi = (p) \to q$ olur. Bu dizgi bir parantezle başlar, bu yüzden $(\theta \circ \chi)$ biçiminde olmalı ve sağ parantezle bitmelidir. Oysa $q$ ile biter.
3. Formül değildir. $(\psi \circ \chi)$ olsaydı, $\psi$ ve $(p \to q)$ ikisi de ikinci sembolde başlayan formüller olurdu, bu yüzden @cor:plf-no-prefix gereğince $\psi = (p \to q)$ olurdu. O zaman sonraki sembol bir ikili bağlaç değil, bir sağ parantez olur.
4. Bir formüldür: $p, \neg p, q, \neg q, \neg \neg q, (\neg p \leftrightarrow \neg \neg q)$.
5. Formül değildir. $(\psi \circ \chi)$ olsaydı, $\psi$ değişken $p$ ile başlardı, bu yüzden @lem:plf-forms gereğince $\psi = p$ olurdu. O zaman $\circ = \wedge$ ve $\chi = q \wedge r$ olurdu. Bu dizgi bir değişkenle başlar ve birden çok sembol içerir.
6. Formül değildir: $\bot$ ile başlar, bu yüzden atomik olmalıdır ama iki sembolü vardır.
:::

::: solution exr:plf-trees
1. Ana bağlaç $\wedge$ olup altında $p \to q$ ve $q \to p$ ağaçları vardır. Derinlik 2. Alt formüller: formülün kendisi, $(p \to q)$, $(q \to p)$, $p$, $q$; beş tane.
2. Ana bağlaç $\neg$; sonra $\neg$, $\vee$ ve yapraklar olarak $p$ ile $q$ üzerindeki $\neg$. Derinlik 4. Alt formüller: $\neg \neg (p \vee \neg q)$, $\neg (p \vee \neg q)$, $(p \vee \neg q)$, $p$, $\neg q$, $q$; altı tane.
3. Ana bağlaç $\vee$. Sol parça $((p \wedge q) \wedge r)$ ve sağ parça $\neg (p \to \bot)$ derinlik 2'dedir, bu yüzden derinlik 3'tür. Alt formüller: formülün kendisi, $((p \wedge q) \wedge r)$, $(p \wedge q)$, $\neg (p \to \bot)$, $(p \to \bot)$, $p$, $q$, $r$, $\bot$; dokuz tane.
:::

::: solution exr:plf-evaluate
1. $p \to q$ değeri 0, $q \to r$ değeri 1 olur, bu yüzden değer 1'dir.
2. $\neg r$ değeri 0, $q \vee \neg r$ değeri 0, $p \leftrightarrow 0$ değeri 0 olur ve değer 1'dir.
3. $p \wedge q$ değeri 0 olur, bu yüzden $(p \wedge q) \to r$ değeri 1'dir. $q \to r$ değeri 1 olur, bu yüzden $p \to (q \to r)$ değeri 1'dir. Değer $1 \leftrightarrow 1 = 1$ olur. Aslında bu formül bir totolojidir.
:::

::: solution exr:plf-tautologies
1, 2, 3, 5 ve 6 totolojidir. 2 için 0 değeri, $p = 0$ ve $(p \to q) \to p$ değerinin 1 olmasını gerektirir. Ama $p = 0$ iken $p \to q$ değeri 1'dir, bu yüzden $(p \to q) \to p$ değeri $1 \to 0 = 0$ olur. 4. formül totoloji değildir: $p = 1$, $q = 0$ için $1 \to 0 = 0$ olur.
:::

::: solution exr:plf-smallest-set
1. Formüller kümesi atomik formülleri içerir ve $\psi$ ile $\chi$ formülse $\neg \psi$ ve $(\psi \circ \chi)$ de formüldür: kuruluş dizilerini birleştirin ve yeni dizgiyi ekleyin. Şimdi $S$ kapalı bir küme olsun. Formüller üzerinde tümevarımla her formül $S$ içindedir: atomik olanlar $S$ içindedir ve kurallar $S$'yi korur. Yani formüller kümesi kapalıdır ve her kapalı kümenin içinde yer alır, dolayısıyla bütün kapalı kümelerin kesişimidir.
2. $L(\sigma)$ sol parantezlerin sayısı, $B(\sigma)$ ikili bağlaçların sayısı olsun. Atomik formüllerde $L = B = 0$ olur. $\neg \sigma$ dizgisi $\sigma$'nın $L$ ve $B$ değerlerine sahiptir. $(\sigma \circ \tau)$ dizgisinde $L = L(\sigma) + L(\tau) + 1$ ve $B = B(\sigma) + B(\tau) + 1$ olur. Yani $L = B$ olan küme kapalıdır ve 1. madde gereğince her formülü içerir. $(p)$ dizgisinde $L = 1$ ve $B = 0$, $((p \wedge q))$ dizgisinde $L = 2$ ve $B = 1$ olur.
:::

::: solution exr:plf-recursion-parts
$Y$, $\varphi$ bir formül ve $x \in X$ olmak üzere $(\varphi, x)$ ikililerinin kümesi olsun. @thm:plf-recursion-formulas teoremini $Y$ içinde değerlerle uygulayın: $a'(\alpha) = (\alpha, a(\alpha))$, $g'_\neg((\psi, x)) = (\neg \psi, h_\neg(\psi, x))$ ve $g'_\circ((\psi, x), (\chi, y)) = ((\psi \circ \chi), h_\circ(\psi, \chi, x, y))$. Teoremin verdiği fonksiyon $G$ olsun. $\varphi$ üzerinde tümevarımla $G(\varphi)$'nin ilk bileşeni $\varphi$'dir. Böylece $F(\varphi)$, $G(\varphi)$'nin ikinci bileşeni ise $F(\neg \psi) = h_\neg(\psi, F(\psi))$ olur ve $\circ$ için de aynısı geçerlidir. Teoremdeki gibi, teklik formüller üzerinde bir tümevarımdır. $\operatorname{Sub}$ için $h_\neg(\psi, A) = \{\neg \psi\} \cup A$ ve $h_\circ(\psi, \chi, A, B) = \{(\psi \circ \chi)\} \cup A \cup B$ alın.
:::

::: solution exr:plf-consequence-both
1. $\Gamma$ sağlanabilir değilse, kontrol edilecek bir atama olmadığı için iki iddia da geçerlidir. $v$, $\Gamma$'yı sağlıyorsa iki iddia $\overline{v}(\varphi) = 1$ ve $\overline{v}(\neg \varphi) = 1$ sonucunu verir ve bunlar birlikte doğru olamaz.
2. $\Delta$'yı sağlayan bir atama $\Gamma$'yı da sağlar, bu yüzden $\varphi$'yi de sağlar.
3. $v$, $\Gamma$'yı sağlasın. O zaman $\overline{v}(\varphi) = 1$ olur, yani $v$, $\Gamma \cup \{\varphi\}$ kümesini sağlar ve $\overline{v}(\psi) = 1$ olur.
4. $\overline{v}(\varphi \wedge \psi) = \min(\overline{v}(\varphi), \overline{v}(\psi))$ değeri, ancak ve ancak iki değer de 1 ise 1'dir. Örnek için $\Gamma = \varnothing$, $\varphi = p$ ve $\psi = \neg p$ alın: $\models p \vee \neg p$ geçerlidir ama ne $p$ ne de $\neg p$ bir totolojidir.
:::

::: solution exr:plf-depth
1. $\varphi$ üzerinde tümevarımla. Atomik $\varphi$ için $\ell = 1 = 2^{2} - 3$. $\neg \psi$ için $d(\psi) = d - 1$ olur, bu yüzden $\ell = 1 + \ell(\psi) \leq 1 + 2^{d+1} - 3 \leq 2^{d+2} - 3$. $(\psi \circ \chi)$ için iki parçanın da derinliği en çok $d - 1$'dir ve sınır derinlikle birlikte büyür, bu yüzden $\ell \leq 3 + 2(2^{d+1} - 3) = 2^{d+2} - 3$.
2. Atomik $\varphi$ için $0 \leq 0$. $\neg \psi$ için $d = d(\psi) + 1 \leq \ell(\psi) = \ell - 1$. $(\psi \circ \chi)$ için $d = \max(d(\psi), d(\chi)) + 1 \leq \max(\ell(\psi), \ell(\chi)) \leq \ell - 1$, çünkü $\ell = \ell(\psi) + \ell(\chi) + 3$.
3. 1\. maddede eşitlik: $\varphi_0 = p$ ve $\varphi_{d+1} = (\varphi_d \wedge \varphi_d)$; aynı hesapla uzunluğu $2^{d+2} - 3$ olur. 2. maddede eşitlik: önünde $d$ tane $\neg$ sembolü bulunan $p$.
:::

::: solution exr:plf-equivalences
1. İki taraf da ancak ve ancak $p$ ile $q$ aynı değeri alıyorsa 1'dir.
2. İki taraf da ancak ve ancak $p$ ile $q$ farklı değerler alıyorsa 1'dir.
3. 2 modülünde $a \leftrightarrow b = 1 + a + b$. Bu yüzden iki taraf da $p + q + r \pmod 2$ olur.
4. $p = 0$, $r = 0$ iken sol taraf 1'dir ve sağ taraf $(0 \to q) \to 0 = 1 \to 0 = 0$ olur.
:::

::: solution exr:plf-count-neg-and
Bağlacı olmayan bir formül $p$ ya da $q$'dur. @thm:plf-unique-readability gereğince $k \geq 1$ bağlaçlı bir formül ya $k - 1$ bağlaçlı bir $\psi$ ile $\neg \psi$ ya da bir $i$ için sırasıyla $i$ ve $k - 1 - i$ bağlaçlı $\psi$ ve $\chi$ ile $(\psi \wedge \chi)$ biçimindedir ve bu durumlar çakışmaz. Bu, özyinelemeyi ve $N_1 = 6$, $N_2 = 30$, $N_3 = 186$, $N_4 = 1290$ değerlerini verir. Paketin Go testi, formülleri listeleyerek bu sayıları kontrol eder.
:::

::: solution exr:plf-readability-by-count
1. $\circ$ öncesindeki parça $(\psi$ olup sayımı $1 + c(\psi) = 1$ olur. $\psi$ içindeki bir ikili bağlaç $(\tau$ ifadesinden sonra gelir, burada $\tau$, $\psi$'nin boş olmayan öz bir başlangıç dilimidir. Bir formülde $\neg$ asla bir ikili bağlaçla devam etmez, bu yüzden $\tau$ yalnızca $\neg$ sembollerinden oluşmaz. Böylece @lem:plf-parenthesis-count gereğince $c(\tau) \geq 1$ olur ve sayım en az 2'dir. $\chi$ içindeki bir ikili bağlaç $(\psi \circ \tau'$ ifadesinden sonra gelir ve aynı biçimde sayımı $1 + c(\tau') \geq 2$ olur.
2. $(\psi \circ \chi) = (\psi' \circ' \chi')$ olsun. Birinci okuma için 1. madde gereğince ana bağlacı sayımı 1 olan tek ikili bağlaçtır. İkinci okuma için 1. madde gereğince $\circ'$ bağlacının sayımı 1'dir. Yani $\circ'$ ile $\circ$ aynı bulunuştur ve o zaman $\psi = \psi'$ ve $\chi = \chi'$ olur.
3. Formülü soldan okuyun ve sayımı tutun. İlk sembol $\neg$ ise ana bağlaç bu $\neg$ sembolüdür. Aksi hâlde ana bağlaç, sayım 1 iken karşılaşılan ilk ikili bağlaçtır.
:::

::: solution exr:plf-replacement-direct
$\overline{v}(\psi) = \overline{v}(\psi')$ olacak biçimde bir $v$ seçin ve $\overline{v}(\chi[\psi/p]) = \overline{v}(\chi[\psi'/p])$ eşitliğini $\chi$ üzerinde tümevarımla ispatlayın. $\chi = p$ için bu, varsayımdır. Başka bir atomik $\chi$ için iki taraf da $\overline{v}(\chi)$ olur. Adımlar $\overline{v}$ için özyinelemeden çıkar. $\psi \equiv \psi'$ ise her $v$ için $\overline{v}(\psi) = \overline{v}(\psi')$ olur ve bu @prop:plf-replacement önermesini verir. $\Gamma \models \psi \leftrightarrow \psi'$ ise $\Gamma$'yı sağlayan her $v$ için $\overline{v}(\psi) = \overline{v}(\psi')$ olur, dolayısıyla $v$, $\chi[\psi/p] \leftrightarrow \chi[\psi'/p]$ formülünü sağlar.
:::

::: solution exr:plf-polish
1. Formüller üzerinde tümevarımla. Atomik bir formülün ağırlığı 1'dir ve boş olmayan öz bir başlangıç dilimi yoktur. $\neg \psi$ için ağırlık $0 + 1$ olur ve boş olmayan öz bir başlangıç dilimi ya ağırlığı 0 olan $\neg$ ya da $w(\tau) \leq 0$ olan $\neg \tau$ biçimindedir. $\circ \psi \chi$ için ağırlık $-1 + 1 + 1 = 1$ olur ve boş olmayan öz başlangıç dilimleri $\circ$ (ağırlık $-1$), $\circ \tau$ (ağırlık en çok $-1$), $\circ \psi$ (ağırlık 0) ve $\circ \psi \tau'$ (ağırlık en çok 0) biçimindedir.
2. Bir Polonya biçiminin öz bir başlangıç diliminin ağırlığı en çok 0'dır, bu yüzden ağırlığı 1 olan bir Polonya biçimi değildir. O zaman @thm:plf-unique-readability ispatı işler: ilk sembol biçimi belirler ve $\circ \psi \chi = \circ \psi' \chi'$ eşitliğinde $\psi$ ile $\psi'$ formüllerinden biri ötekinin başlangıç dilimidir, dolayısıyla $\psi = \psi'$ ve $\chi = \chi'$ olur.
3. $\sigma$'nın uzunluğu üzerinde güçlü tümevarımla. Ağırlığı 1 olan tek sembollü bir dizgi bir değişken ya da $\bot$ olur. Aksi hâlde ilk sembol $s$'nin ağırlığı en çok 0'dır. $s = \neg$ ise geri kalanın ağırlığı 1'dir ve aynı özelliğe sahiptir, bu yüzden tümevarım hipotezi gereğince bir Polonya biçimidir. $s$ bir ikili bağlaç ise geri kalanın başlangıç dilimlerinin ağırlıkları 0'dan başlar, her sembolde en çok 1 artar ve 2'de biter. Geri kalanı $\tau \rho$ olarak yazın; burada $\tau$ ağırlığı 1 olan en kısa başlangıç dilimidir. O zaman $\tau$ ve $\rho$ ikisi de ağırlık 1'e ve bu özelliğe sahiptir, bu yüzden birer Polonya biçimidir ve $s \tau \rho$ da öyledir.
:::

::: solution exr:plf-catalan
1. @exr:plf-polish gereğince bu özelliğe sahip dizgiler Polonya biçimleridir ve tek türlü okunabilirlik gereğince her biri tek bir formülden gelir. $p$ ve $\wedge$ içeren $n$ bağlaçlı bir formülün, @ex:plf-length gereğince $p$'nin $n + 1$ bulunuşu vardır.
2. Dizgileri ters çevirin: ağırlığı 1 olan bir dizgi, ancak ve ancak tersinin boş olmayan bütün başlangıç dilimlerinin ağırlığı pozitifse iyidir. Bu yüzden toplamı 1 olan $\pm 1$ sayılarından oluşan bir $y_1, \dots, y_N$ dizisinin, bütün kısmi toplamları pozitif olan tek bir döndürmesi olduğunu göstermek yeterlidir. $P_k = y_1 + \dots + y_k$ olsun ve $y_k$ değerleri $N$ periyoduyla tekrarlansın, böylece $P_{k+N} = P_k + 1$ olur. $0 \leq i < N$ için $i$ konumundan sonra başlayan döndürmenin kısmi toplamları, $i < k \leq i + N$ için $P_k - P_i$ olur. Bunların hepsi, ancak ve ancak $i < k < N$ için $P_i < P_k$ ve $0 \leq j \leq i$ için $P_i \leq P_j$ ise pozitiftir. Yani $i$, $\{0, \dots, N - 1\}$ içinde $P$ değerinin en küçük değerini aldığı son indis olmalıdır ve böyle tek bir indis vardır.
3. $n$ ile $n + 1$ ortak çarpana sahip olmadığı için, $n$ tane $\wedge$ ve $n + 1$ tane $p$ sembolünden oluşan bir dizginin $2n + 1$ farklı döndürmesi vardır. Böylece $\binom{2n+1}{n}$ dizgi, her birinde tek bir iyi dizgi bulunan $2n + 1$'lik gruplara ayrılır ve $T_n = \frac{1}{2n+1} \binom{2n+1}{n} = \frac{(2n)!}{n! \, (n+1)!} = \frac{1}{n+1} \binom{2n}{n}$ olur.
:::

::: solution exr:plf-iff-parity
1. 2 modülünde $1 - a \equiv 1 + a$ ve $(a \leftrightarrow b) \equiv 1 + a + b$. Bir değişken için formül $c = 0$ ile geçerlidir. $\neg \psi$ ve $(\psi \leftrightarrow \chi)$ için sabit 1 artar ve $n_p$ sayıları toplanır, bu yüzden formül sonraki adıma geçer.
2. $\bot$ yokken @ex:plf-length, $\leftrightarrow$ bağlacının $\sum_p n_p - 1$ kez bulunduğunu gösterir. Her $n_p$ çiftse, her $v$ için değer $c$ olur ve $c \equiv 1 + (\neg \text{ sayısı})$ olur; bu da ancak ve ancak $\neg$ çift sayıda bulunuyorsa 1'dir. Tersine, $\varphi$ bir totoloji olsun. Bütün değerleri 0 olan atama $c \equiv 1$ verir ve bir $p$ değişkeninin değerini değiştirmek sonucu $n_p$ kadar değiştirir, bu yüzden her $n_p$ çifttir. O zaman $\neg$ daha önceki gibi çift sayıda bulunur.
3. Birincisi bir totolojidir: $p$ ve $q$ ikişer kez bulunur ve $\neg$ hiç bulunmaz. İkincisi değildir, çünkü $q$ bir kez bulunur.
:::

::: solution exr:plf-post
1. $(p \vee p) \to p$ formülü $\neg (p \vee p) \vee p$ olur ve $p = 1$ ile $p = 0$ için 1'dir. İkinci, üçüncü ve dördüncü aksiyomlar geçerlidir, çünkü bir tikel evetlemenin parçalarından biri 1 ise, hangi sırada olursa olsun, değeri 1'dir. Beşinci için 0 değeri, $q \to r = 1$, $p \vee q = 1$ ve $p \vee r = 0$ olmasını gerektirir. O zaman $p = r = 0$ olur, dolayısıyla $q = 1$ ve $q \to r = 0$ olur; bu bir çelişkidir.
2. @prop:plf-substitution gereğince yerine koyma totolojileri korur. $\varphi$ ve $\varphi \to \psi$ totolojiyse her $v$ için $\overline{v}(\varphi) = 1$ ve $\overline{v}(\varphi \to \psi) = 1$ olur, bu yüzden $\overline{v}(\psi) = 1$ olur. Bir türetimin uzunluğu üzerinde tümevarımla her teorem bir totolojidir.
3. $\varphi$ ve $\neg \varphi$ ikisi de teorem olsaydı, ikisi de totoloji olurdu ama $\overline{v}(\neg \varphi) = 1 - \overline{v}(\varphi)$. $p$ formülü bir totoloji değildir, bu yüzden bir teorem değildir.
:::

::: solution exr:plf-frege
1. $a \to (b \to a)$ için 0 değeri $a = 1$ ve $b \to a = 0$ olmasını gerektirir, bu yüzden $a = 0$ olur. İkincisi için 0 değeri $c = 1$ ve $c \to a = 0$ ifadesinden $a = 0$ olmasını gerektirir. O zaman $c \to b = 1$ ifadesi $b = 1$ verir, dolayısıyla $c \to (b \to a) = 1 \to 0 = 0$ olur ve bu, birinci öncülle çelişir. Üçüncüsü için 0 değeri $b = 1$, $d = 1$ ve $a = 0$ olmasını gerektirir ve o zaman $d \to (b \to a)$ değeri 0 olur. Dördüncüsü karşıt terstir (@prop:contrapositive) ve son ikisi çift değillemedir.
2. Her koşullu önerme, hükmünü ve hipotezini bir çizgiyle birleşen iki satıra koyar, bu yüzden çizim oluşum ağacıdır ve sayfadaki konum parantezlerin işini yapar.
3. $\varphi \wedge \psi \equiv \neg (\varphi \to \neg \psi)$, $\varphi \vee \psi \equiv \neg \varphi \to \psi$, $\varphi \leftrightarrow \psi \equiv \neg ((\varphi \to \psi) \to \neg (\psi \to \varphi))$ ve $\bot \equiv \neg (p \to p)$. Formüller üzerinde tümevarımla ve her adımda @prop:plf-replacement kullanılarak, her formül $\neg$ ve $\to$ ile yazılmış bir formüle denktir.
:::

::: solution exr:plf-compute-table
1. Tablolar @exr:plf-tautologies ile uyuşur.
2. Her $n$ için sayı $2^{n-1}$'dir. @exr:plf-iff-parity gereğince $\overline{v}(\varphi_n) \equiv (n - 1) + v(p_1) + \dots + v(p_n) \pmod 2$ olur ve $2^n$ atamanın tam yarısı her bir pariteyi verir.
3. Süre $n 2^n$ gibi büyür: $n$'nin her 2 artışı süreyi yaklaşık 4 ile çarpar. $n = 20$'den $n = 40$'a çarpan yaklaşık $2 \cdot 2^{20}$, yani iki milyondur. $n = 20$ için bir saniye süren bir tablo, $n = 40$ için yaklaşık 24 gün sürer.
:::
