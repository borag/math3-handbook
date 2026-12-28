---
title: Çözümler
source: content/D14-computational-complexity/04-polynomial-hierarchy/solutions.md
source_hash: "e34d8ad9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:phie-opening
1. Birinci soru, “$k$ köşeli bir küme vardır” ifadesiyle $\mathrm{NP}$ içindedir. İkinci soru, “$k + 1$ köşeli bütün kümeler için” ifadesiyle $\mathrm{coNP}$ içindedir. Üçüncü soru iki niceleyiciyi de kullanır. Bu soru ancak $\mathrm{NP} = \mathrm{coNP}$ ise $\mathrm{NP}$ ya da $\mathrm{coNP}$ içindedir, çünkü $\mathrm{DP}$ için tamdır (@prop:phie-exact-independence, @pit:phie-dp).
2. $4$ köşeli hiçbir kümenin bağımsız olmadığının bir ispatı: $4$ köşeli $\binom{6}{4} = 15$ kümenin her biri bir ayrıt içerir.
3. Şunu söyler: öyle bir $a$ girdisi vardır ki daha az kapılı her $D$ devresi için $D(a) \neq C(a)$ olur. $C$'nin en az $3$ kapısı varsa $x_1 \wedge \neg x_1$ ile $x_1 \vee \neg x_1$ devrelerinin kapıları daha azdır ve bunlardan biri $a$'da $C$ ile aynı değeri alır. Demek ki önerme bu $C$'ler için yanlıştır.
:::

::: answer chk:phie-levels
1. $n$ köşe sayısı olsun; $y_1$ ve $y_2$, $n$ harfli kelimeler olarak yazılmış köşe kümeleri olsun. O zaman $\alpha(G) = k$ ancak ve ancak $\exists y_1 \, \forall y_2$ için şu geçerliyse doğrudur: $y_1$, $k$ köşeli bağımsız bir kümedir ve $y_2$, $k + 1$ köşeli bağımsız bir küme değildir. @prop:phie-rules önermesinin 1. maddesi gereğince, $\ell_i(x) = n$ ile, küme $\Sigma_2^p$ içindedir.
2. Matris, kelimeleri kesmek için $\ell_i(x)$'i bulmalıdır. $|x| \geq 1$ ise ve kodu $\operatorname{bin}(|x|)$ olan makine boş kelime üzerinde duruyorsa $\ell(x) = 1$, değilse $\ell(x) = 0$ olsun. $D$, $\langle x, 1 \rangle$ ikililerinin kümesi olsun. O zaman $\exists y \in \{0, 1\}^{\ell(x)} \, \langle x, y \rangle \in D$ ancak ve ancak $\ell(x) = 1$ ise geçerlidir. Bu küme karar verilemezdir, bu yüzden $\Sigma_1^p$ içinde değildir.
3. @thm:phie-collapse gereğince bütün $j \geq 3$ için $\Sigma_j^p = \Pi_j^p = \Sigma_3^p = \mathrm{PH}$ olur, dolayısıyla $j \geq 4$ için $\Delta_j^p = \mathrm{PH}$ olur.
:::

::: answer chk:phie-complete
1. Evet. Son niceleyici $\exists$'tir, bu yüzden formül konjonktif normal biçimde olmalıdır ve iki tümceyle öyledir. Her $x$ için $y = \neg x$ değeri iki tümceyi de doğru yapar, demek ki formül doğrudur.
2. Son blok, $Y_3$ ile birlikte, çünkü $k = 3$ tektir ve son niceleyici $\exists$'tir.
3. $\mathrm{PH}$'nin her kümesi bir $\Sigma_k^p$ içindedir ve ispat $C$ için bu $k$'ye ihtiyaç duyar: @prop:phie-rules önermesinin 4. maddesi o zaman $\mathrm{PH}$'nin tamamını $\Sigma_k^p$ içine koyar. $\mathrm{TQBF}$ gibi, $\mathrm{PH}$ için yalnızca zor olan bir küme $\mathrm{PH}$'nin dışında olabilir ve hiçbir şey vermez.
:::

::: answer chk:phie-oracles
1. $7$ adım: $01$ yazmak için $2$, soru için $1$, $110$ yazmak için $3$ ve soru için $1$.
2. $k = 2$ için, hayır cevabının niceleyicileri $2$ ve $3$ yerlerindedir. Demek ki $w_1^j$, $\forall$ alan $Z_2$ içindedir.
3. @prop:phie-oracle-rules önermesinin 1. maddesi gereğince $\mathrm{P}^A = \mathrm{P}^{\overline{A}}$ olur ve $A \in \mathrm{NP}$ ancak ve ancak $\overline{A} \in \mathrm{coNP}$ ise geçerlidir. Demek ki iki birleşim de aynı $\mathrm{P}^A$ sınıfları üzerinden alınır.
:::

::: answer chk:phie-few-questions
1. “$\alpha(G) \geq k$ mi?” ve “$\alpha(G) \geq k + 1$ mi?” sorularını paralel olarak sorun ve cevaplar sırasıyla evet ve hayır olmadıkça kabul edin. Küme, $\mathrm{DP}$ için tam olan bir kümenin tümleyenidir. Bu yüzden ancak ve ancak $\mathrm{DP}$ tümleyen altında kapalıysa $\mathrm{DP}$ içindedir. 25 Aralık 2026'da bunun doğru olup olmadığını kimse bilmiyor.
2. $a \in \{3, 2\}$ ve $b \in \{2, 1\}$ olmak üzere $\alpha(H) = 2a + b$, $8$, $7$, $6$ ve $5$ değerlerini verir. Burada $k = 7$'dir, yani “$\varphi$ sağlanabilir, $\psi$ sağlanamaz” durumudur.
3. $s < t$ ise $B_2$ için bir sertifika, evet cevaplarının yalnızca bir kısmını seçebilir ve o zaman $a$ kelimesinde yanlış bir $0$ bulunur. $s > t$ ise böyle indisler yoktur.
:::

::: answer chk:phie-alternation
1. $h = 3$ ile $(1, 3, 2)$ ve $(3, 5, 1)$ üçlülerini denetler. İkisi de doğrudur, çünkü $11$ içinde iki tane, $01$ içinde bir tane bir vardır. Demek ki $(1, 5, 0)$ iddiası kabul edilir: $1101$ içinde üç tane bir vardır.
2. Evrensel bir seçim, her yolu iki yarıdan birine gönderir ve yol bir daha geri dönmez. Savitch'in yordamı iki çağrıyı aynı makinede art arda çalıştırır. İlk çağrıdan sonra devam edebilmek için her düzeyin $C$, $D$, $E$ ve $i$ değerlerini saklamalıdır.
3. Zaman kurulabilir olan $T(n) = n^k + 1$ ile 2. madde: $\mathrm{SPACE}(n^k + 1) \subseteq \mathrm{ATIME}((n^k + 1)^2) \subseteq \mathrm{AP}$.
:::

::: answer chk:phie-fortnow
1. $\mathrm{Sol}$'un girdi kafası her seferinde bir hücre ilerler. $x$ için olan tümceler başta olduğunda, $j < n$ olan $j$ tümcesi $x_{j+1}$ harfini ister ve $D$ kendi girdi kafasını o hücrede tutar.
2. O zaman $ks \approx n^{0.9}$ olur, ama her parçanın $t/k \approx n^{1.9}$ adımı vardır. @lem:phie-cut lemmasının $t \leq k^2 s$ koşulu sağlanmaz. $Q$, uzunluğu $m \approx 2n$ olan girdilerde yaklaşık $n^{1.9}$ zaman ister ve @lem:phie-solver yaklaşık $n^{2.28}$ zaman verir. Bu, $n^2$'den büyüktür: çelişki yoktur.
3. Son makinenin zamanı, $n^{1.68}$ ile $\log n$'nin bir kuvvetinin çarpımıdır ve bu, $O(n^{1.68})$ değildir. Ayrıca $f$ fonksiyonu tam sayı değerli ve zaman kurulabilir olmalı ve $f(n + 1) = o(g(n))$ koşulunu sağlamalıdır. $1.68$ ile $2$ arasında, ikisine de eşit olmayan her üs işe yarar.
:::

::: answer chk:phie-two-oracles
1. $n_2 > 6$ ve $4n^2 < 2^n$. $n = 7$ için $196 > 128$, $n = 8$ için $256 = 256$ olur. Demek ki $n_2 = 9$'dur ve $324 < 512$ olur.
2. Aşama $j + 1$'in koşulu gereğince $n_{j+1} > p_j(n_j)$ olur. Uzunluklar arttığı için $n_i \geq n_{j+1} > p_j(n_j)$ olur. $P_j$'nin çalışması yalnızca uzunluğu $p_j(n_j)$'ye kadar olan kelimeleri sorar, bu yüzden daha sonraki bir aşamada eklenen $n_i$ uzunluğundaki bir kelime cevaplarının hiçbirini değiştirmez.
3. Uzunluğu $3$ olan ve sorulmamış en küçük kelime, yani $010$.
:::

## Alıştırmalar

::: solution exr:phie-three-problems
(a) $\exists y$: $y$, bütün köşelerin bir listesidir; listede art arda gelen köşeler ile son ve ilk köşe birleştirilmiştir. Düzey $1$, $\Sigma_1^p$. (b) $\forall y$: $y$ ataması en az bir terimi doğru yapar. Düzey $1$, $\Pi_1^p$. (c) $\forall \psi \, \exists a$: $\psi$, $\varphi$'den daha az sembollü bir formülse $\psi(a) \neq \varphi(a)$ olur. Burada $\psi$, $\varphi$'nin kodunun uzunluğuna dolguyla tamamlanır ve $a$, $\varphi$ ile $\psi$'nin değişkenlerine bir atamadır. Düzey $2$, $\Pi_2^p$. Her durumda uzunluklarla @prop:phie-rules önermesinin 1. maddesi ilgilenir.
:::

::: solution exr:phie-sigma-one
$A \in \Sigma_1^p$, $q$ ve $D$ ile verilmiş olsun. $V(x, y)$ doğrulayıcısı $|y| = q(|x|)$ ve $\langle x, y \rangle \in D$ olduğunu denetler. Zamanı $|\langle x, y \rangle| = 2|x| + 2 + q(|x|)$ cinsinden, dolayısıyla $|x|$ cinsinden polinomdur. Tersine, $V$ ve $p$, $A$ için bir doğrulayıcı olsun. $|y| \leq p(|x|)$ olan bir $y$ kelimesini, uzunluğu $q(|x|) = p(|x|) + 1$ olan $y 1 0^{p(|x|) - |y|}$ ile kodlayın. $D$; $z$ en az bir $1$ içerecek ve $z$'nin son $1$'inden önceki $y$ kelimesi için $V(x, y) = 1$ olacak şekildeki $\langle x, z \rangle$ ikililerinin kümesi olsun. O zaman $D \in \mathrm{P}$ olur ve $x \in A$ ancak ve ancak $\exists z \in \{0, 1\}^{q(|x|)} \, \langle x, z \rangle \in D$ ise geçerlidir.
:::

::: solution exr:phie-ph-pspace
$A \in \Sigma_k^p$, $q$ ve $D$ ile verilmiş olsun. Bir makine $y_1, \dots, y_k$ kelimelerini bir şeritte tutar ve niceleyicileri özyinelemeyle değerlendirir. $\exists y_i$ için, $y_i$'nin bütün değerlerini bir sayacın sırasıyla dolaşır ve evet veren ilk değerde evet ile durur. $\forall y_i$ için ilk hayırda hayır ile durur. Bütün kelimelerin değerleri verildiğinde $\langle x, y_1 \cdots y_k \rangle \in D$ olup olmadığına $r(2n + 2 + k \, q(n))$ zamanda, dolayısıyla bu kadar alanda karar verir. Şeritler $k$ kelimeyi ve her düzey için bir bit tutar. Alan $O(k \, q(n) + n) + r(2n + 2 + k \, q(n))$'dir ve bu bir polinomdur. Demek ki $\Sigma_k^p \subseteq \mathrm{PSPACE}$ ve $\mathrm{PH} \subseteq \mathrm{PSPACE}$ olur. Zaman, $D$'nin yaklaşık $2^{k q(n)}$ çalışmasıdır.
:::

::: solution exr:phie-p-p
$M$, $L$'ye $A \in \mathrm{P}$ kâhiniyle $p(n)$ zamanda karar versin ve bir $M_A$ makinesi $A$'ya $r(n)$ zamanda karar versin; burada $r$ azalmayan bir fonksiyondur. Kâhinsiz bir makine $M$'yi çalıştırır. Bir $u$ sorusunda $u$'yu bir çalışma şeridine kopyalar, bu şeridi girdi olarak kullanıp $M_A$'yı $u$ üzerinde çalıştırır ve cevapla devam eder. $|u| \leq p(n)$ olduğundan ve en çok $p(n)$ soru bulunduğundan zaman $O(p(n) (p(n) + r(p(n))))$'dir. Bu, $\mathrm{P}^{\mathrm{P}} \subseteq \mathrm{P}$ olduğunu gösterir; nondeterministik bir $M$ için aynı ispat $\mathrm{NP}^{\mathrm{P}} \subseteq \mathrm{NP}$ olduğunu gösterir. Öbür kapsamalar geçerlidir, çünkü bir makine soru sormak zorunda değildir.
:::

::: solution exr:phie-p-np
Tümevarımla $\Sigma_k^p = \mathrm{P}$ olduğunu gösteriyoruz. $k = 0$ için bu, tanımdır. $\Sigma_k^p = \mathrm{P}$ ise @thm:phie-oracle ve @exr:phie-p-p, $\Sigma_{k+1}^p = \mathrm{NP}^{\Sigma_k^p} = \mathrm{NP}^{\mathrm{P}} = \mathrm{NP} = \mathrm{P}$ verir. Kâhinler olmadan: $\Sigma_{k+1}^p$'nin bir kümesi, $B \in \Pi_k^p$ olmak üzere $\exists y \, \langle x, y \rangle \in B$ biçimindedir ve $\mathrm{P}$ tümleyen altında kapalı olduğundan $\Pi_k^p = \mathrm{P}$ olur. Demek ki küme $\mathrm{NP} = \mathrm{P}$ içindedir.
:::

::: solution exr:phie-ph-pspace-collapse
$\mathrm{TQBF} \in \mathrm{PSPACE} = \mathrm{PH}$ olduğundan en az bir $k$ için $\mathrm{TQBF} \in \Sigma_k^p$ olur. $\mathrm{PSPACE}$'in her kümesi $\mathrm{TQBF}$'ye indirgenir (@thm:spcx-tqbf), dolayısıyla @prop:phie-rules önermesinin 4. maddesi gereğince $\Sigma_k^p$ içindedir. Buradan $\mathrm{PH} \subseteq \mathrm{PSPACE} \subseteq \Sigma_k^p \subseteq \mathrm{PH}$ çıkar. Bu, $C = \mathrm{TQBF}$ ile @cor:phie-complete-collapse sonucudur.
:::

::: solution exr:phie-critical
$\varphi$'nin tümceleri $C_1, \dots, C_m$ olsun ve $\varphi_i$, $C_i$ çıkarılmış $\varphi$ olsun. $L_1$, her $\varphi_i$'nin sağlanabilir olduğu $\varphi$'lerin kodlarının kümesi olsun; bir sertifika, her $\varphi_i$ için bir tane olmak üzere $m$ atamanın listesidir, bu yüzden $L_1 \in \mathrm{NP}$ olur. $L_2$, sağlanabilir bir formülün kodu olmayan kelimelerin kümesi olsun; bu küme $\mathrm{coNP}$ içindedir. Minimal sağlanamaz formüller $L_1 \cap L_2$ kümesini oluşturur.
:::

::: solution exr:phie-last-assignment
(a) $a_1, a_2, \dots$ değerlerini sırayla bulun. $a_1, \dots, a_{i-1}$ belirlenmişken, $x_1 = a_1, \dots, x_{i-1} = a_{i-1}, x_i = 1$ konmuş $\varphi$'nin sağlanabilir olup olmadığını $\mathrm{SAT}$'a sorun; evetten sonra $a_i = 1$, hayırdan sonra $a_i = 0$ koyun. İlk soru $\varphi$'nin sağlanabilir olduğunu denetler. Bunlar $n + 1$ sorudur. Demek ki $\mathrm{LASTBIT} \in \mathrm{P}^{\mathrm{NP}}$ olur.

(b) $A \in \mathrm{P}^{\mathrm{NP}}$ olsun. @prop:phie-oracle-rules önermesinin 3. maddesi gereğince bir $M$ makinesi $A$'ya $\mathrm{SAT}$ kâhiniyle, $p(n)$ zamanda ve en çok $p(n)$ soruyla karar verir. $V$; $x$'i, iddia edilen $p(n)$ cevabın $a$ kelimesini, bir $r$ bitini ve $w_1, \dots, w_{p(n)}$ kelimelerini alan deterministik makine olsun. $M$'yi $x$ üzerinde $a_j$ cevaplarıyla çalıştırır, çalışmayı $p(n)$ adımdan sonra durdurur ve o zaman cevabı $0$ sayar. $r$ bu çalışmanın cevabıysa ve sorulan ve $a_j = 1$ olan her $u_j$ sorusu için $w_j$, $u_j$'yi sağlıyorsa kabul eder. @thm:phie-sigma-sat ispatındaki gibi, @thm:npcr-short-cook-levin, değişkenleri önce $a$'nınkiler, sonra $r$, sonra öbürlerinin hepsi olan, konjonktif normal biçimde bir $\psi_x$ formülü verir. $\psi_x$ formülü, $a$, $r$ ve $w_j$ için verilen değerlerle ancak ve ancak $V$ kabul ediyorsa sağlanabilir. Polinom zamanda hesaplanır.

Formülü sağlayan en büyük atamanın $a$ kısmında doğru cevaplar bulunur. $a_1, \dots, a_{j-1}$ doğru olsun. O zaman $u_j$ belirlenmiştir. $u_j \in \mathrm{SAT}$ ise, $u_j$'yi sağlayan bir $w_j$ ile $a_j = 1$ mümkündür, bu yüzden en büyük atamada $a_j = 1$ olur. $u_j \notin \mathrm{SAT}$ ise $a_j = 1$ olanaksızdır. Demek ki $a$ doğrudur ve o zaman $r$, $M$'nin $x$ üzerindeki cevabıdır. Formül, $a = 0 \cdots 0$ ve buna uyan $r$ ile sağlanabilir. Demek ki $x \mapsto \langle \psi_x, p(n) + 1 \rangle$, $A$'yı $\mathrm{LASTBIT}$'e indirger.
:::

::: solution exr:phie-np-cap-conp
$N$, $L$'ye bir $A \in \mathrm{NP} \cap \mathrm{coNP}$ kâhiniyle $p(n)$ zamanda karar versin. $V_1$ ve $V_0$, $A$ ve $\overline{A}$ için doğrulayıcılar olsun. Kâhinsiz nondeterministik bir makine $N$'yi çalıştırır. Her $u$ sorusunda bir cevap ve uzunluğu $|u| \leq p(n)$ cinsinden polinom olan bir sertifika tahmin eder, sertifikayı evet cevabından sonra $V_1$ ile, hayırdan sonra $V_0$ ile denetler ve denetim başarısız olursa reddeder. Devam eden her yolda cevaplar doğrudur. Demek ki makine, $x$'i ancak ve ancak $A$ kâhinli $N$ kabul ediyorsa, polinom zamanda kabul eder.
:::

::: solution exr:phie-oracle-in-p
@exr:phie-p-p gereğince $\mathrm{P}^A = \mathrm{P}$ olur, dolayısıyla $\Sigma_k^{p, A}$'nın matrisleri $\mathrm{P}$'nin kümeleridir ve $\Sigma_k^{p, A} = \Sigma_k^p$ olur. Aynı şekilde $\mathrm{NP}^A = \mathrm{NP}$ olur, dolayısıyla @thm:phie-oracle gereğince $\mathrm{NP}^{\mathrm{NP}^A} = \mathrm{NP}^{\mathrm{NP}} = \Sigma_2^p$ olur.
:::

::: solution exr:phie-alternating-path
$R_0 = \{t\}$ olsun ve $R_{i+1}$, $R_i$ ile kuralların $R_i$'den yola çıkarak eklediği köşelerden oluşsun. Kümeler büyür, bu yüzden $n$ köşe için $R_n = R_{n+1}$ olur; $R_n$ kuralları sağlar ve kuralları sağlayan her kümenin içindedir. Demek ki $R = R_n$'dir.

Almaşık makine, ikisi de $O(\log n)$ hücrede olmak üzere bir $v$ köşesi ve bir $c$ sayacı tutar ve $v = s$, $c = n$ ile başlar. $v = t$ ise kabul eder. $c = 0$ ise ya da $v$ ardılı olmayan evrensel bir köşeyse reddeder. Varlıksal bir $v$'de, varlıksal durumlarda bir $w$ sayısını bit bit tahmin eder ve $(v, w)$ bir ayrıt değilse reddeder. Evrensel bir $v$'de $w$'yi evrensel durumlarda seçer ve $(v, w)$ bir ayrıt değilse kabul eder. Sonra $w$ ve $c - 1$ ile devam eder. $c$ üzerinde tümevarımla, $(v, c)$'den ancak ve ancak $v \in R_c$ ise kabul eder. Demek ki kümeye $O(\log n)$ alanda karar verir.

Doğrudan: $t$'yi işaretleyin, sonra şunu $n$ kez yineleyin: işaretli bir ardılı olan her varlıksal köşeyi ve ardılları olan, ardıllarının hepsi de işaretli olan her evrensel köşeyi işaretleyin. Bu, $O(n^3)$ zaman alır. Sonuç, $\mathrm{AL} = \mathrm{P}$ eşitliğinden de çıkar (@cor:phie-ap).
:::

::: solution exr:phie-turing-complete
$A \in \mathrm{NP}$ olduğundan $\mathrm{NP}^A \subseteq \mathrm{NP}^{\mathrm{NP}} = \Sigma_2^p$ olur. Tersine, $\Sigma_2^p = \mathrm{NP}^{\mathrm{SAT}}$ olur. $N$, $L$'ye $\mathrm{SAT}$ kâhiniyle $p(n)$ zamanda, $M$ de $\mathrm{SAT}$'a $A$ kâhiniyle $r(n)$ zamanda karar versin. $N$'yi çalıştırın ve her $u$ sorusunda, aynı soru şeridi üzerinde $A$ kâhiniyle $M$'yi $u$ üzerinde çalıştırın. Bu çalışmaların her biri $r(p(n))$ zaman ve ayrıca $u$'yu kopyalama zamanını alır, demek ki $L \in \mathrm{NP}^A$ olur.
:::

::: solution exr:phie-all-words
$w$, uzunluğu $n$ olan ve $M$'nin $\emptyset$ kâhiniyle $1^n$ üzerinde sormadığı bir kelime olsun. $\{w\}$ kâhiniyle çalışma aynı cevapları alır, bu yüzden sonucu da aynı olan aynı çalışmadır. Ama doğru cevaplar farklıdır: $\emptyset$ için hayır, $\{w\}$ için evet. Demek ki uzunluğu $n$ olan her kelime sorulur ve çalışmada en az $2^n$ soru vardır. Nondeterministik bir makineye her yolda bir soru yeter: $w$'yi tahmin eder ve sorar. @thm:phie-baker-gill-solovay ispatının $i$. aşamasında $p_i(n_i) < 2^{n_i}$ koşulunun gerekmesinin nedeni budur.
:::

::: solution exr:phie-simulation
(a) $\mathrm{PSPACE} = \mathrm{P}^{\mathrm{TQBF}}$'nin her kümesi, nicelenen kelimeleri göz ardı eden bir matrisle $\Sigma_k^{p, \mathrm{TQBF}}$ içindedir. Tersine, $A \in \Sigma_k^{p, \mathrm{TQBF}}$ ve matrisi $\mathrm{P}^{\mathrm{TQBF}} = \mathrm{PSPACE}$ içinde olsun (@thm:phie-baker-gill-solovay). @exr:phie-ph-pspace içindeki makine, nicelenen kelimelerin bütün değerlerini dolaşır ve matrise polinom alanda karar verir. Demek ki $A \in \mathrm{PSPACE}$ olur.

(b) Görelileşen bir ispat, her $X$ kâhini için $\Sigma_2^{p, X} \neq \Sigma_1^{p, X}$ olduğunu gösterir. $X = \mathrm{TQBF}$ için iki sınıf da (a) gereğince $\mathrm{PSPACE}$'dir. Demek ki böyle bir ispat yoktur. Bir simülasyon, bir makineyi adım adım çalıştırır ve her soruyu tek bir adım sayar; bu yüzden her kâhinle işler. Aynısı, makinelerin bir listesi üzerinde köşegenleştirme için de geçerlidir.
:::

::: solution exr:phie-root-two
@thm:phie-fortnow ispatını, $c (c + \varepsilon) < e < 2$ koşulunu sağlayan rasyonel bir $e$ için $g(n) = n^2 + 2$ ve $f(n) = \lfloor n^e \rfloor + 2$ ile izleyin. $L \in \mathrm{NTIME}(g) \setminus \mathrm{NTIME}(f)$ olsun. @lem:phie-solver, $1.2$ ve $0.2$ yerine $c$ ve $\varepsilon$ üsleriyle, $L$ için zamanı $t \approx n^{2c}$ ve alanı $s \approx n^{2\varepsilon}$ olan bir makine verir; bu değerler $\log n$'nin kuvvetleri farkıyla geçerlidir. $k^2 s \approx t$ olacak şekilde $k \approx n^{c - \varepsilon}$ alın. $c \geq 1$ ve $c (c + \varepsilon) < 2$ olduğundan $\varepsilon < 1 \leq c$ olur, dolayısıyla $k$ büyür. @lem:phie-cut, $m \approx ks \approx n^{c + \varepsilon} \geq n$ ile $Q \in \mathrm{NTIME}(m + 1)$ verir. $Q$ için @lem:phie-solver, yaklaşık $m^c \approx n^{c (c + \varepsilon)}$ zaman verir ve $C$'yi tahmin etmek $L \in \mathrm{NTIME}(f)$ verir. Bu bir çelişkidir. $\varepsilon \to 0$ için koşul $c^2 < 2$ olur, bu yüzden yeterince küçük bir $\varepsilon$ ile her $c < \sqrt{2}$ üssüne izin vardır.
:::

::: solution exr:phie-sparse
$d$ bir polinom olmak üzere $|S \cap \{0, 1\}^{\leq r}| \leq d(r)$ olsun ve $c(r)$ bu sayı, yani *sayım*, olsun. $c(r) \geq s$ olan $\langle 1^r, s \rangle$ ikililerinin kümesi $\mathrm{NP}$ içindedir: bir sertifika, $S$'nin uzunluğu en çok $r$ olan $s$ farklı kelimesini, her birini kendi sertifikasıyla birlikte, listeler. Demek ki $\mathrm{NP}$ içinde bir kâhini olan bir makine, $c(r)$'yi yaklaşık $\log d(r)$ soruluk bir ikili aramayla bulur.

$A \in \Sigma_2^p$ olsun; $|y| = q(|x|)$ ve $B \in \mathrm{coNP}$ olmak üzere $x \in A$ ancak ve ancak $\exists y \, \langle x, y \rangle \in B$ ise geçerli olsun. $B$'nin tümleyeni $\mathrm{SAT}$'a indirgenir, dolayısıyla $B \leq_T^p \mathrm{SAT} \leq_T^p S$ olur ve bir $M$ makinesi, uzunluğu $m$ olan girdilerde $B$'ye $S$ kâhiniyle $r(m)$ zamanda karar verir. $A$ için deterministik bir makine $m = 2|x| + 2 + q(|x|)$ değerini ve $c(r(m))$ sayımını hesaplar. Sonra $\mathrm{NP}$'ye, bir $y$ kelimesi ve $S$'nin uzunluğu en çok $r(m)$ olan $c(r(m))$ farklı kelimesinin, her biri bir sertifikayla verilen, bir listesi hakkında tek bir soru sorar. $M$'nin, tam olarak listedeki kelimeler için evet cevabı aldığında $\langle x, y \rangle$'yi $r(m)$ adım içinde kabul ettiği böyle bir $y$ ve böyle bir liste var mıdır? Liste, $S$'nin $r(m)$ uzunluğuna kadar olan bütün kelimeleridir, bu yüzden bu cevaplar doğrudur. Buradan $A \in \mathrm{P}^{\mathrm{NP}} = \Delta_2^p$ çıkar. Demek ki $\Sigma_2^p \subseteq \Delta_2^p \subseteq \Pi_2^p$ olur ve @thm:phie-collapse, $\mathrm{PH} = \Sigma_2^p = \Delta_2^p$ verir.
:::

::: solution exr:phie-compute
Paketin testleri, çizgeleri Go'nun PCG üreteciyle, $(n, 7)$ tohumlarıyla çeker. $100$ çizge üzerinden toplamlar şöyledir: $n = 16$ için $\alpha$ $495$ verir, `Search` $400$ ve `Doubling` $600$ soru sorar; $n = 32$ için $639$, $500$ ve $602$; $n = 64$ için $816$, $600$ ve $798$. `Search`, $\lceil \log (n + 1) \rceil$ soru ya da bir eksiğini sorar. `Doubling`, yaklaşık $2 \log \alpha + 1$ soru sorar. Bu çizgelerin çoğunda $\alpha(G)$ yaklaşık $2 \log n$ olduğundan, `Doubling` yaklaşık $2 \log \log n$ soru sorar ve büyük $n$ için kazanır, ama $n = 64$ için henüz kazanmaz.
:::

::: solution exr:phie-lean
$k$'den başlayarak $j$ üzerinde tümevarım kullanın. $\sigma_j \subseteq \sigma_k$ olsun. $A \in \pi_j$ ise $A^c \in \sigma_j \subseteq \sigma_k \subseteq \pi_k$ olur, dolayısıyla $(A^c)^c = A \in \sigma_k$ olur. Böylece $\pi_j \subseteq \sigma_k$ ve $\sigma_{j+1} = E(\pi_j) \subseteq E(\sigma_k) \subseteq \sigma_k$ elde edilir.

```lean
import Mathlib.Order.Monotone.Basic
import Mathlib.Order.BooleanAlgebra.Set

theorem collapse {β : Type*} (E : Set (Set β) → Set (Set β)) (hE : Monotone E)
    (σ π : ℕ → Set (Set β)) (hπ : ∀ k, π k = {A | Aᶜ ∈ σ k})
    (hσ : ∀ k, σ (k + 1) = E (π k)) (hmerge : ∀ k, E (σ k) ⊆ σ k)
    (k : ℕ) (h : σ k ⊆ π k) : ∀ j, k ≤ j → σ j ⊆ σ k := by
  intro j hj
  induction j, hj using Nat.le_induction with
  | base => exact fun _ hA => hA
  | succ j _ ih =>
    rw [hσ j]
    have hj : π j ⊆ σ k := by
      intro A hA
      rw [hπ] at hA
      have hc : Aᶜ ∈ π k := h (ih hA)
      rw [hπ] at hc
      simpa using hc
    exact (hE hj).trans (hmerge k)
```

Hiyerarşide $\sigma_k$, $\Sigma_{k+1}^p$'nin yerini tutar, çünkü $E(\mathrm{P}) = \mathrm{NP}$'dir. Orada $E$, polinom uzunluktaki kelimeler üzerindeki varlıksal niceleyicidir ve $E(\sigma_k) \subseteq \sigma_k$, @prop:phie-rules önermesinin 3. maddesidir.
:::
