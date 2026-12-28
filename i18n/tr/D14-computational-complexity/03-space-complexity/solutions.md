---
title: Çözümler
source: content/D14-computational-complexity/03-space-complexity/solutions.md
source_hash: "cbc77a64"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:spcx-opening
1. $2^{10} = 1024$ olduğundan sayılar $10$ basamaklıdır. Demek ki $10 \cdot 30 = 300$ bit ve birkaç bit daha yeter.
2. Bir yol bir odadan iki kez geçiyorsa aradaki parçayı kesip atabiliriz. Demek ki her odaya en çok bir kez giren bir yol vardır. Bu yolun en çok $10^6 - 1$ adımı vardır.
3. Ortadaki $w$ odasını bulduğunda, kendini önce ilk yarı için, sonra ikinci yarı için çağırır ve her parçanın odalarını yazdırır. En alt düzeyde bir oda yazdırır. Her düzeyde yine yalnızca bir açık soru vardır.
:::

::: answer chk:spcx-classes
1. @lem:spcx-configurations gereğince en çok $(n + 2) \, 2^{10c}$ konfigürasyon vardır. Makine durur, bu yüzden deterministik bir makinenin hiçbir konfigürasyonu bir yolda iki kez ortaya çıkmaz ve zaman $O(n)$ olur. (Aynısı tahmin yapan bir makine için de geçerlidir, çünkü tekrar içeren bir yol sonsuza kadar sürebilirdi.)
2. $M_w$ işaretli hücreler üzerinde bir döngüye girebilir. O zaman $D$ durmazdı ve bir kümeye karar vermezdi.
3. Her iki sınıf da $\mathrm{PSPACE}$ sınıfının parçasıdır. Teorem, $\mathrm{SPACE}(n^2)$ içinde olan ama $\mathrm{SPACE}(n)$ içinde olmayan bir küme verir. Ama bu küme $\mathrm{P}$ içinde olabilir, çünkü $\mathrm{P} \subseteq \mathrm{SPACE}(n)$ olup olmadığını bilmiyoruz.
:::

::: answer chk:spcx-log-space
1. $G$'nin, girdi kafasının $0$ yerinde olmadığı her adımı için bir kez, yani en çok $10^4$ kez.
2. Makine iki sayaçla bütün $(u, v)$ ikililerinin üzerinden geçer. Her ikili için ayrıt listesinin üzerinden bir kez geçer ve $(u, v)$'yi arar.
3. Çizgenin bir döngüsünde dolanıp duran bir yol durmazdı. Kabul eden yollar aynı kalır.
:::

::: answer chk:spcx-savitch
1. Alan $O(n^2)$'dir. Sabit değişir ama $\mathrm{SPACE}(n^2)$ sınıfı ona bağlı değildir.
2. İkinci yarı soruluyorsa ilk yarı için cevap evetti. $E$'den önceki bütün kelimeler için cevapların ikisi birden evet değildi. Bu yüzden başka hiçbir şeyin saklanması gerekmez.
3. Bir düzey, ortada bir kelime yerine üç kelime ister, yani $5m$ harf ve bir işaret. Ama yalnızca $\lceil m/2 \rceil$ düzey vardır. Bu yüzden alan $3 m^2$ yerine yaklaşık $2.5 m^2$ olur. Mertebe değişmez.
:::

::: answer chk:spcx-counting
1. En çok $i$ ayrıtı olan hiçbir yol bu köşede bitmez. Bu yüzden makinenin yolu 4. satırda vazgeçer.
2. Listenin $2^m$ girişi olabilir, bellekte ise sabit sayıda köşe için yer vardır. Bu yüzden makine elemanları tekrar tekrar bulur.
3. $R_1$ kümesi $\{4, 5\}$'tir, sonra $R_2 = \{2, 4, 5\}$ olur ve $2$'den çıkan yalnız bir ayrıt vardır, o da $4$'e gider. Bu yüzden sayılar $1, 2, 3, 3, 3, 3$'tür.
:::

::: answer chk:spcx-tqbf
1. Birincisi yanlıştır: $x = 0$ için $y = 1$ gerekir ve o zaman $z = 0$ ikinci tümceyi yanlış yapar. İkincisi doğrudur: $y = \neg x$ alın.
2. Her zaman doğrudur. $(U, W)$ için ne $(C, E)$ ne de $(E, D)$ olan bir ikili alın. O zaman koşullu önermenin sol tarafı yanlıştır.
3. $m$ düzeyin her birinde $3m$ niceleyici vardır, yani $3m^2 = 30\,000$.
:::

::: answer chk:spcx-games
1. I kazanır. I, $s$'den $v$'ye gider ve II hamle yapamaz.
2. $x_i = 1$ ise I, $c_j$'den $t_i$'ye gidemez. $x_i = 0$ ise I, $t_i$'ye gider ve II, $b_i$'ye gidemez. Demek ki I yanlış bir literalle kazanırdı, doğru bir literalle kazanmazdı.
3. Tümceyi II seçmelidir, çünkü kötü bir tümce varsa II kazanır. Değişkenlerin sayısı tektir ve niceleyiciler almaşıktır, bu yüzden $c$'de hamleyi II yapar.
:::

::: answer chk:spcx-tree
1. Toplam, $5$ modülüne göre $8 + 27 + 64 + 125 = 224 = 4$'tür ve $-P(1) = -1 = 4$ olur. $x^4$ için toplam $1 + 1 + 1 + 1 = 4$'tür ama $-P(0) = 0$'dır. $4$ derecesi $p - 1$'den küçük değildir.
2. $db = 16$, bu yüzden $a = 4$, $M = 4$ ve sınır $512$'dir.
3. $V$ bloğu, eski içeriğine ihtiyaç duyan daha üst düzeydeki bir hesaplamaya aittir. Bir kopya her düzeyde $db$ bit tutardı ve yöntemin kaçındığı şey budur.
:::

::: answer chk:spcx-williams
1. En çok iki. Bloğunun her iki komşusunu ziyaret etmek için kafanın $2b + 1$ hücrelik bir uzaklık gitmesi gerekir ve kafanın $b$ adımı vardır.
2. Girdi değişmez, bu yüzden makine onu her an okuyabilir. Ama sırada hangi harfin olduğunu bilmelidir.
3. $\sqrt T + \sqrt T \log \sqrt T$, yani $O(\sqrt T \log T)$. Bu, $\sqrt{\log T}$ mertebesinde bir çarpan kadar daha kötüdür.
:::

## Alıştırmalar

::: solution exr:spcx-palindromes
Makine $\operatorname{bin}(n)$'yi bir sayaçla bulur. Her $i = 1, \dots, n$ için $i$ hücresine gider, $x_i$ harfini durumunda tutar, $n + 1 - i$ hücresine gider ve karşılaştırır. İki harf farklıysa reddeder, sonunda ise kabul eder. $n$ ve $i$ sayılarına ve kafanın yolu için bir sayaca ihtiyaç duyar; bunların her biri en çok $\ell(n + 1)$ basamaklıdır. $n = 1000$ için bunlar $10$ basamaklı üç sayıdır, yani yaklaşık $30$ hücre ve uçlar için birkaç hücre daha.
:::

::: solution exr:spcx-addition
$x_i$ ve $y_i$, $2^i$ yerindeki basamaklar olsun. $c_0$ eldesi $0$'dır ve ancak ve ancak $x_i + y_i + c_i \geq 2$ ise $c_{i+1} = 1$ olur. $i = n, n - 1, \dots, 0$ için makine $c_i$'yi, $0, \dots, i - 1$ yerleri üzerinde bir döngüyle ve o andaki elde için bir bitle baştan hesaplar. Sonra $x_n = y_n = 0$ alarak $2$ modülüne göre $x_i + y_i + c_i$ yazar. İki sayaç ve girdiye bir işaretçi yeter, bu yüzden alan $O(\log n)$'dir. Eldeler saklanmaz, her basamak için yeniden hesaplanır.
:::

::: solution exr:spcx-l-complement
Tümleyen için “kabul” ile “ret”i değiştirin. Makine her girdide durur, bu yüzden bu doğrudur. Birleşim ve kesişim için $A$ ve $B$'nin makinelerini art arda çalıştırın ve ilk cevabı durumda tutun. Alan, iki $O(\log n)$ sınırının toplamıdır.

$\mathrm{NL}$ için birinci ispat başarısız olur. Nondeterministik bir makinenin $x$ üzerinde kabul eden bir yolu ve reddeden bir yolu varsa makine $x$'i kabul eder ve değiştirmeden sonra da kabul eder. $\mathrm{NL}$ için sonuç doğrudur ama @thm:spcx-immerman-szelepcsenyi gerekir. Diğer iki ispat işler.
:::

::: solution exr:spcx-tqbf-values
1. Doğru. E, $y = x$ alır. $x = 0$ için birinci tümcede $\neg y$, ikincide $\neg x$ vardır. $x = 1$ için birincide $x$, ikincide $y$ vardır.
2. Yanlış. A, $x = 0$ alır. E, $y = 0$ alırsa A, $z = 0$ alır ve birinci tümce yanlış olur. E, $y = 1$ alırsa A, $z = 1$ alır ve ikinci tümce yanlış olur.
3. Yanlış. $y = 0$ ise A, $x = 1$ alır. $y = 1$ ise A, $x = z = 0$ alır.
:::

::: solution exr:spcx-two-sat
*$\mathrm{NL}$ içindedir.* Tümcelerinde en çok iki literal olan bir formül ve onun gerektirme çizgesini alın. Formül ancak ve ancak en az bir $x$ değişkeni için bu çizgede $x$'ten $\neg x$'e bir yol ve $\neg x$'ten $x$'e bir yol varsa sağlanabilir değildir (@prop:ckl-two-sat). Logaritmik alanlı bir makine bu çizgenin yönlü ayrıtlarını bulur: tümcelerden biri, herhangi bir sırayla, $(\neg a \vee b)$ ise $a$'dan $b$'ye bir yönlü ayrıt vardır. $(a)$ tümcesi $(a \vee a)$ sayılır. Nondeterministik bir makine, @thm:spcx-path-nl-complete ispatındaki gibi, $x$'i ve sonra iki yolu adım adım tahmin eder. Demek ki sağlanabilir olmayan formüller $\mathrm{NL}$ içindedir ve @thm:spcx-immerman-szelepcsenyi ile sağlanabilir olanlar da öyledir.

*NL-zordur.* $A \in \mathrm{NL}$ olsun. $A$'nın tümleyeni de $\mathrm{NL}$ içindedir, bu yüzden bir logaritmik alanlı indirgeme $x$'i $\langle G, s, t \rangle$'ye öyle götürür ki ancak ve ancak $s$'den $t$'ye *hiçbir* yol yoksa $x \in A$ olur. Her $v$ köşesi için bir $x_v$ değişkeni, $u$'dan $v$'ye her ayrıt için $(\neg x_u \vee x_v)$ tümcesini, ayrıca $(x_s)$ ve $(\neg x_t)$ tümcelerini alırız. $s$'den $t$'ye bir yol varsa $x_s = 1$, yol boyunca $x_v = 1$ olmasını zorlar ve bu $(\neg x_t)$ ile çelişir. Yol yoksa tam $s$'nin ulaştığı köşeler için, yalnız onlar için, $x_v = 1$ koyun. Bu, bütün tümceleri sağlar. Formül logaritmik alanda yazılır ve @prop:spcx-log-composition iki indirgemeyi birleştirir.
:::

::: solution exr:spcx-strongly-connected
*$\mathrm{NL}$ içindedir.* Bir makine iki sayaçla bütün $(u, v)$ ikililerinin üzerinden geçer ve $\mathrm{PATH}$ için olduğu gibi her ikili için bir yol tahmin eder. Bir tahmin başarısız olursa reddeder.

*NL-zordur.* $\mathrm{PATH}$'i indirgeriz. $\langle G, s, t \rangle$'den, bütün $v$ köşeleri için $v \to s$ ve $t \to v$ ayrıtlarını ekleyerek $G'$'yi elde ederiz. $G$'de $s$'den $t$'ye bir yol varsa $G'$ içinde bütün $u$ ve $v$ için $u \to s \to \dots \to t \to v$ biçiminde bir yol vardır. Tersine, $G'$ güçlü bağlantılı olsun. O zaman $s$'den $t$'ye hiçbir köşeyi tekrarlamayan bir yolu vardır. Bu yol $s$'ye giren hiçbir yeni ayrıtı ve $t$'den çıkan hiçbir yeni ayrıtı kullanmaz. Demek ki $G$'de bir yoldur.
:::

::: solution exr:spcx-loglog
*Az alan.* Makine ilk sayı yazımının $1$ olduğunu kontrol eder. Sonra $i = 1, 2, \dots$ için bir sonraki sayı yazımının $\operatorname{bin}(i + 1)$ olduğunu kontrol eder. Bunun için en düşük basamaktan başlayarak $r = 1, 2, \dots$ yerlerinin üzerinden geçer. Her yer için, bir sayaçla her iki sayı yazımının sondan $r$'inci basamağını bulur ve eldeyi durumunda tutar. İlk hatada durur. $\operatorname{bin}(i)$'den sonraki sayı yazımı üzerinde çalışıyorsa girdi $w_i$ ile başlar, yani $n \geq i$ olur. Sayaçlar en çok $\ell(i) + 2$'ye kadar çıkar ve $O(\log \ell(i)) = O(\log \log n)$ hücreye ihtiyaç duyar.

*Düzenli değil.* $n_m$, $w_m$'nin bit cinsinden uzunluğu olsun. O zaman $n_{m+1} - n_m = 2 (\ell(m + 1) + 1)$ olur ve bu sınırsız büyür. $q$ durumlu bir sonlu otomatın kümeye karar verdiğini varsayalım. $n_m \geq q$ olan bir $w_m$ kelimesinde otomat bir durumu tekrarlar, bu yüzden $1 \leq k \leq q$ olmak üzere $k$ uzunluğunda, istediğimiz kadar tekrarlanabilen bir parça vardır. Demek ki kümede $n_m, n_m + k, n_m + 2k, \dots$ uzunluklarında kelimeler vardır ve komşu uzunluklar arasındaki fark en çok $q$'dur. Bu bir çelişkidir.
:::

::: solution exr:spcx-complete-sets
1. Evrensel bir makine (@cor:tihi-universal), $M_\alpha$'nın $x$ üzerindeki $t$ adımını $|\alpha| + |x| + t$'ye göre polinom zamanda simüle eder, bu yüzden $K_{\mathrm{P}} \in \mathrm{P}$ olur. $M_\alpha$, $A$'ya en çok $n^k + k$ adımda karar versin. $x \mapsto \langle \langle \alpha, x \rangle, 1^{n^k + k} \rangle$ fonksiyonu bir indirgemedir. $\alpha$ kelimesi sabittir ve $O(\log n)$ basamaklı bir sayaç birleri denetler.

2. $\mathrm{L} = \mathrm{P}$ ise $K_{\mathrm{P}} \in \mathrm{L}$ olur. $K_{\mathrm{P}} \in \mathrm{L}$ ise @prop:spcx-log-composition gereğince her $A \in \mathrm{P}$, $\mathrm{L}$ içindedir.

3. $K_{\mathrm{NL}}$, şu koşulu sağlayan bütün $\langle \langle \alpha, x \rangle, 1^s \rangle$'lerin kümesi olsun: $N_\alpha$, $x$'i, sabit bir kodlamayla $\{0, 1\}$ üzerinde kelimeler olarak yazılan konfigürasyonlarının uzunluğu en çok $\ell(s)$ olan bir yolda kabul eder. Nondeterministik bir makine böyle bir kelimeyi tutar, $N_\alpha$'nın seçimlerini tahmin eder ve adımları girdi şeridindeki $\alpha$ tablosunda bulur. Böyle kelimelerin sayısı $4s$'den azdır, bu yüzden makine $4s$ adımdan sonra durur. Bütün bunlar $O(\log n)$ hücre tutar. Şimdi $N_\alpha$, $A$'ya $O(\log n)$ alanda karar versin. Konfigürasyonları, bir $k$ sabiti için en çok $k \, \ell(n) + k$ uzunluğunda kelimelerdir. Bu yüzden $s = (2n + 2)^{2k}$ alırız; bunun uzunluğu $n \geq 1$ için en az bu sayı kadardır.

$N_\alpha$'nın hücreleri için bir sınır yetmez, çünkü $N_\alpha$'nın alfabesi büyük olabilir. $N_\alpha$'nın bir hücresi, simüle eden makinenin yaklaşık $\log |\alpha|$ hücresini gerektirebilir. $\log |\alpha| \cdot \log s$ çarpımı $\log^2 n$ mertebesinde olabilir ve bu $O(\log n)$ değildir.
:::

::: solution exr:spcx-nspace-hierarchy
$U$ şu nondeterministik makine olsun. $n$ uzunluğundaki bir $w$ girdisinde $g(n)$ hücre işaretler. Bunların üzerinde, @thm:spcx-hierarchy ispatındaki kodlamayla, $N_w$ nondeterministik makinesini $w$ üzerinde simüle eder ve seçimleri tahmin eder. Daha fazla hücreye ihtiyaç duyarsa ya da bir sayaç $(n + 2) \, 2^{g(n)}$'ye ulaşırsa reddeder. $B'$, $U$'nun karar verdiği küme olsun. O zaman $B' \in \mathrm{NSPACE}(g)$ olur. @thm:spcx-immerman-szelepcsenyi gereğince tümleyeni $B$ de $\mathrm{NSPACE}(g)$ içindedir.

$N$'nin $B$'ye $c_0 f(n)$ alanda karar verdiğini varsayalım ve $u$ onun kodu olsun. $w = u10^j$ alın. @thm:spcx-hierarchy ispatındaki gibi, büyük $j$ için $N$'nin $w$ üzerindeki yolları $g(n)$ hücreye sığar. $N$, $w$'yi kabul ederse @lem:spcx-configurations gereğince $(n + 2) \, 2^{g(n)}$'den az adımı olan, kabul eden bir yol vardır. Demek ki $U$, $w$'yi ancak ve ancak $N$ kabul ederse kabul eder. Bu, ancak ve ancak $w \in B$ ise $w \in B'$ olduğunu söyler, bu bir çelişkidir. $f(n) = O(g(n))$ olduğundan kapsama geçerlidir.
:::

::: solution exr:spcx-padding
$N$, $A \in \mathrm{NSPACE}(n)$ kümesine karar versin. $A'$, $x \in A$ olmak üzere $x' = \langle x, 1^{2^{|x|}} \rangle$ kelimelerinin kümesi olsun. Elemanlarının uzunluğu $n' > 2^{|x|}$'tir, bu yüzden $|x| < \log n'$ olur. Nondeterministik bir makine, girdisinin biçimini $O(\log n')$ basamaklı sayaçlarla kontrol eder. Önce $|x| \leq \log n'$ olduğunu kontrol eder, sonra $N$'yi $x$ üzerinde $O(|x|)$ hücrede çalıştırır. Demek ki $A' \in \mathrm{NL}$ olur.

Varsayım gereğince deterministik bir $V$ makinesi $A'$'ya $O(\log n')$ alanda karar verir. $n = |x|$ olmak üzere $x$'ten $A$'ya karar vermek için, $V$'yi $x'$ üzerinde, $x'$'i yazmadan simüle edin. $V$'nin girdi kafasının $i$ konumu $O(n)$ basamaklı bir sayıdır ve $i$ yerindeki harf $i$, $n$ ve $x$'ten elde edilir. $V$'nin çalışma şeritleri $O(\log n') = O(n)$ hücreye ihtiyaç duyar. Demek ki $A \in \mathrm{SPACE}(n)$ olur.
:::

::: solution exr:spcx-mod-three-game
$\forall \exists$ sırası için: E'nin ancak ve ancak $3$, $m$'yi bölüyorsa bir kazanma planı vardır. $W_j$, daha $j$ ikili gelecekse E'nin kazanabileceği, $3$ modülüne göre toplamların kümesi olsun. O zaman $W_0 = \{0\}$ olur. A, $0$ seçerse E, $0$ ya da $1$ ekleyebilir. A, $1$ seçerse E, $1$ ya da $2$ ekleyebilir. Demek ki ancak ve ancak $r, r + 1$'den biri $W_j$ içindeyse ve $r + 1, r + 2$'den biri de öyleyse $r \in W_{j+1}$ olur. $W_j$'nin tek bir $w$ elemanı varsa bu yalnızca $r + 1 = w$ için geçerlidir. Tümevarımla $W_j = \{-j\}$ olur. Oyun $r = 0$ ile başlar, bu yüzden E ancak ve ancak $m$, $3$'e bölünüyorsa kazanır. Plan, $x_{2i} = 1 - x_{2i-1}$ ile cevap vermektir; böylece her ikili $1$ ekler.

$\exists \forall$ sırası için: şimdi ancak ve ancak $r, r + 1$'in ikisi de $W_j$ içindeyse ya da $r + 1, r + 2$'nin ikisi de öyleyse $r \in W_{j+1}$ olur. $W_0$'ın tek bir elemanı olduğundan $W_1$ boştur ve sonraki bütün kümeler de boştur. Demek ki A'nın her $m \geq 1$ için bir kazanma planı vardır.
:::

::: solution exr:spcx-power-sums
$i = 0$ ise toplam $p \cdot 1 = 0$'dır. $i \geq 1$ olsun. O zaman $\lambda = 0$ için terim $0$'dır. $p - 1$, $i$'yi bölüyorsa Fermat teoremi gereğince diğer her terim $1$'dir, bu yüzden toplam $p - 1 = -1$ olur. Aksi hâlde $1 \leq r \leq p - 2$ olmak üzere $i = k(p - 1) + r$ yazın. O zaman $\lambda \neq 0$ için $\lambda^i = \lambda^r$ olur ve toplam, @lem:spcx-dirty-sum ispatı gereğince $S_r = 0$'dır. Demek ki toplam, $i \geq 1$ ise ve $p - 1$, $i$'yi bölüyorsa $-1$, aksi hâlde $0$'dır.

$P(x) = x^{p-1}$ için, $c_0 = v^{p-1}$ ve $c_{p-1} = \tau^{p-1}$ olmak üzere $P(\lambda \tau + v) = \sum_i c_i \lambda^i$ yazarız. $\lambda \neq 0$ üzerinden toplam $-c_0 - c_{p-1} = -P(v) - P(\tau)$'dur. Demek ki $p - 1$ derecesi için lemma $-P(\tau)$ terimi kadar yanlıştır.
:::

::: solution exr:spcx-squaring
1. Her karenin yerine $EE$ yazılınca, $n$ uzunluğundaki bir ifadenin uzunluğu en çok $2^n$ olur ve ifade $2^{O(n)}$ durumlu bir nondeterministik otomat verir. Nondeterministik bir makine iki ifadenin farklı olduğunu gösterir: bir kelimeyi harf harf tahmin eder ve her iki otomat için ulaşılabilen durumların kümesini tutar. Bir anda bu kümelerden yalnız birinde kabul eden bir durum varsa kabul eder. Bir sayaç onu, küme ikililerinin sayısı kadar adımdan sonra durdurur. Alan $2^{O(n)}$'dir, @thm:spcx-savitch gereğince tahminsiz de böyledir.

2. $S = 2^N$ olsun; bu, $c \geq 1$ için en az $n + 2$'dir. Bir konfigürasyon $S$ sembollü bir kelimedir ve bunda kafanın hücresinde (durum, harf) ikilisi için bir sembol vardır. Bu semboller ve $\#$, $\Delta$'yı oluşturur. $M$'nin $x$ üzerindeki çalışması $\#C_0\#C_1\#\dots$ kelimesini verir ve durduktan sonra konfigürasyon tekrarlanır. Komşuları $a$ ve $c$ olan bir $b$ sembolünden $S + 1$ yer sonraki sembol, sabit bir $\varphi$ fonksiyonu için $\varphi(a, b, c)$'dir ve $\varphi(a, \#, c) = \#$ olur. Demek ki ancak ve ancak bir kelime $\#C_0\#$ ile başlıyor, $\varphi$ kuralına uyuyor ve reddeden durumlu bir sembol içeriyorsa $x \notin A$ olur. $E_x$, bu koşullardan birini bozan kelimeler için ifadelerin birleşimidir. Karelerle, $K$'nin ikili basamakları sayesinde $E^K$'nin uzunluğu $O(|E| \log K)$'dir.

- *Çok kısa:* $(\Delta \cup \varepsilon)^{S+1}$.
- *Yanlış bir başlangıç:* burada $n \geq 1$'dir. $\#C_0$'ın ilk $n + 1$ sembolü $c_0 = \#, c_1, \dots, c_n$ için $\Delta^i (\Delta \setminus \{c_i\}) \Delta^*$ alın. Sonra $\Delta^{n+1} (\Delta \cup \varepsilon)^{S - n - 1} (\Delta \setminus \{\text{boş}\}) \Delta^*$ ve $\Delta^{S+1} (\Delta \setminus \{\#\}) \Delta^*$.
- *Yanlış bir adım:* $d \neq \varphi(a, b, c)$ koşulunu sağlayan bütün $a, b, c, d$ için $\Delta^* \, a b c \, \Delta^{S-1} \, d \, \Delta^*$.
- *Ret yok:* $(\Delta \setminus R)^*$; burada $R$, reddeden durumlu sembollerin kümesidir.

İkinci maddede $O(n)$ uzunluğunda $n + 1$ ifade vardır, diğerlerinin uzunluğu ise $O(N)$'dir. Demek ki $E_x$'in uzunluğu $O(n^2)$'dir ve $E_x$ polinom zamanda yazılır. Ancak ve ancak hiçbir kelime bütün koşulları sağlamıyorsa, yani ancak ve ancak $x \in A$ ise $\Delta^*$'ı betimler.

3. @thm:spcx-hierarchy gereğince, yuvarlanmış sınırlarla, $\mathrm{SPACE}(2^{n/2})$ içinde olmayan bir $A \in \mathrm{SPACE}(2^n)$ kümesi vardır. Tek şeritli bir makine ona $2^{n+c}$ hücreyle karar verir: girdi ve çalışma şeritleri, şeridin izleridir. $A$'yı, bu makineyi ve onun 2. maddedeki $\Delta$ alfabesini sabit tutarız. $\mathrm{EQ}_\Delta \in \mathrm{SPACE}(2^{n^{1/3}})$ ise $E_x$'i yazıp $\Delta^*$ ile karşılaştırarak $A$'ya karar veririz. $|E_x| = O(n^2)$ olduğundan bu $2^{O(n^{2/3})} = o(2^{n/2})$ alan tutar, bu bir çelişkidir. Her polinom büyük $n$ için en çok $2^{n^{1/3}}$'tür, bu yüzden bu $\Delta$ için $\mathrm{EQ}_\Delta \notin \mathrm{PSPACE}$ olur. Sonuç [@meyerstockmeyer1972] kaynağındandır.
:::

::: solution exr:spcx-three-registers
Derinlik üzerinde tümevarım kullanırız. $f$ bir değişken ya da $1$ ise bir komut, $R_i \leftarrow R_i + R_j \cdot f$, yeter. $g \oplus h$ için $g$'nin ve $h$'nin programlarını çalıştırırız; bunlar en çok $2 \cdot 4^{d-1}$ komuttur. $\neg g = g \oplus 1$ için $g$'nin programını çalıştırır ve $R_i \leftarrow R_i + R_j$ ekleriz.

$g \wedge h$ için $k$ üçüncü sayı olsun. Tümevarım hipotezi gereğince var olan dört programı art arda çalıştırırız:
$$ R_k \mathrel{+}= R_j g , \qquad R_i \mathrel{+}= R_k h , \qquad R_k \mathrel{+}= R_j g , \qquad R_i \mathrel{+}= R_k h . $$
$r_i, r_j, r_k$ başlangıçtaki içerikler olsun. İlk iki programdan sonra $R_k = r_k + r_j g$ ve $R_i = r_i + r_k h + r_j g h$ olur. Üçüncüsü $R_k = r_k$'yi geri verir, çünkü $2 r_j g = 0$'dır. Sonuncusu $R_i = r_i + r_j g h$ verir. Bunlar en çok $4 \cdot 4^{d-1} = 4^d$ komuttur. $R_j$ ve $R_k$ yazmaçları eski değerlerini tutar.

$f$'yi değerlendirmek için $R_1 = 0$ ve $R_2 = 1$ ile başlayın ve programı $i = 1$, $j = 2$ için çalıştırın. Sonunda $R_1 = f(x)$ olur. Bellekte üç bit ve o andaki komutun, en çok $2d + 1$ basamaklı olan numarası vardır. Bu numaradan ve formülden komut bulunur. Demek ki $O(\log n)$ derinlikle alan $O(\log n)$'dir. Kurulum [@benorcleve1992] kaynağındandır ve @sec:spcx-tree kısmındaki yöntemin erken bir akrabasıdır.
:::

::: solution exr:spcx-one-tape-tree
1. Şeridin blokları başlangıçta boş değildir ama makine onların ilk içeriğini kendi girdi şeridinden okur. $q(i)$, $i$ aralığının başındaki blok olsun. $i$ aralığı, $i - 1$'den durumu ve konumu, ayrıca $q(i) - 1$, $q(i)$, $q(i) + 1$ bloklarını ister. $i - 1$'in kaydında $q(i-1) - 1$, $q(i-1)$, $q(i-1) + 1$ blokları vardır ve $|q(i) - q(i-1)| \leq 1$'dir. Demek ki üç bloktan en çok biri bu kayıtta eksiktir. Eksik blok, onu içeren daha önceki son aralıktan ya da girdiden gelir. Demek ki en çok iki çocuk vardır. Aynı biçimde, $k$ çalışma şeridi olan bir makine için her aralığın en çok $k + 1$ çocuğu vardır.

2. $b_0 = \sqrt{T \log T}$ olsun, yani $b_0 \geq 8$. $b \geq b_0$ ise birinci terim yeterince büyüktür. $2 \leq b < b_0$ olsun. $\frac{\log b}b$ fonksiyonu $b = e$'ye kadar artar, sonra azalır; bu yüzden bu aralıkta en küçük değeri bir uçtadır. Bu değer $2$'de $\frac12$'dir, $4$'te de öyledir ve $b_0 \geq 8$'de daha küçüktür. Demek ki
$$ \frac Tb \log b \geq T \, \frac{\log b_0}{b_0} \geq \frac{T \cdot \frac12 \log T}{\sqrt{T \log T}} = \tfrac12 \sqrt{T \log T} . $$
:::

::: solution exr:spcx-one-tape-root
$t = c \, T(n)$, $M$'nin adımları için bir sınır olsun ve $b = \lceil \sqrt t \, \rceil$ olsun.

*Az geçiş.* $0 \leq r < b$ için, bütün $q$ tam sayıları için $r + qb$ hücrelerinin solundaki kenarları alın. Bir adım şeridin en çok bir kenarını geçer. Demek ki $r$'nin $b$ değeri için geçişler birlikte en çok $t$ tanedir ve bir $r$ için bunların sayısı en çok $t / b \leq \sqrt t$'dir. Bu $r$ için $\Lambda$ *listesi*, geçiş olan her kenar için, soldan sağa, geçişlerdeki $M$ durumlarını zaman sırasıyla içerir. Kafanın başladığı parçayı da işaretler. Sabit bir alfabeden $O(\sqrt t)$ sembolü vardır.

*Bir parçayı kontrol etmek.* Bir parça, şeridin iki komşu kenar arasındaki, $b$ hücreli bölümüdür. Verilen bir liste için makine, ilk içeriği girdiden alarak $M$'yi bir parça üzerinde simüle eder. Başlangıç parçasında $M$'nin ilk adımıyla başlar. Onun sağındaki bir parçada kafa ilk kez sol kenardan, orada listelenen ilk durumda girer. Öbür taraf simetriktir. Kafa bir kenardan çıktığında durumu orada listelenen bir sonraki durum olmalıdır ve kafa aynı kenardan, ondan sonraki durumda geri gelir. Demek ki iki kenardaki geçişlerin sırası belirlenmiştir. Bir durum yanlış ya da eksikse, sonunda listede kullanılmamış girişler kalırsa ya da $t$'den fazla adım varsa kontrol başarısız olur. $M$ bir parçada durursa o parça *durur* deriz. O zaman da kullanılmamış giriş kalamaz.

*Bütün listeler.* Makine bütün $r$'lerin ve en çok $\sqrt t$ durumlu bütün listelerin üzerinden, bütün parçalar kontrolü geçene ve tek bir parça durana kadar geçer. $M$'nin bu parçadaki cevabını verir. Böyle bir liste bulur, çünkü iyi $r$ için gerçek liste kontrolü geçer.

*Cevap doğrudur.* Kontrolü geçen bir liste belki gerçek liste değildir. Ama tümevarımla, gerçek kafa bir parçadayken bu parçanın simülasyonu aynı adımları yapar. Başlangıçta bu geçerlidir. Gerçek kafa bir parçadan $q$ durumunda çıktığında, kontrol bu kenar için bir sonraki giriş olarak $q$'yu bulmuştur. Komşu parça aynı girişte bekler, bu yüzden $q$ durumunda, gerçek çalışmanın orada bıraktığı içerikle devam eder. Demek ki $M$, kontrolde duran bir parçada durur. Yalnız bir tane böyle parça vardır, bu yüzden cevap gerçek cevaptır.

*Alan.* Liste, bir parça ve sayaçlar $O(\sqrt t)$ hücre tutar. Demek ki $A \in \mathrm{SPACE}(\sqrt T)$ olur. 25 Eylül 2026 tarihli bir ön baskı, tek şerit için, $\log T$'nin kuvvetleri farkıyla, $T^{2/5}$ alan iddia eder [@openai2026onetape]. 24 Aralık 2026'da bu iddia hakem incelemesinden geçmemişti.
:::

::: solution exr:spcx-count-calls
Sayılar $1, 17, 273, 4369, 69\,905$'tir. Bir iç köşedeki bir çağrı, köşenin iki çocuğu için $2 \cdot 2 \cdot (p - 1) = 16$ çağrı yapar. Demek ki $N_h$ sayısı $N_0 = 1$ ve $N_{h+1} = 1 + 16 N_h$ koşullarını sağlar ve bu $N_h = \frac{16^{h+1} - 1}{15}$ verir. `TestRegisters` testi bunu rastgele ağaçlar ve yazmaçların rastgele içerikleri için kontrol eder. $h$ yüksekliğindeki bir ağacın $2^{h+1} - 1$ köşesi vardır, bu yüzden zaman yaklaşık olarak ağacın büyüklüğünün dördüncü kuvvetidir.

$p = 3$ için $f(x, y) = xy$ fonksiyonunu, bitleri $0$ ve $0$ olan iki yaprağı ve $X = Y = 1$, $Z = 0$ alın. $\lambda = 1$ ve $\lambda = 2$ için $XY$ çarpımı $1$ ve $4 = 1$'dir. Demek ki $Z$, $-2 = 1$ olur ama köşenin değeri $0$'dır. $2$ derecesi $p - 1 = 2$'den küçük değildir.
:::

::: solution exr:spcx-lean-sum
$x = 0$ dâhil bütün $x$'ler üzerinden toplam $0$'dır: iki toplamın sırasını değiştirin ve kuvvetlerin toplamlarını kullanın. Sonra $x = 0$ için olan terimi öbür tarafa geçirin.

```lean
import Mathlib.Algebra.Polynomial.Eval.Degree
import Mathlib.FieldTheory.Finite.Basic

open Polynomial

theorem sum_eval (p : ℕ) [Fact p.Prime] (P : (ZMod p)[X]) (h : P.natDegree < p - 1) :
    ∑ x ∈ Finset.univ.erase 0, P.eval x = -P.eval 0 := by
  have all : ∑ x : ZMod p, P.eval x = 0 := by
    simp_rw [eval_eq_sum_range]
    rw [Finset.sum_comm]
    refine Finset.sum_eq_zero fun i hi => ?_
    have hi' := Finset.mem_range.mp hi
    rw [← Finset.mul_sum, FiniteField.sum_pow_lt_card_sub_one, mul_zero]
    rw [ZMod.card]
    omega
  rw [← Finset.sum_erase_add _ _ (Finset.mem_univ 0)] at all
  exact eq_neg_of_add_eq_zero_left all
```
:::
