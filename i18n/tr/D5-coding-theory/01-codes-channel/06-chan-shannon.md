---
title: "İkili simetrik kanal için Shannon teoremi"
source: content/D5-coding-theory/01-codes-channel/06-chan-shannon.md
source_hash: "7b6dab1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tekrar, başarısızlığı ve oranı birlikte küçültür. Shannon 1948'de bu takasın zorunlu olmadığını gösterdi [@shannon1948].

::: theorem thm:chan-shannon-bsc (BSC için Shannon teoremi) {lean="none: a random code with a concentration bound; Mathlib has no channel coding theorem and the proof is long"}
$0 \le p < 1/2$ ve $0 < R < 1 - h(p)$ olsun, $\varepsilon > 0$ olsun. Yeterince büyük her $n$ için, uzunluğu $n$ olan, $2^{\lceil Rn \rceil}$ kod kelimeli bir $C$ ikili kodu ve şu özelliğe sahip bir çözücü vardır. Çapraz geçiş olasılığı $p$ olan ikili simetrik kanaldan gönderilen her $c \in C$ kod kelimesi için çözücü $\varepsilon$'dan küçük bir olasılıkla başarısız olur.
:::

İspat kod kelimelerini rastgele çeker, rastgele kodun ortalamada iyi olduğunu gösterir ve onun iyi parçasını tutar. Bu, D1'in olasılıksal yöntemidir.

::: proof
$\varepsilon < 1/2$ olduğunu varsayabiliriz. $h$ sürekli ve $h(p) < 1 - R$ olduğu için, $p + \gamma < 1/2$ ve $h(p + \gamma) < 1 - R$ olan bir $\gamma > 0$ vardır. $\eta = 1 - R - h(p + \gamma) > 0$, $r = \lfloor (p + \gamma) n \rfloor$ ve $k = \lceil Rn \rceil$ yazın.

*Çözücü.* Uzunluğu $n$ olan kelimelerin bir $x_1, \dots, x_N$ listesi için yuvar çözücüsü, $x_j \in B(y, r)$ olan tek bir $j$ indisi varsa onu döndürür, yoksa başarısız olur. $x_i$ gönderilip $y$ alındığında yalnızca $d(x_i, y) > r$ ise ya da bir $j \ne i$ için $x_j \in B(y, r)$ ise başarısız olur.

*Rastgele liste.* $N = 2^{k+1}$ olsun. $x_1, \dots, x_N$ kelimelerini $\{0, 1\}^n$'den düzgün dağılımla ve bağımsız olarak çekin, kanalın $z$ gürültüsünü de çekin. Bunların hepsi bir tek çarpım uzayında yaşar (@def:dp-product-space). Bir $i$ indisi sabitleyin, $x_i$'yi gönderin ve $y = x_i + z$ olsun. $\operatorname{wt}(z)$ ağırlığının beklenen değeri $pn$, varyansı $p(1 - p) n$'dir. $\operatorname{wt}(z) > r$ ise $\operatorname{wt}(z) - pn > \gamma n$ olur, çünkü $r + 1 > (p + \gamma) n$'dir. Chebyshev eşitsizliği (@thm:chebyshev-finite) gereğince
$$ \mathbb{P}(\operatorname{wt}(z) > r) \le \frac{p(1 - p) n}{\gamma^2 n^2} = \frac{p(1 - p)}{\gamma^2 n} . $$ {#eq:chan-shannon-cheb}
Şimdi $j \ne i$ olsun. $x_i$ ile $z$'nin her sabit değeri için, $x_j$'nin $2^n$ değerinden tam olarak $V_2(n, r)$ tanesi $B(y, r)$ içindedir; $x_j$ düzgün dağılımlıdır ve $x_i$ ile $z$'den ayrı çekilir. Demek ki $\mathbb{P}(x_j \in B(y, r)) = V_2(n, r)/2^n$. $r/n \le p + \gamma < 1/2$ olduğu için @thm:chan-ball-entropy ve @prop:chan-entropy-increasing $V_2(n, r) \le 2^{h(r/n) n} \le 2^{h(p + \gamma) n}$ verir. $X_i$, $x_j \in B(y, r)$ olan $j \ne i$ indislerinin sayısı olsun. Beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) gereğince
$$ \mathbb{E}[X_i] \le N \, 2^{h(p + \gamma) n - n} \le 2^{Rn + 2 - (1 - h(p + \gamma)) n} = 4 \cdot 2^{-\eta n} , $$
çünkü $k + 1 \le Rn + 2$'dir. Markov eşitsizliği (@prop:dp-markov) gereğince $\mathbb{P}(X_i \ge 1) \le \mathbb{E}[X_i]$ olur.

*Ortalama kod iyidir.* Sabit bir liste için $P_i$, $x_i$ gönderildiğinde yuvar çözücüsünün başarısız olmasının gürültü üzerinden olasılığı olsun. İki sınır, $P_i$'nin rastgele liste üzerinden beklenen değerinin en çok $p(1 - p)/(\gamma^2 n) + 4 \cdot 2^{-\eta n}$ olduğunu gösterir. $n$'yi, bu sayı $\varepsilon/2$'den küçük olacak kadar büyük alın. O zaman $\bar{P} = \frac{1}{N} \sum_i P_i$'nin beklenen değeri $\varepsilon/2$'den küçüktür. Bir rastgele değişken, beklenen değerinden büyük olmayan bir değer alır (@prop:dp-first-moment), dolayısıyla en az bir liste için $\bar{P} < \varepsilon/2$ olur. Bu listeyi sabitleyin.

*Kötü yarıyı silin.* Markov eşitsizliği gereğince $P_i \ge \varepsilon$ olan indislerin kesri en çok $\bar{P}/\varepsilon < 1/2$'dir. Demek ki en az $N/2 = 2^k$ indis için $P_i < \varepsilon$ olur. Bunlardan $2^k$ tanesini tutun ve $C$, bunların kelimelerinin kümesi olsun. Bu kelimeler birbirinden farklıdır. $i \ne j$ için $x_i = x_j$ olsaydı çözücü, $\operatorname{wt}(z) \le r$ olduğu her durumda $x_i$'de başarısız olurdu; bu yüzden @eq:chan-shannon-cheb gereğince $P_i \ge 1 - \varepsilon/2 > \varepsilon$ olurdu ve $i$ tutulmamış olurdu. Tutulan listenin yuvar çözücüsünü kullanın. Kelime silmek, başarısızlığın ikinci nedeninden $j$ indislerini çıkarır ve hiç indis eklemez. Demek ki tutulan her $i$ için başarısızlık olasılığı hâlâ en çok $P_i < \varepsilon$'dur.
:::

Kodun oranı en az $R$'dir ve başarısızlık olasılığı yalnızca ortalamada değil, her kod kelimesi için küçüktür.

$1 - h(p)$ sınırı aşılamaz. Karşıtı ispatsız veriyoruz; ispatı P5'in (Bilgi Teorisi) karşılıklı bilgisini ve Fano eşitsizliğini kullanır.

::: proposition prop:chan-shannon-converse (Karşıt, ispatsız) {lean="none: Mathlib has no mutual information of random variables and no inequality of Fano"}
$0 \le p \le 1/2$ olsun. $C$, uzunluğu $n$ olan, $R > 0$ olmak üzere $2^{Rn}$ kod kelimeli bir ikili kod olsun; çapraz geçiş olasılığı $p$ olan ikili simetrik kanalda herhangi bir çözücüyle kullanılsın ve bütün kod kelimeleri eşit olasılıklı olsun. O zaman çözücünün başarısız olma olasılığı en az şudur:
$$ 1 - \frac{1 - h(p)}{R} - \frac{1}{nR} . $$
:::

Demek ki sabit bir $R > 1 - h(p)$ için $n$ büyürken başarısızlık 0'dan uzak kalır. $1 - h(p)$ sayısı, P5'teki anlamıyla, ikili simetrik kanalın kapasitesidir. Bu sayı $p = 0.01$ için $0.919$, $p = 0.1$ için $0.531$'dir. İkili silinti kanalının kapasitesi $1 - p$'dir (@exr:chan-shannon-bec).

::: example ex:chan-hamming-family (Sınırın karşısında Hamming kodları)
Bölüm 3, her $r \ge 2$ için uzunluğu $n = 2^r - 1$ olan, $2^{n - r}$ kod kelimeli bir Hamming kodu kurar. Bu kod, @ex:chan-fail-small örneğindeki gibi, ancak ve ancak iki ya da daha çok bit çevrilirse başarısız olur. $p = 0.01$'de $r = 2, \dots, 7$ için kodların oranları $0.33$, $0.57$, $0.73$, $0.84$, $0.90$ ve $0.94$'tür; başarısızlık olasılıkları ise $0.0003$, $0.002$, $0.010$, $0.038$, $0.13$ ve $0.36$'dır. Oranlar yükselir, ama başarısızlıklar da yükselir. Shannon teoremi, büyük bir uzunlukta, oranı $0.9$ ve başarısızlığı $10^{-6}$ olan kodlar vaat eder. @fig:chan-shannon bu kodları bu vaadin karşısında gösteriyor.
:::

::: figure fig:chan-shannon {fig=d5-chan-shannon width=1}
$p = 0.01$ olan ikili simetrik kanalda $R$ oranı ve başarısızlık olasılığı (logaritmik ölçek). Uzunluğu $1, 3, 5, 7$ olan tekrar kodları (halkalar) ve uzunluğu $3, 7, \dots, 127$ olan Hamming kodları (noktalar). Kesikli çizgi $0.919$ kapasitesidir: onun solunda Shannon teoremi, büyük bir uzunlukta, 0'ın üstündeki her başarısızlığı verir; sağında karşıt, uzun kodların başarısızlığını 0'dan uzak tutar.
:::

Aradaki boşluk geniştir. Shannon'ın kodu $2^k$ kelimelik rastgele bir listedir, bu yüzden kodlayıcı $n 2^k$ bit saklar ve çözücü $y$'yi her kelimeyle karşılaştırır. $R = 1/2$ ve $n = 200$ için bu $2^{100}$ kelimedir. Kullanışlı bir kodun yapıya ihtiyacı vardır. Bölüm 2, $k n$ bitlik bir matrisin betimlediği doğrusal kodlarla başlar; Bölüm 4 ise oran ile uzaklık arasındaki takasta rastgele doğrusal kodların rastgele kodlar kadar iyi olduğunu gösterir. Bu ciltte Kesim II ve Kesim IV, hızlı çözücüleri olan kodlar kurar.

::: check chk:chan-shannon
1. $p = 0.05$ için $1 - h(p)$'yi bulun. Oranı $0.8$ olan bir kod bu kanalda küçük bir başarısızlık olasılığına ulaşabilir mi?
2. İspatta rastgele listenin neden $2^k$ değil $2^{k+1}$ kelimesi vardır?
3. İspat $p + \gamma < 1/2$ olduğunu nerede kullanır?
:::
