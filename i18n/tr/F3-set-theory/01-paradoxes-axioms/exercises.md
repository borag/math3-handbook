---
title: Alıştırmalar
source: content/F3-set-theory/01-paradoxes-axioms/exercises.md
source_hash: "aac1b5a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:zfc-union-power {level=1}
$A = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ ve $B = \{\{\emptyset\}, \{\{\emptyset\}\}\}$ olsun. Her kümeyi hesaplayın ve onu küme yapan aksiyomları söyleyin.

1. $\bigcup A$, $\bigcup B$ ve $\bigcup \bigcup B$.
2. $A \cap B$, $A \cup B$ ve $A \setminus B$.
3. $\mathcal{P}(B)$ ve $\mathcal{P}(\bigcup B)$.
:::

::: exercise exr:zfc-which-sets {level=1}
Bu sınıflardan hangileri kümedir? Her küme için onu veren aksiyomları söyleyin. Her öz sınıf için bir gerekçe gösterin, bunun için @thm:zfc-no-universal-set sonucunu ya da onun ispatındaki argümanı kullanın.

1. $\{x : x \subseteq \omega\}$.
2. $\{x : x = x\}$.
3. $\{x \in \omega : x \notin x\}$.
4. $\{x : \emptyset \in x\}$.
5. $a$ ve $b$ kümeleri için $\{x : x \in a \text{ veya } x \in b\}$.
:::

::: exercise exr:zfc-formulas {level=1}
@ex:zfc-abbreviations içindeki gibi, her ifadeyi yalnızca $\in$ ve $=$ kullanan bir formül olarak yazın.

1. $x \subseteq y$.
2. $z = \{x, y\}$.
3. $z = \bigcup x$.
4. $z = \mathcal{P}(x)$.
:::

::: exercise exr:zfc-codes-small {level=1}
@thm:zfc-ackermann sonucunu kullanın.

1. $\{\{\emptyset\}, \{\{\emptyset\}\}\}$, $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ ve $\{\{\emptyset, \{\emptyset\}\}\}$ kümelerinin kodlarını bulun.
2. $d(20)$ ve $d(100)$ kümelerini yalnızca $\emptyset$ ve küme parantezleriyle yazın.
3. $d(0), \dots, d(15)$ kümelerinden hangilerinin tam olarak iki elemanı vardır?
:::

::: exercise exr:zfc-no-universal {level=2}
$A$ bir küme olsun ve $r_A = \{x \in A : x \notin x\}$ olsun.

1. Russell paradoksundaki argümanla $r_A \notin A$ olduğunu gösterin.
2. Cantor teoremini kullanmadan, her $A$ kümesi için $\mathcal{P}(A) \not\subseteq A$ olduğunu çıkarın.
3. Madde 2'den @thm:zfc-no-universal-set sonucunu yeniden çıkarın.
:::

::: exercise exr:zfc-separation-replacement {level=2}
Bu alıştırma, @prop:zfc-replacement-separation ispatını inceler.

1. $A = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ ve $\varphi(x) = (x \ne \emptyset)$ olsun. Bir $a$ seçin, ispattaki $\psi(x, y)$ formülünü yazın ve her $x \in A$ için $F(x)$ değerini ve $F[A]$ görüntüsünü hesaplayın.
2. İspat, $\varphi$ formülünü sağlayan bir $a$ değeri seçer. Neden her $\varphi$ formülü için $\emptyset$ gibi aynı sabit kümeyi kullanamaz?
3. Aynı yöntemle, ayırma yerine değiştirmeyi kullanarak, $A \setminus B \ne \emptyset$ olduğunda $A \setminus B$ sınıfının bir küme olduğunu gösterin.
:::

::: exercise exr:zfc-pairing-replacement {level=2}
Bu alıştırma, @prop:zfc-pairing-from-replacement ispatını izler.

1. Genişleme aksiyomunu kullanarak $\mathcal{P}(\emptyset) = \{\emptyset\}$ ve $\mathcal{P}(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$ olduğunu gösterin.
2. Çiftleme aksiyomunu kullanmadan, $\{\emptyset\}$ üzerinde değiştirmeyi kullanarak her $a$ kümesi için $\{a\}$ sınıfının bir küme olduğunu gösterin.
3. Önermenin ispatında $a = b$ olduğunda görüntü nedir?
4. Bu ispatta $\emptyset$ kümesinin varlığını hangi aksiyom verir? Aynı işi görecek ikinci bir aksiyom söyleyebilir misiniz?
:::

::: exercise exr:zfc-no-loops {level=2}
Temel aksiyomunu kullanın.

1. $a \in b$, $b \in c$ ve $c \in a$ olacak biçimde $a, b, c$ kümelerinin olmadığını gösterin.
2. Her $n \ge 1$ için $a_1 \in a_2 \in \dots \in a_n \in a_1$ olacak biçimde $a_1, \dots, a_n$ kümelerinin olmadığını gösterin.
3. Her $x$ kümesi için $x \ne \{x\}$ ve $x \ne \{\{x\}\}$ olduğunu gösterin.
:::

::: exercise exr:zfc-intersection {level=2}
Bu alıştırma, @prop:zfc-intersection-set ispatını izler.

1. $\bigcap \{A, B\} = A \cap B$ olduğunu gösterin.
2. Her $X \in \mathcal{F}$ için $\bigcap \mathcal{F} \subseteq X$ olduğunu ve boş olmayan her $\mathcal{F}$ için $\bigcap \mathcal{F} \subseteq \bigcup \mathcal{F}$ olduğunu gösterin.
3. $\bigcap \mathcal{F}$ kümesinin tanımlayıcı formülü $\forall y \, (y \in \mathcal{F} \to x \in y)$ formülüdür. $\mathcal{F} = \emptyset$ olduğunda bu formül hangi sınıfı tanımlar? Bu sınıf bir küme midir?
:::

::: exercise exr:zfc-hf-power-code {level=2}
$x \in \mathrm{HF}$ kümesinin kodu $n = c(x)$ olsun. $m$'nin 1 olan her biti $n$'nin de 1 olan bir bitiyse $m$'ye $n$'nin bir *alt maskesi* deyin.

1. Şunu gösterin: $y \subseteq x$ ancak ve ancak $c(y)$, $n$'nin bir alt maskesi ise doğrudur.
2. $c(\mathcal{P}(x)) = \sum 2^m$ olduğunu çıkarın. Burada toplam, $n$ sayısının alt maskeleri $m$ üzerinden alınır.
3. $\mathcal{P}(d(3))$ ve $\mathcal{P}(d(5))$ kümelerinin kodlarını hesaplayın ve birincisini @ex:zfc-codes ile karşılaştırarak kontrol edin.
:::

::: exercise exr:zfc-rank-codes {level=2 compute=true}
@thm:zfc-ackermann gereğince $H_5$'in elemanlarının kodları $0$'dan $65\,535$'e kadar olan sayılardır. Bölüm 10 bunların rankı en çok 4 olan kümeler olduğunu gösterir. Bir $x$ kümesinin her elemanı $x$ kümesinin alt kümesiyse $x$ kümesine *geçişken* denir.

1. Şunu gösterin: $d(n)$ ancak ve ancak, $n$'nin 1 olan her $i$ biti için $i$'nin 1 olan her biti $n$'nin de 1 olan bir biti ise geçişkendir.
2. `examples/F3/hfset` paketiyle ya da kendi programınızla, geçişken kümelerin 64'ten küçük kodlarını listeleyin.
3. $H_4$ ve $H_5$ içindeki geçişken kümeleri sayın.
:::

::: exercise exr:zfc-singletons-proper {level=3}
$\mathbf{S} = \{x : \exists y \; x = \{y\}\}$, bütün tek elemanlı kümelerin sınıfı olsun.

1. $\mathbf{S}$ bir küme olsaydı $\bigcup \mathbf{S}$ kümesinin her kümeyi içeren bir küme olacağını gösterin.
2. $\mathbf{S}$ sınıfının bir öz sınıf olduğunu çıkarın.
3. Tam olarak iki elemanlı bütün kümelerin sınıfının da öz sınıf olduğunu aynı yolla gösterin.
:::

::: exercise exr:zfc-successors-differ {level=3}
$s_0 = \emptyset$ ve $s_{n+1} = S(s_n) = s_n \cup \{s_n\}$ olsun. Temel aksiyomunu kullanmayın.

1. $n$ üzerinde güçlü tümevarımla $s_n = \{s_0, \dots, s_{n-1}\}$ olduğunu ve $s_n$ kümesinin tam olarak $n$ elemanı olduğunu gösterin.
2. $m \ne n$ için $s_m \ne s_n$ olduğunu çıkarın.
3. Her tümevarımsal kümenin sonsuz olduğunu çıkarın.
:::

::: exercise exr:zfc-hf-finite {level=3}
$x = y_0 \ni y_1 \ni \dots \ni y_k = y$ biçimindeki bütün sonlu zincirler üzerindeki her $y$ kümesi sonluysa $x$ kümesine *ikinci anlamda kalıtsal sonlu* deyin. Bölüm 2'deki bir olguyu kullanabilirsiniz: böyle zincirler üzerindeki kümeler bir $T(x)$ kümesi oluşturur ve $T(x)$, elemanlarının her elemanını içerir.

1. Her $x \in \mathrm{HF}$ kümesinin ikinci anlamda kalıtsal sonlu olduğunu gösterin.
2. Karşıtını ispatlamak için $\{y \in T(x) : y \notin \mathrm{HF}\}$ kümesine temel aksiyomunu uygulayın.
3. Madde 2 temel aksiyomunu nerede kullanır? Temel aksiyomu olmayan bir teoride karşıtın geçerli olmadığı bir küme görebiliyor musunuz?
:::

::: exercise exr:zfc-hf-arith {level=3}
$x, y \in \mathrm{HF}$ kümelerinin kodları $m = c(x)$ ve $n = c(y)$ olsun. Bit düzeyinde “veya” ve bit düzeyinde “ve” işlemlerini $\mathbin{|}$ ve $\mathbin{\&}$ ile yazın.

1. $c(x \cup y) = m \mathbin{|} n$ ve $c(x \cap y) = m \mathbin{\&} n$ olduğunu gösterin.
2. $c(\{x, y\}) = 2^m \mathbin{|} 2^n$ olduğunu ve $c(\bigcup x)$ değerinin $x$ kümesinin elemanlarının kodlarının bit düzeyinde “veya”sı olduğunu gösterin.
3. $c(S(x)) = m + 2^m$ olduğunu gösterin. Bu, $x$ hakkında hangi olguyu kullanır?
4. $S(d(3))$ ve $\bigcup d(11)$ kümelerinin kodlarını hesaplayın.
:::

::: exercise exr:zfc-hf-foundation {level=3}
Bu alıştırma, temel aksiyomunun $\mathrm{HF}$ içinde geçerli olduğunun, kodlar yerine $H_n$ aşamalarını kullanan ikinci bir ispatını verir.

1. $x \in \mathrm{HF}$ boş olmayan bir küme olsun ve $n$, $x \cap H_n \ne \emptyset$ olan en küçük sayı olsun. $y \in x \cap H_n$ seçin. $y \cap x = \emptyset$ olduğunu gösterin.
2. İspatın, bütün kümeler için temel aksiyomunu kullanmadığını gösterin. Yani bir kümenin kendi elemanı olduğu bir teoride bile $\mathrm{HF}$ temel aksiyomunu sağlar.
3. $x_0 \in \mathrm{HF}$ olmak üzere $x_0 \ni x_1 \ni x_2 \ni \dots$ biçiminde sonsuz bir dizinin olmadığını gösterin.
:::

::: exercise exr:zfc-fraenkel {level=4 source=fraenkel1922}
Fraenkel 1922'de, Zermelo'nun 1908 tarihli aksiyomlarının $\omega, \mathcal{P}(\omega), \mathcal{P}(\mathcal{P}(\omega)), \dots$ kümelerinin her birini verdiğini ama hepsini içeren bir küme vermediğini gözlemledi. $W_0 = \omega$, $W_{n+1} = W_n \cup \mathcal{P}(W_n)$ olsun ve $\mathbf{M}$, bir $W_n$ içinde bulunan kümelerin sınıfı olsun. ZFC içinde çalışın.

1. Her $W_n$ kümesinin geçişken olduğunu gösterin: $W_n$ kümesinin her elemanı $W_n$ kümesinin bir alt kümesidir.
2. $\mathbf{M}$ sınıfının $\omega$ kümesini içerdiğini ve $a$, $b$, $x$ kümelerini içerdiğinde $\{a, b\}$, $\bigcup x$, $\mathcal{P}(x)$ ve $x$ kümesinin her alt kümesini de içerdiğini gösterin. Böylece ayırma, çiftleme, birleşim, kuvvet kümesi ve sonsuzluk aksiyomları $\mathbf{M}$ içinde geçerlidir. Genişleme, temel ve seçim aksiyomları da orada geçerlidir ve bunu doğru kabul edebilirsiniz.
3. Tümevarımla $\mathcal{P}^n(\omega) \notin W_n$ olduğunu gösterin.
4. $\{\mathcal{P}^n(\omega) : n \in \omega\}$ kümesinin $\mathbf{M}$ içinde olmadığını, dolayısıyla değiştirmenin $\mathbf{M}$ içinde geçerli olmadığını çıkarın.
:::

::: exercise exr:zfc-mirimanoff {level=4 source=mirimanoff1917}
Mirimanoff, her azalan $x = x_0 \ni x_1 \ni x_2 \ni \dots$ zinciri sonluysa bir kümeye *olağan* (ordinary), böyle zincirlerden biri sonsuzsa *olağandışı* (extraordinary) dedi.

1. Olağan bir kümenin her elemanının olağan olduğunu ve bütün elemanları olağan olan bir kümenin olağan olduğunu gösterin.
2. Olağan kümelerin bir $\Omega$ kümesi oluşturduğunu varsayın. $\Omega$ kümesinin olağan olduğunu gösterin ve $\Omega \in \Omega$ varsayımından bir çelişki türetin. Bu, Mirimanoff paradoksudur.
3. Temel aksiyomu altında her kümenin olağan olduğunu, dolayısıyla $\Omega$ kümesinin $\mathbf{V}$ sınıfı olacağını gösterin. Bu durumda madde 2, bu bölümün hangi teoremini yeniden ispatlar?
:::
