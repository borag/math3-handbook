---
title: Robinson aritmetiği ve Peano aritmetiği
source: content/F2-logic/10-peano-arithmetic/02-pa-axioms.md
source_hash: "f77c13b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım dili belirler ve iki aksiyom kümesi yazar. Birincisi, ardıl, toplam ve çarpım hakkında sonlu bir olgu listesidir. İkincisi, her formül için @sec:pa-two-kinds içindeki tümevarım aksiyomunu ekler.

## Dil ve standart model

::: definition def:pa-language (Aritmetiğin dili)
*Aritmetiğin dili* $\mathcal{L}_A$ bir $0$ sabit sembolüne, tekli bir $S$ fonksiyon sembolüne, $+$ ve $\cdot$ ikili fonksiyon sembollerine ve ikili bir $<$ bağıntı sembolüne sahiptir.
:::

::: lean def:pa-language
:::

Bu dil, Bölüm 5'teki $\mathcal{L}_{\mathrm{ar}}$ dilidir ve Bölüm 8'deki $\mathcal{L}_A$ dilidir. $x + y$, $x \cdot y$ ve $x < y$ ifadelerini argümanların arasına yazarız. $x \leq y$, $x < y \vee x = y$ anlamına gelir. $x \neq y$, $\neg (x = y)$ anlamına gelir.

::: definition def:pa-standard-model (Standart model)
Evreni $\mathbb{N}$ olan, $0$ sembolünün $0$ sayısı olduğu, $S(n) = n + 1$ olduğu ve $+$, $\cdot$, $<$ sembollerinin olağan anlamlarını taşıdığı $\mathfrak{N} = (\mathbb{N}, 0, S, +, \cdot, <)$ $\mathcal{L}_A$-yapısına **aritmetiğin standart modeli** (standard model of arithmetic) denir. Bu yapının $\operatorname{Th}(\mathfrak{N})$ teorisine *doğru aritmetik* denir.
:::

::: lean def:pa-standard-model
:::

::: definition def:pa-numeral (Sayı terimi)
Her $n \in \mathbb{N}$ için **sayı terimi** (numeral) $\bar{n}$, özyinelemeyle tanımlanan kapalı terimdir: $\bar{0} = 0$ ve $\overline{n + 1} = S(\bar{n})$.
:::

::: lean def:pa-numeral
:::

Yani $\bar{3}$, $S(S(S(0)))$'tür. $\mathfrak{N}$ içinde $\bar{n}$'nin değeri, $n$ üzerinde tümevarımla, $n$'dir. Başka bir $\mathfrak{M}$ yapısında $\bar{n}^{\mathfrak{M}}$ değeri, $0^{\mathfrak{M}}$ elemanından $S^{\mathfrak{M}}$'nin $n$ adımıyla ulaşılan elemandır.

## Robinson aritmetiği

::: definition def:pa-robinson (Robinson aritmetiği)
Şu sekiz formülün evrensel kapanışlarından oluşan $\mathsf{Q}$ kümesine **Robinson aritmetiği** (Robinson arithmetic) denir.

| Ad | Aksiyom |
|---|---|
| Q1 | $S(x) \neq 0$ |
| Q2 | $S(x) = S(y) \to x = y$ |
| Q3 | $x \neq 0 \to \exists y \, (x = S(y))$ |
| Q4 | $x + 0 = x$ |
| Q5 | $x + S(y) = S(x + y)$ |
| Q6 | $x \cdot 0 = 0$ |
| Q7 | $x \cdot S(y) = x \cdot y + x$ |
| Q8 | $x < y \leftrightarrow \exists z \, (x + S(z) = y)$ |
:::

::: lean def:pa-robinson
:::

Q1'den Q7'ye kadar olan aksiyomlar R. M. Robinson'un aksiyomlarıdır. Dilimizde $<$ sembolü bulunduğu için Q8, sıralamayı toplamdan tanımlar. Her aksiyom $\mathfrak{N}$ içinde doğrudur. Q4'ten Q7'ye kadar olanlar, F1 Bölüm 7'deki toplam ve çarpımın özyinelemeli tanımlarıdır.

$\mathsf{Q} \vdash \sigma$ olduğunu ispatlamak için $\mathsf{Q}$'nun her modelinin $\sigma$'yı sağladığını göstereceğiz. O zaman $\mathsf{Q} \models \sigma$ olur ve @cor:henk-strong-completeness ile $\mathsf{Q} \vdash \sigma$ olur. İspatlarda bir modelin elemanlarını dilin terimleriyle adlandırırız ve $0$, $S$, $+$, $\cdot$, $<$ sembollerini bunların modeldeki değerleri için yazarız. Bu yöntemi bölümün tamamında kullanırız.

::: proposition prop:pa-numerals (Q, sayı terimleriyle hesap yapar)
Her $n, m \in \mathbb{N}$ için:

1. $\mathsf{Q} \vdash \bar{n} + \bar{m} = \overline{n + m}$ ve $\mathsf{Q} \vdash \bar{n} \cdot \bar{m} = \overline{n m}$;
2. $n \neq m$ ise $\mathsf{Q} \vdash \bar{n} \neq \bar{m}$;
3. $\mathsf{Q} \vdash \neg (x < 0)$ ve $\mathsf{Q} \vdash x < S(y) \leftrightarrow (x < y \vee x = y)$; dolayısıyla $n \geq 1$ için $\mathsf{Q} \vdash x < \bar{n} \leftrightarrow (x = \bar{0} \vee x = \bar{1} \vee \dots \vee x = \overline{n - 1})$;
4. $n < m$ ise $\mathsf{Q} \vdash \bar{n} < \bar{m}$ ve $n \geq m$ ise $\mathsf{Q} \vdash \neg (\bar{n} < \bar{m})$.
:::

::: proof
$\mathfrak{M}$, $\mathsf{Q}$'nun bir modeli olsun. Aşağıdaki her tümevarım, teorinin dışında, $\mathbb{N}$ içindeki bir $m$ ya da $n$ sayısı üzerindedir. $\mathsf{Q}$ teorisinin tümevarım aksiyomları yoktur.

1. $m = 0$ için Q4 ile $\bar{n} + \bar{0} = \bar{n}$ olur. Adım için Q5 ve tümevarım hipotezi ile $\bar{n} + \overline{m + 1} = \bar{n} + S(\bar{m}) = S(\bar{n} + \bar{m}) = S(\overline{n + m}) = \overline{n + m + 1}$ olur. Çarpım için Q6 ile $\bar{n} \cdot \bar{0} = 0$ olur. Q7, hipotez ve toplam kısmı ile $\bar{n} \cdot S(\bar{m}) = \bar{n} \cdot \bar{m} + \bar{n} = \overline{n m} + \bar{n} = \overline{n m + n}$ olur.
2. $n < m$ olsun ve $n$ üzerinde tümevarım kullanalım. $n = 0$ ise Q1 ile $\bar{m} = S(\overline{m - 1}) \neq 0$ olur. $n \geq 1$ ve $\bar{n} = \bar{m}$ ise $S(\overline{n - 1}) = S(\overline{m - 1})$ olur. Q2 ile $\overline{n - 1} = \overline{m - 1}$ çıkar ve bu hipoteze aykırıdır.
3. Q8 ile $x < 0$, bir $z$ için $x + S(z) = 0$ demektir. Oysa Q5 ve Q1 ile $x + S(z) = S(x + z) \neq 0$'dır. Sonra $x < S(y)$, bir $z$ için $x + S(z) = S(y)$ demektir. Bu, $S(x + z) = S(y)$ demektir. Q2 ile bu, $x + z = y$ demektir. Q3 ile $z = 0$ ya da $z = S(w)$ olur. $z = 0$ ise Q4 ile $x = y$ olur. $z = S(w)$ ise $x + S(w) = y$ olur, yani $x < y$. Karşıt yön aynı adımların tersine yürütülmesiyle gelir. Son iddia $n$ üzerinde tümevarımla çıkar.
4. $n < m$ ise $\bar{n}$, $\bar{m}$ için madde 3'teki listede yer alan terimlerden biridir. $n \geq m$ ve $\bar{n} < \bar{m}$ ise madde 3 gereğince bir $k < m \leq n$ için $\bar{n} = \bar{k}$ olur. Bu da madde 2'ye aykırıdır.
:::

Demek ki $\mathsf{Q}$, değişken içermeyen her cümleye karar verir. Böyle bir cümle kapalı terimleri karşılaştırır. Madde 1 gereğince her kapalı terim $\mathsf{Q}$ içinde bir sayı terimine eşittir ve madde 2 ile madde 4 karşılaştırmaya karar verir. @sec:pa-proves bunu sınırlı niceleyicili cümlelere genişletir.

## Q'nun ispatlamadıkları

$\mathsf{Q}$, belirli sayılar hakkındaki olguları ispatlar. $x + y = y + x$ gibi genel yasaları ispatlamaz. Bunu görmek için yasanın sağlanmadığı bir model kurarız.

::: proposition prop:pa-q-not-commutative (Toplamanın değişmeli olmadığı bir Q modeli)
$\mathsf{Q} \nvdash \forall x \, \forall y \, (x + y = y + x)$.
:::

::: proof
$M = \mathbb{N} \cup \{a, b\}$ olsun; $a$ ve $b$ iki yeni elemandır. $a$ ve $b$'ye *yeni* diyelim. $\mathfrak{M}$ işlemlerini şöyle tanımlayalım. $\mathbb{N}$ üzerinde işlemler olağan işlemlerdir. $S(a) = a$ ve $S(b) = b$ olsun. Toplam için $y$ yeni ise $x + y = y$, $x$ yeni ve $n \in \mathbb{N}$ ise $x + n = x$ olsun. Çarpım için $x \cdot 0 = 0$ olsun. $x$ yeni ve $n \geq 1$ ise $x \cdot n = x$ olsun. $0 \cdot y = 0$ olsun. $y$ yeni ve $n \geq 1$ ise $n \cdot y = y$ olsun. $x$ ve $y$ yeni ise $x \cdot y = x$ olsun. $<$ sembolünü Q8 ile tanımlayalım.

Q1, Q2 ve Q3 sağlanır: $S$ birebirdir, $0$ sayısı $S$'nin bir değeri değildir ve $a = S(a)$, $b = S(b)$'dir. Q4 her $x$ için sağlanır. Q5 için $y$ yeni ise, $S(y) = y$ olduğundan iki taraf da $y$'ye eşittir. $y \in \mathbb{N}$ ve $x$ yeni ise iki taraf da $x$'e eşittir. $\mathbb{N}$ üzerinde Q5 olağan yasadır. Q6 ve Q7'nin kontrolleri benzerdir. Örneğin yeni $x$ ve $y$ için $x \cdot S(y) = x \cdot y = x$ ve $x \cdot y + x = x + x = x$ olur. Dolayısıyla $\mathfrak{M} \models \mathsf{Q}$. Ama $a + b = b$ ve $b + a = a$'dır. Böylece $\mathfrak{M}$, $\forall x \, \forall y \, (x + y = y + x)$ cümlesini sağlamaz ve sağlamlık teoremiyle (@thm:fnd-soundness) $\mathsf{Q}$ bu cümleyi ispatlamaz.
:::

@fig:pa-q-countermodel bu yapıyı gösteriyor. Aynı model, $a + S(a) = a$ olduğundan, $\mathsf{Q}$'nun $S(x) \neq x$ ve $\neg (x < x)$ önermelerini de ispatlamadığını gösterir.

::: figure fig:pa-q-countermodel {fig=f2-pa-q-countermodel width=0.95}
@prop:pa-q-not-commutative içindeki $\mathsf{Q}$ modeli. Ardıl okları olan $0, 1, 2, \dots$ sayıları ve her biri kendi ardılı olan iki yeni nokta $a$ ve $b$. Tablo, yeni noktalar için $x + y$ değerini verir: sağdaki yeni eleman kazanır ve bir yeni elemana eklenen sayı onu değiştirmez. Yani $a + b = b$ iken $b + a = a$'dır.
:::

## Peano aritmetiği

::: definition def:pa-induction-schema (Tümevarım şeması)
$\varphi(x, y_1, \dots, y_m)$, $\mathcal{L}_A$'nın bir formülü olsun. Bu formülün *tümevarım aksiyomu* $\mathrm{I}_\varphi$ şu cümledir:
$$ \forall y_1 \cdots \forall y_m \, \Bigl( \bigl( \varphi(0, \bar{y}) \wedge \forall x \, (\varphi(x, \bar{y}) \to \varphi(S(x), \bar{y})) \bigr) \to \forall x \, \varphi(x, \bar{y}) \Bigr) , $$
burada $\bar{y}$, $y_1, \dots, y_m$ dizisini gösterir. Bütün $\varphi$ formülleri için $\mathrm{I}_\varphi$ cümlelerinin kümesine **tümevarım şeması** (induction schema) denir.
:::

::: lean def:pa-induction-schema
:::

Her formül için bir aksiyom olmak üzere, tek biçimli aksiyomlardan oluşan bir kümeye **aksiyom şeması** (axiom schema) denir. Tümevarım şeması sonsuzdur, ama bir program üyelerini listeleyebilir ve verilen bir cümlenin bunlardan biri olup olmadığına karar verebilir. @fig:pa-induction-schema ilk üyeleri listeler. $y_j$ değişkenleri parametrelerdir. Bir $\mathfrak{M}$ modelinde $\mathrm{I}_\varphi$ aksiyomu, $\varphi$ ile $M$'den alınan parametrelerle tanımlanan her kümenin, $0$'ı içeriyorsa ve $S$ altında kapalıysa, $M$'nin tamamı olduğunu söyler.

::: figure fig:pa-induction-schema {fig=f2-pa-induction-schema width=0.95}
Her $\varphi$ formülü için bir aksiyom olan bir aksiyom sütunu olarak tümevarım şeması. Her aksiyom, formülünün tanımladığı kümeyi kapsar. Sütun sonsuza kadar gider ama modelin alt kümeleri arasında nokta olarak çizilen yalnızca tanımlanabilir kümelere ulaşır.
:::

::: definition def:pa-peano-arithmetic (Peano aritmetiği)
$\mathsf{Q}$ aksiyomlarından ve tümevarım şemasından oluşan $\mathsf{PA}$ cümle kümesine **Peano aritmetiği** (Peano arithmetic) denir.
:::

::: lean def:pa-peano-arithmetic
:::

$\mathsf{PA}$'nın her aksiyomu $\mathfrak{N}$ içinde doğrudur: $\mathbb{N}$ tüm alt kümeler için tümevarımı sağladığından her $\mathrm{I}_\varphi$ geçerlidir. Dolayısıyla $\mathfrak{N} \models \mathsf{PA}$ ve $\mathsf{PA}$ tutarlıdır (@cor:fnd-consistent-if-model). Bölüm 9'daki gibi $\operatorname{Cn}(\mathsf{PA})$, $\mathsf{PA}$'nın türettiği cümlelerin kümesidir. Bu küme $\operatorname{Th}(\mathfrak{N})$ içinde yer alır. Bölüm 11, iki kümenin farklı olduğunu gösterir.

::: check chk:pa-axioms
1. $\bar{1} + \bar{1} = \bar{2}$ eşitliğini $\mathsf{Q}$ aksiyomlarıyla türetin ve her adımda aksiyomun adını yazın.
2. $(\mathbb{Z}, 0, x \mapsto x + 1, +, \cdot, <)$ yapısında $\mathsf{Q}$'nun hangi aksiyomu sağlanmaz? Sıralama hâlâ Q8 ile veriliyor mu?
3. $\varphi(x, y)$ formülü $y + x = x + y$ olduğunda $\mathrm{I}_\varphi$ tümevarım aksiyomunu yazın. Bu aksiyom bir modelde hangi küme hakkında konuşur?
:::
