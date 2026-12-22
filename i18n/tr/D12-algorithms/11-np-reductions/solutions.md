---
title: Çözümler
source: content/D12-algorithms/11-np-reductions/solutions.md
source_hash: "1c4c5b48"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:npc-problems
1. Satırlar 010, 101 ve 010'dur, bu yüzden kod 010101010'dur.
2. Liste yaklaşık $2m \lceil \log_2 (n + 1) \rceil$ bit ister, matris ise $n^2$ bit. $m$ yaklaşık $n^2 / (2 \log_2 n)$ değerinden küçük olduğunda, yani seyrek çizgelerde liste daha kısadır.
3. Evet. Tablo $O(nt) = O(n^3)$ adım alır ve girdi en az $n$ bit uzunluğundadır.
:::

::: answer chk:npc-turing
1. İkisi de palindromdur, bu yüzden makine kabul eder. 010 üzerinde $(3 + 1)(3 + 2)/2 = 10$ adım, 0110 üzerinde 15 adım atar.
2. $s$ durumunda makine $\sqcup$ üzerinde kabul eder, 1 üzerinde reddeder ve bir 0 siler. Sağ uca kadar koşar, son simgenin 1 olduğunu kontrol eder, onu siler ve geri koşar. Bir 1'den sonra gelen 0 hiçbir zaman silinmez, bu yüzden makine 0101 gibi dizgileri de reddeder. Palindromlarda olduğu gibi $O(n^2)$ adım atar.
3. Evet. $s$ noktasından başlayan derinlik öncelikli arama (@alg:gra-dfs-times) buna $O(n + m)$ adımda karar verir.
:::

::: answer chk:npc-np
1. 0, 1, 2, 3, 4, 5 sırası: 01, 12, 23, 34, 45 ve 50 ayrıtlarının hepsi çizgededir.
2. Hiçbir ikisi komşu olmayan $k$ köşenin listesi. Bu liste $O(k \log n)$ bit uzunluğundadır. Doğrulayıcı, komşuluk testi tersine çevrilmiş @alg:npc-verify-clique algoritmasıdır.
3. $a_1, \dots, a_6 = 3, 34, 4, 12, 5, 2$ için $\{3, 5\}$ kümesi ($4 + 5 = 9$) ve $\{1, 3, 6\}$ kümesi ($3 + 4 + 2 = 9$).
:::

::: answer chk:npc-reductions
1. $K_4$ çizgesinin tümleyeninde hiç ayrıt yoktur, bu yüzden indirgeme (dört yalıtılmış köşe, 2) verir. Bunda 2 köşeli bir klik yoktur ve cevap hayırdır. Bu doğrudur, çünkü $K_4$ çizgesinin herhangi iki köşesi komşudur.
2. @prop:npc-cover-independent gereğince $10 - 4 = 6$.
3. Tek köşe için $G$ çizgesinin bir Hamilton yolu vardır, ama $G^+$ çizgesinin iki köşesi vardır ve hiç döngüsü yoktur. Dönüşüm bir evet örneğini bir hayır örneğine gönderirdi.
:::

::: answer chk:npc-complete
1. @prop:npc-p-closed gereğince $C \in \mathrm{NP}$ olur. Bu, $C$'nin ne kadar zor olduğu hakkında hiçbir şey söylemez. $C$'nin zor olduğunu göstermek için bilinen zor bir problemin $C$ problemine indirgenmesi gerekir.
2. 3, 4 ve 5 köşeleri için yapılan çağrılar hayır cevabı verir. $k = 2$ için 0, 1, 2 ve 3 köşelerinin çağrıları evet, 4 ve 5 köşelerinin çağrıları hayır cevabı verir ve algoritma 45 ayrıtını döndürür.
3. İkili aramayla $D(G, k)$ ifadesinin doğru olduğu en büyük $k$ değerini $O(\log n)$ çağrıyla bulun. Sonra bu $k$ için @alg:npc-search-clique algoritmasını çalıştırın. İlk çağrısı atlanabilir, bu yüzden $n$ çağrı daha yapar.
:::

::: answer chk:npc-conp
1. Bütün sayılar çifttir ve 5 tek sayıdır, bu yüzden hiçbir alt küme 5 toplamını vermez. Bu, hayır cevabını yalnızca bu örnek için ispatlar. Bir problem, her hayır örneğinin aynı doğrulayıcının kontrol ettiği bir sertifikası varsa coNP içindedir; sayıların tek ya da çift olması bunu sağlamaz.
2. $L \in \mathrm{coNP}$ ise $\overline L \in \mathrm{NP}$ olur. CLIQUE NP-tam olduğundan $\overline L \le_p \text{CLIQUE}$ elde edilir. $\overline L \le_p \text{CLIQUE}$ ise @prop:npc-p-closed gereğince $\overline L \in \mathrm{NP}$ olur, yani $L \in \mathrm{coNP}$.
3. CLIQUE'in tümleyeni olarak coNP içindedir. CLIQUE'in NP-tam olduğu bilindiğine göre, NP içinde olması yalnızca $\mathrm{NP} = \mathrm{coNP}$ ise, P içinde olması yalnızca $\mathrm{P} = \mathrm{NP}$ ise mümkündür. İkisi de bilinmiyor.
:::

## Alıştırmalar

::: solution exr:npc-encode-graph
Matrisin satırları 0101, 1010, 0101 ve 1010'dur, bu yüzden kod 0101101001011010'dur ve 16 bittir. Liste için $n = 4$ sayısını 100 olarak yazın ve her köşeyi 2 bitle yazın: 00 01, 01 10, 10 11, 11 00. Genişlikler için sabit bir kural alınırsa bu $3 + 16 = 19$ bittir. Uzunluğu 3 olan bir dizgi hiçbir çizgenin matris kodu değildir, çünkü 3 bir tam kare değildir. 0100 da değildir, çünkü matris simetrik değildir. Listede, numarası en az $n$ olan bir köşe hiçbir şeyi kodlamaz.
:::

::: solution exr:npc-certificates-hand
$k = 2$ için CLIQUE probleminde her ayrıt bir sertifikadır, örneğin $\{0, 1\}$. Doğrulayıcı iki köşenin farklı ve komşu olduğunu test eder. $\overline G$ tümleyeninin ayrıtları 02, 03, 04, 13, 15, 24, 25 ve 35'tir ve 0, 3, 1, 5, 2, 4 bir Hamilton döngüsüdür. Doğrulayıcı her köşenin bir kez geçtiğini ve 03, 31, 15, 52, 24 ve 40 çiftlerinin ayrıt olduğunu test eder. SUBSET-SUM için $7 + 11 + 13 + 19 = 50$: doğrulayıcı dört sayıyı toplar. COMPOSITE için 13 böleni, çünkü $221 = 13 \cdot 17$: doğrulayıcı bölme yapar.
:::

::: solution exr:npc-reduce-hand
Yolun tümleyeninin ayrıtları 13, 14, 15, 24, 25 ve 35'tir. 1, 3, 5 köşeleri $\overline G$ çizgesinin bir kliğidir ve yolda bunlardan hiçbir ikisi komşu değildir, bu yüzden 3 köşeli bir bağımsız küme oluştururlar.
:::

::: solution exr:npc-unary-subset-sum
$N$ girdinin uzunluğu olsun. O zaman $n \le N$ ve $t \le N$ olur. Bölüm 8'deki tablo $O(nt) = O(N^2)$ adım alır, bu yüzden UNARY-SUBSET-SUM problemi P içindedir. Bu, ikili girdiler için işe yaramaz. $t$ sayısını ikiliden birliğe çevirmek girdiyi üstel olarak uzatır, bu yüzden iki kodlama polinom ilişkili değildir ve @prop:npc-encodings uygulanamaz.
:::

::: solution exr:npc-divisor-search
Sertifika $d$ bölenidir. Doğrulayıcı $2 \le d \le y$ koşulunu kontrol eder ve $x$ sayısını $d$ sayısına böler. Bu, bit sayısına göre polinom zaman alır. Çarpanlara ayırma için $[2, x]$ aralığında ikili aramayla $(x, y) \in \text{DIVISOR}$ olan en küçük $y$ değerini $O(\log x)$ çağrıyla bulun. Bu $y$, $x$ sayısının 1'den büyük en küçük bölenidir, yani bir $p$ asalıdır. $p$ sayısını kaydedin, $x$ yerine $x / p$ yazın ve $x = 1$ olana kadar yineleyin. En çok $\log_2 x$ asal çarpan vardır, bu yüzden çağrı sayısı $O((\log x)^2)$ olur.
:::

::: solution exr:npc-preorder
Özdeşlik fonksiyonu polinom zamanda hesaplanır ve $x \in A \iff x \in A$ olur. İkinci kısım için $y_1 \in B$ ve $y_0 \notin B$ seçin. $x \in A$ ise $f(x) = y_1$, aksi hâlde $f(x) = y_0$ olsun. Bir makine $x \in A$ sorusuna polinom zamanda karar verir ve sonra sabit bir dizgi yazar, bu yüzden $f$ bir indirgemedir. $B = \emptyset$ ise $f(x) \in B$ hiçbir zaman olmaz, bu yüzden yalnızca $A = \emptyset$ kümesi $B$ kümesine indirgenir. Aynı biçimde $\{0, 1\}^*$ kümesine yalnızca $\{0, 1\}^*$ indirgenir.
:::

::: solution exr:npc-union-intersection
$(V_A, p_A)$ ve $(V_B, p_B)$ doğrulayıcılar olsun. $A \cup B$ için sertifika bir $b$ biti ile bir $y$ dizgisidir. Doğrulayıcı $b = 0$ ise $V_A(x, y)$ işlemini, $b = 1$ ise $V_B(x, y)$ işlemini $1 + p_A + p_B$ sınırıyla çalıştırır. $A \cap B$ için sertifika, önce $y_1$ uzunluğu yazılarak yazılan bir $(y_1, y_2)$ ikilisidir. Doğrulayıcı $V_A(x, y_1) = 1$ ve $V_B(x, y_2) = 1$ ise kabul eder. İkisi de polinom zamanda çalışır ve ikisi de tanımlar gereğince doğrudur. P için iki makineyi art arda çalıştırın ve cevapları “veya” ya da “ve” ile birleştirin.
:::

::: solution exr:npc-search-ham
$D(G)$ yanlışsa durun. Aksi hâlde $H = G$ olsun ve sırayla her $e$ ayrıtı için, $D(H - e)$ doğruysa $H = H - e$ olsun. Bu $m + 1$ çağrı yapar. Değişmez şudur: $H$ çizgesinin bir Hamilton döngüsü vardır. Sonda bunlardan biri $C$ olsun. $e$, son $H$ çizgesinin bir ayrıtı olsun. Onun denendiği anda $D(H_e - e)$ yanlıştı, bu yüzden $H_e$ çizgesinin her Hamilton döngüsü $e$ ayrıtını kullanır. Son $H$, $H_e$ çizgesinin bir alt çizgesidir, bu yüzden $C$, $H_e$ çizgesinin bir Hamilton döngüsüdür ve $e \in C$ olur. Böylece $H$ çizgesinin her ayrıtı $C$ içindedir ve $H = C$ olur.
:::

::: solution exr:npc-one-tape
Tek şeritli makine $(\Gamma \times \{0, 1\})^k$ alfabesini kullanır: bir hücre $k$ şeridin $k$ simgesini aynı yerde tutar ve her simgeye o şeridin kafasını işaretleyen bir bit eşlik eder. Önce girdiyi bu biçimde, $O(n^2)$ adımda yeniden yazar, bu da $O(t(n)^2)$ eder. Bir adımı benzetmek için kullanılan kısmın sol ucundan sağ ucuna tarar ve işaretlerin altındaki $k$ simgeyi durumunda tutar. Böylece $k$ şeritli makinenin hareketini bilir. Geri tarar, yeni simgeleri yazar ve her işareti bir hücre kaydırır. $k$ şeritli makine her şeritte en çok $t(n)$ hücreyi ziyaret eder, bu yüzden kullanılan kısım $O(t(n))$ hücredir ve benzetilen her adım $O(t(n))$ adıma mal olur. Toplam $O(t(n)^2)$ eder.
:::

::: solution exr:npc-space
Arama bir seferde tek bir $y$ sertifikası tutar, bu en çok $p(n)$ hücre ister, ayrıca $y$ dizgisini bütün dizgiler boyunca sırayla ilerleten bir sayaç tutar. $V(x, y)$ çalışması $q(n)$ adım alır ve en çok $q(n)$ hücre ziyaret eder. Çalışmadan sonra hücreleri temizlenir ve yeniden kullanılır. Böylece bellek alanı $O(p(n) + q(n))$ olur. Zaman yeniden kullanılamaz: $2^{p(n)}$ çalışmanın her biri kendi adımlarına ihtiyaç duyar.
:::

::: solution exr:npc-p-np-conp
$\mathrm{P} = \mathrm{NP}$ olsun. $L \in \mathrm{NP}$ ise $L \in \mathrm{P}$ olur, bu yüzden $\overline L \in \mathrm{P} \subseteq \mathrm{NP}$ ve $L \in \mathrm{coNP}$ elde edilir. $L \in \mathrm{coNP}$ ise $\overline L \in \mathrm{NP} = \mathrm{P}$ olur, bu yüzden $L \in \mathrm{P} \subseteq \mathrm{NP}$. İkinci kısım için $B$ hem NP-tam hem coNP içinde olsun. $A \in \mathrm{NP}$ için $A$ kümesinden $B$ kümesine bir indirgeme aynı zamanda $\overline A$ kümesinden $\overline B$ kümesine bir indirgemedir ve $\overline B \in \mathrm{NP}$ olur. @prop:npc-p-closed gereğince $\overline A \in \mathrm{NP}$, yani $A \in \mathrm{coNP}$. Böylece $\mathrm{NP} \subseteq \mathrm{coNP}$ olur. O zaman $L \in \mathrm{coNP}$ ise $\overline L \in \mathrm{NP} \subseteq \mathrm{coNP}$ olur, yani $L \in \mathrm{NP}$.
:::

::: solution exr:npc-halting
$A \in \mathrm{NP}$ olsun, doğrulayıcısı $V$ ve sınırı $p$ olsun. $x$ için $M_x$, uzunluğu en çok $p(|x|)$ olan her $y$ dizgisini sırayla yazan, $V(x, y)$ işlemini çalıştıran ve sonuç 1 ise duran makine olsun. Hiçbir $y$ işe yaramazsa sonsuza kadar sağa giden bir duruma girer. $f(x) = (M_x, \varepsilon)$ olsun. $M_x$ makinesinin tablosu, $x$ dizgisi içine gömülmüş sabit bir tablodur, bu yüzden $f$ fonksiyonu $|x|$'e göre polinom zamanda hesaplanır. Şimdi $x \in A$, ancak ve ancak bir $y$ işe yarıyorsa doğrudur; bu da ancak ve ancak $M_x$ duruyorsa doğrudur. HALT problemi NP içinde değildir, çünkü karar verilebilir bile değildir [@turing1937].
:::

::: solution exr:npc-edmonds-paper
Edmonds, zorluğu çizgenin büyüklüğüyle yalnızca cebirsel olarak artan bir algoritmaya iyi algoritma der ve bunu, zorluğu üstel olarak artan bariz sonlu aramayla karşılaştırır. Sonra en büyük eşleme için iyi bir algoritma verir. “Cebirsel olarak”, bir polinomla sınırlı demektir, bu yüzden iyi algoritmalar bir problemi P içine yerleştirenlerdir. Tutte-Berge formülü, en büyük eşlemenin $\min_U \frac12 (n + |U| - o(G - U))$ ayrıtı olduğunu söyler. Burada $o(G - U)$, $G - U$ çizgesinin tek sayıda köşesi olan bileşenlerinin sayısıdır. $k$ için bir evet sertifikası $k$ ayrıtlı bir eşlemedir. Bir hayır sertifikası, $\frac12 (n + |U| - o(G - U)) < k$ olan bir $U$ kümesidir ve bileşenlerin taranmasıyla polinom zamanda kontrol edilir. Böylece problem $\mathrm{NP} \cap \mathrm{coNP}$ içindedir.
:::

::: solution exr:npc-hartmanis-paper
Hartmanis ve Stearns, sonsuz bir bit dizisi basan çok şeritli bir makinenin adımlarını sayar. $n$. bit $T(n)$ adım içinde basılıyorsa dizi $S_T$ sınıfındadır. Hiyerarşi teoremleri kabaca şunu söyler: $U$ kendi sınırı içinde hesaplanabiliyorsa ve $T(n)^2 / U(n)$ ifadesinin alt limiti 0 ise $S_U$ sınıfı, $S_T$ içinde olmayan bir dizi içerir. İspat, $T$ sınırı içinde kalan bütün makineler üzerinde köşegenleştirme yapar. Aynı argüman karar problemleri için de işler. $T(n) = 2^n$ ve $U(n) = 2^{3n}$ alın. Büyük $n$ için P içindeki her probleme $2^n$ adımda karar verilir; $2^{3n}$ adımda karar verilen en az bir probleme ise $2^n$ adımda karar verilemez. Bu problem EXP içindedir ve P içinde değildir.
:::

::: solution exr:npc-ladner-paper
$B$ NP-tam olsun ve $\mathrm{P} \ne \mathrm{NP}$ olsun. Ladner kümesi $A = \{x \in B : f(|x|) \text{ çifttir}\}$ kümesidir. Burada $f$, bir makinenin $n$'ye göre polinom zamanda hesapladığı, yavaş büyüyen bir fonksiyondur. $f(n) = 2i$ iken $A$ kümesi, $n$ uzunluklu girdilerde $B$ ile aynıdır. Evre, bir arama $i$. polinom zamanlı makinenin ve $A$ kümesinin farklı cevap verdiği bir girdi bulunca biter. Böyle bir girdi vardır, çünkü yoksa $A$ ve $B$ yalnızca sonlu sayıda girdide farklı olurdu ve $B$ kümesi P içinde olurdu. $f(n) = 2i + 1$ iken $A$ kümesi bu uzunluklarda boştur. Evre, $i$. indirgemenin bir girdide başarısız olduğu görülünce biter. Böyle bir girdi vardır. Yoksa evre hiç bitmez, $A$ kümesi daha büyük bütün uzunluklarda boştur ve bu yüzden P içindedir, indirgeme de $B$ kümesini P içine koyar. Her makine ve her indirgeme başarısız olur, bu yüzden $A \notin \mathrm{P}$ ve $A$ NP-tam değildir. $A$ kümesine üyelik, $B$ için bir sertifika ve polinom zamanda hesaplanan $f(|x|)$ değerini ister, yani $A \in \mathrm{NP}$.
:::

::: solution exr:npc-fortnow-paper
Fortnow, $\mathrm{P} = \mathrm{NP}$ olan ve hızlı algoritmaların bulunduğu bir dünyayı anlatır: en iyi çizelgeler ve tasarımlar kolayca bulunurdu ve veriden öğrenme çok kolaylaşırdı. Açık anahtarlı şifreleme imkânsız olurdu. $\mathrm{P} \ne \mathrm{NP}$ için dört yaklaşımı tartışır. Köşegenleştirme, ispatları her kâhine göre geçerli olduğu için Baker, Gill ve Solovay'ın engeline çarpar. Boole devreleri için alt sınırlar, kısıtlı devreler için güçlü sonuçlar verdi ve sonra Razborov ile Rudich'in doğal ispatlar engeline çarptı. İspat karmaşıklığı yalnızca kısıtlı sistemlerde ispat uzunlukları için alt sınırlar verir. Mulmuley ve Sohoni'nin geometrik yaklaşımı cebirsel geometri ve temsil teorisini kullanır ve hedeften hâlâ uzaktır.
:::

::: solution exr:npc-adder-compute
Makine eldeyi durumunda tutar. $c_0$ ya da $c_1$ durumunda sütunu okur, toplamın bitini yazar ve sağa gider. İlk boşlukta, elde varsa son bir 1 yazar ve durur. Go fonksiyonu `Adder` onu kurar.

```go file=examples/D12/np/turing.go region=turing-adder
d := map[Key]Action{}
sum := map[byte]int{'a': 0, 'b': 1, 'c': 1, 'd': 2}
carry := []string{"c0", "c1"} // the state holds the carry
for c := 0; c <= 1; c++ {
    for sym, s := range sum {
        t := s + c
        d[Key{carry[c], sym}] = Action{carry[t/2], byte('0' + t%2), 1}
    }
}
d[Key{"c0", '_'}] = Action{"done", '_', 1}
d[Key{"c1", '_'}] = Action{"done", '1', 1}
return TM{Start: "c0", Accept: "done", Reject: "no", Delta: d}
```

Test, $n \le 7$ için $n$ bitlik bütün sayı çiftleri üzerinde onu çalıştırır ve her çift için $n + 1$ adım bulur. $x + y$ toplamını olağan biçimde alan tek şeritli bir makinede iki sayı birbirinden uzaktadır. Doğrudan bir makine $y$ sayısının bir bitini getirir, onu $x$ sayısının eşleşen yerine taşır, toplar ve geri döner. Böylece her bit $O(n)$ adıma mal olur ve bütün toplam $O(n^2)$ adım tutar. Sütunlarla kodlama bu işi girdi makineye ulaşmadan önce yapar.
:::
