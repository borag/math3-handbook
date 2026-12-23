---
title: Cook-Levin teoremi
source: content/D12-algorithms/12-cook-levin/02-ckl-cook-levin.md
source_hash: "051264e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir çalışmanın tablosu

$A$, NP içinde bir problem olsun ve @def:npc-verifier içindeki gibi bir $V$ doğrulayıcısı ile bir $p$ polinomu verilsin. Amaç, $A$'dan CNF-SAT'a bir indirgemedir: $A$'nın her $x$ örneği için, ancak ve ancak bir $y$ sertifikası $V$'ye kabul ettiriyorsa sağlanabilir olan bir $\varphi_x$ formülü. Formül, $V$'nin bütün çalışmasını adım adım anlatır. Değişkenleri, şeridin her hücresinin her adımda hangi simgeyi tuttuğunu söyler. Tümceleri ise çalışmanın $x$ ve bir sertifika üzerinde başladığını, $V$'nin kurallarına uyduğunu ve kabul ettiğini söyler.

Bölüm 11'e göre (@exr:npc-one-tape) bir doğrulayıcı tek şeritli bir Turing makinesi olabilir (@def:npc-turing-machine) ve bu kısımda öyledir. Şeridi $x$, yeni bir ayırıcı simge $\#$ ve $y$ ile başlar. $V$, bir $q$ polinomu için $q(n)$ adım içinde durur. Burada $n = |x|$ ve $|y| \le p(n)$'dir. $V$'nin bir konfigürasyonu bir simge satırı olarak yazılır: her hücre şerit simgesini tutar, kafanın altındaki hücre ise $r$ durumu ile $a$ simgesinin $(r, a)$ ikilisini tutar. Satırlar $S = \Gamma \cup (Q \times \Gamma)$ alfabesini kullanır.

::: definition def:ckl-tableau (Tablo)
$M$ tek şeritli bir Turing makinesi, $w$ bir girdi ve $T \ge |w|$ adım sayısı olsun. Satırları $0, \dots, T$ ve her satırda hücreleri $0, \dots, T$ olan tabloya, $M$'nin $w$ üzerinde $T$ adımlık **tablo**su (tableau) denir. $i$. satır, $M$'nin $i$ adım sonraki konfigürasyonudur; $M$ $i$ adımdan daha az adımda durmuşsa son konfigürasyondur.
:::

::: lean def:ckl-tableau
:::

$T$ adımda kafa 0. hücreden en çok $T$ hücre uzaklaşır, bu yüzden bütün çalışmayı $T + 1$ hücre tutar. Durmuş bir makine son satırını tekrarlar, dolayısıyla tabloda tam $T + 1$ satır vardır. Çalışma ancak ve ancak $T$. satır $q_{\mathrm{acc}}$ durumunu tutuyorsa $T$ adım içinde kabul eder. @fig:ckl-tableau içindeki resim, tek sayıda 1 içeren dizgileri kabul eden bir makinenin tablosunu 10 girdisi üzerinde gösterir.

::: figure fig:ckl-tableau {fig=d12-ckl-tableau width=0.8}
Durumları even, odd ve yes olan bir makinenin 10 girdisi üzerindeki tablosu, $T = 3$ adım için. Her satır bir konfigürasyondur ve kafanın altındaki hücre durumu tutar. Bir pencere işaretlenmiştir: bir hücrenin üstündeki üç hücre o hücreyi belirler.
:::

## Pencereler

Bir adım şeridi yalnızca kafanın yakınında değiştirir. Bu yüzden $i + 1$. satırın her hücresi, yalnızca $i$. satırdaki üstündeki üç hücreye bağlıdır.

::: definition def:ckl-window (Pencere)
$i + 1$. satırın $j$. hücresi için **pencere** (window), $i$. satırın içerikleri $a$, $b$, $c$ olan $j - 1$, $j$, $j + 1$ hücreleri ile $i + 1$. satırın $j$. hücresinden oluşur. $0, \dots, T$ dışındaki bir hücre atlanır. $i + 1$. satırın $j$. hücresi $\nu(a, b, c)$ değerini tutuyorsa pencere yasaldır. Burada $\nu$ şu kuraldır:

1. $b = (r, s)$ ise ve $r$ bir durma durumuysa $\nu = b$;
2. $b = (r, s)$ ise ve $\delta(r, s) = (r', s', D)$ ise, kafa hareket edemiyorsa, yani 0. hücrede $D = \mathrm{L}$ ise $\nu = (r', s')$; aksi hâlde $\nu = s'$;
3. $b$ bir şerit simgesiyse, kafa $j$. hücreye giriyorsa $\nu = (r', b)$; bu, $a = (r, s)$ olması ve $\delta(r, s)$'nin sağa gitmesi ya da $c = (r, s)$ olması ve $\delta(r, s)$'nin sola gitmesi demektir; aksi hâlde $\nu = b$.
:::

::: lean def:ckl-window
:::

::: lemma lem:ckl-windows (Pencereler sonraki satırı belirler) {lean="none: the proof checks each window against the step of the machine, and it is long"}
$i$. satır, kafası $h \le T - 1$ hücresinde olan bir $M$ konfigürasyonu olsun. $T + 1$ simgeli bir satır, ancak ve ancak $i$. satırla birlikte bütün pencereleri yasalsa $i$. satırın ardıl konfigürasyonudur.
:::

::: proof
Her pencere alttaki hücreyi üstteki satırın bir fonksiyonu olarak belirler, bu yüzden en çok bir satırın bütün pencereleri yasaldır. Geriye, $i$. satırın ardılı $R'$'nin bütün pencerelerinin yasal olduğunu göstermek kalır. Kafanın $h$'de olduğu bir adım, $h$'ye yeni bir simge yazar ve kafayı $h - 1$ ya da $h + 1$'e taşır ya da $h = 0$'da tutar. $h$ ve kafanın yeni yeri dışındaki hücreler simgelerini korur. Bir $j$ hücresi alın. $j = h$ ise kuralın 1. ya da 2. durumu $R'$'nin hücresini verir. Kafa $h$'den $j$'ye geçiyorsa $h = j - 1$ ya da $h = j + 1$ olur, yani $a$ ya da $c$ kafayı tutar ve 3. durum $(r', b)$ verir. $i$. satırda tek bir kafa vardır, bu yüzden 3. durumun iki kısmı birlikte uygulanmaz. Diğer bütün durumlarda $b$ bir şerit simgesidir, hiçbir komşu kafayı $j$'ye göndermez ve $\nu = b$, $R'$'nin hücresidir. $h \le T - 1$ olduğundan kafa hiçbir zaman $0, \dots, T$ hücrelerinin dışına çıkmaz.
:::

@fig:ckl-windows içindeki resim, bir kural için yasal ve yasal olmayan pencereleri gösterir. $\nu$ kuralı yalnızca $\delta$'ya bağlıdır, bu yüzden $|S|^3$ elemanlı sabit bir tablodur ve büyüklüğü $x$'e bağlı değildir.

::: figure fig:ckl-windows {fig=d12-ckl-windows width=0.95}
$\delta(\text{odd}, 0) = (\text{odd}, 0, \mathrm{R})$ kuralı için pencereler. Soldaki iki pencere yasaldır: kafa boş hücreye girer ve ayrıldığı hücre 0'ı korur. Sağdaki ikisi yasal değildir: kafa kaybolur ve yanında kafa yokken bir simge değişir.
:::

Go paketinde `next` fonksiyonu, $\nu(a, b, c)$ değerini makinenin kurallarından hesaplar; eksik hücreler `nil` olarak verilir.

## Teorem

::: theorem thm:ckl-cook-levin (Cook-Levin) {lean="none: the proof needs the lemma that the windows fix the next row, which this library has not stated yet"}
CNF-SAT, NP-tamdır.
:::

::: proof
CNF-SAT, @prop:ckl-sat-in-np gereğince NP içindedir. $A \in \mathrm{NP}$ olsun; $V$, $p$ ve $q$ yukarıdaki gibi olsun ve $x$, $n = |x|$ olan bir örnek olsun. $T$, $q(n)$ ile $n + 1 + p(n)$ sayılarından büyüğü olsun; böylece $T$, $n$'nin bir polinomudur. Her $i$ satırı, $j$ hücresi ve $s \in S$ simgesi için $\varphi_x$ formülünün bir $z_{i,j,s}$ değişkeni vardır ve bu değişken, $i$. satırın $j$. hücresinin $s$ tuttuğunu söylemek içindir. Tümceleri dört grupta toplanır.

1. Hücreler. Her $i$ ve $j$ için $\bigvee_{s} z_{i,j,s}$ tümcesi ve $s \ne s'$ için $(\neg z_{i,j,s} \vee \neg z_{i,j,s'})$ tümceleri. Böylece her hücre tek bir simge tutar.
2. Başlangıç. Birim tümceler, $0, \dots, n$ hücrelerini $x\#$ üzerindeki başlangıç konfigürasyonuna sabitler; 0. hücrede $(q_0, \cdot)$ ikilisi bulunur. $\#$ simgesinden sonraki $p(n)$ serbest hücrenin her biri $0$, $1$ ya da $\sqcup$ tutar ve $(\neg z_{0,j,\sqcup} \vee z_{0,j+1,\sqcup})$ tümcesi bir boşluktan sonra bit gelmesini yasaklar. Diğer bütün hücreler $\sqcup$ tutar.
3. Hareketler. Her $i < T$, her $j$ hücresi ve en çok bir kafa içeren her $a, b, c$ üçlüsü için $(\neg z_{i,j-1,a} \vee \neg z_{i,j,b} \vee \neg z_{i,j+1,c} \vee z_{i+1,j,\nu(a,b,c)})$ tümcesi; eksik hücrelerin literalleri çıkarılır. Bu tümce, $i + 1$. satırın $j$. hücresindeki pencerenin yasal olduğunu söyler.
4. Kabul. $\bigvee_{j,a} z_{T,j,(q_{\mathrm{acc}},a)}$ tümcesi.

$S$ alfabesi $V$ tarafından sabitlenir, bu yüzden $\varphi_x$'in $O(T^2)$ değişkeni ve $O(T^2)$ tümcesi vardır; tümcelerin her birinde $O(1)$ literal bulunur, 1. ve 4. gruplarda ise $O(T)$ literal bulunur. $i$, $j$ ve simgeler üzerindeki döngüler onu $n$'ye göre polinom zamanda yazar.

$V$'nin, $|y| \le p(n)$ olan bir $y$ için $x\#y$'yi kabul ettiğini varsayın. Her değişkene, $V$'nin $x\#y$ üzerindeki $T$ adımlık tablosundaki değerini verin. 1. ve 2. gruplar bu tablo için sağlanır. 3. grup @lem:ckl-windows gereğince sağlanır, çünkü kafa $i$. satırda $\le i$ olan bir hücrede kalır. 4. grup sağlanır, çünkü $V$, $q(n) \le T$ adım içinde kabul eder. Demek ki $\varphi_x$ sağlanabilirdir.

Tersine, bir atama $\varphi_x$'i sağlasın. 1. gruba göre her hücre bir simgeyle dolar. 2. gruba göre 0. satır, $x\#y$ üzerindeki başlangıç konfigürasyonudur; burada $y$, serbest hücrelerin ilk boşluğundan önceki bit dizgisidir. 3. grup ve @lem:ckl-windows gereğince, $i$ üzerinden tümevarımla, $i = 1, \dots, T$ için $i$. satır $V$'nin $i$ adım sonraki konfigürasyonudur. 4. gruba göre $V$, $x\#y$'yi kabul etmiştir, yani $x \in A$. Dolayısıyla ancak ve ancak $\varphi_x$ sağlanabilirse $x \in A$ olur ve $A \le_p$ CNF-SAT elde edilir.
:::

Bu sonuca **Cook-Levin teoremi** (Cook-Levin theorem) denir. İspatı, $A$ hakkında doğrulayıcısından başka hiçbir şey kullanmaz. Teoremin gücü buradan gelir: NP tanımını tek bir somut probleme dönüştürür. Sertifika, 0. satırın serbest hücreleri olarak görünür. Formül “bu hücreleri doldurmanın bir yolu kabule götürür” der ve sağlayan bir atama onları doldurur.

Go'daki `NewTableau` fonksiyonu, bir makine, bir girdi, serbest hücre sayısı ve $T$ için $\varphi_x$'i yazar. Sertifikaları tek bir sabit uzunlukta alır, bu yüzden serbest hücreleri yalnızca bit tutar. Testler formülü iki makine ve uzunluğu en çok 3 olan bütün girdiler için kurar ve `DPLL` ile, formülün ancak ve ancak makine $T$ adım içinde kabul ettiğinde sağlanabilir olduğunu kontrol eder. Eşlik makinesinin 1 girdisi için formülün $T = 2$ iken 1984, $T = 4$ iken 7516 ve $T = 8$ iken 29 548 tümcesi vardır. $T$ iki katına çıkınca sayı yaklaşık dört katına çıkar; $O(T^2)$ sınırı da bunu söyler. Yapı polinomdur ama pratikte bir probleme karar vermenin yolu değildir.

::: check chk:ckl-cook-levin
1. $p(n) = n$ ise, $q(n) = n^2$ olan bir doğrulayıcının tablosunda $n = 10$ için kaç satır ve kaç hücre vardır?
2. 2\. grubun tümceleri neden bir boşluktan sonra bit gelmesini yasaklamalıdır?
3. $V$ her sertifikayı reddettiğinde $\varphi_x$'in hangi tümcesi sağlanmaz?
:::
