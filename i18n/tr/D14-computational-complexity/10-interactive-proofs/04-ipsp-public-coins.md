---
title: Açık paralar
source: content/D14-computational-complexity/10-interactive-proofs/04-ipsp-public-coins.md
source_hash: "09a07464"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Arthur ve Merlin

Paralar açık olduğunda iki oyuncuya adlarını L. Babai verdi [@babai1985]. Kral Arthur para atar ve polinom zamanı vardır. Büyücü Merlin her şeyi hesaplayabilir ve yalan söyleyebilir. Bir **açık paralı protokol**de (protocol with public coins) Arthur'un her mesajı, son mesajından beri attığı bütün paralardan oluşur. Son mesajdan sonra deterministik bir makine girdiyi ve bütün mesajları okur ve polinom zamanda karar verir. Demek ki Merlin, Arthur'un geçmişteki bütün paralarını bilir, gelecektekilerin ise hiçbirini bilmez.

İki mesajın iki sırası iki sınıf verir.

::: definition def:ipsp-am (MA ve AM) {lean="none: Mathlib has no classes defined by coins"}
$A$ bir küme, $q$, $q(n) \geq 1$ olan bir polinom ve $D \in \mathrm{P}$ olsun. Uzunluğu $n$ olan bir $x$ girdisi için $r$, $\{0, 1\}^{q(n)}$ içinde düzgün dağılsın ve $y$, $\{0, 1\}^{q(n)}$'yi tarasın.

1. Bir $q$ ve bir $D$ için şunlar geçerliyse $A$, **MA sınıfı** (class MA) içindedir: $x \in A$ için $\Pr_r[\langle x, r y \rangle \in D] \geq \frac23$ olan bir $y$ vardır ve $x \notin A$ için her $y$, $\Pr_r[\langle x, r y \rangle \in D] \leq \frac13$ koşulunu sağlar.
2. Bir $q$ ve bir $D$ için şu geçerliyse $A$, **AM sınıfı** (class AM) içindedir: en az bir $y$ için $\langle x, r y \rangle \in D$ olmasının $r$ üzerinden olasılığı $x \in A$ için en az $\frac23$, $x \notin A$ için en çok $\frac13$'tür.
:::

$\mathrm{MA}$'da önce Merlin yazar, sonra Arthur mesajı paralarla test eder. $\mathrm{AM}$'de önce Arthur paraları gönderir, dolayısıyla Merlin'in $y$'si $r$'ye bağlı olabilir. $\langle x, ry \rangle \in D$ ise $y$'nin $r$ *için iyi* olduğunu söyleriz. $r$ ve $y$ kelimelerinin uzunlukları farklı iki polinom da olabilir: kısa olanı doldurun ve $D$ eklenen harfleri yok saysın. Arthur paralarını yok sayarsa $\mathrm{NP} \subseteq \mathrm{MA}$, Merlin'in mesajını yok sayarsa $\mathrm{BPP} \subseteq \mathrm{MA}$ elde ederiz. Her iki sınıf da $\mathrm{IP}$ içindedir. $\mathrm{AM}$ için doğrulayıcı paralarını sorusu olarak gönderir. $\mathrm{MA}$ için boş bir soru sorar ve sonra cevabı paralarıyla test eder.

::: lemma lem:ipsp-votes (Küçük hata) {lean="none: a statement about classes with coins"}
$s$, $s(n) \geq 1$ olan bir polinom olsun. $\mathrm{MA}$ ya da $\mathrm{AM}$ içindeki bir kümenin, hatası en çok $2^{-s(n)}$ olan aynı türden bir protokolü vardır. $\mathrm{MA}$ için $y$'nin uzunluğu değişmez.
:::

::: proof
Arthur $t = 18 s(n)$ bağımsız $r_1, \dots, r_t$ rastgele seçim kelimesi kullanır ve oyları sayar. $\mathrm{MA}$'da aynı $y$, $t$ kelimenin hepsiyle test edilir. $\mathrm{AM}$'de Merlin $y_1, \dots, y_t$ ile cevap verir ve $y_i$, $r_i$ için iyiyse $i$ numaralı oy “evet”tir. En iyi Merlin “evet” oyunu tam olarak, iyi bir kelimenin var olduğu $i$'ler için alır ve bu $t$ olay bağımsızdır, çünkü $i$ numaralı olay yalnızca $r_i$'ye bağlıdır. Her iki durumda da “evet” oranının, ortalamasından yanlış yönde $\frac16$ ya da daha fazla farklı olmasının olasılığı @thm:hoeffding gereğince en çok $e^{-2t/36} = e^{-s(n)}$'dir. (Oran $\frac12$'den büyükse kabul edin.)
:::

## Mesajların sırası

::: theorem thm:ipsp-am-pi-two (Babai) {lean="none: Mathlib has no such classes and no polynomial hierarchy"}
$\mathrm{MA} \subseteq \mathrm{AM} \subseteq \Pi_2^p$.
:::

Birinci kapsamanın fikri: bir yalancı $r$'yi önce görürse bir şey kazanır, ama yalnızca $2^{q}$ mesaj vardır ve $2^{-q}$'nun altındaki bir hata bunların hepsini karşılar. İkinci kapsama için, @thm:bppr-sigma-two içindeki gibi, bir kümenin kaydırmalarını kullanırız.

::: proof
*MA, AM içindedir.* $A \in \mathrm{MA}$ olsun ve $q = q(n)$, $y$'nin uzunluğu olsun. @lem:ipsp-votes gereğince hatanın en çok $2^{-q-2}$ olduğunu varsayabiliriz. Şimdi Arthur önce $r$ paralarını göndersin. $x \in A$ için eski protokolün $y$ kelimesi en az $1 - 2^{-q-2} \geq \frac34$ olasılıkla $r$ için iyidir. $x \notin A$ için sabit her $y$, en çok $2^{-q-2}$ olasılıkla $r$ için iyidir. $2^q$ kelimenin hepsi üzerinden birleşim sınırı, en az bir $y$'nin $r$ için iyi olmasının olasılığının en çok $\frac14$ olduğunu söyler.

*AM, $\Pi_2^p$ içindedir.* $A \in \mathrm{AM}$ olsun ve protokolü $p = p(n) \geq 1$ para kullansın. $90p$ oyla protokolün $m = 90p^2$ parası olur ve hatası, @thm:bppr-sigma-two içindeki gibi, en çok $e^{-5p} < \frac1m$'dir. $S_x \subseteq \{0, 1\}^m$, iyi bir $y$'si olan $r$'lerin kümesi olsun. Şunu iddia ediyoruz:
$$ x \in A \iff \forall u_1, \dots, u_m \; \exists r, y_1, \dots, y_m : \; y_i \text{ şunun için iyidir: } r \oplus u_i \text{, bütün } i \leq m , $$ {#eq:ipsp-pi-two}
burada bütün $u_i$'lerin ve $r$'nin uzunluğu $m$'dir. Niceleyicilerden sonraki parçaya polinom zamanda karar verilir. Demek ki, bütün bloklar aynı uzunluğa getirildikten sonra (@prop:phie-rules), iddia $A \in \Pi_2^p$ verir.

$x \in A$ olsun ve $u_1, \dots, u_m$ verilmiş olsun. Rastgele bir $r$ için her $r \oplus u_i$ kelimesi düzgün dağılır, dolayısıyla $\frac1m$'den küçük olasılıkla $S_x$ dışındadır. Birleşim sınırı gereğince bir $r$ için $m$ tane $r \oplus u_i$ kelimesinin hepsi $S_x$ içindedir. Her biri için iyi bir $y_i$ alın.

$x \notin A$ olsun. O zaman $S_x$'in $\frac{2^m}{m}$'den az elemanı vardır. $u_1, \dots, u_m$'yi rastgele seçin. Sabit bir $r$ için $m$ tane $r \oplus u_i$ kelimesinin hepsi $m^{-m}$'den küçük olasılıkla $S_x$ içindedir. $2^m$ tane $r$ kelimesi vardır ve $2^m m^{-m} < 1$ olur. Demek ki öyle $u_1, \dots, u_m$ vardır ki hiçbir $r$ için kaydırılmış kelimelerin hepsi $S_x$ içinde değildir ve @eq:ipsp-pi-two içindeki sağ taraf yanlıştır.
:::

@fig:ipsp-classes bu sınıfları $\mathrm{IP}$ ile birlikte gösterir. Protokoldeki bir değişiklik $\mathrm{MA}$ için $1$ tamlığını verir (@exr:ipsp-perfect) ve o zaman $\mathrm{MA} \subseteq \Sigma_2^p$ de çıkar.

::: figure fig:ipsp-classes {fig=d14-ipsp-classes width=0.9}
Bu bölümün sınıfları. Bir çizgi bir sınıftan onu içeren bir sınıfa yukarı doğru gider. Bütün bu kapsamaların ispatları bu kitaptadır.
:::

## Sabit sayıda tur

Daha çok mesaj, örneğin AMAM sırasıyla, daha çok küme vermez. Bunu Babai ve S. Moran ispatladı [@babaimoran1988].

::: theorem thm:ipsp-babai-moran (Babai, Moran) {lean="none: a statement about games with coins"}
$k$ bir sabit olsun. Bir kümenin tamlığı $\frac23$ ve sağlamlık hatası $\frac13$ olan, $k$ mesajlı ve açık paralı bir protokolü varsa küme $\mathrm{AM}$ içindedir.
:::

Fikir, MA ile AM'nin yer değiştirmesinin daha uzun bir oyunun içinde kullanılmasıdır (@fig:ipsp-swap). Bir yer değiştirmeden sonra oyunun geri kalanı birçok kopyada oynanmalıdır. Bir oyunun ortasında bir hatadan söz edemeyiz, bu yüzden bir puanın ortalamasıyla çalışırız.

::: figure fig:ipsp-swap {fig=d14-ipsp-swap width=1}
Bir yer değiştirme. AMAM sırasında iki ve üç numaralı mesajlar yer değiştirir. Arthur bir kelimenin yerine $l$ kelime gönderir ve Merlin oyunun sonunu $l$ kez oynar. Aynı oyuncunun komşu mesajları tek bir mesaj olur.
:::

*Puanlı oyunlar.* Bir oyunun sonunda deterministik bir makine $x$'ten ve bütün mesajlardan polinom zamanda $0$ ile $1$ arasında bir rasyonel sayı, yani *puanı* hesaplar. Oyunun *değeri*, Merlin en iyi oynarsa ortalama puandır: sondan geriye gidin, Arthur'un kelimeleri üzerinden ortalamayı ve Merlin'in kelimeleri üzerinden en büyük değeri alın. Bir protokol, puanları $0$ ve $1$ olan bir oyundur ve değeri en büyük kabul olasılığıdır.

::: lemma lem:ipsp-copies (Bağımsız oyunlar) {lean="none: a statement about games with coins"}
$l$ oyunu aynı anda, bağımsız paralarla oynayın ve puan $l$ puanın ortalaması olsun. O zaman değer, $l$ değerin ortalamasıdır. Demek ki bir oyunun $l$ kopyası için değer, bir kopyanın değeridir.
:::

::: proof
Sondan geriye gidin. Ortalama puan $l$ terimin bir toplamıdır ve $j$ numaralı terim yalnızca $j$ numaralı oyunun mesajlarına bağlıdır. Bağımsız kelimeler üzerinden ortalama her terimde ayrı alınır. $j$ numaralı terimi yalnızca $y^j$'ye bağlı olan bir toplamın $(y^1, \dots, y^l)$ üzerinden en büyük değeri, en büyük değerlerin toplamıdır. Demek ki toplam bu biçimini birinci mesaja kadar korur.
:::

::: proof {of=thm:ipsp-babai-moran}
*Bir yer değiştirme.* Merlin'in $q$ harfli $y$'yi gönderdiği, sonra Arthur'un $r$'yi gönderdiği ve ardından oyunun geri kalanının geldiği bir oyunu ele alın. $g(y, r) \in [0, 1]$, geri kalanın değeri olsun. Bütün oyunun değeri $v = \max_y \mathbb{E}_r \, g(y, r)$'dir. Yeni oyunda Arthur bağımsız $r^1, \dots, r^l$ kelimelerini gönderir, sonra Merlin tek bir $y$ kelimesi gönderir ve sonra geri kalanı aynı anda $l$ kez oynarlar; $j$ numaralı kopya $y$ ve $r^j$'den sonradır. Puan ortalamadır. @lem:ipsp-copies gereğince yeni değer şudur:
$$ v' = \mathbb{E}_{r^1, \dots, r^l} \, \max_y \, \frac1l \sum_{j=1}^{l} g(y, r^j) . $$
Merlin eski oyunun en iyi $y$'sini kullanırsa $v$ ortalamasını elde eder. Demek ki $v' \geq v$ olur. Sabit bir $y$ için $g(y, r^j)$ terimleri bağımsızdır, $[0, 1]$ içindedir ve ortalamaları en çok $v$'dir. @thm:hoeffding gereğince aritmetik ortalamaları en çok $e^{-2 \delta^2 l}$ olasılıkla $v + \delta$'nın üzerindedir. $y$ üzerinden birleşim sınırı gereğince ve puanlar en çok $1$ olduğundan
$$ v \leq v' \leq v + \delta + 2^q e^{-2 \delta^2 l} . $$ {#eq:ipsp-exchange}
olur. $y$'den önce başka mesajlar gelirse bu, o mesajların her değeri için, dolayısıyla onlar üzerinden ortalamalar ve en büyük değerler için de geçerlidir.

*Bütün yer değiştirmeler.* $j$ bir sabit olmak üzere, sıra $2j$ mesajlı AMAM...AM olacak şekilde boş mesajlar ekleyin. $j \geq 2$ ise $2$ ve $3$ numaralı mesajların yerlerini değiştirin. Şimdi $1$ ve $2$ numaralı mesajlar Arthur'a, $3$ ve $4$ numaralılar Merlin'e aittir. Bunları birleştirin. Yeni oyunun $2j - 2$ mesajı vardır. $j - 1$ yer değiştirmeden sonra sıra AM olur.

Her yer değiştirmede $q$, $2$ numaralı mesajın o andaki uzunluğu olsun ve $\delta = \frac{1}{24j}$ ile $l = 288 j^2 \, (q + \lceil \log 24j \rceil)$ olsun. O zaman $2 \delta^2 l \geq q + \log 24j$ olur, dolayısıyla @eq:ipsp-exchange içindeki son terim en çok $\delta$'dır. Bütün yer değiştirmeler birlikte değeri en çok $(j - 1) \cdot 2\delta < \frac1{12}$ kadar yükseltir. Demek ki son oyunun değeri kümenin elemanları için en az $\frac23$, eleman olmayanlar için en çok $\frac13 + \frac1{12} = \frac5{12}$'dir.

*Uzunluk.* Bütün mesajların en çok $L$ harfi varsa bir yer değiştirmeden sonra en çok $(l + 1) L$ harfleri vardır ve $l$, $L$'ye göre en çok doğrusaldır. Demek ki sabit sayıda yer değiştirmeden sonra uzunluk hâlâ $n$'ye göre bir polinomdur; puan için gereken zaman da öyledir.

*Puanlardan kabule.* Son oyunun $80$ kopyasını aynı anda oynayın ve ortalama puan en az $\frac12$ ise kabul edin. $i$ numaralı kopyanın en iyi puanı yalnızca Arthur'un bu kopya için olan kelimesine bağlıdır. Demek ki bunlar $[0, 1]$ içinde, ortalaması $v$ olan $80$ bağımsız sayıdır. Burada $v$, $\frac12$'den en az $\frac1{12}$ kadar farklıdır. @thm:hoeffding gereğince hata en çok $e^{-160/144} = 0.329\ldots < \frac13$'tür.
:::

Burada yer değiştirmelerin sayısı bir sabit olmalıdır. Bir yer değiştirme mesajların uzunluğunun karesini alabilir. $\log n$ yer değiştirmeden sonra uzunluk $n^{n}$ olabilirdi ve Arthur onu okuyamazdı.

Bu kısmın ispatları görelileşir: her makineye aynı kâhini koyun.

::: check chk:ipsp-public-coins
1. Merlin cevap vermeden önce $t$ rastgele seçim kelimesinin hepsini gördüğü hâlde, bir $\mathrm{AM}$ protokolünün $t$ kopyası arasındaki bir oylama neden işler?
2. Hata yalnızca $\frac13$ ise $\mathrm{MA} \subseteq \mathrm{AM}$ ispatının hangi parçası geçersiz kalır?
3. MAMA sırasındaki ilk yer değiştirmeden sonra Arthur ve Merlin hangi sırayla konuşur?
:::
