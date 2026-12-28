---
title: Çözümler
source: content/D14-computational-complexity/09-barriers/solutions.md
source_hash: "de0179d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:barr-opening
1. İspat her $A$ için $\mathrm{P}^A \neq \mathrm{PSPACE}^A$ olduğunu gösterirdi. Ama $\mathrm{P}^{\mathrm{TQBF}} = \mathrm{PSPACE}^{\mathrm{TQBF}}$ olur, çünkü her iki sınıf da $\mathrm{PSPACE}$'e eşittir (@exr:barr-np-pspace).
2. $2$-CNF biçimindeki bir formül, literaller arasında bir gerektirmeler çizgesi verir ve polinom zamanda bir makine sağlanabilirliğe bu çizgeden karar verir. Algoritma formülü okur. Argüman yalnızca atamalardan ve onların değerlerinden söz eder, dolayısıyla bunu gözden kaçırır.
3. Hayır. Zaman hiyerarşisi teoreminin ispatı görelileşir, dolayısıyla her $A$ için $\mathrm{P}^A \neq \mathrm{EXP}^A$ olur. Engel yalnızca en az bir kâhinle geçersiz kalan önermelerden söz eder.
:::

::: answer chk:barr-relativizing
1. Boş olamaz: boş küme $\mathrm{P}$ içindedir ve her kelimeyi sağlanabilir olmayan aynı formüle gönderen bir indirgeme $\emptyset \leq_p \mathrm{SAT}$ olduğunu gösterir. Karar verilebilir olabilir: $\mathrm{PSPACE}$ dışındaki her karar verilebilir küme işe yarar, çünkü $\mathrm{SAT}$ ve $\mathrm{TQBF}$, $\mathrm{PSPACE}$ içindedir. Böyle kümeler alan hiyerarşisi teoremi gereğince vardır.
2. Savitch teoreminin ispatı konfigürasyonlardan geçer ve soru şeridi bir konfigürasyonun bir parçasıdır. Hücreleri sayılmasaydı $O(\log n)$ çalışma hücresi olan bir makine $n^5$ uzunluğunda ya da daha uzun bir soru yazabilirdi. O zaman $2^{O(\log n)}$'den çok daha fazla konfigürasyon olurdu ve bir orta nokta simülasyonun alanına sığmazdı.
3. Evet. Deterministik bir makine $p(n)$ uzunluğundaki bütün seçim kelimelerinden art arda geçer ve her yolun sorularını kendisi sorar. Bu, herhangi bir kâhinle $2^{O(p(n))}$ zaman alır.
:::

::: answer chk:barr-random-oracle
1. $n = 1$ için $N = 2$'dir, dolayısıyla $\Pr[Z_1] = (\frac12)^2 = \frac14$ olur. $n = 2$ için $N = 4$'tür, dolayısıyla $\Pr[Z_2] = (\frac34)^4 = \frac{81}{256}$ olur.
2. İkililerin sayımı, $x$'in $B = A \cup W_x$ içindeki tek tanık olmasını, dolayısıyla $B$'nin $x$'i belirlemesini kullanır. $A$'nın zaten beş tanığı varsa $B$'nin altı tanığı vardır ve altıya kadar ikili aynı $B$'yi verebilir. O zaman $B$, $\Pr[A = B]$'den büyük bir olasılıkla ortaya çıkabilir ve lemma geçersiz kalır.
3. Bir uzunluk yalnızca en az $\frac18$ olasılıkla bir hata verir ve bir makine $\frac78$ olasılıkla doğru cevap verebilir. Birçok uzunluk her $r$ için $(\frac78)^r$ sınırını verir ve yalnızca bu $0$'a yaklaşır.
:::

::: answer chk:barr-natural
1. Yapıcıdır: parite tablosunu $O(2^n)$ zamanda hesaplayın ve karşılaştırın. Büyük değildir: $\mathcal{P}_n$'nin bir fonksiyonu vardır ve her $c$ ve büyük $n$ için $1 < 2^{-cn} \cdot 2^{2^n}$ olur.
2. Burada $d = 1$'dir. Bir fonksiyon, en az bir kelimede $1$ değerini alıyorsa ve değeri $1$ olan iki komşu kelime yoksa $\mathcal{D}_2$ içindedir. Bunlar tam olarak bir kelimede $1$ değerini alan dört fonksiyon ile $x_1 \oplus x_2$ ve onun değillemesidir. Demek ki $\mathcal{D}_2$'nin $6$ fonksiyonu vardır.
3. Büyüktür: $N = 2^n$ ile böyle $\binom{N}{N/2} \geq 2^N/(N + 1)$ fonksiyon vardır ve $N + 1 \leq 2^{2n}$ olur. Yararlı değildir: $x_1$ fonksiyonu bütün kelimelerin yarısında $1$ değerini alır ve büyüklüğü $0$'dır.
:::

::: answer chk:barr-razborov-rudich
1. Test, $g \in \mathcal{P}_m$ olup olmadığına $g$'nin bütün tablosundan karar vermelidir. $m = k$ ile bu, $2^{O(k)}$ büyüklüğünde bir devre gerektirir, ama bir testin en çok $2^{k^\varepsilon}$ kapısı olabilir. Demek ki “$C$ izin verilen bir testtir” adımı geçersiz kalır.
2. Ailenin fonksiyonlarının kesmeden sonraki büyüklüğü $k^b \leq m^{2b/\varepsilon}$'dir. $2b/\varepsilon$ üssü aileye bağlıdır ve aile $\mathrm{P/poly}$ içindeki herhangi bir aile olabilir. Demek ki ispat, Koşul 3'e önceden bilmediği bir üs için ihtiyaç duyar.
3. $m = \lceil (10^8)^{1/4} \rceil = 100$'dür. Demek ki $2^m = 2^{100}$ ve $2^{k^\varepsilon} = 2^{10^4}$ olur; ikincisi çok daha büyüktür.
:::

::: answer chk:barr-mcsp
1. $0110$ tablosu $x_1 \oplus x_2$'ye aittir. Bu fonksiyon sabit değildir ve bir değişken değildir, dolayısıyla büyüklüğü $0$ değildir ve bir $\oplus$ kapısı onu hesaplar. Demek ki $\langle 0110, 0 \rangle \notin \mathrm{MCSP}$ ve $\langle 0110, 1 \rangle \in \mathrm{MCSP}$ olur.
2. Uzunluğu $8$ olan bir tablo üç değişkenli bir fonksiyona aittir. Böyle bir fonksiyonun en büyük büyüklüğü $4$'tür (@sec:ckts-opening). Demek ki cevap $s \geq 4$'tür.
3. “Büyüklük $n^2$'den büyüktür” özelliği büyüktür, ama $\mathrm{P/poly}$'ye karşı yararlı değildir: büyüklüğü $n^3$ olan fonksiyonlar içerir. Koşul 3, her $k$ için $n^k$'den büyük bir büyüklük ister ve $\lfloor 2^n/(2n) \rfloor$ sınırı büyük $n$ için her $n^k$'den büyüktür. Demek ki ispat $n^2$ ile işlemezdi.
:::

::: answer chk:barr-algebrization
1. Polinom $x_1 + x_2 - x_1 x_2$'dir ve $(3, 3)$'teki değeri $-3 = 2$'dir. İkinci yol: $\delta_{01}$, $\delta_{10}$ ve $\delta_{11}$'in $(3, 3)$'teki toplamı $(-2) \cdot 3 + 3 \cdot (-2) + 9 = -3 = 2$'dir.
2. Tek bir $A$ kümesi vardır ve $w$, $A$'ya girer. Bütün cisimler üzerindeki polinomlar bu tek kümeyi genişletmelidir, dolayısıyla aynı kelime bütün cisimler üzerindeki sorulardan gizlenmelidir.
3. $\delta_w$ polinomunun, $P_i$'nin sorduğu noktalarda $0$ olması gerekmez. Örneğin $\mathbb{F}_5$ üzerinde $\delta_{01}(3, 3) = (1 - 3) \cdot 3 = 4$'tür. O zaman yeni genişletme daha önceki bir sorunun cevabını değiştirirdi ve $P_i$'nin çalışması değişirdi.
:::

::: answer chk:barr-ways-around
1. Hayır. $B$ kâhiniyle $\mathrm{P} \neq \mathrm{NP}$ sonucu doğru kalır, dolayısıyla hiçbir satırın geçersiz kalması gerekmez ve test hiçbir şey bulmaz.
2. Özellik büyük değildir, çünkü $2^{-2^{n/2}}$, $2^{-cn}$'den çok daha küçüktür. Demek ki ispat, doğal ispatlar engelinden kaçınır.
3. Test, $\mathrm{P} \neq \mathrm{NP}$'nin yanlış olduğu bir kâhin gerektirir. Rastgele bir kâhinle $\mathrm{P}^A \neq \mathrm{NP}^A$ doğru kalır (@thm:barr-random-oracle).
:::

::: answer chk:barr-link-prf
1. @def:barr-family, değerleri $0$ ve $1$ olan fonksiyonlardan söz eder. $k$ bitin hepsiyle değerler kelimeler olurdu ve test $f_y$'yi, değerleri kelimeler olan rastgele bir fonksiyonla karşılaştırırdı. Bir bit için bir test, $k$ bit için öbür bitleri yok sayan bir testtir, dolayısıyla ilk bit, ispatlaması daha kolay olan biçimdir.
2. Avantaj, rastgele kelimeler üzerinden ortalamadır. Demek ki kelimelerin sabit bir seçimi en az ortalamayı verir. Bir devre düzgün değildir ve bu kelimeleri, kapı olarak hiçbir maliyeti olmadan sabitler olarak içerebilir.
:::

## Çözümler

::: solution exr:barr-nl-conl
$L \in \mathrm{NL}^A$ olsun ve ona $A$ kâhinli bir $N$ makinesi $O(\log n)$ alanda karar versin. $N$'nin bir konfigürasyonu durumdan, kafaların yerlerinden, çalışma şeridinden ve soru şeridinden oluşur. Uğranan bütün hücreler alana sayılır, dolayısıyla bir konfigürasyonun $O(\log n)$ biti vardır ve konfigürasyonların sayısı polinomdur.

@thm:spcx-immerman-szelepcsenyi ispatı, $i$ adımda ulaşılabilen konfigürasyonları sayar. $N$'yi yalnızca bir satırda kullanır: “$c'$'nün $c$'den bir adımda çıkıp çıkmadığını test edin”. $c$ soru durumundaysa sonraki durum, $c$'nin soru şeridindeki kelime için verilen cevaba bağlıdır. Sayan makine bu kelimeyi kendi soru şeridine yazar ve $A$'ya sorar. Bu $O(\log n)$ hücre alır. Bütün öbür satırlar sayaçlarla ve konfigürasyonlarla ilgilidir ve değişmez. Demek ki $\overline{L} \in \mathrm{NL}^A$ ve $\mathrm{NL}^A = \mathrm{coNL}^A$ olur.

Soru şeridi alana sayılmalıdır, çünkü sayaçların ve saklanan konfigürasyonların $O(\log n)$ biti olması, ancak bir konfigürasyonun $O(\log n)$ biti varsa doğrudur. Uzun bir soru şeridiyle, böyle sayaçlarla sayılamayacak kadar çok konfigürasyon olurdu.
:::

::: solution exr:barr-p-poly
$P$, $L$'ye $A$ kâhiniyle, $t(n)$ bir polinom olmak üzere, $t(n)$ zamanda karar versin. @thm:ckts-from-machines içindeki devrenin her adım için bir düğüm satırı vardır ve devre, $i + 1$ satırını $i$ satırından hesaplar. Soru şeridi her satıra, sembolleri $0$, $1$ ve boş olan $t(n)$ hücre ekler ve şeritteki kelime, ilk boş hücreden önceki parçadır.

Her $i$ adımına, her $m \leq t(n)$ uzunluğu için bir tane olmak üzere, $A$ için $t(n)$ kapı koyun. $m$ için olan kapı soru şeridinin ilk $m$ hücresini okur. Küçük bir devre, $m$ hücresinin boş olmadığını ve $m + 1$ hücresinin boş olduğunu test eder ve bu $m$ için olan kapının cevabını seçer. Durum soru durumuysa bu cevap kullanılır. $A$ için kapılar en çok $t(n) \cdot t(n) \cdot (t(n) + 1)$ kapı olarak sayılır ve gerisi @thm:ckts-from-machines içindeki gibidir. Demek ki büyüklük polinomdur ve $L \in \mathrm{P/poly}^A$ olur.
:::

::: solution exr:barr-count-tables
(a) Bir tablonun her birinde $2$ değer bulunabilen $2^n$ yeri vardır, dolayısıyla $2^{2^n}$ tablo vardır.

(b) İki değişkenli $16$ fonksiyon vardır. En çok bir değişkene bağlı olan fonksiyonlar iki sabit, $x_1$, $\neg x_1$, $x_2$ ve $\neg x_2$'dir. Demek ki $16 - 6 = 10$ fonksiyon her iki değişkene de bağlıdır.

(c) En az $2^{-cn} \cdot 2^{2^n} = 2^{-10} \cdot 2^{1024} = 2^{1014}$ fonksiyon.
:::

::: solution exr:barr-and
(a) @eq:barr-multilinear gereğince genişletme $\delta_{11} = x_1 x_2$'dir. $(3, 3)$'teki değer $\mathbb{F}_5$ içinde $9 = 4$'tür.

(b) $x_1 (1 - x_1)$ polinomu $x_1 = 0$'da ve $x_1 = 1$'de $0$'dır. Demek ki $x_1 x_2 + x_1 (1 - x_1)$ de $f$'yi genişletir ve $x_1$'e göre derecesi $2$'dir. $(3, 3)$'teki değeri $4 + 3 \cdot (-2) = -2 = 3$'tür. Bu $4$ değildir, dolayısıyla derecesi $2$ olan genişletme tek değildir.
:::

::: solution exr:barr-bpp
(a) @sec:barr-random-oracle kısmındaki gibi, her $A$ için $\mathrm{BPP}^A$'yı kapsayan, saatli olasılıksal kâhinli makinelerin bir $M_1, M_2, \dots$ listesi vardır. Olasılığı $0$ olan olayların sayılabilir bir birleşiminin olasılığı $0$'dır. Demek ki bir $M = M_i$'yi sabitlemek ve şunu göstermek yeterlidir: $1$ olasılıkla, $A$ kâhinli $M$'nin hatası bütün girdilerde en çok $\frac13$ ise kümesi $\mathrm{P}^A$ içindedir.

@thm:bppr-amplification gereğince, zaman sınırı bir $q(n)$ polinomu olan ve $M$'nin $O(n)$ çalıştırmasının çoğunluğunu alan bir $M'$ makinesi vardır. $M$'nin $x$ üzerindeki hatası en çok $\frac13$ ise $M'$'nün $x$ üzerindeki hatası en çok $4^{-n}$'dir. $D$, $|x| = n$ olan $x$ üzerinde şunu yapan deterministik makine olsun. $j < q(n)$ için $u_{x, j} = x \, b_j \, 1^{q(n) + 1 - n - l}$ kelimesini sorar; burada $b_j$, $j$'nin $l = \lceil \log_2 q(n) \rceil + 1$ harfli ikili yazılışıdır. Bu kelimelerin uzunluğu $q(n) + 1$'dir ve hepsi farklıdır. Sonra $D$, cevapları rastgele seçimler olarak kullanarak $M'$'yü çalıştırır.

$x$'i ve $A$'nın, uzunluğu en çok $q(n)$ olan bütün kelimelere verdiği cevapları sabitleyin. O zaman $M'$'nün çalışması yalnızca sabit kelimeler sorar ve rastgele seçimler bağımsızdır ve düzgün dağılır. Demek ki $M$'nin $x$ üzerindeki hatası en çok $\frac13$ ise $D$, $x$ üzerinde en çok $4^{-n}$ olasılıkla yanılır. $F_x$, $M$'nin $x$ üzerindeki hatasının en çok $\frac13$ olması ve $D$'nin $x$ üzerinde yanılması olayı olsun. O zaman $\Pr[F_x] \leq 4^{-n}$ olur ve
$$ \sum_x \Pr[F_x] \leq \sum_{n \geq 0} 2^n 4^{-n} < \infty . $$
@thm:borel-cantelli-first gereğince $1$ olasılıkla yalnızca sonlu sayıda $F_x$ olayı gerçekleşir. Şimdi $M$'nin hatası bütün girdilerde sınırlıysa $D$ yalnızca sonlu sayıda girdide yanılır. Bu girdileri ve cevaplarını sonlu bir tabloda tutan ve bütün öbürlerinde $D$'yi çalıştıran bir makine $M$'nin kümesine karar verir. Demek ki bu küme $\mathrm{P}^A$ içindedir.

(b) $1$ olasılıkla $\mathrm{P}^A \neq \mathrm{NP}^A$ olur (@thm:barr-random-oracle) ve (a) gereğince $1$ olasılıkla $\mathrm{BPP}^A \subseteq \mathrm{P}^A$ olur. İki olayın birlikte olasılığı $1$'dir, dolayısıyla her ikisinde de olan bir $A$ vardır. Bu $A$ için $\mathrm{P}^A = \mathrm{BPP}^A \neq \mathrm{NP}^A$ olur.
:::

::: solution exr:barr-np-pspace
(a) $\mathrm{PSPACE}^A \subseteq \mathrm{PSPACE} \subseteq \mathrm{P}^A \subseteq \mathrm{NP}^A \subseteq \mathrm{PSPACE}^A$ olduğunu gösteririz.

- $\mathrm{PSPACE}^A \subseteq \mathrm{PSPACE}$. $M$, bir $s(n)$ polinomu kadar alan kullansın. Her sorunun uzunluğu en çok $s(n)$'dir, çünkü soru şeridi alana sayılır. Kâhinsiz bir makine $M$'yi çalıştırır ve her $u$ sorusu için, her seferinde aynı hücrelerle, bir $r$ polinomu için $r(|u|)$ alanda $u \in \mathrm{TQBF}$ olup olmadığına karar verir (@thm:spcx-tqbf). Alan $O(s(n) + r(s(n)))$'dir.
- $\mathrm{PSPACE} \subseteq \mathrm{P}^A$. $L \in \mathrm{PSPACE}$ için, $x \in L$ olması ancak ve ancak $f(x) \in \mathrm{TQBF}$ ise doğru olacak şekilde bir $f$ indirgemesi vardır (@thm:spcx-tqbf). Bir makine $f(x)$'i polinom zamanda hesaplar, onu soru şeridine yazar ve sorar.
- $\mathrm{P}^A \subseteq \mathrm{NP}^A$ geçerlidir, çünkü deterministik bir makine nondeterministik bir makinedir.
- $\mathrm{NP}^A \subseteq \mathrm{PSPACE}^A$. Bir makine bütün seçim kelimelerinden geçer ve $\mathrm{NP}^A$'nın makinesini her biriyle, aynı hücreleri kullanarak çalıştırır. Sorularının uzunluğu polinomdur.

(b) (a) gereğince $\mathrm{NP}^A = \mathrm{P}^A$ olur. $\mathrm{P}^A$ sınıfı tümleyen alma altında kapalıdır: kabul eden ve reddeden durumların yerlerini değiştirin. Demek ki $\mathrm{coNP}^A = \mathrm{P}^A = \mathrm{NP}^A$ olur. $\Sigma_k^{p, A}$ için: içindeki bir küme şu biçimdedir: $x \in L$ olması, ancak ve ancak $\exists y_1 \forall y_2 \dots Q y_k \; R(x, y_1, \dots, y_k)$ ise doğrudur; burada $y_j$ kelimelerinin uzunluğu polinomdur ve $R \in \mathrm{P}^A$ olur. Polinom alanda bir makine, derinliği $k$ olan bir özyinelemeyle $y_1, \dots, y_k$'nin bütün değerlerinden geçer ve $R$'ye (a)'daki gibi polinom alanda karar verir. Demek ki $\Sigma_k^{p, A} \subseteq \mathrm{PSPACE} = \mathrm{P}^A$ olur; $\mathrm{P}^A \subseteq \Sigma_k^{p, A}$ ise açıktır.

(c) İlk adımda, yani $\mathrm{PSPACE}^A \subseteq \mathrm{PSPACE}$ kapsamasında. Bu kural olmasaydı polinom alanda bir makine $2^{p(n)}$ uzunluğunda bir soru yazabilir ve bu uzunluktaki bir formülün değerini bir adımda alabilirdi. O zaman $r(|u|)$ sınırı $n$'ye göre polinom olmazdı.
:::

::: solution exr:barr-zero-one
Her $w$ kelimesi için $X_w$, $A$'nın $w$'ye verdiği cevap olsun. Bunlar bağımsız hilesiz bitlerdir. $E$, $\mathrm{P}^A = \mathrm{NP}^A$ olayı olsun.

$A$ ve $A'$ yalnızca sonlu sayıda kelimede farklı olsun. $A$ kâhinli bir makine, $A'$ kâhinli bir makineyi simüle edebilir: değişen sonlu sayıda kelimeyi durumlarında tutar ve bütün öbür kelimeleri $A$'ya sorar. Bunun zaman olarak maliyeti yoktur. Demek ki $\mathrm{P}^A = \mathrm{P}^{A'}$ ve $\mathrm{NP}^A = \mathrm{NP}^{A'}$ olur ve $A \in E$ olması ancak ve ancak $A' \in E$ ise doğrudur.

$m$'yi sabitleyin ve $\phi(A)$, uzunluğu $m$'den küçük hiçbir kelimesi olmayan ve öbür bütün kelimelerde $A$'ya eşit olan küme olsun. O zaman $A$ ve $\phi(A)$ sonlu sayıda kelimede farklıdır, dolayısıyla $A \in E$ olması ancak ve ancak $\phi(A) \in E$ ise doğrudur. $\phi$ dönüşümü yalnızca $|w| \geq m$ olan $X_w$ bitlerine bağlıdır. Demek ki $E$, her $m$ için, bu bitlerin σ-cebirindedir. Başka bir deyişle $E$, bağımsız bitler dizisinin bir kuyruk olayıdır ve @thm:indep-kolmogorov-01 gereğince olasılığı $0$ ya da $1$'dir.

Aynı argüman $\mathrm{NP}^A = \mathrm{coNP}^A$ için ve kâhinin sonlu değişiklikleri altında değişmeyen sınıflar hakkındaki her önerme için işler.
:::

::: solution exr:barr-mcsp-np
(a) $g$ kapılı bir devreyi kapılarının bir listesi olarak kodlayın. Her kapı için iki bitin $16$ fonksiyonundan birini $4$ bitle ve $n$ girdinin ve önceki kapıların numaraları olan iki girdisini, her biri $\lceil \log_2 (n + g) \rceil$ bitle verin. $g_0 = \min(s, \lfloor 13 \cdot 2^n / n \rfloor)$ olsun. Her fonksiyonun büyüklüğü en çok $13 \cdot 2^n / n$'dir (@prop:ckts-upper), dolayısıyla ikili, ancak ve ancak en çok $g_0$ kapılı bir devre tabloyu hesaplıyor ise $\mathrm{MCSP}$ içindedir. Sertifikanın $O(g_0 \log (n + g_0)) = O(2^n)$ biti vardır, dolayısıyla uzunluğu $N = 2^n$'ye göre doğrusaldır. Denetleme, devreyi $2^n$ kelimenin her birinde, kapılara erişim için alışılmış polinom maliyeti olan bir makinede $O(g_0)$ adımla hesaplar ve sonucu tabloyla karşılaştırır. Bu $N$'ye göre polinom zaman alır ve girdinin uzunluğu en az $N$'dir.

(b) $C$'nin $c$ kapısı olsun. $s \geq c$ ise cevap evettir. Aksi hâlde $\langle C, s \rangle$, ancak ve ancak şu koşul sağlanıyor ise kümededir:
$$ \exists D \ \forall x \in \{0, 1\}^n : \; D \text{ devresinin kapı sayısı en çok } s \text{ ve } D(x) = C(x) . $$
$D$'nin kodunun $c$'den az kapısı vardır, dolayısıyla uzunluğu girdinin uzunluğuna göre polinomdur. $x$ kelimesinin $n$ harfi vardır. İçteki koşul polinom zamanda denetlenir. Demek ki küme $\Sigma_2^p$ içindedir.
:::

::: solution exr:barr-not-useful
(a) Bir makine tablonun ilk harfini okur, dolayısıyla özellik yapıcıdır. Bütün fonksiyonların tam yarısı için $f(0^n) = 0$'dır, dolayısıyla özellik $c = 1$ ile büyüktür. $0$ sabiti, $0$ büyüklüğüyle, bu özelliği taşır. Demek ki özellik yararlı değildir.

(b) Bir makine tablodaki $1$ harflerini $O(2^n \cdot n)$ zamanda sayar. $0^n$'deki değeri değiştirin: bu, $1$ değerini aldığı kelimelerin sayısı tek sayı olan fonksiyonlarla çift sayı olan fonksiyonlar arasında birebir örten bir eşlemedir. Demek ki bütün fonksiyonların tam yarısı bu özelliği taşır ve özellik $c = 1$ ile büyüktür. $x_1 \wedge \dots \wedge x_n$ fonksiyonu tam olarak bir kelimede $1$ değerini alır ve $n - 1$ kapılı bir devresi vardır. Demek ki özellik $\mathrm{P/poly}$'ye karşı yararlı değildir.

Tümel evetlemelerin tikel evetlemelerine karşı da yararlı değildir: $x_1 \wedge \dots \wedge x_n$, büyüklüğü $1$ olan, bir tümel evetlemenin tikel evetlemesidir.
:::

::: solution exr:barr-not-large
(a) Bir makine paritenin ve onun değillemesinin tablosunu $O(2^n \cdot n)$ zamanda hesaplar ve karşılaştırır. Demek ki $\mathcal{P}$ yapıcıdır. $2$ fonksiyonu vardır ve her $c$ ve büyük $n$ için $2 < 2^{-cn} \cdot 2^{2^n}$ olur, dolayısıyla büyük değildir. @thm:ckts-parity gereğince, bir $\varepsilon > 0$ ve büyük $n$ için, parite için derinliği $d$ olan her devrenin $2^{\varepsilon n^{1/(d-1)}}$'den fazla kapısı vardır. Bu, büyük $n$ için her $n^k$'den büyüktür. Değilleme için bir devre, üstüne bir kapı daha koyarak parite için bir devre verir, dolayısıyla aynı sınır, bir kapı farkıyla, değilleme için de geçerlidir. Demek ki $\mathcal{P}$, derinliği $d$ olan devrelere karşı yararlıdır.

(b) $\pi$ parite olsun ve her $f$ fonksiyonunu $f \oplus \pi$ ile eşleyin. Bu, $\pi \neq 0$ olduğundan sabit noktası olmayan, mertebesi $2$ olan birebir örten bir dönüşümdür. Demek ki fonksiyonlar $f \oplus g = \pi$ olan $\{f, g\}$ ikililerine ayrılır. Hem $f$'nin hem de $g$'nin, derinliği $d$ olan ve en çok $S$ kapılı devreleri olduğunu varsayalım. O zaman
$$ \pi = (f \wedge \neg g) \vee (\neg f \wedge g) $$
fonksiyonunun, derinliği $d + 3$ olan ve en çok $2S + 5$ kapılı bir devresi vardır: iki DEĞİL kapısı, iki VE kapısı ve bir VEYA kapısı. Bu mümkün değildir. Demek ki her ikilide en çok bir fonksiyonun böyle bir devresi vardır ve bütün fonksiyonların en az yarısının böyle bir devresi yoktur.

“Derinliği $d$ olan ve en çok $S$ kapılı bir devresi yoktur” özelliği büyük ve yararlıdır. Ama argüman onun için hızlı bir test vermez. Bütün küçük devrelerden geçen bir test $2^{\Theta(S \log S)}$ zaman alır ve $k \geq 2$ olmak üzere $S = n^k$ için bu $2^{O(n)}$ değildir. Demek ki özelliğin yapıcı olduğu bilinmez ve ispat doğal değildir.
:::

::: solution exr:barr-unique
(a) $n = 0$ için polinom bir sabittir ve boş kelimede $0$'dır. $n \geq 1$ olsun ve $q_0$ ile $q_1$, $x_1, \dots, x_{n-1}$ değişkenlerinde çok doğrusal olmak üzere $q = q_0 + x_n q_1$ yazın. $x_n = 0$ koyun: o zaman $q_0$, $n - 1$ uzunluğundaki bütün kelimelerde $0$'dır, dolayısıyla tümevarımla $q_0 = 0$ olur. $x_n = 1$ koyun: o zaman $q_0 + q_1 = q_1$ bütün bu kelimelerde $0$'dır, dolayısıyla $q_1 = 0$ olur. Demek ki $q = 0$'dır.

(b) $V$ bu polinomların uzayı olsun. Bir tabanı, bütün $e_i \leq 2$ olan $x_1^{e_1} \cdots x_n^{e_n}$ tek terimlileridir, dolayısıyla $\dim V = 3^n$ olur. Kelimelerdeki değerleri alan $V \to \mathbb{F}_p^{2^n}$ dönüşümü doğrusaldır ve örtendir, çünkü @eq:barr-multilinear içindeki çok doğrusal polinomlar bütün değerleri verir. Demek ki çekirdeğinin boyutu $3^n - 2^n$'dir. Verilen bir fonksiyonu genişleten polinomlar çekirdeğin bir yan kümesini oluşturur. Bunlardan $p^{3^n - 2^n}$ tane vardır.
:::

::: solution exr:barr-up
(a) @thm:phie-baker-gill-solovay ispatının her aşaması en çok bir kelime ekler ve bu kelimenin uzunluğu $n_i$'dir. Demek ki $B$'nin her uzunlukta en çok bir kelimesi vardır. $L_B$ için makine $n$ uzunluğunda bir kelime tahmin eder, onu sorar ve $q_{\mathrm{yes}}$'ten sonra kabul eder. Kabul eden yolları $B$ içindeki $n$ uzunluğundaki kelimelere aittir, dolayısıyla en çok bir tane vardır. Böylece $L_B \in \mathrm{UP}^B$ ve $L_B \notin \mathrm{P}^B$ olur.

(b) $1^{10}$ üzerindeki kabul eden yollar, uzunluğu $10$ olan tanıklara aittir. $N = 1024$ ve $q = \frac1N$ olsun. Kelimelerin tanık olması bağımsız olaylardır ve her birinin olasılığı $q$'dur. Hiç tanık olmamasının olasılığı $(1 - q)^N \approx 0.36770$'tir. Tam olarak bir tanık olmasının olasılığı $N q (1 - q)^{N - 1} = (1 - q)^{1023} \approx 0.36806$'dır. Toplam yaklaşık $0.7358$'dir.

(c) $U_n$, uzunluğu $n$ olan en çok bir tanık olması olayı olsun ve $N = 2^n$ olsun. (b)'deki gibi,
$$ \Pr[U_n] = \left(1 - \tfrac1N\right)^N + \left(1 - \tfrac1N\right)^{N - 1} \leq e^{-1} \left(1 + \tfrac{N}{N - 1}\right) \leq \tfrac{7}{3e} < 0.86 $$
eşitsizlikleri, $1 - t \leq e^{-t}$ gereğince, $N \geq 4$ için geçerlidir. $U_n$ olayları uzunluğu $2n$ olan kelimelere bağlıdır, dolayısıyla bağımsızdır. Bu yüzden $\Pr[U_2 \cap \dots \cap U_r] \leq 0.86^{r - 1}$ olur ve bu $0$'a yaklaşır. Demek ki makinenin bütün girdilerde en çok bir kabul eden yolu olmasının olasılığı $0$'dır.
:::

::: solution exr:barr-fix-polynomial
(a) $V$'den $\{0, 1, c\}^n$'deki değerlere giden dönüşüm doğrusaldır. Çekirdeğinin $0$ olduğunu $n$ üzerinde tümevarımla gösteririz. $n = 0$ için bu açıktır. $q_j$'ler, her değişkene göre derecesi en çok $2$ olan $n - 1$ değişkenli polinomlar olmak üzere $q = q_0 + x_n q_1 + x_n^2 q_2$ yazın. $q$, $\{0, 1, c\}^n$ üzerinde $0$ olsun ve $a \in \{0, 1, c\}^{n-1}$ noktasını sabitleyin. $t \mapsto q(a, t)$ polinomunun derecesi en çok $2$'dir ve üç farklı sıfırı $0, 1, c$ vardır, dolayısıyla $0$'dır ve $q_0(a) = q_1(a) = q_2(a) = 0$ olur. Tümevarımla $q_0 = q_1 = q_2 = 0$, dolayısıyla $q = 0$ olur. Bu yüzden bu noktalarda aynı değerleri alan iki polinom eşittir.

(b) $V$ uzayının boyutu $3^n$'dir. $m < 3^n$ olmak üzere $V$'den $K^m$'ye doğrusal bir dönüşümün $0$'dan farklı bir çekirdeği vardır. Demek ki $V$'nin iki farklı polinomu bu $m$ noktada aynı değerleri alır.

(c) Bilinen fonksiyonu genişleten polinomlar, $V$ içinde bütün kelimelerde $0$ olan polinomların $W$ uzayının bir yan kümesini oluşturur. @exr:barr-unique gereğince (ispatı her cisim üzerinde işler) $\dim W = 3^n - 2^n$ olur. $\{0, 1, c\}^n$'nin kelime olmayan $3^n - 2^n$ noktası yeterlidir: kelimelerdeki bilinen değerlerle birlikte $\{0, 1, c\}^n$ üzerindeki bütün değerleri verirler ve (a) uygulanır. Daha az nokta yeterli değildir: $m < 3^n - 2^n$ olmak üzere $W$'den $K^m$'ye doğrusal bir dönüşümün $0$'dan farklı bir çekirdeği vardır, dolayısıyla iki farklı genişletme bu noktalarda ve bütün kelimelerde aynı değerleri alır.
:::

::: solution exr:barr-parity-natural
$2^{r(n)} \geq 2 n^2$ olur.

*Yapıcı.* Boyutu $r$ olan bir alt küp, sabit olan $n - r$ harfle ve onların değerleriyle verilir. En çok $3^n$ alt küp vardır, çünkü her harf $0$'a sabitlenmiştir, $1$'e sabitlenmiştir ya da serbesttir. Her alt küp için makine $f$'nin onun üzerindeki $2^r$ değerini okur ve eşit olup olmadıklarını test eder. Zaman $3^n \cdot \mathrm{poly}(2^n) = 2^{O(n)}$'dir. $r(n) > n$ ise bu boyutta alt küp yoktur ve bütün fonksiyonlar $\mathcal{R}_n$ içindedir.

*Büyük.* Rastgele bir fonksiyon, boyutu $r$ olan sabit bir alt küpte $2 \cdot 2^{-2^r} \leq 2^{1 - 2n^2}$ olasılıkla sabittir. Birleşim sınırı gereğince böyle alt küplerin en az birinde sabit olmasının olasılığı en çok $3^n \cdot 2^{1 - 2n^2}$'dir. Bu, bütün $n \geq 1$ için $\frac12$'den küçüktür. Demek ki bütün fonksiyonların en az yarısı $\mathcal{R}_n$ içindedir ve $\mathcal{R}$, $c = 1$ ile büyüktür.

*Yararlı.* $d$ ve $k$'yi sabitleyin ve $\delta$ ile $n_0$'ı verilen olgudan alın. $n \geq n_0$, $n^\delta \geq r(n)$ olacak kadar büyük olsun. $f$'nin derinliği $d$ olan ve en çok $n^k$ kapılı bir devresi olsun. Bazı girdileri, devre sabit olacak ve en az $n^\delta$ girdi serbest kalacak şekilde sabitleyin. O zaman $f$, boyutu en az $n^\delta$ olan bir alt küpte sabittir. $r(n)$ girdi serbest kalana kadar başka girdileri de sabitleyin: $f$, boyutu $r(n)$ olan bir alt küpte sabittir, dolayısıyla $f \notin \mathcal{R}_n$ olur.

*Parite.* Boyutu en az $1$ olan her alt küpte parite iki değeri de alır, çünkü serbest bir harfin değişmesi onu değiştirir. Demek ki parite bütün $n$'ler için $\mathcal{R}_n$ içindedir.
:::

::: solution exr:barr-factoring
(a) $\mathrm{MCSP} \in \mathrm{BPP}$ olsun. @thm:ckts-adleman gereğince $\mathrm{MCSP}$'nin polinom büyüklükte devreleri vardır. Demek ki @cor:barr-mcsp ispatındaki $\mathcal{H}$ özelliğine tablodan $2^{O(n)}$ büyüklüğünde devreler karar verir. @thm:barr-razborov-rudich ispatı Koşul 1'i yalnızca bir yerde kullanır: $g' \in \mathcal{P}_m$ olup olmadığına karar veren, $2^{O(m)}$ büyüklüğünde bir devreye ihtiyaç duyar. Bu devreler bu işi görür. Demek ki ispat yine işler ve her $\varepsilon > 0$ için $\mathrm{P/poly}$ içindeki hiçbir aile, büyüklüğü $2^{k^\varepsilon}$ olan devrelere karşı sözde rastgele değildir.

(b) $\mathrm{MCSP} \in \mathrm{BPP}$ ve $\delta > 0$ olsun. Bütün büyük $n$'ler için, büyüklüğü $2^{n^\delta}$ olan hiçbir devre çarpımların $2^{-n^\delta}$ oranındaki bir kısmını çarpanlarına ayırmıyorsa verilen olgu sözde rastgele bir aile verir ve bu (a) ile çelişir. Demek ki varsayım yanlıştır: sonsuz çoklukta $n$ için böyle bir devre vardır.
:::

::: solution exr:barr-np-conp-oracle
*Küme her iki sınıftadır.* $A$'nın her $n \geq 1$ uzunluğunda tam olarak bir kelimesi olsun ve $L_A = \{ 1^n : n \geq 1, \text{ uzunluğu } n \text{ olan ve } A \text{'da bulunan kelimenin ilk harfi } 1 \}$ olsun. Bir makine $n$ uzunluğunda bir $w$ kelimesi tahmin eder, onu sorar ve $w \in A$ ise ve $w$, $1$ ile başlıyorsa kabul eder. Ancak ve ancak $1^n \in L_A$ ise kabul eden bir yolu vardır, dolayısıyla $L_A \in \mathrm{NP}^A$ olur. İkinci bir makine, girdi $n \geq 1$ olmak üzere $1^n$ biçiminde değilse hemen kabul eder. Aksi hâlde $w$'yi tahmin eder, onu sorar ve $w \in A$ ise ve $w$, $0$ ile başlıyorsa kabul eder. Bu makine $L_A$'nın tümleyenine karar verir, dolayısıyla $L_A \in \mathrm{coNP}^A$ olur.

*Kuruluş.* @sec:phie-two-oracles kısmındaki $P_1, P_2, \dots$ listesini kullanın. $n_{i+1} > p_i(n_i)$ ve $p_i(n_i) < 2^{n_i - 1}$ olan $n_1 < n_2 < \dots$ seçin. Her $m < n_1$ uzunluğu için $0^m$'yi $A$'ya koyun. $i$ aşamasında $n_i$'nin altındaki bütün uzunluklar belirlenmiştir. $P_i$'yi $1^{n_i}$ üzerinde, $n_i$'den kısa kelimeler için $A$ gibi, öbür bütün kelimeler için “hayır” cevabını veren kâhinle çalıştırın. En çok $p_i(n_i)$ kelime sorar.

- $m = n_i$ için: uzunluğu $n_i$ olan ve $1$ ile başlayan $2^{n_i - 1} > p_i(n_i)$ kelime ve $0$ ile başlayan aynı sayıda kelime vardır. $P_i$ kabul ettiyse $0$ ile başlayan, sorulmamış bir kelimeyi $A$'ya koyun. Reddettiyse $1$ ile başlayan, sorulmamış bir kelimeyi koyun.
- $n_i < m < n_{i+1}$ için: uzunluğu $m$ olan $2^m > p_i(n_i)$ kelime vardır. $P_i$'nin sormadığı birini $A$'ya koyun.

O zaman her uzunluk tam olarak bir kelime alır. $P_i$'nin sorduğu, uzunluğu en az $n_i$ olan bütün kelimeler $A$ dışındadır, dolayısıyla $A$ kâhinli $P_i$, $1^{n_i}$ üzerinde $i$ aşamasındaki cevabın aynısını verir. Kabul ederse uzunluğu $n_i$ olan kelime $0$ ile başlar ve $1^{n_i} \notin L_A$ olur. Reddederse $1^{n_i} \in L_A$ olur. Demek ki hiçbir $P_i$, $L_A$'ya karar vermez ve $L_A \notin \mathrm{P}^A$ olur.
:::

::: solution exr:barr-size-random
(a) `examples/D14/barriers/barriers_test.go` içindeki `TestCounts` testi, $256$ tablonun hepsi için `Size(3, Table(f))` değerini hesaplar ve $0, 1, 2, 3, 4$ büyüklüklerini sayar. Sayılar, @sec:ckts-opening kısmındaki gibi, $5, 33, 114, 80, 24$'tür.

(b) Ortalama şudur:
$$ \frac{0 \cdot 5 + 1 \cdot 33 + 2 \cdot 114 + 3 \cdot 80 + 4 \cdot 24}{256} = \frac{597}{256} \approx 2.33 . $$

(c) $x_1 \oplus x_2 \oplus x_3$ fonksiyonunun büyüklüğü $2$'dir: iki $\oplus$ kapısı onu hesaplar ve fonksiyon bir sabit, bir değişken ya da bir kapılı bir fonksiyon değildir. Demek ki olasılık $\frac{114 + 80 + 24}{256} = \frac{218}{256} = \frac{109}{128} \approx 0.85$'tir.
:::

::: solution exr:barr-lean
$w = v$ için olan dışında bütün toplananlar $0$'dır, çünkü $w \neq v$ için $w_i \neq v_i$ olan bir $i$ harfi bir $0$ çarpanı verir. $v$ için olan toplanan $f(v)$'dir, çünkü her çarpan $1$'dir.

```lean
import Mathlib

open Finset

theorem extension_agrees {R : Type*} [CommRing R] {n : ℕ} (f : (Fin n → Bool) → R)
    (v : Fin n → Bool) :
    (∑ w, f w * ∏ i, (if w i then (if v i then (1 : R) else 0)
      else 1 - (if v i then (1 : R) else 0))) = f v := by
  rw [Finset.sum_eq_single v]
  · simp
  · intro w _ hw
    obtain ⟨i, hi⟩ : ∃ i, w i ≠ v i := by
      by_contra h
      push_neg at h
      exact hw (funext h)
    rw [Finset.prod_eq_zero (Finset.mem_univ i)]
    · simp
    · cases hw' : w i <;> cases hv : v i <;> simp_all
  · intro h
    exact absurd (Finset.mem_univ v) h
```
:::
