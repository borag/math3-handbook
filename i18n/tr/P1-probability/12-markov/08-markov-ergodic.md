---
title: Uzun dönemler, tersinirlik ve PageRank
source: content/P1-probability/12-markov/08-markov-ergodic.md
source_hash: "f6280edb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yakınsama teoremi tek bir $n$ zamanı hakkındadır. Bir zincirin tek bir uzun yolu da bilgi taşır: yolun bir durumda geçirdiği zaman oranı. Bu kısım, bu oranın durağan olasılığa yakınsadığını gösterir. Sonra birçok zincirin durağan dağılımını bulmak için hızlı bir yol verir ve web sayfalarını sıralayan zincirle biter.

## Ergodik teorem

::: theorem thm:markov-ergodic (Markov zincirleri için ergodik teorem) {lean="none: this library has only the convergence of the means for an aperiodic chain, not the convergence with probability 1"}
$(X_n)$, sonlu bir $S$ kümesi üzerinde, $\pi$ durağan dağılımına sahip indirgenemez bir zincir olsun ve başlangıç dağılımı herhangi biri olsun. Her $f : S \to \mathbb{R}$ fonksiyonu için 1 olasılıkla şu yakınsama geçerlidir:
$$ \frac1n \sum_{t=0}^{n-1} f(X_t) \to \sum_{i \in S} \pi(i) f(i) \qquad (n \to \infty) . $$ {#eq:markov-ergodic}
Özel olarak, $t < n$ olup $X_t = i$ olan zamanların oranı $\pi(i) = \frac{1}{\mathbb{E}_i[T_i]}$ değerine yakınsar.
:::

::: proof (Taslak)
$f$'yi bir $k$ durumunun gösterge fonksiyonu alın; genel bir $f$ bunların bir bileşimidir. $\tau_1 < \tau_2 < \cdots$, $k$ durumuna yapılan ziyaretlerin zamanları olsun. Sonlu indirgenemez bir zincir kalıcı olduğundan bu zamanlar 1 olasılıkla sonludur. Her ziyarette @prop:markov-restart gereğince, $k$'dan çıkan gezintilerin $\tau_{r+1} - \tau_r$ uzunlukları bağımsızdır ve her birinin dağılımı $\mathbb{P}_k$ altında $T_k$'nın dağılımıdır; @exr:markov-excursions alıştırması bunu ispatlar. Ortalaması $\mathbb{E}_k[T_k]$, @lem:markov-geometric-tail gereğince sonludur. Güçlü büyük sayılar yasası (@thm:strong-law) gereğince 1 olasılıkla $\frac{\tau_r}{r} \to \mathbb{E}_k[T_k]$ olur. $V_n$, $n$ zamanından önce $k$'ya yapılan ziyaret sayısı olsun; böylece $\tau_{V_n} < n \le \tau_{V_n + 1}$ olur. $\infty$'a giden $V_n$'ye bölün:
$$ \frac{\tau_{V_n}}{V_n} < \frac{n}{V_n} \le \frac{\tau_{V_n + 1}}{V_n + 1} \cdot \frac{V_n + 1}{V_n} . $$
İki taraf da $\mathbb{E}_k[T_k]$ değerine yakınsar; dolayısıyla @eq:markov-kac gereğince $\frac{V_n}{n} \to \frac{1}{\mathbb{E}_k[T_k]} = \pi(k)$ olur.
:::

Teorem indirgenemezliği ister ama aperiyodikliği istemez. Ehrenfest zinciri, $X_n$'nin dağılımı yakınsamasa da uzun dönemde zamanının $\frac38$ oranını 1 durumunda geçirir. Teorem, bağımlı bir dizi için büyük sayılar yasasıdır ve Markov'un 1906'da istediği sonuçtur.

`TestOccupationMatchesStationary` testi hava durumu zincirini $10^6$ gün çalıştırır. Güneşli, bulutlu ve yağmurlu günlerin oranları $0.4562$, $0.2823$ ve $0.2614$ çıkar; karşılığı $0.4565$, $0.2826$ ve $0.2609$'dur. $\pi$'ye havanın uzun dönem dağılımı demenin nedeni budur.

Bölüm 11'deki merkezî limit teoreminin zincirler için de bir sürümü vardır. Sonlu indirgenemez bir zincir için $\frac1n \sum_{t<n} f(X_t) - \sum_i \pi(i) f(i)$ hatası $\sqrt n$ ile çarpıldığında dağılımda bir normal dağılıma yakınsar. Varyansı $f$'nin $\pi$ altındaki varyansı değildir: tüm $s$ gecikmeleri için $f(X_t)$ ile $f(X_{t+s})$ arasındaki korelasyonları da içerir. Bunu ispatsız veriyoruz; notlar bir kaynak gösterir.

Ergodik teorem, Markov zinciri Monte Carlo'nun temelidir. Çok büyük bir $S$ kümesi üzerinde $\sum_i \pi(i) f(i)$ ortalamasını hesaplamak için durağan dağılımı $\pi$ olan bir zincir kurun, onu çalıştırın ve yol boyunca $f$'nin ortalamasını alın. Bölüm 13 böyle zincirler kurar.

## Tersinir zincirler

$\pi P = \pi$ denklemini çözmek, her durum için bir denklem çözmek demektir. Birçok zincir, her durum çifti için bir denklem içeren daha güçlü bir koşulu sağlar ve bu denklemleri çözmek çoğu zaman kolaydır.

::: definition def:reversible-chain (Tersinir zincir)
Bir $\pi$ dağılımı şu eşitlikleri sağlıyorsa, $\pi$ dağılımının $P$ için **ayrıntılı denge** (detailed balance) denklemlerini sağladığı söylenir:
$$ \pi(i) \, P(i, j) = \pi(j) \, P(j, i) \quad \text{şu durumların hepsi için: } i, j . $$ {#eq:markov-detailed-balance}
Bir zincir, @eq:markov-detailed-balance denklemini sağlayan bir $\pi$ dağılımına sahipse **tersinir** (reversible) zincirdir.
:::

::: lean def:reversible-chain
:::

::: proposition prop:detailed-balance-stationary (Ayrıntılı denge bir durağan dağılım verir)
$\pi$, $P$ için ayrıntılı dengeyi sağlıyorsa $\pi$ durağandır. Ayrıca $\pi$'den başlayan zincir, zamanda ileri ve geri aynı görünür: her $n$ için $(X_n, X_{n-1}, \dots, X_0)$ yolunun dağılımı $(X_0, X_1, \dots, X_n)$ yolununkiyle aynıdır.
:::

::: proof
@eq:markov-detailed-balance denklemini $i$ üzerinden toplayın: $j$ satırının toplamı 1 olduğundan $\sum_i \pi(i) P(i, j) = \pi(j) \sum_i P(j, i) = \pi(j)$ olur. İkinci iddia için @eq:markov-path ve ayrıntılı dengeyi her seferinde bir çarpana uygulayın:
$$ \pi(i_0) P(i_0, i_1) \cdots P(i_{n-1}, i_n) = P(i_1, i_0) \, \pi(i_1) P(i_1, i_2) \cdots P(i_{n-1}, i_n) = \cdots = \pi(i_n) P(i_n, i_{n-1}) \cdots P(i_1, i_0) . $$
Sol taraf, $X_0, \dots, X_n$ yolunun $i_0, \dots, i_n$ olma olasılığıdır; sağ taraf ise bu dizinin ters çevrilmiş $i_n, \dots, i_0$ yolu olma olasılığıdır.
:::

::: lean prop:detailed-balance-stationary
:::

Sözle söylersek, @eq:markov-detailed-balance denklemi durağan durumda $i$'den $j$'ye akışın, her çift için, $j$'den $i$'ye akışa eşit olduğunu söyler. Ehrenfest zinciri tersinirdir: $\binom{M}{k} 2^{-M} \frac{M - k}{M} = \binom{M}{k+1} 2^{-M} \frac{k + 1}{M}$ olur, bu da @ex:markov-ehrenfest-stationary örneğinin ikinci özdeşliğidir. Kumarbazın iflası gibi yalnızca komşu tam sayılar arasında hareket eden her zincir bu biçimdedir.

Hava durumu zinciri tersinir değildir. Durağan dağılımının akışları şöyledir:
$$ \pi(0) P(0, 1) = \tfrac{21}{46} \cdot 0.2 = \tfrac{4.2}{46} , \qquad \pi(1) P(1, 0) = \tfrac{13}{46} \cdot 0.3 = \tfrac{3.9}{46} . $$
Güneşli günlerin bulutlu güne dönüşmesi, bulutlu günlerin güneşli güne dönüşmesinden daha sıktır. Bulutludan yağmurluya ve yağmurludan güneşliye akışlar da geri akışları aynı $\frac{0.3}{46}$ kadar aşar. Böylece havanın net bir dolaşımı vardır: güneşli, bulutlu, yağmurlu, güneşli. Durağan havanın geriye doğru oynatılan filmi, ileri oynatılan filminden farklı görünürdü.

## Çizgeler üzerinde rastgele yürüyüşler

::: example ex:markov-graph-walk (Bir çizge üzerindeki yürüyüşün durağan dağılımı)
$G$, ayrıt kümesi $E$ olan sonlu bağlantılı bir çizge olsun ve yürüyüş $u$'dan, düzgün seçilen bir komşuya geçsin. Şunu tanımlayın:
$$ \pi(u) = \frac{\deg u}{2 |E|} . $$
Bu bir dağılımdır, çünkü derecelerin toplamı el sıkışma lemması (@thm:handshake) gereğince $2|E|$'dir. Her $uv$ ayrıtı için $\pi(u) P(u, v) = \frac{\deg u}{2|E|} \cdot \frac{1}{\deg u} = \frac{1}{2|E|}$ olur ve bu $u$ ile $v$ için simetriktir. Ayrıt olmayan bir çift için @eq:markov-detailed-balance denkleminin iki tarafı da 0'dır. Yani yürüyüş tersinirdir ve @prop:detailed-balance-stationary gereğince $\pi$ onun durağan dağılımıdır. Yürüyüş indirgenemez olduğundan $\pi$ tek durağan dağılımdır ve yürüyüş zamanının $\frac{\deg u}{2|E|}$ oranını $u$'da geçirir. @fig:random-walk-graph içindeki resim, dereceleri $2, 2, 4, 3, 3, 2$ olan, 6 köşeli ve 8 ayrıtlı bir çizgeyi gösterir. $10^5$ adımda her köşedeki zaman oranı ile $\frac{\deg u}{16}$ arasındaki fark $0.005$'ten küçüktür.
:::

::: figure fig:random-walk-graph {fig=p1-random-walk-graph width=1}
(a) 6 köşeli ve 8 ayrıtlı bir çizge; her köşe derecesini gösterir. (b) Rastgele yürüyüşün $10^5$ adımda her köşede geçirdiği zaman oranı (çubuklar) ve durağan dağılım $\frac{\deg u}{16}$ (kesik çizgiler). Derecesi 4 olan köşe en büyük payı alır: $\frac{4}{16} = 0.25$.
:::

Dağılım, derecelerin ötesinde çizgenin biçimine bağlı değildir. @eq:markov-kac ile bu, hesap yapmadan dönüş zamanlarını verir. Bir at boş bir satranç tahtasında, her adımda yasal hamleleri arasından düzgün seçilen bir kareye gider. Atın çizgesinin 64 köşesi ve 168 ayrıtı vardır ve tahtanın köşesindeki bir karenin derecesi 2'dir. Yani tahtanın köşesinden başlayan bir at, ortalama olarak $\frac{2 \cdot 168}{2} = 168$ hamlede oraya geri döner.

## PageRank

1998'de Sergey Brin ve Larry Page, web sayfalarını bir Markov zinciriyle sıraladı [@brin1998]. Rastgele bir gezgin bir sayfayı okur, sonra onun bağlantılarından birini düzgün seçerek izler. Gezgin bir sayfada sık bulunuyorsa, yani sayfanın durağan olasılığı büyükse sayfa önemlidir. İki sorun çıkar. Bağlantısı olmayan bir sayfa gezgini hapseder ve web indirgenemez değildir. Brin ve Page ikisini de bir sıçramayla çözdü: her adımda gezgin $d$ olasılıkla bir bağlantıyı izler, $1 - d$ olasılıkla tüm $m$ sayfa arasından düzgün seçilen bir sayfaya sıçrar. Bağlantısı olmayan bir sayfa onu düzgün seçilen bir sayfaya gönderir. Bağlantısı olan bir $i$ sayfası için matris şudur:
$$ G(i, j) = \frac{1 - d}{m} + d \, \frac{\mathbb{1}[i \text{ sayfasından şu sayfaya bağlantı var: } j]}{\text{şu sayfadaki bağlantı sayısı: } i} $$
Bağlantısı olmayan bir sayfa için $G(i, j) = \frac1m$ olur. $d < 1$ için $G$'nin her elemanı pozitiftir; dolayısıyla zincir indirgenemez ve aperiyodiktir. @thm:stationary-exists-unique gereğince tek bir durağan dağılımı vardır, bu PageRank'tir ve @thm:markov-convergence gereğince kuvvet yinelemesi (@alg:power-iteration) onu her başlangıçtan bulur; hata en fazla $C d^n$'dir (@exr:markov-pagerank-rate). Brin ve Page $d = 0.85$ kullandı. `Google` fonksiyonu matrisi kurar.

::: example ex:markov-pagerank (Altı sayfalık bir web)
Altı sayfayı $0, \dots, 5$ diye numaralayın. 0 numaralı sayfa 1 ve 2'ye, 1 numaralı sayfa 2'ye, 2 numaralı sayfa 0'a, 3 numaralı sayfa 0, 2 ve 4'e, 4 numaralı sayfa 3 ve 5'e bağlantı verir; 5 numaralı sayfada bağlantı yoktur. $d = 0.85$ ile kuvvet yinelemesi $10^{-12}$ toleransıyla 52 adımda durur ve PageRank şudur:
$$ (0.3347, \ 0.1747, \ 0.3381, \ 0.0526, \ 0.0473, \ 0.0526) . $$
0, 1 ve 2 numaralı sayfalar yalnızca birbirine bağlantı verir; bu yüzden gezgin sıçrayana kadar bunların arasında kalır ve PageRank toplamının yaklaşık $\%85$'i bu sayfalara düşer. 2 numaralı sayfa birinci sıradadır: üç sayfadan bağlantı alır. `TestPageRank` testinin $10^6$ adım çalıştırdığı rastgele bir gezgin, ergodik teoremin dediği gibi zamanının $0.3347$, $0.1753$, $0.3382$, $0.0525$, $0.0472$, $0.0521$ oranlarını sayfalarda geçirir.
:::

::: pitfall pit:markov-detailed-balance-not-needed
Ayrıntılı denge bir durağan dağılım için yeterlidir ama gerekli değildir. Hava durumu zincirinin bir durağan dağılımı vardır ve ayrıntılı denge onun için sağlanmaz. Bir zincir için $\pi$'yi bulurken önce ayrıntılı dengeyi deneyin, çünkü kolaydır. Denklemlerinin çözümü yoksa $\pi P = \pi$ denklemine dönün.
:::

::: check chk:markov-ergodic
1. Bir rastgele yürüyüş, 7 köşeli döngü çizgesi üzerinde hareket ediyor. Zamanının hangi oranını her köşede geçirir ve bir köşeye ortalama dönüş zamanı kaçtır?
2. @ex:markov-three örneğindeki zincirin tersinir olmadığını gösterin. İpucu: 3'ten 1'e giden oka bakın.
3. Bir kale boş bir satranç tahtasında, her adımda 14 yasal hamlesi arasından düzgün seçilen bir kareye gidiyor. Köşeye ortalama dönüş zamanı kaçtır?
:::
