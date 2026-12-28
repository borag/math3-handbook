---
title: Çözümler
source: content/D14-computational-complexity/01-time-hierarchy/solutions.md
source_hash: "e4a047f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tihi-opening
1. Pal $\frac{101 \cdot 102}2 + 1 = 5152$ adım, Pal2 ise $304$ adım atar.
2. $n = 5$'ten itibaren; orada $22$ adıma karşı $19$ adım vardır. $3n + 4 < \frac{(n+1)(n+2)}2 + 1$ eşitsizliği $(n - 4)(n + 1) > 0$ demektir. $n = 4$ için her ikisi de $16$ adım atar.
3. Aynı küme için başka bir makine daha hızlı olabilir.
:::

::: answer chk:tihi-machines
1. $\langle 011, 0 \rangle = 001111\,01\,0$. $001101\,01$ kelimesinin harf çiftleri $00, 11, 01$'dir, bu yüzden birinci kelime $01$'dir ve ikinci kelime $01$'dir. $011$ kelimesinin sayısı, ikilik yazılışı $1011$ olan sayıdır, bu da $11$'dir.
2. İspattaki sınır $n + \frac nm + \frac{240 n^2}m + c$'dir. $m = 241$ için bu, bütün büyük $n$ değerleri için $n^2$'den küçüktür.
3. Dört okuma adımının sonunda durum, ortadaki bloğu ve onun iki komşusunu bilir. $M$'nin kafası ortadaki blokta başladığı için $m$ adımda bu üç bloğun dışına çıkamaz ve komşuların ikisini birden ziyaret edemez.
:::

::: answer chk:tihi-clocks
1. $T(n) = n + \ell(n + 1)$ olur. Makine girdiyi $O(n)$ adımda sayar, $1$ ekler, ikilik yazılışın basamaklarını sayar ve toplar. Ayrıca $T(n) \geq n + 1$ olur.
2. $0$'dan $1024$'e kadar çıkarken olduğu kadar, yani $2 \cdot 1024 - 1 = 2047$.
3. Hayır. Bize gereken, $\mathrm{P}$'deki her kümenin geçmesidir, bir kez geçmesi değil.
:::

::: answer chk:tihi-universal
1. Tur $5$'ten sonra $1, 0, 1$ olurlar. Tur $6$'dan sonra $0, 1, 1$, tur $7$'den sonra $1, 1, 1$ ve tur $8$'den sonra $0, 0, 0$ olurlar. Tur $8$'de üç elde vardır ve $e_3$, $1$ olur.
2. Her yanda $6(1 + 2 + 4 + 8 + 16) = 186$, birlikte $372$.
3. Aşama 1 başarısız olur, çünkü makine ne zaman duracağını bilmez. $Z$ makinesi $M$'yi yine bölgelerle simüle eder ve kafaları aynı uzunluktaki bütün girdiler için aynı biçimde hareket eder. $M$ durduğunda o da durursa, adım sayısı $x$'e bağlı olabilir.
:::

::: answer chk:tihi-hierarchy
1. $(n^2, n^2 \log n)$ için hayır, çünkü $f \log f$ ile $g$ aynı mertebedendir. $(n^2, n^2 \log^2 n)$ için evet. $(2^n, 2^{n+5})$ için hayır ve iki sınıf eşittir, çünkü sınırlar sabit bir çarpan kadar farklıdır.
2. Herhangi bir cevap olur. İspatta, çelişkiyi veren $w$ kelimesi için saat dolmaz, bu yüzden $D$ saat dolduğunda kabul etse de ispat işler.
3. @prop:tihi-exp-complete ispatı $K_{\mathrm{EXP}}$ kümesine $O(2^{3m})$ zamanında karar verir, bu yüzden küme $\mathrm{E}$'dedir. Bir $A \in \mathrm{EXP}$ kümesi ona indirgenir, ama $x$'in görüntüsü $x$'ten çok daha uzun, yaklaşık $n^k$ harf olabilir. Bu yüzden indirgeme $A$ için $2^{O(n^k)}$ zamanını verir, $2^{O(n)}$ zamanını değil.
:::

::: answer chk:tihi-ntime
1. Her $y$ kelimesi için bir tane olmak üzere $2^n$ yol vardır ve bunların tek biri kabul eder.
2. $D$ makinesi $|w| < L$ olup olmadığını bilmek için $L = i \cdot f(h)$ sayısını hesaplamalıdır ve saat buna en çok $g(n)$ adım bırakır. Deterministik teoremde $D$, $f$'yi hiç hesaplamaz.
3. $110\,10$ kökü için $h = 5$ ve $L = 2 \cdot 25 = 50$ olur. Yaprakların uzunluğu $55$'tir.
:::

::: answer chk:tihi-gap
1. $a_0 = 3$ ve $r(3) = 9$, sonra $a_1 = 10$ ve $r(10) = 100$, sonra $a_2 = 101$ ve $r(101) = 10\,201$. Böylece $I_0 = \{4, \dots, 9\}$, $I_1 = \{11, \dots, 100\}$ ve $I_2 = \{102, \dots, 10\,201\}$ olur.
2. $I_0 = \{5, \dots, 16\}$ üç zamanın hiçbirini içermez, çünkü $4$ onun içinde değildir. Bu yüzden $t(3) = 4$ olur.
3. $t(n)$ sayısı yalnızca $M_1, \dots, M_n$ ile ilgilenir, bu yüzden $n < i$ uzunlukları için $M_i$'ye bakılmaz.
:::

::: answer chk:tihi-padding
1. $\sqrt{10^6} = 1000$ tane bir.
2. $\mathrm{NP}$ de $\mathrm{EXP}$ olsaydı $\mathrm{P} = \mathrm{EXP}$ olurdu, bu da @cor:tihi-p-exp ile çelişir.
3. Her $x$ kelimesini çok daha kısa bir kelimeye çevirmemiz gerekirdi. Kısa kelimeler uzun kelimelerden çok daha azdır, bu yüzden farklı $x$'ler aynı kısa kelimeyi alırdı.
:::

::: answer chk:tihi-link-one-tape
1. $o(n \log n)$ değildir. Bu yüzden öyle bir $a > 0$ sabiti vardır ki sonsuz çoklukta $n$ için $T(n) \geq a \, n \log n$ olur.
2. Üç. Kalan sıfırların sayıları $5, 2, 1, 0$'dır ve birlerin sayıları da aynıdır.
:::

## Alıştırmalar

::: solution exr:tihi-copy
Makine $x$'i okur ve her harfi çıktı şeridine yazar. $n$ adımdan sonra girdi kafası $n + 1$ hücresindedir. Orada bir boşluk görür ve $0$ hücresindeki boşluğu görene kadar sola geri gider. Bunlar $n + 1$ adımdır. Bir adımla $1$ hücresine döner. Sonra $x$'i $n$ adımda yeniden yazar ve ikinci boşlukta bir adım daha atarak durur. Toplam $n + (n + 1) + 1 + n + 1 = 3n + 3$'tür. Her adım çıktı şeridine en çok bir sembol yazar, bu yüzden her makineye en az $2n$ adım gerekir.
:::

::: solution exr:tihi-cube
Girdinin harflerini ikilik bir sayaçla sayın. Bu $O(n)$ adım alır, çünkü $2n$'den az basamak değişir. Okulda öğretilen yöntemle $\operatorname{bin}(n)$'yi kendisiyle, sonra sonucu $\operatorname{bin}(n)$ ile çarpın. Sayıların en çok $3\,\ell(n)$ basamağı vardır, bu yüzden bu iş $O(\ell(n)^2)$ adım alır, bu da $O(n + 1)$'dir. $n \leq 1$ ise $\operatorname{bin}(n + 1)$ yazın. Toplam $O(n^3 + 1)$'dir. $n = 1000$ için $1000$, $10^6$ ve $10^9$ sayılarının ikilik yazılışları $10$, $20$ ve $30$ basamaklıdır.
:::

::: solution exr:tihi-square-cube
$f(n) = \max(n^2, n + 1)$ ve $g(n) = \max(n^3, n + 1)$ alın. O zaman $f(n) \geq n + 1$ olur. $g$ fonksiyonu @exr:tihi-cube gereğince zaman kurulabilirdir. $n \geq 2$ için $f(n) \log f(n) = 2n^2 \log n$ ve $\frac{2 n^2 \log n}{n^3} = \frac{2 \log n}n \to 0$ olur. Bu yüzden @thm:tihi-time-hierarchy şunu verir: $\mathrm{DTIME}(n^2) \subsetneq \mathrm{DTIME}(n^3)$.
:::

::: solution exr:tihi-p-closed
$M$, $A$'ya $c \, T$ zamanında ve $M'$, $B$'ye $c' \, T$ zamanında karar versin. $M$'nin $q_{\mathrm{acc}}$ ve $q_{\mathrm{rej}}$ durumlarının yerlerini değiştirin. Yeni makine $A$'nın tümleyenine aynı zamanda karar verir. Bu işe yarar, çünkü $M$ her girdide durur.

Birleşim için, her ikisinin çalışma şeritlerine sahip bir makine alın. Bu makine $M$'yi çalıştırır, girdi kafasını en çok $n + 2$ adımda $1$ hücresine geri getirir ve $M'$'yü çalıştırır. İkisinden biri kabul etmişse kabul eder. Zaman en çok $c \, T(n) + c' \, T(n) + n + 2 = O(T(n))$'dir. $\mathrm{P}$ için, iki üssün büyüğüyle $T(n) = n^k$ alın.
:::

::: solution exr:tihi-composition
$C_S$ ve $C_T$, $\operatorname{bin}(S(n))$ ve $\operatorname{bin}(T(n))$ değerlerini $O(S(n))$ ve $O(T(n))$ adımda hesaplasın. Uzunluğu $n$ olan $x$ üzerinde $C_S$'yi çalıştırın. Sonra bir çalışma şeridine $1^{S(n)}$ kelimesini yazın: ikilik yazılış $0$ olana kadar bir $1$ yazın ve ondan $1$ çıkarın. @lem:tihi-clock ispatındaki gibi bu $O(S(n))$ adım alır. Şimdi $C_T$'yi, girdi şeridinin yerine bu çalışma şeridiyle çalıştırın. Bu $O(T(S(n)))$ adım alır ve $\operatorname{bin}(T(S(n)))$ yazar. $T(m) \geq m + 1$ olduğundan birinci kısım da $O(T(S(n)))$'dir ve $T(S(n)) \geq S(n) + 1 \geq n + 1$ olur.
:::

::: solution exr:tihi-to-and-fro
1. Her tek turda $e_0$, $1$ olur ve her çift turda harekette $0$ olur. Bu yüzden $0$ için elde adımı geldiğinde $e_0 = 0$'dır ve hiçbir şey aktarılmaz. Değişen son bölge her turda $0$ bölgesidir. Bu, her tur için $2 \cdot 2^0 = 2$ sembol verir.
2. Başlangıç $0$ ise, $p$ sayısı $M$'nin kafasının konumu olsun. Kafa sağa giderse solda bir sembol daha olur. Bir elde, soldaki sembollerin sayısını korur. Bu yüzden $p$, soldaki sembollerin sayısı eksi başlangıçtaki sayıdır ve $p = \sum_i e_i 2^i$ olur. Bu, iki elde arasında da geçerlidir.

$q$ bölgesinden sonraki bir bölgenin değiştiğini varsayalım ve bunun ilk olduğu zamanı alalım. Değişiklik bir elde adımından gelir, bu yüzden $q$ için elde adımında $q + 1$ bölgesinin değişmesidir. Bu anda $i > q$ olan bütün $e_i$'ler $0$'dır ve $|e_q| \geq 2$ olur. Bütün $i < q$ için elde adımları yapılmıştır, bu yüzden bu $i$'ler için $|e_i| \leq 1$ olur. Dolayısıyla şu elde edilir:
$$ |p| \geq 2 \cdot 2^q - (2^{q-1} + \dots + 2 + 1) > 2^q , $$
bu da varsayımla çelişir. Bu yüzden yalnızca $0, \dots, q$ bölgeleri değişir. $v$ bölgesi en çok $T / 2^v$ turda son bölgedir ve bu turların her biri $2 \cdot 2^v$ sembol sayar. Bu yüzden her $v \leq q$ en çok $2T$ verir ve toplam en çok $2(q + 1)T$'dir. $q = 0$ için bu, Madde 1'in sınırıdır.
:::

::: solution exr:tihi-p-not-fixed
$k \geq 2$ olmak üzere $f(n) = \max(n^k, n + 1)$ ve $g(n) = \max(n^{k+1}, n + 1)$ olsun. O zaman $g$ zaman kurulabilirdir ve $f(n) \log f(n) = O(n^k \log n) = o(n^{k+1})$ olur. Bu yüzden $\mathrm{DTIME}(n^{k+1}) \subseteq \mathrm{P}$ içinde olup $\mathrm{DTIME}(n^k)$ içinde olmayan bir küme vardır. $k = 1$ için $\mathrm{DTIME}(n) \subseteq \mathrm{DTIME}(n^2)$ içermesini kullanın.

$\mathrm{NP}$ hakkında bu yalnızca, $\mathrm{P} \subseteq \mathrm{NP}$ olduğundan, her $k$ için $\mathrm{NP} \not\subseteq \mathrm{DTIME}(n^k)$ olduğunu söyler. Bu kümelerin hepsi yine de $\mathrm{P}$'de olabilir.
:::

::: solution exr:tihi-e-exp
Her $c$ için $2^{cn} = O(2^{n^2})$ olur, bu yüzden $\mathrm{E} \subseteq \mathrm{DTIME}(2^{n^2})$ olur. $f(n) = \max(2^{n^2}, n + 1)$ ve $g(n) = \max(2^{n^3}, n + 1)$ olsun. $\operatorname{bin}(2^{n^3})$ yazmak için $\operatorname{bin}(n^3)$ değerini hesaplayın ve bir $1$, sonra da $0$'a kadar inen bir sayacın her adımı için bir $0$ yazın. Bu $O(n^3 + 1)$ adım alır, bu yüzden $g$ zaman kurulabilirdir. $n \geq 2$ için $f(n) \log f(n) = n^2 2^{n^2} = o(2^{n^3})$ olur. @thm:tihi-time-hierarchy gereğince $\mathrm{DTIME}(2^{n^3}) \subseteq \mathrm{EXP}$ içinde olup $\mathrm{DTIME}(2^{n^2})$ içinde olmayan bir küme vardır. Bu yüzden bu küme $\mathrm{E}$'de değildir.
:::

::: solution exr:tihi-e-not-closed
$A \in \mathrm{EXP}$ ve $A \notin \mathrm{E}$ olsun (@exr:tihi-e-exp) ve bir makine $A$'ya, $k \geq 1$ olmak üzere $c \, 2^{n^k}$ zamanında karar versin. Şöyle olsun:
$$ B = \{ x \, 0 \, 1^{|x|^k} : x \in A \} . $$
Uzunluğu $m$ olan bir girdide son $0$'ı bulun, birlerin sayısını kontrol edin ve $A$ için olan makineyi $x$ üzerinde çalıştırın. $|x|^k \leq m$ olduğundan bu $O(2^m)$ adım alır, bu yüzden $B \in \mathrm{E}$ olur. $x \mapsto x \, 0 \, 1^{|x|^k}$ dönüşümü polinom zamanda hesaplanabilir ve $x \in A$, ancak ve ancak görüntü $B$'deyse doğrudur. Bu yüzden $A \le_p B$ ve $B \in \mathrm{E}$, ama $A \notin \mathrm{E}$ olur.
:::

::: solution exr:tihi-np-e
$\mathrm{NP}$, @prop:npc-p-closed gereğince $\le_p$ altında kapalıdır; $\mathrm{E}$ ise @exr:tihi-e-not-closed gereğince kapalı değildir. Bu yüzden sınıflar farklıdır. İspat, hangi sınıfın öbüründe olmayan bir küme içerdiğini söylemez. $\mathrm{E} \subseteq \mathrm{NP}$ ise son çözümdeki $A$ kümesi $\mathrm{NP}$'dedir ve $\mathrm{E}$'de değildir. Aksi hâlde bir küme $\mathrm{E}$'dedir ve $\mathrm{NP}$'de değildir. Hangi durumun geçerli olduğu 24 Aralık 2026'da çözülmemişti.
:::

::: solution exr:tihi-exp-hard
$K \in \mathrm{P}$ ise her $A \in \mathrm{EXP}$, @prop:npc-p-closed gereğince $\mathrm{P}$'dedir, çünkü $A \le_p K$ olur. Bu, @cor:tihi-p-exp ile çelişir.

İkinci kısım için, @cor:tihi-p-exp ispatındaki gibi, $\mathrm{DTIME}(2^n)$ içinde olmayan bir $A \in \mathrm{DTIME}(4^n)$ kümesi alın. $\rho$, $A$'dan $K$'ye bir indirgeme olsun ve $k \geq 1$ olmak üzere $n \geq n_0$ için en çok $n^k$ adım alsın. Bu yüzden $|\rho(x)| \leq n^k$ olur. $a = \frac 1{2k}$ olsun ve $K \in \mathrm{DTIME}(2^{n^a})$ olduğunu varsayalım. $A$'ya karar vermek için $\rho(x)$'i hesaplayın ve $K$'de olup olmadığına karar verin. Büyük $n$ için bunun aldığı adım sayısı en çok şudur:
$$ n^k + c \cdot 2^{(n^k)^a} + O(n^k) = O\bigl( n^k + 2^{\sqrt n} \bigr) = O(2^n) $$
Bu yüzden $A \in \mathrm{DTIME}(2^n)$ olur, bu bir çelişkidir.
:::

::: solution exr:tihi-np-fixed
Ayrıca $\mathrm{P} = \mathrm{NP}$ olduğunu varsayalım. O zaman $\mathrm{P} \subseteq \mathrm{DTIME}(n^{10})$ ve dolayısıyla $\mathrm{P} = \mathrm{DTIME}(n^{10})$ olur. Bu, $k = 10$ ile @exr:tihi-p-not-fixed gereğince yanlıştır.
:::

::: solution exr:tihi-one-tape-speedup
Bir $m \geq \max(2, \frac 7\varepsilon)$ tam sayısını sabit tutalım. @thm:tihi-speedup içindeki gibi, bir hücre $m$ hücrelik bir blok tutacaktır. Ama ikinci bir şerit yoktur, bu yüzden makine blokları yerinde toplamalıdır. $b = 1, 2, 3, \dots$ için, hâlâ orada olan ilk harfe gider, $m$ harfi durumuna okur, onları siler ve arkadan başka bir harf gelip gelmediğine bakar. Sonra $b$ hücresine geri gider ve bloğu oraya tek bir sembol olarak yazar. $b$ bloğu için kafa en çok $2(bm + 1)$ adım yürür. $\lceil \frac nm \rceil$ blok vardır, bu yüzden toplam en çok şudur:
$$ \sum_{b=1}^{\lceil n/m \rceil} 2(bm + 1) \leq \frac{n^2}m + O(n) . $$
Sonra kafa $O(n)$ adımda ilk bloğa geri gider. Artık makine, teoremin ispatındaki gibi, $M$'nin $m$ adımı için en çok yedi adımlık aşamalarla çalışır. Yedinci adım gereklidir, çünkü F5'teki bir kafa bir hücrede kalamaz: komşu bir bloğu yazdıktan sonra bu bloktan ayrılmalı ve geri gelmelidir. Bu en çok $\frac{7 T(n)}m + 7$ adım alır. Sonunda cevabı kafasının altına yazar. Toplam en çok $\varepsilon \, T(n) + \varepsilon \, n^2 + O(n)$'dir.

$n^2$ terimi, harfleri bir araya taşımanın bedelidir. Kelimenin ortasındaki bir harf yaklaşık $\frac n2$ hücre boyunca taşınmalıdır ve bir seferde yalnızca $m$ harf gider. @thm:tihi-speedup içinde bir kafa okurken başka bir kafa yazar, bu yüzden hiçbir harf taşınmaz.
:::

::: solution exr:tihi-not-constructible
Aralık teoremi, $t$'nin hesaplanabilir olduğunu ve $t(n) \geq n + 1$ olduğunu söyler. $t$'nin zaman kurulabilir olduğunu varsayalım. O zaman bir makine $\operatorname{bin}(t(n))$ değerini $O(t(n))$ adımda hesaplar. $0$'a kadar inen bir sayaçla, $O(t(n))$ adım daha atarak bir $1$ ve $t(n)$ tane sıfır yazar. Bu, $2^{t(n)}$ sayısının ikilik yazılışıdır. Bu yüzden $2^t$ zaman kurulabilirdir. Üstelik $t(n) \to \infty$ olur, bu yüzden $t(n) \log t(n) = o(2^{t(n)})$ olur. @thm:tihi-time-hierarchy gereğince $\mathrm{DTIME}(t) \neq \mathrm{DTIME}(2^t)$ elde ederiz. Bu, @eq:tihi-gap-classes ile çelişir. Bu yüzden $t$ zaman kurulabilir değildir ve ispat aynısını $2^t$ için de gösterir.
:::

::: solution exr:tihi-cook-padding
1. $n = |x|$ olsun. Uzunluğu $n^3$ olan $2^{n^3}$ seçim kelimesinin hepsini birbiri ardına deneyin ve her biri boyunca $N_x$'i $x$ üzerinde en çok $n^3$ adım simüle edin. @prop:tihi-exp-complete ispatındaki gibi, her simülasyon $n$'ye göre polinom zaman alır. Bu yüzden toplam $2^{O(n^3)}$'tür.

2. $R$'nin kabul ettiği kelimelerin $B$ kümesi, saat sayesinde $\mathrm{NTIME}(n^3)$ içindedir. $z(\alpha, x, N)$ biçiminde olmayan kelimeler reddedilir. İkinci durumda $R$, $z(\alpha, x, 2N)$ kelimesini yazar, bu $O(N)$ adım alır, ve @lem:tihi-two-tape-ntime içindeki $V$ makinesini çalıştırır. Uzunluk, en az $2^{|x|^4}$ olmadan önce en çok $|x|^4$ kez iki katına çıkar.

3. $N_\beta$, $B$'ye $c \max(n^2, n + 1)$ zamanında karar versin. İddiamız şudur: bütün uzun $x$'ler ve kelimenin var olduğu bütün $N$'ler için $z(\beta, x, N) \in B$, ancak ve ancak $x \in D_0$ ise doğrudur. Birinci durumda, yani $N \geq 2^{|x|^4}$ iken, deterministik karar uzun $x$ için $2^{O(|x|^3)} \leq N$ adım alır. Bu yüzden saat yeterince uzundur ve iddia geçerlidir. İkinci durumda $R$, $N_\beta$'yı uzunluğu $2N$ olan bir kelime üzerinde simüle eder. $N_\beta$'nın kabul eden bir yolunun en çok $4cN^2$ adımı vardır, bu yüzden $V$'nin $O(N^2)$ adımlık bir kabul eden yolu vardır ve buradaki sabit yalnızca $\beta$'ya bağlıdır. Uzun $x$ için bu, $N^3$'ten küçüktür ve saat yine yeterince uzundur. Bu yüzden $z(\beta, x, N) \in B$, ancak ve ancak $N_\beta$, $z(\beta, x, 2N)$'yi kabul ederse, yani ancak ve ancak $z(\beta, x, 2N) \in B$ ise doğrudur. En çok $|x|^4$ böyle adımdan sonra birinci durumdayız. Bu, iddiayı ispatlar.

$j = 0$ olan en kısa $z(\beta, x, N)$ kelimesini alın. O zaman $N = O(|x|)$ olur. $x \in D_0$ olup olmadığına karar vermek için bu kelimeyi yazın ve $N_\beta$'yı onun üzerinde çalıştırın. Bu $O(|x|^2)$ adım alır ve sonlu sayıdaki kısa $x$ bir tabloya konur. Bu yüzden bir makine $D_0$'a $c' \max(n^2, n + 1)$ zamanında karar verir. $x$, bu makinenin $c' |x|^2 \leq |x|^3$ ve $|x| \geq 2$ koşullarını sağlayan bir kodu olsun. $D_0$'ın tanımı gereğince $x \in D_0$, ancak ve ancak $N_x$, $x$'i $|x|^3$ adım içinde kabul etmezse doğrudur. Ama $N_x$'in $x$ üzerindeki bütün yolları bu süre içinde durur, bu yüzden $x \in D_0$, ancak ve ancak $N_x$, $x$'i kabul etmezse doğrudur. Oysa $N_x$, $D_0$'a karar verir. Bu bir çelişkidir.
:::

::: solution exr:tihi-crossing
Girdi $1, \dots, n$ hücrelerindedir. $b$ sınırı, her $b$ tam sayısı için $b$ ile $b + 1$ hücreleri arasındaki sınırdır. Her adımda kafa bir sınırı geçer, bu yüzden zaman, bütün geçiş dizilerinin uzunluklarının toplamıdır.

1. Kafa $w_1$'in ilk harfinde başlar, bu harf $w_2$'nin her iki ucunun solundadır. Bu yüzden her iki uçta birinci geçiş sağa, ikincisi sola gider ve bu böyle sürer. $S$ ortak geçiş dizisi olsun. Uzunluğu tek ise son geçiş her iki uçta sağa gider ve $M$, $w_2$'nin sağında durur. Çift ise $M$, $w_2$'nin solunda durur. Bu yüzden $M$, $w_2$'nin içinde durmaz.

İki sınır yerine bir sınırın olduğu $w_1 w_3$ üzerindeki çalışmayla karşılaştırın. Bu sınırın solunda $M$, $S$'nin birinci durumundaki ilk geçişe kadar, $w$ üzerinde $w_2$'nin solunda yaptığının aynısını yapar. Sonra sağda, $w$ üzerinde $w_2$'nin sağında yaptığının aynısını yapar, çünkü aynı durumda girer ve aynı şeridi bulur. $S$'nin ikinci durumunda geri gelir ve bu böyle sürer. Geçişler üzerinde tümevarımla, her iki yan da daha önce gördüğünü görür. Bu yüzden $M$ aynı cevapla durur ve diğer bütün sınırlar geçiş dizilerini korur.

2. $w$, bir $b_0$ sınırında uzunluğu en az $K$ olan bir geçiş dizisine sahip en kısa kelimelerden biri olsun. $n = |w|$ olsun. $1, \dots, n$ arasındaki $b_1 < b_2 < b_3$ sınırlarının aynı geçiş dizisine sahip olduğunu varsayalım. $b_0$ sınırı $b_1$ ile $b_2$'nin kesin olarak arasında değildir veya $b_2$ ile $b_3$'ün kesin olarak arasında değildir. Bu parçada kelimeyi Madde 1 gereğince kesebiliriz ve daha kısa kelime $b_0$'ın geçiş dizisine hâlâ sahiptir. Bu, $w$'nin seçimiyle çelişir. Bu yüzden her geçiş dizisi $1, \dots, n$ sınırlarında en çok iki kez geçer.

$q \geq 2$ alabiliriz. $s$'den kısa olan en çok $q^s$ dizi vardır. $n \geq 4q$ için $s = \lfloor \log_q \frac n4 \rfloor$ olsun. O zaman $n$ sınırın en çok $2 q^s \leq \frac n2$ tanesinin dizisi $s$'den kısadır. En az $\frac n2$ sınırda uzunluk en az $s$'dir ve bu yüzden $T(n) \geq \frac n2 \lfloor \log_q \frac n4 \rfloor$ olur. $K$ büyürse $n$ sınırsız büyür, çünkü $K \leq T(n)$ olur. Bu yüzden bu eşitsizlik sonsuz çoklukta $n$ için geçerlidir, bu da $T(n) = o(n \log n)$ ile çelişir.

3. Madde 2 gereğince öyle bir $K$ vardır ki bütün kelimeler üzerindeki bütün geçiş dizilerinin uzunluğu en çok $K$'dir. Bir $u \neq \varepsilon$ kelimesi için yalnızca $u$'nun sağ ucuna kadar olan hücrelere bakın. Başlangıçtan sonra $M$ ya orada bir cevapla durur, ya orada sonsuza kadar çalışır, ya da bir $s_1$ durumunda sağa çıkar. Bir $s_2$ durumunda geri gelirse aynı üç durum mümkündür ve bu böyle sürer. $u$'nun *tablosu*, en çok $K$ dönüş durumundan oluşan her $(s_2, s_4, \dots)$ listesi için sonuncusundan sonra ne olduğunu söyler. Sonlu sayıda tablo vardır.

$u$ ile $u'$ aynı tabloya sahip olsun ve $v$ bir kelime olsun. $uv$ ve $u'v$ üzerindeki çalışmalar, $u$ ve $u'$ kelimelerinin sağ ucunda aynı geçiş dizisine sahiptir: sağ yan aynıdır ve sol yan aynı tablodan cevap verir. Tablo yeterince uzundur, çünkü $uv$ üzerindeki geçiş dizisinin en çok $K$ terimi vardır. Bu yüzden iki çalışma aynı yanda aynı cevapla biter. Bu yüzden $uv \in A$, ancak ve ancak $u'v \in A$ ise doğrudur.

$S(u) = \{ v : uv \in A \}$ olsun. $u \neq \varepsilon$ ise $S(u)$'nun yalnızca $u$'nun tablosuna bağlı olduğunu gösterdik. Bu yüzden sonlu sayıda $S(u)$ kümesi vardır. Bunlar bir sonlu otomatın durumlarıdır. Başlangıç durumu $S(\varepsilon) = A$'dır. $a$ harfi $S(u)$'dan $S(ua) = \{ v : av \in S(u) \}$ durumuna götürür, bu da yalnızca $S(u)$'ya bağlıdır. Bir durum $\varepsilon$'u içeriyorsa kabul eden durumdur. $u$ kelimesinden sonra otomat $S(u)$ durumundadır ve ancak ve ancak $\varepsilon \in S(u)$ ise, yani $u \in A$ ise kabul eder. Bu yüzden $A$ düzenlidir.
:::

::: solution exr:tihi-random-walk
`TestRandomWalk` testi her tur sayısı için üç çalışma yapar. Tur başına taşınan sembollerin sayısı, üç ondalık basamaktan sonrası kesilmiş olarak, şöyledir.

| Tur sayısı | Çalışma 1 | Çalışma 2 | Çalışma 3 | Bir yönde |
|---|---|---|---|---|
| $2^{10}$ | $2.914$ | $2.888$ | $2.916$ | $12$ |
| $2^{13}$ | $3.034$ | $3.088$ | $3.051$ | $15$ |
| $2^{16}$ | $3.054$ | $3.074$ | $3.049$ | $18$ |
| $2^{19}$ | $3.059$ | $3.069$ | $3.075$ | $21$ |

$v$ bölgesine bir elde aktarılması için kafa bir yönde yaklaşık $2^v$ hücre ilerlemelidir ve bir rastgele yürüyüşe bunun için yaklaşık $4^v$ tur gerekir. Bu yüzden $v$ bölgesi, $T$ turun yaklaşık $T / 4^v$ tanesinde son bölgedir ve bunların her biri $2 \cdot 2^v$ sembol taşır. $v$ üzerinden toplam en çok bir sabit çarpı $T$'dir. Bu bir ispat değil, sezgisel bir sayımdır ve çalışmalar onunla uyuşur. @lem:tihi-zones içindeki habersiz makine hiçbir şey kazanmaz, çünkü semboller taşınsa da taşınmasa da kafaları bölgeleri ziyaret eder.
:::

::: solution exr:tihi-lean
$d(n) = \neg \, e(n, n)$ alın. Bu fonksiyon hesaplanabilirdir, çünkü $e$ her iki değişkende hesaplanabilirdir ve bir Boole değerinin değillemesi ilkel özyinelidir. $d = e(i)$ ise $i$'deki değer $\neg \, e(i, i) = e(i, i)$ verir, bu da olanaksızdır.

```lean
import Mathlib.Computability.Partrec

theorem diagonal (e : ℕ → ℕ → Bool) (he : Computable₂ e) :
    ∃ d : ℕ → Bool, Computable d ∧ ∀ i, d ≠ e i := by
  refine ⟨fun n => !e n n, ?_, fun i h => ?_⟩
  · exact Primrec.not.to_comp.comp (he.comp Computable.id Computable.id)
  · have h' := congrFun h i
    simp at h'
```
:::
