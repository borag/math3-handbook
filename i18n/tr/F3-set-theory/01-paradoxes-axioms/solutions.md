---
title: Çözümler
source: content/F3-set-theory/01-paradoxes-axioms/solutions.md
source_hash: "c7ec2dfe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:zfc-russell
1. Üçü de. $1$ sayısı kendisinin elemanı değildir, $\{1\} \ne 1$ olduğundan $\{1\} \notin \{1\}$, ve $\{\{1\}\} \ne \{1\}$ olduğundan $\{\{1\}\} \notin \{\{1\}\}$. Dolayısıyla küme $A$'nın kendisidir. Bu küme $A$'nın elemanı değildir: üç elemanı vardır, $\{1\}$ ve $\{\{1\}\}$ ise birer elemana sahiptir.
2. Berber $r$'nin rolünü oynar, “$y$, $x$'i tıraş eder” ifadesi de $x \in y$ rolünü oynar.
3. Dönüşüm her $x$'i $x$'e gönderir, bu yüzden köşegen kümesi $\{x \in U : x \notin f(x)\}$, $\{x \in U : x \notin x\}$ olur. Her küme $U$ içindedir, dolayısıyla bu küme $\{x : x \notin x\} = R$'dir.
:::

::: answer chk:zfc-language
1. $\neg \exists z \, (z \in x \wedge z \in y)$.
2. $\exists y \, \bigl( y \in x \wedge \forall z \, (z \in x \to z = y) \bigr)$.
3. Bu bir sınıftır, çünkü $x \in x$ tek serbest değişkenli bir formüldür. Temel aksiyomu gereğince hiçbir küme $x \in x$ koşulunu sağlamaz (@thm:zfc-no-self-member), bu yüzden sınıfın hiç elemanı yoktur ve sınıf $\emptyset$ kümesidir.
:::

::: answer chk:zfc-separation
1. Her $z$ için: $z \in \{a, a\}$ ancak ve ancak $z = a$ ya da $z = a$ ise doğrudur; bu da ancak ve ancak $z = a$ ise, yani ancak ve ancak $z \in \{a\}$ ise doğrudur. Genişleme aksiyomu gereğince iki küme eşittir.
2. $A \setminus (A \setminus B) = \{x \in A : x \notin A \setminus B\}$. $x \in A$ için $x \notin A \setminus B$ koşulu $x \notin A$ ya da $x \in B$ demektir, burada bu $x \in B$ anlamına gelir. Böylece küme $\{x \in A : x \in B\} = A \cap B$ olur.
3. $\bigcap \mathcal{F} = \{3\}$.
:::

::: answer chk:zfc-pairing-union
1. $\bigcup \{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\} = \{\emptyset, \{\emptyset\}\}$ ve $\bigcup \bigcup \{\{\{\emptyset\}\}\} = \bigcup \{\{\emptyset\}\} = \{\emptyset\}$.
2. $x \in \bigcup \mathcal{P}(A)$ ise bir $B \subseteq A$ için $x \in B$ olur, dolayısıyla $x \in A$. $x \in A$ ise $x \in A$ ve $A \in \mathcal{P}(A)$ olur, dolayısıyla $x \in \bigcup \mathcal{P}(A)$.
3. Çiftleme $\{a, b\}$ ve $\{c\} = \{c, c\}$ kümelerini verir, yeniden çiftleme $\{\{a, b\}, \{c\}\}$ kümesini verir, birleşim de $\{a, b\} \cup \{c\} = \{a, b, c\}$ kümesini verir. Genişleme aksiyomu sonucun tek olmasını sağlar.
:::

::: answer chk:zfc-infinity-replacement
1. $S(S(S(\emptyset))) = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$. Üç elemanı vardır.
2. Hayır. $\{\emptyset\}$ kümesini içerir ama kümenin kendisi olan $S(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$ kümesini içermez.
3. $F[\{\emptyset, \{\emptyset\}\}] = \{\{\emptyset\}, \{\{\emptyset\}\}\}$. Çiftleme $\{\emptyset\}$ ve $\{\{\emptyset\}\}$ kümelerini verir, yeniden çiftleme görüntüyü verir. Burada değiştirmeye gerek yoktur, çünkü listeleyebildiğiniz sonlu bir kümenin görüntüsü çiftleme ve birleşimden gelir.
:::

::: answer chk:zfc-foundation-choice
1. Yalnızca $\emptyset$. Öbür üç elemanın her biri $\emptyset$ ya da $\{\emptyset\}$ kümesini içerir ve ikisi de kümenin elemanıdır.
2. $\{a, \{a\}\} = a$ ise $a \in \{a, \{a\}\} = a$ olur ve @thm:zfc-no-self-member bunu yasaklar.
3. $f(X)$, $X$'in doğal sayıların sıralamasındaki en küçük elemanı olsun. $\omega$'nın boş olmayan her alt kümesinin bir en küçük elemanı vardır (Bölüm 2), dolayısıyla $f$ bir formülle tanımlanır ve $\mathcal{P}(\omega) \times \omega$ içinde ayırma onu bir küme olarak verir.
:::

::: answer chk:zfc-hereditarily-finite
1. $6 = 2^1 + 2^2$, dolayısıyla $d(6) = \{d(1), d(2)\} = \{\{\emptyset\}, \{\{\emptyset\}\}\}$. $9 = 2^0 + 2^3$, dolayısıyla $d(9) = \{\emptyset, \{\emptyset, \{\emptyset\}\}\}$. $\{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ kümesinin kodu $2^1 + 2^3 = 10$'dur.
2. $11 = 2^0 + 2^1 + 2^3$, dolayısıyla elemanların kodları $0$, $1$ ve $3$'tür. Birleşimleri $\emptyset \cup \{\emptyset\} \cup \{\emptyset, \{\emptyset\}\} = \{\emptyset, \{\emptyset\}\}$ olur ve kodu $3$'tür.
3. Her kalıtsal sonlu küme sonludur ve $\omega$ sonsuzdur (@exr:zfc-successors-differ).
:::

::: answer chk:zfc-lean
1. `ZFSet.mem_sep`. Argümanı `p`, `ZFSet → Prop` tipindeki bütün özellikler üzerinde dolaşır ve Lean bunlar üzerinde niceleme yapabilir, bu yüzden tek bir teorem her formülü kapsar.
2. Ardıl $S(n) = n \cup \{n\}$: `n` kümesine `n` elemanının eklenmesi.
3. `hU : r ∈ U` ve durum hipotezi `h : r ∉ r` ifadelerini kullanır. Bunlar birlikte `r`'nin `U` içinde olduğunu ve $x \notin x$ koşulunu sağladığını söyler.
:::

## Alıştırmalar

::: solution exr:zfc-union-power
1. $\bigcup A = \{\emptyset, \{\emptyset\}\}$, $\bigcup B = \{\emptyset, \{\emptyset\}\}$ ve $\bigcup \bigcup B = \{\emptyset\}$. Birleşim bir ya da iki kez uygulanır.
2. Ayırmayla $A \cap B = \{\{\emptyset\}\}$ ve $A \setminus B = \{\emptyset, \{\emptyset, \{\emptyset\}\}\}$. Çiftleme ve birleşimle $A \cup B = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}, \{\{\emptyset\}\}\}$.
3. Kuvvet kümesi aksiyomuyla $\mathcal{P}(B) = \{\emptyset, \{\{\emptyset\}\}, \{\{\{\emptyset\}\}\}, B\}$ ve $\mathcal{P}(\bigcup B) = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$.
:::

::: solution exr:zfc-which-sets
1. Bir küme: sonsuzluk ve kuvvet kümesi aksiyomlarıyla $\mathcal{P}(\omega)$ kümesidir.
2. Bir öz sınıf: $\mathbf{V}$ sınıfıdır (@thm:zfc-no-universal-set).
3. $\omega$ üzerinde ayırmayla bir küme. Temel aksiyomu altında $\omega$'ya eşittir.
4. Bir öz sınıf. Bir $B$ kümesi olsaydı, her $y$ kümesi için $\{\emptyset, y\}$ kümesi $B$ içinde olurdu, dolayısıyla $y \in \bigcup B$ olurdu ve $\bigcup B$ bütün kümeleri içerirdi.
5. Bir küme: çiftleme ve birleşimle $\bigcup \{a, b\} = a \cup b$ kümesidir.
:::

::: solution exr:zfc-formulas
1. $\forall z \, (z \in x \to z \in y)$.
2. $\forall w \, (w \in z \leftrightarrow w = x \vee w = y)$.
3. $\forall w \, \bigl( w \in z \leftrightarrow \exists u \, (u \in x \wedge w \in u) \bigr)$.
4. $\forall w \, \bigl( w \in z \leftrightarrow \forall u \, (u \in w \to u \in x) \bigr)$.
:::

::: solution exr:zfc-codes-small
1. $2^1 + 2^2 = 6$, $2^0 + 2^1 + 2^2 = 7$ ve $2^3 = 8$.
2. $20 = 2^2 + 2^4$ ve $d(4) = \{d(2)\}$, dolayısıyla $d(20) = \{\{\{\emptyset\}\}, \{\{\{\emptyset\}\}\}\}$. $100 = 2^2 + 2^5 + 2^6$, dolayısıyla $d(100) = \{\{\{\emptyset\}\}, \{\emptyset, \{\{\emptyset\}\}\}, \{\{\emptyset\}, \{\{\emptyset\}\}\}\}$.
3. Tam iki biti 1 olan kodlar: $3, 5, 6, 9, 10, 12$.
:::

::: solution exr:zfc-no-universal
1. $r_A \in A$ ise $r_A$'nın tanımı gereğince şu olur: $r_A \in r_A$ ancak ve ancak $r_A \notin r_A$ ise. Bu bir çelişkidir, dolayısıyla $r_A \notin A$.
2. $r_A \subseteq A$, dolayısıyla $r_A \in \mathcal{P}(A)$, ve madde 1'den $r_A \notin A$.
3. $U$ her kümeyi içerseydi $\mathcal{P}(U) \subseteq U$ olurdu ve madde 2 bunu yasaklar.
:::

::: solution exr:zfc-separation-replacement
1. $a = \{\emptyset\}$ ve $\psi(x, y) = (x \ne \emptyset \wedge y = x) \vee (x = \emptyset \wedge y = \{\emptyset\})$ alın. O zaman $F(\emptyset) = \{\emptyset\}$, $F(\{\emptyset\}) = \{\emptyset\}$ ve $F(\{\{\emptyset\}\}) = \{\{\emptyset\}\}$, dolayısıyla $F[A] = \{\{\emptyset\}, \{\{\emptyset\}\}\}$ olur ve bu $\{x \in A : x \ne \emptyset\}$ kümesidir.
2. $\varphi$'yi sağlamayan $x$'lere verilen değer görüntüye düşer. Bu değer $\emptyset$ olsaydı ve $\emptyset$, $\varphi$'yi sağlamasaydı ya da $\emptyset \notin A$ olsaydı, görüntü ayrılan kümenin sahip olmadığı bir eleman içerirdi.
3. Bir $a \in A \setminus B$ seçin ve $\psi(x, y) = (x \notin B \wedge y = x) \vee (x \in B \wedge y = a)$ olsun. Bunun $A$ üzerindeki görüntüsü $A \setminus B$ olur.
:::

::: solution exr:zfc-pairing-replacement
1. $\emptyset$ kümesinin tek alt kümesi $\emptyset$'dir. $\{\emptyset\}$ kümesinin alt kümeleri $\emptyset$ ve $\{\emptyset\}$'dir. Genişleme aksiyomu, listelenen kümelerin tam olarak bu elemanlara sahip olduğunu gösterir.
2. $\psi(x, y) = (y = a)$ olsun. $\{\emptyset\}$ üzerinde tek bir $a$ değeri alır, dolayısıyla görüntü $\{a\}$ bir kümedir.
3. Görüntü $\{a\}$'dır: $\{\emptyset, \{\emptyset\}\}$ kümesinin iki elemanı da $a$'ya gider.
4. İspat, başlamak için bir kümeye ihtiyaç duyar. Herhangi bir $A$ kümesinden ayırma $\emptyset = \{x \in A : x \ne x\}$ kümesini verir ve sonsuzluk aksiyomu böyle bir $A$ kümesi verir.
:::

::: solution exr:zfc-no-loops
1. $\{a, b, c\}$ kümesi boş değildir. Elemanı $a$ onunla $c$'de kesişir, $b$ onunla $a$'da kesişir, $c$ de onunla $b$'de kesişir. Dolayısıyla $\in$-minimal elemanı yoktur ve temel aksiyomu bunu yasaklar.
2. Aynı argüman $\{a_1, \dots, a_n\}$ için de geçerlidir: her $a_i$, $a_{i-1}$'i içerir ve $a_1$, $a_n$'i içerir.
3. $x = \{x\}$ ise $x \in x$. $x = \{\{x\}\}$ ise $x \in \{x\} \in x$, yani uzunluğu 2 olan bir döngü.
:::

::: solution exr:zfc-intersection
1. $x \in \bigcap \{A, B\}$ ancak ve ancak hem $y = A$ hem $y = B$ için $x \in y$ ise doğrudur; bu da ancak ve ancak $x \in A \cap B$ ise doğrudur.
2. $x \in \bigcap \mathcal{F}$ ise her $y \in \mathcal{F}$ için, özel olarak $y = X$ için $x \in y$ olur. $\mathcal{F}$ boş değilse bir $X \in \mathcal{F}$ seçin; o zaman $\bigcap \mathcal{F} \subseteq X \subseteq \bigcup \mathcal{F}$.
3. $\mathcal{F} = \emptyset$ için $y \in \mathcal{F}$ koşulu hiç sağlanmaz, dolayısıyla her $x$ formülü sağlar. Sınıf $\mathbf{V}$'dir ve bir küme değildir.
:::

::: solution exr:zfc-hf-power-code
1. @thm:zfc-ackermann gereğince $c(y)$'nin 1 olan bitleri $y$'nin elemanlarının kodlarıdır, $n$'nin 1 olan bitleri de $x$'in elemanlarının kodlarıdır. Dolayısıyla $y \subseteq x$ ancak ve ancak $c(y)$'nin 1 olan her biti $n$'nin de 1 olan bir biti ise doğrudur.
2. $\mathcal{P}(x)$'in elemanları $x$'in alt kümeleri $y$'dir ve $c(y)$, $n$'nin alt maskeleri üzerinde dolaşır. $c$ için formül toplamı verir.
3. $3$'ün alt maskeleri $0, 1, 2, 3$'tür, dolayısıyla $c(\mathcal{P}(d(3))) = 1 + 2 + 4 + 8 = 15$ olur ve bu $H_3 = \mathcal{P}(H_2)$ kümesinin kodudur. $5$'in alt maskeleri $0, 1, 4, 5$'tir, dolayısıyla $c(\mathcal{P}(d(5))) = 1 + 2 + 16 + 32 = 51$.
:::

::: solution exr:zfc-rank-codes
1. $d(n)$, $n$'nin 1 olan her $i$ biti için $d(i)$ elemanı $d(n)$'nin bir alt kümesi olduğunda geçişkendir. @exr:zfc-hf-power-code gereğince bu, $i$'nin $n$'nin bir alt maskesi olması demektir.
2. Madde 1'deki testle, yani `n`'nin 1 olan her `i` biti için `i &^ n == 0` koşuluyla, kodlar $0, 1, 3, 7, 11, 15, 23, 31, 39, 47, 55, 63$ olur.
3. $H_4$'te kodları $0, 1, 3, 7, 11, 15$ olan 6 geçişken küme vardır. $H_5$'te 4131 geçişken küme vardır.
:::

::: solution exr:zfc-singletons-proper
1. Her $y$ kümesi için $\{y\}$ kümesi $\mathbf{S}$ içindedir, dolayısıyla $y \in \bigcup \mathbf{S}$.
2. Her kümeyi içeren bir küme yoktur (@thm:zfc-no-universal-set), dolayısıyla $\mathbf{S}$ bir küme değildir.
3. $y \ne \emptyset$ için $\{\emptyset, y\}$ kümesinin iki elemanı vardır ve $y$'yi içerir, ayrıca $\emptyset \in \{\emptyset, \{\emptyset\}\}$. Dolayısıyla sınıfın birleşimi her kümeyi içerirdi.
:::

::: solution exr:zfc-successors-differ
1. $n = 0$ için $s_0 = \emptyset$ kümesinin hiç elemanı yoktur. İddianın her $k \le n$ için doğru olduğunu varsayın. O zaman $s_{n+1} = \{s_0, \dots, s_{n-1}\} \cup \{s_n\} = \{s_0, \dots, s_n\}$. Her $k < n$ için $s_n \ne s_k$ ise $n + 1$ elemanı vardır ve bu doğrudur, çünkü $s_k$'nin $k$, $s_n$'nin $n$ elemanı vardır.
2. $m \ne n$ ise $s_m$ ve $s_n$ kümelerinin eleman sayıları farklıdır.
3. Bir tümevarımsal küme her $s_n$'yi içerir ve bunların hepsi farklıdır, dolayısıyla $\mathbb{N}$ ile arasında birebir örten eşleme bulunan bir alt kümesi vardır.
:::

::: solution exr:zfc-hf-finite
1. $x \in H_n$ olsun. $x = y_0 \ni y_1 \ni \dots$ zinciri boyunca @lem:zfc-stages gereğince $y_k$, $H_{n-k}$ içindedir, dolayısıyla her $y_k$ bir $H_m$ içindedir ve sonludur.
2. $x$ ikinci anlamda kalıtsal sonlu olsun ve $Y = \{y \in T(x) : y \notin \mathrm{HF}\}$ kümesinin boş olmadığını varsayın. Temel aksiyomu gereğince $Y$'nin, $y \cap Y = \emptyset$ koşulunu sağlayan bir $y$ elemanı vardır. $y$'nin her elemanı $T(x)$ içindedir ve $Y$ içinde değildir, dolayısıyla $\mathrm{HF}$ içindedir. $y$ kümesi, $x$'ten çıkan bir zincir üzerinde olduğu için sonludur. Yani $y$, $\mathrm{HF}$'nin sonlu bir alt kümesidir ve @thm:zfc-hf-model ispatındaki gibi $y \in \mathrm{HF}$ olur. Bu $y \in Y$ ile çelişir. Dolayısıyla $Y$ boştur ve $x \in T(x)$, $\mathrm{HF}$ içindedir.
3. Temel aksiyomu $y$ elemanını verir. O olmadan, $x = \{x\}$ olan bir $x$ kümesi için $T(x) = \{x\}$ olur ve $x$'ten çıkan bütün zincirler sonlu kümelerden geçer, ama $x$ hiçbir $H_n$ içinde değildir.
:::

::: solution exr:zfc-hf-arith
1. $c(x \cup y)$'nin 1 bitleri, $x$ ya da $y$'nin elemanlarının kodlarıdır, yani $m$ ya da $n$'nin 1 bitleridir. “Ve” ile aynı akıl yürütme kesişimi verir.
2. $\{x, y\}$ kümesinin elemanlarının kodları $m$ ve $n$'dir, dolayısıyla kodunun bu iki 1 biti vardır, $m = n$ ise bir tane. $\bigcup x$ birleşimi $x$'in elemanlarının birleşimidir, dolayısıyla madde 1 her birine uygulanır.
3. $S(x) = x \cup \{x\}$, dolayısıyla $c(S(x)) = m \mathbin{|} 2^m$. $m < 2^m$ olduğundan $m$'nin $m$ numaralı biti 0'dır, bu yüzden “veya” bir toplamdır. Bu, $x \notin x$ olgusudur.
4. $c(S(d(3))) = 3 + 8 = 11$ ve $c(\bigcup d(11)) = 0 \mathbin{|} 1 \mathbin{|} 3 = 3$.
:::

::: solution exr:zfc-hf-foundation
1. $H_0$ boş olduğundan $n \ge 1$. $y$ kümesi $H_n = \mathcal{P}(H_{n-1})$ içindedir, dolayısıyla $y \subseteq H_{n-1}$. $z \in y \cap x$ olsaydı $z \in x \cap H_{n-1}$ olurdu ve bu $n$'nin seçimiyle çelişirdi.
2. İspat yalnızca aşamaları, @lem:zfc-stages sonucunu ve $\mathbb{N}$ üzerindeki en küçük sayı ilkesini kullanır. $\mathrm{HF}$ dışındaki kümeler için temel aksiyomunu hiç kullanmaz.
3. $x_0 \in H_n$ ise @lem:zfc-stages gereğince $x_k \in H_{n-k}$, dolayısıyla $x_n \in H_0 = \emptyset$ olur ve bu yanlıştır. Yani böyle her dizi en çok $n$ adımda durur.
:::

::: solution exr:zfc-fraenkel
1. Tümevarımla. $W_0 = \omega$ geçişkendir, çünkü her doğal sayı daha küçüklerin kümesidir (Bölüm 2). $W_n$ geçişkense ve $y \in W_{n+1}$ ise $y \in W_n$ ya da $y \in \mathcal{P}(W_n)$ olur. İki durumda da $y \subseteq W_n \subseteq W_{n+1}$.
2. $\omega \subseteq W_0$, dolayısıyla $\omega \in W_1$. $a \in W_m$, $b \in W_n$ ve $x \in W_n$ olsun; burada $n \ge m$. O zaman $\{a, b\} \subseteq W_n$, dolayısıyla $\{a, b\} \in W_{n+1}$. $\bigcup x$ kümesinin her elemanı madde 1 iki kez kullanılarak $W_n$ içindedir, dolayısıyla $\bigcup x \in W_{n+1}$. $x$'in her alt kümesi $W_n$'nin bir alt kümesidir, dolayısıyla $W_{n+1}$ içindedir. O zaman $\mathcal{P}(x) \subseteq W_{n+1}$ ve $\mathcal{P}(x) \in W_{n+2}$.
3. $\omega \notin \omega$. $\mathcal{P}^n(\omega) \notin W_n$ olduğunu ve $\mathcal{P}^{n+1}(\omega) \in W_{n+1}$ olduğunu varsayın. Tanımın iki durumunda da madde 1'den $\mathcal{P}^{n+1}(\omega) \subseteq W_n$ olur. O zaman $\mathcal{P}^n(\omega) \in W_n$ olur ve bu bir çelişkidir.
4. Küme $W_n$ içinde olsaydı madde 1'den $W_n$'nin bir alt kümesi olurdu ve $\mathcal{P}^n(\omega) \in W_n$ olması madde 3 ile çelişirdi. Her $\mathcal{P}^n(\omega)$, $\mathbf{M}$ içinde olduğundan, $\omega$'nın $n \mapsto \mathcal{P}^n(\omega)$ altındaki görüntüsü $\mathbf{M}$ içinde yoktur.
:::

::: solution exr:zfc-mirimanoff
1. Bir $x$ kümesinin $y$ elemanından çıkan bir zincir, $x \ni y \ni \dots$ zincirine uzar, dolayısıyla sonludur. Elemanları olağan olan bir kümeden çıkan $x \ni x_1 \ni \dots$ zinciri $x_1$'den çıkan bir zincir olarak sürer ve bu sonludur.
2. $\Omega$'nın elemanları olağandır, dolayısıyla madde 1'den $\Omega$ olağandır ve $\Omega \in \Omega$. O zaman $\Omega \ni \Omega \ni \Omega \ni \dots$ sonsuz bir zincirdir, dolayısıyla $\Omega$ olağan değildir. Bu bir çelişkidir.
3. Sonsuz bir $x_0 \ni x_1 \ni \dots$ zinciri, $\omega$ üzerinde değiştirmeyle $\{x_0, x_1, \dots\}$ kümesini verir ve bu kümenin $\in$-minimal elemanı yoktur. Dolayısıyla temel aksiyomu altında her küme olağandır ve madde 2 @thm:zfc-no-universal-set sonucunu yeniden ispatlar.
:::
