---
title: Çözümler
source: content/F9-forcing/04-forcing-posets/solutions.md
source_hash: "3f6c31a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fpos-opening
1. Hayır. $p_3$ parçası 0'ın $b$'de olduğunu, 1 ile 2'nin ise olmadığını söyler. Bunların hepsi $a_5$ için de doğrudur. $p_3 \cup \{(3, 1)\}$ genişlemesi talebi karşılar, çünkü $3 \notin a_5$. Bir başkası $p_3 \cup \{(5, 0)\}$ genişlemesidir.
2. Birincisi bir talep değildir: $5 \in b$ olan bir parçanın onu karşılayan hiçbir genişlemesi yoktur. İkincisi bir taleptir, çünkü her parça 5'in bir katını serbest bırakır. Üçüncüsü de bir taleptir. Bir parça verildiğinde büyük bir $m$ alın ve $m$'den küçük bütün serbest sayılar için karar verin: çift olanlar $b$'ye girsin, tek olanlar $b$'nin dışında kalsın. $m$ yeterince büyükse çift sayılar kazanır.
3. $n \in \omega$ olsun ve $D$, en az bir $q \ge n$ asalı için $p(q) = 1$ olan $p$ parçalarının kümesi olsun. Her parça yalnızca sonlu sayıda sayıya karar verir, bu yüzden bir $q \ge n$ asalı serbesttir ve $D$ bir taleptir. $D$, $M$'dedir, çünkü $M$ onu tanımlayabilir. Demek ki $b$ bir $q \ge n$ asalı içerir. Bu, her $n$ için geçerlidir.
:::

::: answer chk:fpos-posets
1. $p$ ve $q$ bağdaşır; en büyük ortak genişlemeleri $\{(0, 1), (3, 0), (5, 1)\}$ koşuludur. $p$ ve $r$ bağdaşır; en büyük ortak genişlemeleri $\{(0, 1), (3, 0), (5, 0)\}$ koşuludur. $q$ ve $r$, 5 yeri yüzünden bağdaşmaz.
2. Yoğun değildir, çünkü dört elemanlı bir koşulun bu kümede hiçbir genişlemesi yoktur. Ön yoğundur: en çok üç elemanlı bir koşulun tam üç elemanlı bir genişlemesi vardır, daha büyük bir koşul da üç elemanlı bir koşulu genişletir. Aşağı doğru kapanış $\{p : |p| \ge 3\}$ kümesidir.
3. $m < n$ olsun. $0^m 1$ ve $0^n 1$ dizileri $m$ yerinde farklıdır, bu yüzden bağdaşmazlar. $s$ herhangi bir dizi olsun. $s = 0^n$ ise $s$, $0^n 1$ dizisinin bir başlangıç parçasıdır. Değilse $k$, $s$'deki ilk 1'den önceki sıfırların sayısı olsun. O zaman $0^k 1$, $s$'nin bir başlangıç parçasıdır. Demek ki $s$, kümenin bir elemanıyla bağdaşır.
4. $b$ sonsuz olsun. $b \cap X$ sonsuzsa $b$'nin kümede olan bir genişlemesidir. Değilse $b \setminus X$ sonsuzdur ve kümededir. Demek ki küme yoğundur. Küme açıktır, çünkü $a$'nın bir alt kümesi $a$'nın özelliğini korur.
:::

::: answer chk:fpos-generic
1. 9 filtre vardır. Burada bir $G$ filtresi sonludur, bu yüzden bütün elemanlarının ortak bir $p$ genişlemesini içerir ve $G = \{q : p \le q\}$ olur. Dokuz koşulun her biri farklı bir filtre verir. İki değerli dört koşul yoğun bir küme oluşturur. Demek ki jenerik bir filtre bunlardan birini içerir ve bu dört filtre bütün yoğun kümeleri keser. 4 jenerik filtre vardır.
2. Her iki sorunun cevabı da evettir. $\{p : |p| \ge 1000\}$ kümesi yoğundur ve $M$'dedir, bu yüzden en az 1000 elemanlı bir $q \in G$ vardır. $q$'nun tam 1000 elemanlı bir alt kümesi $q$'dan daha zayıftır, bu yüzden $G$'dedir. Art arda 1000 yerde değeri 1 olan koşullar da $M$'de yoğun bir küme oluşturur.
3. $G \cap D$'nin sonlu olduğunu varsayalım. O zaman bütün $d \in G \cap D$ için $r \le d$ olan bir $r \in G$ vardır. $D' = \{d \in D : r \not\le d\}$ olsun. Bu küme $M$'dedir ve $G \cap D' = \emptyset$ olur. $D'$ kümesinin yoğun olduğunu gösterelim; bu bir çelişkidir. $p \in \mathbb{P}$ olsun, $q_1, q_2$ koşulları $p$'nin bağdaşmayan genişlemeleri olsun ve $d_1 \le q_1$ ile $d_2 \le q_2$ sağlanacak şekilde $d_1, d_2 \in D$ alalım. $r \le d_1$ ve $r \le d_2$ ise $r$, $q_1$ ve $q_2$'nin ortak bir genişlemesidir. Bu olanaksızdır, bu yüzden $d_1$ ya da $d_2$, $D'$ kümesindedir.
:::

::: answer chk:fpos-what-it-does
1. Her $N$ için, en az bir $n \ge N$ için $p(n) = p(n + 1) = p(n + 2)$ olan $p$ koşullarının kümesi $M$'dedir. Bu küme yoğundur: $\operatorname{dom}(p)$'nin bütün elemanlarından büyük bir $n \ge N$ alın ve üç eşit değer ekleyin. Demek ki her $N$ için böyle bir $n \ge N$ vardır.
2. $\alpha < \lambda$ olsun. O zaman $\alpha + 1 < \lambda$ olur. En az bir $n$ için $p(n) = \alpha$ ve $p(n + 1) = \alpha + 1$ olan $p$'lerin kümesi $M$'dedir ve yoğundur, çünkü $n$'yi $\operatorname{dom}(p)$'nin bütün elemanlarından büyük seçebiliriz.
3. $N \in \omega$ olsun. En az bir $n \ge N$ için $p(\alpha, n) = p(\beta, n)$ olan $p$'lerin kümesi $M$'dedir. Bu küme yoğundur: $p$'nin hiçbir şeye karar vermediği bir $n \ge N$ sütunu alın ve iki eşit değer ekleyin.
4. Hayır. @prop:fpos-equivalent içindeki madde 3 gereğince $G$, $M$'deki her ön yoğun kümeyi keser.
:::

::: answer chk:fpos-baire
1. $U_D$, en az bir değeri 1 olan bütün $x$'lerin kümesidir. Bu, sabit 0 dizisi çıkarılmış $2^\omega$'dır. Yoğundur, çünkü $D$ ön yoğundur. ($D$ kümesi de yoğundur: serbest bir yere 1 değerini ekleyebiliriz.)
2. $D = \{p : p(k) \ne a(k) \text{, en az bir değer için: } k \in \operatorname{dom}(p)\}$ kümesi. $x \ne a$ ise $x$'in kısa bir parçası $D$'dedir. $a$ ise $p \in D$ olan hiçbir $N_p$'de değildir.
3. Evet. $p = \{(0, 1), (1, 5), (2, 6)\}$ fonksiyonu kesin artandır, bu yüzden @thm:fpos-back-and-forth içindeki madde 3, $A = B = \mathbb{Q}$ ile izomorfizmayı verir. İkinci dönüşüm yoktur: $0 < 1$ ama değerler 1 ve 0'dır.
:::

::: answer chk:fpos-completion
1. Birinci küme düzenli açıktır, çünkü kapanışı $[0, 1] \cup [2, 3]$ kümesidir. $\mathbb{R} \setminus \{0\}$ kümesinin kapanışı $\mathbb{R}$'dir, bu yüzden $\neg \neg U = \mathbb{R}$ olur. Üçüncü küme için $\neg \neg U = (0, 2) \cup (3, 4)$ olur.
2. Düzenli açık kümeler $\emptyset$, $\{a\}$, $\{b\}$ ve $\mathbb{P}$'dir. Cebirin 4 elemanı vardır; atomları $e(a) = \{a\}$ ve $e(b) = \{b\}$'dir.
3. $b = \bigvee \{e(d) : d \in D\}$ olsun. $b \ne 1$ ancak ve ancak $\neg b \ne 0$ ise, yani ancak ve ancak en az bir $p$ için $e(p) \le \neg b$ ise sağlanır. Bu, $e(p) \wedge b = 0$ demektir. Sonsuz supremumlar yasası gereğince bu, bütün $d \in D$ için $e(p) \wedge e(d) = 0$ olmasıyla, yani bütün $d \in D$ için $p \perp d$ olmasıyla aynıdır. Böyle bir $p$ ancak ve ancak $D$ ön yoğun değilse vardır.
4. @thm:fpos-completion içindeki madde 2 gereğince $e(a) \le e(b)$, her sonsuz $c \subseteq a$ için $c \cap b$'nin sonsuz olduğunu söyler. $a \setminus b$ sonluysa bu doğrudur. $a \setminus b$ sonsuzsa $c = a \setminus b$ için sağlanmaz.
:::

::: answer chk:fpos-embeddings
1. Biri $q \restriction E = \{(0, 1), (4, 0)\}$, bir başkası $\{(0, 1), (2, 0), (4, 0)\}$ koşuludur. Bir indirgemenin her genişlemesi de bir indirgemedir.
2. $j(0, 0, 2) = 11001$ olur. $0101 = 0^1\, 1\, 0^1\, 1$ eşitliğinden $s = (1, 1)$ buluruz. Bir $\omega \to \omega$ fonksiyonu, sonsuz sayıda 1 içeren bir dizi verir. Demek ki yalnızca sonlu sayıda 1 içeren diziler eksiktir.
3. $q \in \mathbb{Q}$ olsun ve $i(p) \le q$ olan bir $p \in \mathbb{P}$ alalım. $r$ ve $r'$, $p$'nin bağdaşmayan genişlemeleri olsun. O zaman $i(r)$ ve $i(r')$ bağdaşmaz ve her ikisi de $i(p) \le q$ koşulunun altındadır.
:::

::: answer chk:fpos-homogeneous
1. Ortak yerler 1 ve 4'tür. Otomorfizma 1 yerinde 1 ve 0 değerlerini değiş tokuş eder. 4 yerinde her iki değer de 0'dır, bu yüzden orada hiçbir şey değişmez. $i(p) = \{(0, 1), (1, 0), (4, 0)\}$ ve $i(q) = \{(1, 1), (4, 0), (5, 1)\}$ buluruz. Şimdi $i(p) \cup q$ bir koşuldur.
2. Evet. Bağdaşmayan yalnız bir ikili vardır: $a, b$. $a$ ile $b$'yi değiş tokuş eden dönüşüm bir otomorfizmadır ve $a$'yı $b$'ye gönderir.
3. Birincisi değişmezdir. Tam $2^{|p|}$ koşul $p$'den daha zayıftır ya da $p$'ye eşittir ve bir otomorfizma bu sayıyı korur. İkincisi değişmez değildir: 0 ve 1 yerlerinin değiş tokuşu bir otomorfizmadır ve $\{(0, 0)\}$ koşulunu $\{(1, 0)\}$ koşuluna gönderir.
:::

::: answer chk:fpos-computing
1. $19 = 2 \cdot 9 + 0 \cdot 3 + 1$. Demek ki 0'daki değer 0'dır, 1 yeri serbesttir ve 2'deki değer 1'dir. Koşul $\{(0, 0), (2, 1)\}$'dir. $\{(0, 1), (2, 0)\}$ koşulunun numarası $2 \cdot 1 + 1 \cdot 9 = 11$'dir.
2. $n(\mathbb{1}) = \emptyset$, $n(a) = \{b\}$ ve $n(b) = \{a\}$. Kesişimler $\mathbb{P}$ (hiçbir kümenin kesişimi), $\emptyset$, $\{b\}$ ve $\{a\}$'dır. Bunlar dört düzenli açık kümedir.
3. $p_{k - 1}$'in hiçbir genişlemesi $D_k$'de değilse adım 2'deki arama sonsuz sayıda koşuldan geçer ve hiçbir şey bulamaz.
:::

## Alıştırmalar

::: solution exr:fpos-fn32-size
3 yerin her biri için üç durum vardır: değer yok, değer 0 ya da değer 1. Demek ki $3^3 = 27$ koşul vardır. $\operatorname{Fn}(n, k)$'de $k + 1$ durum vardır; bu, $n$ yerin her biri için böyledir. Buna göre $(k + 1)^n$ koşul vardır.
:::

::: solution exr:fpos-no-meet
$\mathbb{P} = \{\mathbb{1}, a, b, c, d\}$ olsun; burada $c$ ve $d$'nin her ikisi de hem $a$'nın hem $b$'nin altında olsun ve $\mathbb{1}$ ile olanlar dışında başka hiçbir şey karşılaştırılabilir olmasın. $a$ ve $b$'nin ortak genişlemeleri $c$ ve $d$'dir. Hiçbiri ötekinin altında değildir, bu yüzden en büyük ortak genişleme yoktur.
:::

::: solution exr:fpos-even-size
$p$ bir koşul olsun. $|p|$ çiftse $p$ kümededir. $|p|$ tekse serbest bir yere bir değer ekleriz ve çift sayıda elemanı olan bir genişleme elde ederiz. Demek ki küme yoğundur. Açık değildir: $\emptyset$ kümededir, genişlemesi $\{(0, 0)\}$ ise kümede değildir.
:::

::: solution exr:fpos-minimal-conditions
$D$ yoğun ve $m$ minimal olsun. Bir $d \in D$, $m$'yi genişletir, bu yüzden $d = m$ ve $m \in D$ olur.

$p \in \mathbb{P}$ olsun. $p$ minimal değilse bir $p_1 \ne p$ genişlemesi alın. $p_1$ minimal değilse bir $p_2 \ne p_1$ genişlemesi alın ve böyle devam edin. Hiçbir koşul iki kez gelemez: $i < j$ ile $p_i = p_j$ ise $p_j \le p_{i + 1} \le p_i = p_j$ olur, buradan da seçime aykırı olarak $p_{i + 1} = p_i$ çıkar. $\mathbb{P}$ sonlu olduğu için $p$'nin altında minimal bir koşula varırız.
:::

::: solution exr:fpos-minimal
*Madde 1.* $G = \{q : p \le q\}$ kümesi $\mathbb{1}$'i içerir ve yukarı doğru kapalıdır. $p \in G$, herhangi iki elemanın ortak bir genişlemesidir. $D$ yoğunsa bir $d \in D$, $p$'yi genişletir. Demek ki $d = p$ ve $p \in G \cap D$ olur.

*Madde 2.* $G$, $p$ ile bağdaşan bütün $q$'ların kümesi olsun. $\mathbb{1}$'i içerir ve yukarı doğru kapalıdır. $q, q' \in G$ olsun. $p$ ve $q$'nun ortak bir $r$ genişlemesini, $p$ ve $q'$'nun da ortak bir $r'$ genişlemesini alalım. $r$ ve $r'$'nün her ikisi de $p$'yi genişletir, bu yüzden varsayım gereğince ortak bir $s$ genişlemeleri vardır. O zaman $s \le p$ olur, bu yüzden $s \in G$'dir ve $s$, $q$ ile $q'$'yu genişletir. $D$ yoğunsa bir $d \in D$, $p$'yi genişletir ve $d \in G$ olur.
:::

::: solution exr:fpos-no-full-generic
$G$ bir filtre olsun. Elemanları ikişer ikişer bağdaşır, bu yüzden $g = \bigcup G$ bir fonksiyondur. $g$'nin bir $n$'de değeri yoksa $G$, yoğun $\{p : n \in \operatorname{dom}(p)\}$ kümesini kesmez. $g$'nin her $n$'de bir değeri varsa $D$, $g$'den en az bir yerde farklı olan koşulların kümesi olsun. Bu küme @ex:fpos-dense gereğince yoğundur ve $G$ onu kesmez, çünkü $G$'nin her elemanı $g$'nin bir parçasıdır.
:::

::: solution exr:fpos-values-on-set
Bu küme $J$'dir. $j \in J$ için $D_j = \{p : p(n) = j \text{, en az bir değer için: } n \in A \cap \operatorname{dom}(p)\}$ olsun. Bu küme $M$'dedir, çünkü $A \in M$. Yoğundur: $A$ sonsuz, $p$ sonludur, bu yüzden bir $n \in A$ serbesttir. Demek ki $G$, $D_j$'yi keser ve $g$, $A$ üzerinde $j$ değerini alır.

$A \notin M$ için bu sağlanmayabilir. $j_0 \in J$'yi sabit tutalım ve $A = \{n : g(n) = j_0\}$ olsun. Bu küme sonsuzdur: her $N$ için ilk kısım, $\omega \setminus N \in M$ kümesine uygulanınca, $g(n) = j_0$ olan bir $n \ge N$ verir. Ama $\{g(n) : n \in A\} = \{j_0\} \ne J$. İlk kısım gereğince bu $A$, $M$'de değildir.
:::

::: solution exr:fpos-infinitely-often
$k, N \in \omega$ olsun. En az bir $n \ge N$ için $p(n) = k$ olan $p$ koşullarının kümesi $M$'dedir ve yoğundur, çünkü bir $n \ge N$ serbesttir. Demek ki en az bir $n \ge N$ için $g(n) = k$ olur. $N$ herhangi bir sayı olduğundan $g$, $k$ değerini sonsuz kez alır.

$f \in M$ olsun. En az bir $n \ge N$ için $p(n) > f(n)$ olan $p$'lerin kümesi $M$'dedir, çünkü $f \in M$. Yoğundur: serbest bir $n \ge N$ alın ve $f(n) + 1$ değerini ekleyin. Demek ki her $N$ için $g(n) > f(n)$ olan bir $n \ge N$ vardır.
:::

::: solution exr:fpos-regular-union
$(0, 1)$ ve $(1, 2)$ düzenli açıktır. Birleşimleri ise değildir; bunu @fig:fpos-regular-open ile verilen örnek gösterir. Supremum $\neg \neg \bigl( (0, 1) \cup (1, 2) \bigr) = (0, 2)$'dir.

$U$ yoğun ve açıksa $\operatorname{int} \overline{U} = \operatorname{int} \mathbb{R} = \mathbb{R}$ olur. Demek ki düzenli açık olan yalnız bir yoğun açık küme vardır, o da $\mathbb{R}$'dir.
:::

::: solution exr:fpos-separative-quotient
*Madde 1.* $p$'nin her genişlemesi $p$ ile bağdaşır, bu yüzden $p \preceq p$ olur. $p \preceq q \preceq q'$ ve $r \le p$ olsun. O zaman $r$ ve $q$'nun ortak bir $t$ genişlemesi vardır. $t \le q$ olduğundan $t$ ve $q'$ koşullarının ortak bir $u$ genişlemesi vardır. Şimdi $u \le t \le r$ olur, bu yüzden $r$, $q'$ ile bağdaşır. $p \le q$ ise $p$'nin her genişlemesi $q$'nun da bir genişlemesidir, bu yüzden $q$ ile bağdaşır.

*Madde 2.* Madde 1 gereğince $\approx$ bir denklik bağıntısıdır. $p$'nin sınıfı için $[p]$ yazarız. $[p] \le [q] \iff p \preceq q$ bağıntısı, $p$ ve $q$'nun kendi sınıflarındaki seçimine bağlı değildir, çünkü $\preceq$ geçişkendir. Bu bağıntı yansıyan ve geçişkendir, $[\mathbb{1}]$ de en büyük sınıftır.

İddiamız şudur: $[p] \perp [q]$ ancak ve ancak $p \perp q$ ise sağlanır. $r$, $p$ ve $q$'nun ortak bir genişlemesiyse $[r]$, $[p]$ ve $[q]$'nun ortak bir genişlemesidir. Şimdi $s \preceq p$ ve $s \preceq q$ olsun. $s$ kendisini genişlettiği için $s$ ve $p$'nin ortak bir $t$ genişlemesi vardır. $t \le s$ olduğundan $t$ ve $q$ koşullarının ortak bir $u$ genişlemesi vardır. Demek ki $u \le p$ ve $u \le q$ olur.

$[p] \not\le [q]$ olsun. O zaman bir $r \le p$, $q$ ile bağdaşmaz. Demek ki $[r] \le [p]$ olur ve iddia gereğince $[r] \perp [q]$ olur. Bu, bölümün ayırıcı olduğunu gösterir.

*Madde 3.* Dönüşüm, madde 1 gereğince sıralamayı, iddia gereğince de bağdaşmazlığı korur. Her sınıf bir değerdir, bu yüzden her $[q]$ için $[r] \le [q]$ olan bir $r$ vardır, örneğin $r = q$.
:::

::: solution exr:fpos-same-completion
$\mathbb{P}$, iki kısmi sıralı kümeden biri olsun. Sayılabilir ve atomsuzdur. @thm:fpos-countable-atomless gereğince yoğun bir $j: \omega^{<\omega} \to \mathbb{P}$ gömmesi vardır. $e: \mathbb{P} \to \operatorname{RO}(\mathbb{P})^+$, @thm:fpos-completion içindeki dönüşüm olsun. Üç özelliği $f = e \circ j$ için kontrol edelim.

- $s \le t$ ise $j(s) \le j(t)$ ve $f(s) \le f(t)$ olur.
- $s \perp t$ ise $j(s) \perp j(t)$ ve $f(s) \wedge f(t) = 0$ olur.
- $b \ne 0$ için $e(p) \le b$ olan bir $p$ vardır ve $j(s) \le p$ olan bir $s$ vardır. Demek ki $f(s) \le b$ olur.

@thm:fpos-completion içindeki madde 3 gereğince $\operatorname{RO}(\omega^{<\omega})$, $\operatorname{RO}(\mathbb{P})$ ile izomorftur. Demek ki her iki kısmi sıralı kümenin de $\operatorname{RO}(\omega^{<\omega})$ ile izomorf bir tamlaması vardır. İspat, her sayılabilir atomsuz kısmi sıralı küme için geçerlidir.
:::

::: solution exr:fpos-tree-branch
$G$'nin iki elemanı bağdaşır, bu yüzden biri ötekinin bir başlangıç parçasıdır. Demek ki $x = \bigcup G$ bir dizidir.

*Sonsuzdur.* $s \in T$ olsun. $s$'nin bağdaşmayan iki genişlemesinden en az biri $s$'den farklıdır, bu yüzden daha uzundur. Bunu yinelersek istenen her uzunlukta genişlemeler elde ederiz. Demek ki $\{s \in T : s \text{ dizisinin uzunluğu en az } n\}$ kümesi yoğundur. Bu küme $M$'dedir ve $G$ onu her $n$ için keser. Bu aynı zamanda $x \restriction n$'nin $T$'nin bir elemanının başlangıç parçası olduğunu gösterir, bu yüzden $x \restriction n \in T$ olur.

*Yenidir.* $x \in M$ olduğunu varsayalım. O zaman $x$'in başlangıç parçası olmayan bütün $s \in T$'lerin $D$ kümesi $M$'dedir. Bu küme yoğundur, çünkü bir dizinin bağdaşmayan iki genişlemesi, ikisi birden $x$'in başlangıç parçası olamaz. Demek ki $G$'nin $D$'de bir elemanı vardır. Ama $G$'nin her elemanı $x$'in bir başlangıç parçasıdır.
:::

::: solution exr:fpos-almost-disjoint
$\omega$'dan $2^{<\omega}$'ya birebir örten bir fonksiyon sonsuz kümeleri sonsuz kümelere taşır, bu yüzden $2^{<\omega}$'nın sonsuz alt kümeleriyle çalışabiliriz. $x \in 2^\omega$ için $A_x = \{x \restriction n : n \in \omega\}$ olsun. Bu, $x$ dalı üzerindeki düğümlerin kümesidir ve sonsuzdur. $x \ne y$ olsun ve $m$, $x(m) \ne y(m)$ olan ilk yer olsun. $A_x \cap A_y$'deki bir dizinin uzunluğu en çok $m$'dir. Demek ki $A_x \cap A_y$ sonludur ve $A_x \perp A_y$ olur. $\{A_x : x \in 2^\omega\}$ kümesi, $2^{\aleph_0} = \mathfrak{c}$ elemanlı bir antizincirdir.
:::

::: solution exr:fpos-countable-dense-subset
$B = \operatorname{RO}(\mathbb{P})$ olsun. $b \in B^+$ için $e(r) \le b$ olan bir $r \in \mathbb{P}$ vardır ve $d \le r$ olan bir $d \in D$ vardır. Demek ki $e(d) \le b$ olur.

*Atomlar.* $S$, $B$'nin atomlarının kümesi olsun. Bir $b$ atomu için, en az bir $d \in D$ ile $b = e(d)$ elde ederiz. Demek ki $S$ sayılabilirdir. $c = \bigvee S$ olsun. $u \in B^+$ için $B_u = \{b \in B : b \le u\}$ olsun. Bu, en büyük elemanı $u$ ve tümleyeni $u \wedge \neg b$ olan bir tam Boole cebiridir. $c \ne 0$ ve $\neg c \ne 0$ ise $b \mapsto (b \wedge c, b \wedge \neg c)$ dönüşümü $B$'den $B_c \times B_{\neg c}$'ye bir izomorfizmadır; tersi $(x, y) \mapsto x \vee y$ dönüşümüdür. $\neg c = 0$ ise $B = B_c$ olur. $c = 0$ ise $B = B_{\neg c}$ olur.

*$c$'nin altındaki kısım.* $c \ne 0$ olsun. $b \le c$'yi $\{s \in S : s \le b\}$ kümesine, $T \subseteq S$'yi de $\bigvee T$'ye göndeririz. Her iki dönüşüm de sıralamayı korur. Sonsuz supremumlar yasası gereğince $b = b \wedge c = \bigvee \{b \wedge s : s \in S\}$ olur ve $s$ bir atom olduğundan $b \wedge s$, $s$ ya da $0$'dır. Demek ki $b = \bigvee \{s \in S : s \le b\}$ olur. $s \in S$, $T$'de değilse bütün $t \in T$ için $s \wedge t = 0$ olur, bu yüzden $s \wedge \bigvee T = 0$ ve $s \not\le \bigvee T$ olur. Demek ki iki dönüşüm birbirinin tersidir ve $B_c \cong \mathcal{P}(S)$ olur.

*$\neg c$'nin altındaki kısım.* $\neg c \ne 0$ olsun. $\mathbb{Q}$, $e(d) \le \neg c$ olan $d \in D$'lerin kümesi olsun; sıralaması $\mathbb{P}$'nin sıralaması olsun ve ona yeni bir en büyük eleman $\mathbb{1}$ eklensin. Bu küme sayılabilirdir. $f(d) = e(d)$ ve $f(\mathbb{1}) = \neg c$ olsun. Bu $f: \mathbb{Q} \to B_{\neg c}^+$ dönüşümü @thm:fpos-completion içindeki üç özelliği taşır:

- Sıralamayı korur.
- $d$ ve $d'$'nün $\mathbb{P}$'de ortak bir $r$ genişlemesi olsun ve $d'' \le r$ olan bir $d'' \in D$ alalım. O zaman $e(d'') \le e(d) \le \neg c$ olur, bu yüzden $d'' \in \mathbb{Q}$ olur. Demek ki $\mathbb{Q}$'da bağdaşmayan koşullar $\mathbb{P}$'de de bağdaşmaz ve değerlerinin infimumu 0'dır.
- Sıfırdan farklı her $b \le \neg c$'nin altında, $d \in D$ olan bir $e(d)$ vardır ve bu $d$, $\mathbb{Q}$'dadır.

Demek ki $B_{\neg c} \cong \operatorname{RO}(\mathbb{Q})$ olur. $\mathbb{Q}$'nun atomsuz olduğunu gösterelim. $q \in \mathbb{Q}$ olsun. $\neg c$'nin altında hiçbir atom yoktur, bu yüzden $0 < x < f(q)$ olan bir $x$ vardır. $e(d_1) \le x$ ve $e(d_2) \le f(q) \wedge \neg x$ sağlanacak şekilde $d_1, d_2 \in \mathbb{Q}$ alalım. Bunlar bağdaşmaz. $q$'nun altındadırlar, çünkü $\mathbb{P}$ ayırıcıdır ve bu yüzden $e(d_i) \le e(q)$, $d_i \le q$ verir. @exr:fpos-same-completion alıştırmasının çözümü gereğince $\operatorname{RO}(\mathbb{Q}) \cong \operatorname{RO}(\operatorname{Fn}(\omega, 2))$ olur.

*Örnekler.* $a \perp b$ olan $\{\mathbb{1}, a, b\}$ kısmi sıralı kümesi, iki atomlu $\mathcal{P}(S)$'yi verir. $\operatorname{Fn}(\omega, 2)$ kısmi sıralı kümesi ikinci durumu verir. Üçüncü durum için bir en büyük eleman $\mathbb{1}$, bir $a$ koşulu ve her koşulu $a$ ile bağdaşmayan bir $\operatorname{Fn}(\omega, 2)$ kopyası alın. Burada $S = \{e(a)\}$ olur.
:::

::: solution exr:fpos-two-colors
$\mathbb{P}$, $A$'nın bir parçasından $B$'ye giden ve her $a \in \operatorname{dom}(p)$ için $a$ ile $p(a)$'nın aynı renkte olduğu bütün sonlu kesin artan $p$ fonksiyonlarının kümesi olsun. Sıralama $\supseteq$'dir.

$D_a = \{p : a \in \operatorname{dom}(p)\}$ kümeleri yoğundur. $a_1 < \dots < a_n$ olmak üzere $p = \{(a_1, b_1), \dots, (a_n, b_n)\}$ olsun ve $a \notin \operatorname{dom}(p)$ olsun. $a_i < a < a_{i + 1}$ ise $b_i$ ile $b_{i + 1}$ arasında $a$'nın renginde bir $b$ elemanı vardır. $a < a_1$ ise bir $b' < b_1$ alın; $B$'nin uç noktaları olmadığı için böyle bir eleman vardır. $b'$ ile $b_1$ arasında $a$'nın renginde bir $b$ elemanı vardır. $a > a_n$ durumu benzerdir. $n = 0$ ise $a$'nın renginde herhangi bir $b \in B$ alın. Bütün durumlarda $p \cup \{(a, b)\} \in D_a$ olur. $A$ ile $B$ değiş tokuş edilince $E_b = \{p : b \in \operatorname{ran}(p)\}$ kümelerinin yoğun olduğu görülür.

Bunlar sayılabilir sayıda yoğun kümedir. Demek ki bir $G$ filtresi hepsini keser ve @thm:fpos-back-and-forth teoreminin ispatındaki gibi $\bigcup G$ fonksiyonu $A$'dan $B$'ye bir izomorfizmadır. Renkleri korur, çünkü ikililerinin her biri bir $p \in G$'dedir.
:::

::: solution exr:fpos-stone
1. $a \ne 0$ olsun. $\{b : a \le b\}$ kümesi, $a$'yı içeren bir öz filtredir. Öz filtrelerden oluşan boş olmayan bir zincirin birleşimi bir öz filtredir, çünkü $0$ bunların hiçbirinde değildir. Zorn lemması gereğince $a$'yı içeren bir maksimal öz filtre vardır ve bu bir ultrafiltredir. Aynı yolla her öz filtre bir ultrafiltrenin içindedir. Demek ki @thm:bool-stone uygulanabilir: $s$ birebirdir, $s(a \wedge b) = s(a) \cap s(b)$, $s(a \vee b) = s(a) \cup s(b)$ ve $s(\neg a) = X \setminus s(a)$ olur.
2. $s(1) = X$ ve $s(a) \cap s(b) = s(a \wedge b)$ olur. Demek ki $s(a)$ kümeleri bir topolojinin tabanını oluşturur. $s(a)$ kümesi açıktır. Tümleyeni $s(\neg a)$ da açıktır, bu yüzden $s(a)$ kapalıdır.
3. Bir $s(a)$ kümesi açık ve kapalıdır, bu yüzden $\operatorname{int} \overline{s(a)} = s(a)$ olur ve küme düzenli açıktır. $a \ne 0$ için madde 1 gereğince boş değildir. $a \le b$ ise $s(a) \subseteq s(b)$ olur. $a$ ve $b$, $B^+$'da bağdaşmıyorsa $a \wedge b = 0$ ve $s(a) \cap s(b) = \emptyset$ olur. Boş olmayan bir düzenli açık küme, tabanın boş olmayan bir kümesini içerir, bu yüzden $a \ne 0$ olan bir $s(a)$ içerir.
4. $\mathbb{P} = B^+$ kısmi sıralı kümesini, $\operatorname{RO}(\mathbb{P})$'ye giden $e$ dönüşümüyle birlikte alın. $f: B^+ \to B^+$ özdeşlik dönüşümü @thm:fpos-completion içindeki üç özelliği taşır ve $B$ tamdır. Demek ki $h(e(a)) = a$ olan bir $h: \operatorname{RO}(\mathbb{P}) \to B$ izomorfizması vardır. Madde 3 gereğince $s: B^+ \to \operatorname{RO}(X)^+$ dönüşümü de bu özellikleri taşır. Demek ki $h'(e(a)) = s(a)$ olan bir $h': \operatorname{RO}(\mathbb{P}) \to \operatorname{RO}(X)$ izomorfizması vardır. Şimdi $h' \circ h^{-1}$, $B$'den $\operatorname{RO}(X)$'e bir izomorfizmadır ve her $a$'yı $s(a)$'ya gönderir. $B$'nin tam olduğunu, teoremde $C = B$ aldığımızda kullandık. $B$ tam değilse böyle bir izomorfizma yoktur, çünkü $\operatorname{RO}(X)$ her zaman tamdır.
5. $W = \bigcup \{s(a) : a \in S\}$ olsun. Madde 4 gereğince $s$, $B$'den $\operatorname{RO}(X)$'e bir izomorfizmadır, bu yüzden supremumları korur ve $s(\bigvee S) = \neg \neg W = \operatorname{int} \overline{W}$ olur. Demek ki $s(\bigvee S) \subseteq \overline{W}$ olur. $s(\bigvee S)$ kümesi $W$'yi içerir ve kapalıdır, bu yüzden $\overline{W}$'yi de içerir.
:::

::: solution exr:fpos-maximal-antichains
Kısım 4.9'daki program bütün antizincirleri listeler ve hangilerinin maksimal olduğunu söyler. $\mathbb{P} = \operatorname{Fn}(3, 2)$ alın ve büyüklükleri sayın.

```go file=examples/F9/posets/posets.go region=sizes
_, sizes := P.CountAntichains()
count := map[int]int{}
for _, n := range sizes {
    count[n]++
}
```

154 maksimal antizincir vardır:

| Büyüklük | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Sayı | 1 | 3 | 12 | 33 | 50 | 42 | 12 | 1 |

En büyüğünün 8 elemanı vardır. Bu antizincir, 3'ten 2'ye giden ve üç yerin her birinde değeri olan fonksiyonlardan oluşur. Hiçbir antizincir daha büyük değildir: her koşul bu 8 fonksiyondan en az birinin bir parçasıdır ve bağdaşmayan iki koşul hiçbir zaman aynı fonksiyonun parçaları değildir.
:::

::: solution exr:fpos-lean
```lean
import Mathlib.Order.Ideal

open Order OrderDual

example {P : Type*} [Preorder P] (p : P) (D : ℕ → Set P)
    (dense : ∀ n q, ∃ d ∈ D n, d ≤ q) :
    ∃ G : Set P, p ∈ G ∧ (∀ q ∈ G, ∀ r, q ≤ r → r ∈ G) ∧
      (∀ q ∈ G, ∀ r ∈ G, ∃ s ∈ G, s ≤ q ∧ s ≤ r) ∧ ∀ n, ∃ d ∈ D n, d ∈ G := by
  let C (n : ℕ) : Cofinal Pᵒᵈ :=
    ⟨ofDual ⁻¹' D n, fun q => dense n (ofDual q)⟩
  let I := idealOfCofinals (toDual p) C
  refine ⟨toDual ⁻¹' I, mem_idealOfCofinals _ C, ?_, ?_, ?_⟩
  · exact fun q hq r hqr => I.lower (toDual_le_toDual.2 hqr) hq
  · exact fun q hq r hr => I.directed (toDual q) hq (toDual r) hr
  · exact fun n => cofinal_meets_idealOfCofinals _ C n
```

`Pᵒᵈ` tipi, ters sıralamayla alınan `P`'dir. `P`'nin yoğun bir kümesi orada kofinal bir kümedir ve oradaki bir ideal, `P` üzerinde bir filtredir. `C n` kümesi, `Pᵒᵈ` içinde görülen yoğun `D n` kümesidir; `I` ise Mathlib'in `p`'den ve bu kümelerden kurduğu idealdir. Hedefin dört parçası bu ideal hakkındaki olgulardır: `p`'yi içerir, bir yönde kapalıdır, herhangi iki elemanın onun içinde bir sınırı vardır ve her `C n`'yi keser. Kısmi sıralı kümenin en büyük elemanına ihtiyaç yoktur: `G` yukarı doğru kapalı olduğu ve `p`'yi içerdiği için `p`'nin üstündeki her koşulu içerir.
:::
