---
title: Çözümler
source: content/D14-computational-complexity/02-np-revisited/solutions.md
source_hash: "fd40112a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:npcr-opening
1. Boş küme ve $\{0, 1\}^*$ dışında $\mathrm{P}$'deki bütün kümeler. Bir $A \in \mathrm{P}$ kümesi böyle bir $B$ kümesine indirgenir: $x \in A$ ise $x$'i $B$'deki sabit bir kelimeye, değilse $B$'nin dışındaki sabit bir kelimeye götürün.
2. O zaman çarpanlara ayırma NP-tamdır. $\mathrm{NP} \cap \mathrm{coNP}$ içinde olduğundan bu, $\mathrm{NP} = \mathrm{coNP}$ verir (@prop:npcr-factoring).
3. Yalnızca $a = 11$. İkinci tümce $x_7 = 1$ verir, sonra birinci tümce $x_2 = 1$ verir.
:::

::: answer chk:npcr-short
1. $y$'nin bir harfinin tahmin edildiği $1, \dots, n$ adımları ve $d$'nin tahmin edildiği $n + 1$ adımı. $n = 3$ için $2^4 = 16$ yol vardır.
2. $s \leq n + 1$ için ve $s = 2n + 2$ için $p(s) = 0$ olur. $n + 2 \leq s \leq 2n + 1$ için $p(s) = 2n + 2 - s$ olur.
3. Üzerinde kafa bulunmayan bir hücrenin sembolünü koruması koşulu. Formülümüzde hücreler için değişken yoktur. Bir anlık görüntüdeki sembol, doğrudan o sembolün yazıldığı anlık görüntüyle karşılaştırılır.
:::

::: answer chk:npcr-tally
1. $\operatorname{bin}(13) = 1101$, dolayısıyla $x = 101$. Boş kelimenin numarası $1$'dir.
2. $U$ için olan makine $M$'yi çalıştırır. $M$ tahmin yapıyorsa yalnızca $U \in \mathrm{NP}$ elde ederiz, bunu ise zaten biliyoruz.
3. Seyrek bir kümenin her alt kümesi, aynı polinomla seyrektir. Seyrek bir kümenin tümleyeni hiçbir zaman seyrek değildir, çünkü $n$ uzunluğunda en az $2^n - p(n)$ kelimesi vardır.
:::

::: answer chk:npcr-ladner
1. $n^{H(n)} = 25$ olması gerekir. $H(5) = 2$ ile $n = 5$ uzunluğu uyar. $n = 25$ uzunluğu için $H(25) = 1$ gerekirdi. Demek ki bunlar, kodu $5$ harfli olan sağlanabilir formüllerdir.
2. $m^{H(m)} \leq n^k + k$ eşitsizliğinden $H(m) = 1$ ile yalnızca $m \leq n^k + k$ elde ederiz. Dolayısıyla $\psi$, $\varphi$'den daha uzun olabilir. Daha kısa bir formül elde etmek için $H(m) > k$ gerekir.
3. İlk aşama hiç bitmez, dolayısıyla bütün $n$'ler için $H(n) = 1$ olur. (O zaman $\mathrm{SAT} \in \mathrm{P}$ olur.)
:::

::: answer chk:npcr-isomorphism
1. Art arda iki kez yazılan son tümce $(x_5)$'tir. Arkasında $(\neg x_6)$ ve $(x_7)$ vardır, dolayısıyla kelime $01$'dir.
2. $1$ kelimesi, boş kelimenin $g$ altındaki değeridir ve boş kelime $f$'nin bir değeri değildir. Zincir sağda durur, dolayısıyla $h(1)$ boş kelimedir. $01$'in zinciri $01, 0$ ve sonra solda boş kelimedir. Zincir solda durur, dolayısıyla $h(01) = f(01) = 010$ olur. $0$ kelimesi $g$'nin bir değeri değildir, dolayısıyla $h(0) = f(0) = 00$ olur.
3. Zaman için ve zincirlerin sona ermesi için. $f$ ve $g$ yalnızca birebir ise bir zincir sonsuz olabilir ya da üstel sayıda kelime içerebilir.
:::

::: answer chk:npcr-sparse
1. Evet, @lem:npcr-pruning gereğince. Her turda $t_0$ etiketli en çok bir kelime listede kalır.
2. $u^*$'ın sol ucu $a^*$'ın solunda olabilir. O zaman etiketi $S$'de değildir ve daha soldaki bir kelimenin etiketine eşit olabilir. Dolayısıyla Adım 2, $u^*$'ı silebilir; Adım 3 de bunu yapabilir.
3. Şimdi $B = 2^{\sqrt{q(N)}}$ olur. İndirgeme kelimeleri yalnızca sabit bir çarpan kadar uzatıyorsa $\mathrm{SAT}$'a $2^{O(\sqrt N)}$ zamanda karar verilebilir. $q(N)$, $N^2$ gibi ya da daha hızlı büyüyorsa ispat, bütün atamaları denemekten daha iyi bir şey vermez.
:::

::: answer chk:npcr-universal-search
1. $2^{j - 8} \geq 40$ eşitsizliği $j = 14$ verir; bu aşamada $A_4$, $64$ adım alır. $A_3$ daha sonra, $16$ numaralı aşamada gelirdi.
2. Toplam $2^j \sum_{i \leq j/2} 2^i$, yani yaklaşık $2^{3j/2}$ olur. Dolayısıyla başarıya kadarki maliyet $t \log t$ gibi değil, $t^{3/2}$ gibi büyürdü.
3. $W$'yi $\varphi$ üzerinde $r(|\varphi|)$ adım çalıştırın. Durmuşsa evet yanıtını verin. Aksi hâlde $\varphi$ sağlanabilir değildir ve hayır yanıtını veririz.
:::

::: answer chk:npcr-tfnp
1. $3^3 = 27 \equiv 1 \pmod{13}$, dolayısıyla $3^{12/2} \equiv 1$ olur ve $g = 3$, $q = 2$ için başarısız olur. $g = 2$ için $2^6 \equiv 12$, $2^4 \equiv 3$ ve $2^{12} \equiv 1$ olur. $3$'ün sertifikasıyla birlikte bu, $13$'ün asal olduğunu ispatlar.
2. $M$ makinesi her çözücü için doğrudur ve bir çözücü bir fonksiyondur. Aynı soru iki farklı yanıt alırsa hiçbir çözücü bu listeyi vermez ve $M$ herhangi bir şey söyleyebilir.
3. Hayır. Bir $y$ köşesinin derecesinin tek olduğunu polinom zamanda test edebiliriz, ama $y$'nin bilinen köşeden başlayan yolun üzerinde olduğunu gösteren hızlı bir test bilmiyoruz. Dolayısıyla bu bağıntıya polinom zamanda karar verilip verilemeyeceğini bilmiyoruz.
:::

::: answer chk:npcr-link-isomorphism
1. Her yolun $2$ otomorfizması vardır. Dolayısıyla parçaları koruyan $2 \cdot 2 = 4$ ve parçaları birbiriyle değiştiren $4$ otomorfizma vardır, toplam $8$.
2. Grubun her elemanı üreteçlerin bir çarpımıdır. Parçaları koruyan permütasyonların çarpımı da parçaları korur. Dolayısıyla bir eleman parçaları birbiriyle değiştiriyorsa bir üreteç de bunu yapar.
:::

## Alıştırmalar

::: solution exr:npcr-tally-sparse
Bir çetele kümesindeki en çok $n$ uzunluğundaki kelimeler $1^0, 1^1, \dots, 1^n$ arasındadır. Dolayısıyla en çok $n + 1$ tane vardır ve bütün $1^m$'lerin kümesinde kesin olarak $n + 1$ tane vardır. Demek ki $p(n) = n + 1$ en küçük sınırdır. $\{ 0^m : m \geq 0 \}$ kümesi seyrektir, her uzunlukta tek bir kelimesi vardır ve bir çetele kümesi değildir.
:::

::: solution exr:npcr-three-sat-padding
$$ \mathrm{pad}(\varphi, 10) = (x_1 \vee \neg x_2 \vee x_3) \wedge (x_4 \vee x_5 \vee x_6) \wedge (x_4 \vee x_5 \vee x_6) \wedge (x_7 \vee x_8 \vee x_9) \wedge (\neg x_{10} \vee \neg x_{11} \vee \neg x_{12}) . $$

1. Yeni tümceler, birbirine eşit olan ikisi dışında, ne $\varphi$ ile ne de birbirleriyle ortak değişken içerir. Her biri sağlanabilir. Dolayısıyla yeni formül, ancak ve ancak $\varphi$ sağlanabilir ise sağlanabilirdir.
2. Kod, $\varphi$'nin kodunu ve $y$'nin her harfi ile işaretçi için en az bir harf daha içerir.
3. İşaretçi, art arda iki kez yazılan son tümcedir, çünkü arkasındaki tümcelerin değişkenleri farklıdır. Arkasındaki işaretler $y$'yi verir.

$x$ bir kod değilse $\varphi$'nin yerine, üç değişken üzerindeki sekiz tümcenin $|x| + 1$ kez yinelenmişi konur. Hiçbir atama sekizinin hepsini sağlamaz, dolayısıyla yanıt, $x$ için olması gerektiği gibi, hayırdır. Formül $x$'ten daha uzundur. İçindeki ardışık iki tümce her zaman farklıdır, ama buna gerek bile yoktur, çünkü işaretçi daha sonra gelir.
:::

::: solution exr:npcr-primes
*Asal değil.* $M \geq 2$ için sertifika, $1 < d < M$ olan bir $d$ bölenidir. $0$ ve $1$ sayıları için sertifika gerekmez. Dolayısıyla $\mathrm{PRIMES} \in \mathrm{coNP}$ olur.

*Asal.* Sertifika, @sec:npcr-tfnp kısmındaki Pratt sertifikalarının ağacıdır. @prop:npcr-pratt gereğince yalnızca asallar için vardır ve @lem:npcr-generator gereğince her asalın bir sertifikası vardır. $O(\log^2 p)$ basamağı vardır ve $\log p$'ye göre polinom zamanda kontrol edilir. Dolayısıyla $\mathrm{PRIMES} \in \mathrm{NP}$ olur.

*$29$ asalı.* $28 = 2^2 \cdot 7$ olur ve $g = 2$ alırız. O zaman $2^{14} \equiv 28$, $2^4 \equiv 16$ ve $2^{28} \equiv 1 \pmod{29}$ olur. $7$ için $6 = 2 \cdot 3$ olur ve $g = 3$ alırız: $3^3 \equiv 6$, $3^2 \equiv 2$, $3^6 \equiv 1 \pmod 7$. $3$ için $g = 2$ alın: $2^1 \equiv 2$ ve $2^2 \equiv 1 \pmod 3$.
:::

::: solution exr:npcr-factor
$N \geq 2$ olsun. $\langle N, d \rangle \in \mathrm{FACTOR}$ olan en küçük $d$, $N$'nin en küçük $p > 1$ bölenidir ve bu bir asaldır. Yanıt bir $d = 2^i$ için evet olana kadar soruyu $d = 2, 4, 8, \dots$ için sorun. Burada $i = \lceil \log p \rceil$ olur. Sonra $p$'yi bulmak için $2^{i-1}$ ile $2^i$ arasındaki aralığı, $i - 1$ soru daha sorarak tekrar tekrar yarıya bölün. Bunlar $2 \lceil \log p \rceil - 1 < 2 \log p + 1$ sorudur. Sonra $N / p$ ile devam edin. Asal çarpanların logaritmalarının toplamı $\log N$'dir ve en çok $\log N$ çarpan vardır. Dolayısıyla $3 \log N$'den az soru yeterlidir. Her biri $\log N$'ye göre polinom zaman alır.

$600$ basamaklı bir sayı $10^{600} < 2^{1994}$ sayısından küçüktür. Dolayısıyla $5982$'den az soru yeterlidir.
:::

::: solution exr:npcr-count-sets
Bir çetele kümesi, doğal sayılardan oluşan bir kümeyle verilir. Dolayısıyla $2^{\aleph_0}$ çetele kümesi, yani sayılamaz çoklukta çetele kümesi vardır. Her çetele kümesi seyrektir ve toplamda yalnızca $2^{\aleph_0}$ kelime kümesi vardır. Dolayısıyla $2^{\aleph_0}$ seyrek küme de vardır.

$n$ uzunluğuna kadar, çetele kümelerinin $2^{n+1}$ olası parçası vardır, çünkü $n + 1$ kelimenin her biri kümede olabilir ya da olmayabilir. En çok $n$ uzunluğunda $2^{n+1} - 1$ kelime vardır. En çok $p(n)$ kelimeli bir parça, $p(n)$ girişli bir listeyle verilir; burada bir giriş, bir kelime ya da “yok” için bir işarettir. Dolayısıyla seyrek kümelerin en çok $(2^{n+1})^{p(n)} = 2^{(n+1) p(n)}$ parçası vardır. En çok $n$ uzunluğundaki kelimelerin bütün kümelerinin sayısı $2^{2^{n+1} - 1}$'dir. Büyük $n$ için bu çok daha fazladır, çünkü $(n + 1) p(n)$ polinomdur.
:::

::: solution exr:npcr-exp-nexp
$A \in \mathrm{NEXP}$ kümesine, $k \geq 1$ olmak üzere, nondeterministik bir makine $c \, 2^{n^k}$ zamanda karar versin. $A' = \{ x \, 0 \, 1^{|x|^k} : x \in A \}$ olsun. Doldurulmuş bir kelimenin uzunluğu $m = n + 1 + n^k$ olur. Nondeterministik bir makine biçimi kontrol eder ve $A$ için olan makineyi $x$ üzerinde çalıştırır; bu en çok $c \, 2^{n^k} \leq c \, 2^m$ adım alır. Dolayısıyla $A' \in \mathrm{NE} = \mathrm{E}$ olur. $A$'ya karar vermek için $x \, 0 \, 1^{n^k}$ yazın ve $A'$ için olan makineyi $2^{O(n + 1 + n^k)}$ zamanda çalıştırın. Dolayısıyla $A \in \mathrm{EXP}$ olur.

Öbür yönde, $\mathrm{EXP} = \mathrm{NEXP}$ ve $A \in \mathrm{NE}$ olsun. O zaman, örneğin $2^{n^5}$ zamanda, $A \in \mathrm{EXP}$ olur. $2^{O(n)}$ sınırına ulaşmak için kelimeleri kısaltmak gerekirdi, dolgu ise onları yalnızca uzatır.
:::

::: solution exr:npcr-tally-converse
$U_A \in \mathrm{NP}$ olsun. $x$ üzerinde, $1^{m(x)}$'i $2^{O(|x|)}$ adımda yazın ve $U_A$ için olan nondeterministik makineyi çalıştırın. Bu, $m(x) < 2^{|x| + 1}$ sayısına göre polinom zaman alır, bu da $2^{O(|x|)}$'tir. Dolayısıyla $A \in \mathrm{NE}$ olur.

$A \in \mathrm{E}$ olsun. $0$ içeren bir kelimede ya da boş kelimede hayır yanıtını verin. $m \geq 1$ olan $1^m$ üzerinde, $\operatorname{bin}(m) = 1x$'i bulmak için sayın ve $x \in A$ olup olmadığına karar verin. Bu $2^{O(|x|)}$ adım alır ve $2^{|x|} \leq m$ olduğundan $m$'ye göre polinomdur. Dolayısıyla $U_A \in \mathrm{P}$ olur.
:::

::: solution exr:npcr-graph-padding
Her iki maddede $y$'yi, $y$'nin her harfi iki kez yazılıp ardına $01$ eklenerek elde edilen $y'$ kelimesiyle kodlarız. $y'$'nün son harfini başa koyarız, böylece son köşeden başlayan bir kod çözücü $y'$'yü başından okur. İki harf eşit olduğu sürece harfleri çift çift okur ve $01$ çifti nerede duracağını söyler. Köşeler biterse de durur.

(a) $x$, $(G, k)$'nin kodu olsun. Birbirleriyle ve $G$'nin bütün köşeleriyle birleştirilmiş üç köşe ekleyin. Sonra $y'$'nün her harfi için bir köşe çifti ekleyin; aralarında $1$ için bir ayrıt olsun, $0$ için ayrıt olmasın. Yeni sayı $k + 3$'tür. $G$'nin $k$ köşeli bir kliği varsa, bu klik üç köşeyle birlikte $k + 3$ köşeli bir klik verir. Tersine, $K$, $k + 3 \geq 3$ köşeli bir klik olsun. Bir çiftin bir köşesinin en çok bir komşusu vardır, dolayısıyla $K$ böyle bir köşe içermez. Üç yeni köşeyi silersek $G$'nin en az $k$ köşesi kalır. Kod çözücü son iki köşeye, onlardan önceki ikisine ve böylece devam ederek bakar. Kod olmayan bir kelimenin yerine, $k = 2$ ile, $|x| + 2$ köşeli ve ayrıtsız çizge konur. Yeni çizgenin matrisinin $|x| + |y|$'den fazla elemanı vardır, çünkü $4|y| + 7$ köşe eklenir.

(b) $y'$'nün her harfi için köşelerden oluşan bir $a, b, c$ üçlüsü kullanın; $ab$ ve $bc$ ayrıtları olsun, $ac$ ayrıtı ise yalnızca $1$ harfi için olsun. $v$'yi ilk üçlünün $a$ köşesiyle, her üçlünün $c$ köşesini de bir sonrakinin $a$ köşesiyle birleştirin. $G$'nin bir Hamilton yolu varsa, son köşesinden $u$'ya, $v$'ye ve zincir boyunca devam edin. Tersine, yeni çizgenin bir Hamilton yolu olsun. $uv$ ayrıtı olmadan çizge iki parçaya ayrılır; birinde $G$ ve $u$, öbüründe $v$ ve zincir vardır. Dolayısıyla yol, $uv$ ayrıtını yalnız bir kez kullanır. Ondan önceki ya da sonraki kısım, $G$'nin bütün köşelerinden ve $u$'dan geçen ve ucunda $u$ bulunan bir yoldur. $G$'nin bir Hamilton yolunu elde etmek için $u$'yu silin. Kod olmayan bir kelimenin yerine $|x| + 2$ köşeli, ayrıtsız bir çizge konur. Problem NP-tam olduğundan (@exr:ckl-ham-path) $\mathrm{SAT}$'a polinom zamanda izomorftur.
:::

::: solution exr:npcr-finite
$F$ sonlu ve NP-zor olsun. O zaman $\mathrm{SAT} \le_p F$ olur. $F$ için bir tablosu olan bir makine $F$'ye polinom zamanda karar verir, dolayısıyla $\mathrm{SAT} \in \mathrm{P}$ ve $\mathrm{P} = \mathrm{NP}$ olur, bu bir çelişkidir. Tümleyeni sonlu olan bir küme de, tümleyen için bir tabloyla, $\mathrm{P}$'dedir. Dolayısıyla o da NP-zor değildir.
:::

::: solution exr:npcr-tfnp-hard
$\mathrm{NP} = \mathrm{coNP}$ ise $\mathrm{SAT}$'ın tümleyeni $\mathrm{NP}$'dedir. Dolayısıyla polinom uzunlukta sertifikaları olan bir $V$ doğrulayıcısı vardır. $R$, $x$'in bir formülün kodu olduğu ve $a$'nın bu formülü sağladığı $(x, 1a)$ ikililerini ve $V$'nin $z$'yi $x \notin \mathrm{SAT}$ için bir sertifika olarak kabul ettiği $(x, 0z)$ ikililerini içersin. Bu bağıntıya polinom zamanda karar verilebilir. Her $x$ için iki tür $y$'den biri vardır, çünkü $x$ ya $\mathrm{SAT}$'tadır ya da değildir. Dolayısıyla $R$, $\mathrm{TFNP}$'dedir.

Bir makine $\mathrm{SAT}$'a bir soruyla karar verir: $s(x)$'i sorar ve ancak ve ancak ilk harf $1$ ise evet der. Dolayısıyla $R$ NP-zordur.
:::

::: solution exr:npcr-sparse-conp
$\mathrm{Left}$'in tümleyeni $\mathrm{coNP}$'dedir, dolayısıyla bir $f$ ile $S$'ye indirgenir. Önceki gibi $B$, olası uzunluklardaki etiketlerden $S$'de olanların sayısı için sınır olsun ve $u$'nun etiketi, sağ ucunun etiketi olsun. $\varphi$ sağlanabilir olsun. O zaman ancak ve ancak $a$'nın etiketi $S$'de ise $a < a^*$ olur.

Her turda bütün kelimeleri bölün. Sonra etiketleri eşit olan kelimelerden en soldakini tutun ve $B + 1$'den fazla kelime kalırsa yalnızca en soldaki $B + 1$ tanesini tutun. $u^*$'ın kaldığını gösterelim. Sağ ucu en az $a^*$'dır, dolayısıyla etiketi $S$'de değildir. Bir $u' < u^*$ kelimesinin sağ ucu $a^*$'dan küçüktür, dolayısıyla etiketi $S$'dedir. Demek ki $u'$ ile $u^*$'ın etiketleri farklıdır ve $u^*$ eşit olduğu için silinmez. Bundan sonra listedeki $u' < u^*$ kelimelerinin $S$'de farklı etiketleri vardır, dolayısıyla bunlardan en çok $B$ tane vardır. Demek ki $u^*$, en soldaki $B + 1$ kelimeden biridir.

Listelerde bir bölmeden sonra en çok $2(B + 1)$ kelime vardır ve sonunda en çok $B + 1$ atama test edilir. $\varphi$ sağlanabilir değilse hiçbir test başarılı olmaz. Dolayısıyla $\mathrm{SAT} \in \mathrm{P}$ olur.
:::

::: solution exr:npcr-slow-growth
(a) $n^{h(n)} = 2^{h(n) \log n} \geq 2^n$ olur. Bir $w$ kelimesi verildiğinde, $n = |\varphi|$ olmak üzere $\varphi$'yi ve birlerin sayısı $e$'yi bulun, $h(n)$'yi hesaplayın ve $e = n^{h(n)}$ olduğunu kontrol edin; burada çarpma, sonuç $e$'yi aştığında durur. Bu doğruysa $|w| > 2^n$ olur ve en çok $2^n$ atama vardır. Dolayısıyla hepsini $|w|$'ye göre polinom zamanda test edebiliriz. $n = 1$ için bir tablo kullanın.

(b) Durum 1 bunu kullanır. $S \in \mathrm{P}$ ise $H$ bir noktadan sonra sabittir ve dolayısıyla $\varphi$'yi doldurulmuş kelimeye götüren dönüşüm polinom zaman alır. $h(n) = \lceil \log \log n \rceil$ ile doldurulmuş kelimenin yaklaşık $n^{\log \log n}$ harfi vardır. $S_h \in \mathrm{P}$ ise yalnızca $\mathrm{SAT}$'a $n^{O(\log \log n)}$ zamanda karar verilebileceğini elde ederiz. Bu, $\mathrm{P} \neq \mathrm{NP}$ ile çelişmez, dolayısıyla $S_h \notin \mathrm{P}$ olduğunu gösteremeyiz. Durum 2, $h$ için de işler, çünkü $h$ sonsuza gider.

(c) Birincisi, en çok $n$ harfli $2^{n+1} - 1$ kelime vardır ve bunların birçoğu için, uzunluğu neredeyse $n$ olan bir formülün sağlanabilir olup olmadığına karar vermek gerekir. Dolayısıyla bu $H$'yi $n$'ye göre polinom zamanda hesaplamanın bir yolunu görmüyoruz ve $S \in \mathrm{NP}$ olduğunu bilmiyoruz. İkincisi, $P_1, P_2, \dots$ makinelerinin farklı polinom zaman sınırları vardır ve hiçbir polinom hepsini birden sınırlamaz. Dolayısıyla $i \leq H(n)$ olan her $P_i$'nin $n$ uzunluğundaki bir kelime üzerinde bir kez çalıştırılması bile fazla uzun sürebilir. $\Pi$ süreci her iki sorundan da kaçınır, çünkü nerede olursa olsun $n$ adımdan sonra durdurulur.
:::

::: solution exr:npcr-incomparable
$f_1, f_2, \dots$, polinom zamanda hesaplanabilen bütün fonksiyonların bir listesi olsun; bu fonksiyonlar @prop:tihi-clocked-list içindeki gibi saatli, ama çıktısı olan makinelerle verilsin. Aşamaları $k = 1, 2, \dots$ olan bir $R$ süreci kurarız ve $\sigma(n)$, sürecin $n$ adımdan sonraki aşaması olsun. Şöyle tanımlayalım:
$$ A = \{ x \in \mathrm{SAT} : \sigma(|x|) \text{ tek} \}, \qquad B = \{ x \in \mathrm{SAT} : \sigma(|x|) \text{ çift} \} . $$

*Süreç.* $k = 2i - 1$ aşaması $r$ adımdan sonra başlasın. $R$, $|x| \geq r$ olan $x$ kelimelerini sırayla gözden geçirir. Her biri için $f_i(x)$'i hesaplar ve $x \in A$ ile $f_i(x) \in B$ önermelerinden yalnız birinin doğru olup olmadığını test eder. Öyleyse aşama biter. $k = 2i$ aşamasında, $A$ ile $B$'nin yerlerini değiştirerek aynısını yapar. Bir $w$ kelimesi için böyle bir soruya karar vermek üzere sürece $\sigma(|w|)$ gerekir. Süreç $w$'yi daha önce yazmıştır ve bu $|w|$ adım alır, dolayısıyla $\sigma(|w|)$ kendi geçmişiyle verilir. Demek ki $\sigma$ iyi tanımlıdır ve $\sigma(n)$, @lem:npcr-ladner-h içindeki gibi, $1^n$'den polinom zamanda hesaplanır. Dolayısıyla $A, B \in \mathrm{NP}$ olur.

*Her aşama biter.* $k = 2i - 1$ aşamasının $r$ adımdan sonra başladığını ve hiç bitmediğini varsayalım. O zaman bütün $n \geq r$ için $\sigma(n) = k$ olur. Dolayısıyla $B$ yalnızca $r$'den az harfli kelimeler içerir ve sonludur. $|x| \geq r$ için, ancak ve ancak $x \in \mathrm{SAT}$ ise $x \in A$ olur. Hiçbir fark bulunmadığından, $|x| \geq r$ olan bütün $x$'ler için, ancak ve ancak $f_i(x) \in B$ ise $x \in \mathrm{SAT}$ olur. Bu, $\mathrm{SAT}$'a polinom zamanda karar verilmesini sağlar, bu bir çelişkidir. Çift $k$ için $A$ ile $B$'nin yerlerini değiştirin.

Dolayısıyla her $i$ için $f_i$ fonksiyonu $A$'dan $B$'ye bir indirgeme değildir, $B$'den $A$'ya bir indirgeme de değildir.

*Ara olma.* $B$ kümesi boş değildir, çünkü boş küme, bütün kelimelerin kümesi olmayan $A$'ya indirgenir. $B$, bütün kelimelerin kümesi de değildir. Dolayısıyla $A \in \mathrm{P}$ ise $A \le_p B$ olur, bu bir çelişkidir. $A$ NP-tam ise $B \le_p A$ olur, bu bir çelişkidir. $A$ ile $B$'nin yerleri değiştirildiğinde de aynısı geçerlidir.
:::

::: solution exr:npcr-density
$f_1, f_2, \dots$, @exr:npcr-incomparable çözümündeki gibi olsun. Yine bir $R$ sürecimiz vardır ve $\sigma(n)$, sürecin $n$ adımdan sonraki aşamasıdır. Şöyle tanımlayalım:
$$ C = \{ 0x : x \in A \} \cup \{ 1x : x \in B, \ \sigma(|x|) \text{ çift} \} . $$
$k$ aşaması $r$ adımdan sonra başlasın.

- $k = 2i$ ise $R$, $|x| \geq r$ olan ve $x \in B$ ile $f_i(1x) \in A$ önermelerinden yalnız birini doğru yapan bir $x$ kelimesi arar.
- $k = 2i - 1$ ise $R$, $x \in B$ ile $f_i(x) \in C$ önermelerinden yalnız birini doğru yapan bir $x$ kelimesi arar.

$A$'ya ve $B$'ye karar vermek için süreç, bu kümeler için sabit makineler kullanır ve bunların bütün adımları sayılır. Önceki gibi $\sigma$ iyi tanımlıdır ve $1^n$'den polinom zamanda hesaplanır.

*Her aşama biter.* $k = 2i$ aşamasının hiç bitmediğini varsayalım. O zaman $|x| \geq r$ olan bütün $x$'ler için, ancak ve ancak $f_i(1x) \in A$ ise $x \in B$ olur. Sonlu sayıdaki diğer $x$'ler için $A$'daki sabit bir kelimeyi ya da dışındaki sabit bir kelimeyi kullanın. Bu, $B$'den $A$'ya bir indirgemedir, bu bir çelişkidir. $k = 2i - 1$ aşamasının hiç bitmediğini varsayalım. O zaman $f_i$, $B$'yi $C$'ye indirger. Ama bütün $n \geq r$ için $\sigma(n)$ tektir, dolayısıyla $C$ ile $\{ 0x : x \in A \}$ yalnızca sonlu sayıda kelimede farklıdır. Dolayısıyla $C \le_p A$ ve $B \le_p A$ olur, bu bir çelişkidir.

*Sonuç.* $k = 2i$ aşamasında süreç bir $x$ bulur. Onu bulduğunda $|x|$'ten fazla adım atmıştır ve hâlâ $k$ aşamasındadır, dolayısıyla $\sigma(|x|) = k$ çifttir. Demek ki ancak ve ancak $x \in B$ ise $1x \in C$ olur ve $f_i$, $C$'yi $A$'ya indirgemez. $2i - 1$ aşamaları, hiçbir $f_i$'nin $B$'yi $C$'ye indirgemediğini verir.

*İndirgemeler.* $x \mapsto 0x$ ile $A \le_p C$ olur. $C \le_p B$ için $0x$'i $f(x)$'e götürün; burada $f$, $A$'yı $B$'ye indirger. $\sigma(|x|)$ çift ise $1x$'i $x$'e götürün. Diğer bütün kelimeler $B$'nin dışındaki sabit bir kelimeye gider. Böyle bir kelime vardır: bütün kelimelerin kümesi $A$'ya indirgenir, çünkü $A$ boş değildir, ama $B$ indirgenmez.
:::

::: solution exr:npcr-clause-count
$m$ değişken üzerindeki bir koşul $3 \cdot 2^m - 3$ tümce verir. $9$ bitlik $2n + 2$ anlık görüntü vardır.

| Koşul | Değişkenler | Her biri için tümce | Kaç tane |
| --- | --- | --- | --- |
| başlangıç | $4$ | $45$ | $1$ |
| durum | $9 + 4 = 13$ | $24\,573$ | $2n + 1$ |
| çalışma sembolü, yeni hücre | $2$ | $9$ | $n + 2$ |
| çalışma sembolü, eski hücre | $9 + 2 = 11$ | $6141$ | $n$ |
| girdi sembolü, bir harf | $1 + 2 = 3$ | $21$ | $2n$ |
| girdi sembolü, bir boşluk | $2$ | $9$ | $2$ |
| seçim | $9$ | $1533$ | $2n + 2$ |
| bitiş | $9$ | $1533$ | $1$ |
| $x$'in harfleri | | $1$ | $n$ |

Kafalar $1, \dots, n + 1$ ve $2n + 2$ adımlarında yeni bir hücrededir. Sabit terimler $45 + 24\,573 + 18 + 18 + 3066 + 1533 = 29\,253$ eder. $n$'nin çarpanı $49\,146 + 9 + 6141 + 42 + 3066 + 1 = 58\,405$'tir. $n = 3$ için $175\,215 + 29\,253 = 204\,468$ tümce vardır. Programın testi, formülü $n \leq 4$ için kontrol eder.
:::

::: solution exr:npcr-uniform-diagonal
(a) Sınıflardan biri boşsa aşağıdaki aşamaları atlanır. $C_1, C_2, \dots$ ve $C'_1, C'_2, \dots$, $\mathcal{C}_1$ ve $\mathcal{C}_2$ için listeler olsun. Bir $R$ süreci, onun $n$ adımdan sonraki $\sigma(n)$ aşamasını ve şu kümeyi kullanırız:
$$ A = \{ x \in A_1 : \sigma(|x|) \text{ tek} \} \cup \{ x \in A_2 : \sigma(|x|) \text{ çift} \} . $$
$k$ aşaması $r$ adımdan sonra başlasın. $k = 2i - 1$ ise $R$, $|x| \geq r$ olan ve üzerinde $A_1$ ile $C_i$'nin farklı olduğu bir $x$ kelimesi arar. $k = 2i$ ise üzerinde $A_2$ ile $C'_i$'nin farklı olduğu bir kelime arar. $R$; $A_1$, $A_2$ ve iki liste için algoritmalar kullanır. Böyle bir $x$ vardır: aksi hâlde $A_1$, $C_i$'den yalnızca sonlu sayıda kelimede farklıdır, dolayısıyla $A_1 \in \mathcal{C}_1$ olur, bu bir çelişkidir ve aynısı $A_2$ için de geçerlidir. $x$ bulunduğunda $R$ toplamda $|x|$'ten fazla adım atmıştır, dolayısıyla $\sigma(|x|) = k$ olur. Demek ki $k$ tek ise $A$, $x$ üzerinde $A_1$ ile uyuşur ve $A \neq C_i$ olur. Aynı şekilde bütün $i$'ler için $A \neq C'_i$ olur.

$A_1 \in \mathrm{P}$ olsun, $b_1 \in A_2$ ve $b_0 \notin A_2$ olsun. $\sigma(|x|)$ çift ise $x$'i $x$'e götürün. $\sigma(|x|)$ tek ise $x$'i, $x \in A_1$ ise $b_1$'e, değilse $b_0$'a götürün. Bu polinom zaman alır, çünkü $\sigma(n)$, $1^n$'den polinom zamanda hesaplanır. Dolayısıyla $A \le_p A_2$ olur.

(b) $\mathrm{P}$ için, @prop:tihi-clocked-list içindeki $P_1, P_2, \dots$ makinelerinin karar verdiği kümeleri alın. NP-tam kümeler için $L_1, L_2, \dots$, polinom saatli nondeterministik makinelerin kümeleri olsun; bunlar $\mathrm{NP}$'deki bütün kümelerdir. $f_1, f_2, \dots$ de polinom zamanda hesaplanan fonksiyonlar olsun. Her $(i, k)$ ikilisi için bir $C_{i,k}$ kümesini şöyle tanımlayın. $x$ üzerinde, $|z| < |x|$ olan bütün $z$ kelimeleri için, $z \in \mathrm{SAT}$ önermesinin ancak ve ancak $f_k(z) \in L_i$ ise geçerli olup olmadığını test edin. Bütün testler başarılıysa, ancak ve ancak $x \in L_i$ ise $x \in C_{i,k}$ olur. Bir test başarısızsa, ancak ve ancak $x \in \mathrm{SAT}$ ise $x \in C_{i,k}$ olur.

$f_k$, $\mathrm{SAT}$'ı $L_i$'ye indirgiyorsa $C_{i,k} = L_i$ NP-tamdır ve her NP-tam küme bu şekilde ortaya çıkar. İndirgemiyorsa bütün uzun $x$'ler için bir test başarısız olur ve $C_{i,k}$, $\mathrm{SAT}$'tan yalnızca sonlu sayıda kelimede farklıdır. Böyle bir küme de NP-tamdır: $\mathrm{NP}$'dedir ve özdeşlik fonksiyonunu bu sonlu sayıda kelimede değiştirirsek $\mathrm{SAT}$'tan bir indirgeme elde ederiz.

(c) $\mathrm{P} \neq \mathrm{NP}$ olsun. $A_1$ boş küme ve $\mathcal{C}_1$ NP-tam kümelerin sınıfı olsun. Boş küme dışında hiçbir küme $A_1$'e indirgenmez, dolayısıyla $A_1 \notin \mathcal{C}_1$ olur. $A_2 = \mathrm{SAT}$ ve $\mathcal{C}_2 = \mathrm{P}$ olsun. $\mathrm{P}$ sınıfı sonlu değişiklikler altında kapalıdır. $\mathcal{C}_1$ de öyledir: $C$ NP-tam olsun ve $C'$, $C$'den sonlu sayıda kelimede farklı olsun. @exr:npcr-finite gereğince hem $C$ hem de tümleyeni sonsuzdur, dolayısıyla $C'$ bir $b_1$ kelimesi içerir ve bir $b_0$ kelimesini içermez. $\mathrm{SAT}$'tan $C$'ye bir indirgemede, üzerinde $C$ ile $C'$'nün farklı olduğu her değerin yerine $b_1$ ya da $b_0$ koyun. Şimdi (a), ne NP-tam olan ne de $\mathrm{P}$'de bulunan bir $A \le_p \mathrm{SAT}$ kümesi verir. $A \le_p \mathrm{SAT}$ olduğundan bu küme $\mathrm{NP}$'dedir.
:::

::: solution exr:npcr-compute-pruning
Paketin `TestCompute` testi, her satırda $50$ formül için şu sayıları verir.

| $m$ | $B$ | Ortalama | Maksimum | $2Bm$ | Ağacın düğümleri |
| --- | --- | --- | --- | --- | --- |
| $8$ | $4$ | $50.9$ | $54$ | $64$ | $510$ |
| $8$ | $8$ | $84.9$ | $94$ | $128$ | $510$ |
| $12$ | $4$ | $83.1$ | $86$ | $96$ | $8190$ |
| $12$ | $8$ | $149.2$ | $158$ | $192$ | $8190$ |
| $16$ | $4$ | $115.4$ | $118$ | $128$ | $131\,070$ |
| $16$ | $8$ | $210.7$ | $220$ | $256$ | $131\,070$ |

Sayılar $2^m$ gibi değil, $m$ gibi büyür. $2Bm$'nin biraz altında kalırlar. İlk turlarda ağaçta $2B$'den az kelime vardır, sonra da bazı kelimelerin etiketleri eşittir, dolayısıyla liste sık sık $B$'den kısadır.
:::

::: solution exr:npcr-lean
`schroeder_bernstein_of_rel` teoremi, $x$ ile $h(x)$'in, bütün $(x, f(x))$ ve $(g(y), y)$ ikilileri için geçerli olan bir bağıntıda bulunduğu birebir örten bir $h$ fonksiyonu verir. İstediğimiz iki şeyi birden söyleyen bağıntıyı alırız.

```lean
import Mathlib.SetTheory.Cardinal.SchroederBernstein

open Function in
theorem same_set {A B : Set (List Bool)} {f g : List Bool → List Bool}
    (hf : Injective f) (hg : Injective g)
    (hA : ∀ x, x ∈ A ↔ f x ∈ B) (hB : ∀ y, y ∈ B ↔ g y ∈ A)
    (hlen : ∀ y, y.length < (g y).length) :
    ∃ h : List Bool → List Bool, Bijective h ∧ (∀ x, x ∈ A ↔ h x ∈ B) ∧
      ∀ x, (h x).length ≤ max (f x).length x.length := by
  obtain ⟨h, hb, hR⟩ := Embedding.schroeder_bernstein_of_rel hf hg
    (fun x y => (x ∈ A ↔ y ∈ B) ∧ y.length ≤ max (f x).length x.length)
    (fun x => ⟨hA x, le_max_left _ _⟩)
    (fun y => ⟨(hB y).symm, (hlen y).le.trans (le_max_right _ _)⟩)
  exact ⟨h, hb, fun x => (hR x).1, fun x => (hR x).2⟩
```

Teorem, $h$ ve $h^{-1}$'in polinom zamanda hesaplanabildiğini söylemez. Bunun için $f$ ile $g$'nin terslerinin polinom zamanda hesaplanabilmesi ve zincirlerin kısa olması gerekir.
:::
