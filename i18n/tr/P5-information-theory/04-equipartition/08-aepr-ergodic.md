---
title: Ergodik kaynaklar
source: content/P5-information-theory/04-equipartition/08-aepr-ergodic.md
source_hash: "b5bcc973"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bağımsız harfler ve indirgenemez zincirler için eşbölüşüm özelliğine sahibiz. Bu özellik her durağan kaynakta var mıdır? Hayır. Bir hilesiz $B$ biti seçip onu sonsuza kadar tekrarlayan kaynak durağandır, oranı $0$'dır ve orada üs gerçekten $0$'a yakınsar. Ama küçük bir değişiklik teoremi bozar.

::: example ex:aepr-mixture (İki madenî paranın bir karışımı)
Biri, iki madenî paradan birini eşit olasılıkla seçiyor ve sonra bu aynı parayı sonsuza kadar atıyor. Birinci para $0.1$ olasılıkla, ikincisi $0.5$ olasılıkla $1$ gösterir. Atışları görüyoruz, seçimi görmüyoruz. $k$ tane bir içeren bir $x^n$ kelimesinin olasılığı şudur:
$$ p(x^n) = \tfrac12 \cdot 0.1^k \, 0.9^{n - k} + \tfrac12 \cdot 2^{-n} . $$ {#eq:aepr-mixture}
Bu yalnızca $k$ ve $n$'ye bağlıdır. Demek ki $n$ bitlik her $w$ kelimesi için $\mathbb{P}(X_2^{n+1} = w) = p(0w) + p(1w) = p(w0) + p(w1) = p(w)$ olur ve kaynak durağandır. Her atış $\frac12 (0.1 + 0.5) = 0.3$ olasılıkla $1$ gösterir.

Birinci para seçildiyse $1$ olasılıkla $\frac kn \to 0.1$ olur. İkinci para seçildiyse $\frac kn \to 0.5$ olur. Demek ki birlerin oranı, her biri $\frac12$ olasılıkla, $0.1$'e ya da $0.5$'e yakınsar, hiçbir zaman $0.3$'e yakınsamaz.

*Üs.* @eq:aepr-mixture içindeki birinci terimin harf başına üssü, $\frac12$ çarpanı bir yana, $\frac kn \log 10 + (1 - \frac kn) \log \frac{10}9$'dur. İkinci terimin üssü $1$'dir. Büyük olan terim belirleyicidir ve toplam, büyük olan terimin en çok iki katıdır. Demek ki $\frac1n \log \frac1{p(x^n)}$ ile iki üssün küçüğünün farkı en çok $\frac1n$'dir. $\frac kn \to 0.1$ ise birinci üs $h(0.1) = 0.469$'a yakınsar ve bu $1$'den küçüktür. $\frac kn \to 0.5$ ise $1.737$'ye yakınsar ve bu $1$'den büyüktür. Buradan $1$ olasılıkla
$$ \frac1n \log \frac1{p(X^n)} \to \begin{cases} 0.469 & \text{birinci para seçildiyse,} \\ 1 & \text{ikinci para seçildiyse,} \end{cases} $$ {#eq:aepr-two-limits}
olur ve her limitin olasılığı $\frac12$'dir.

*Oran.* $B$ seçim olsun. O zaman $H(X^n \mid B) = \frac12 n h(0.1) + \frac12 n$ olur. Zincir kuralı $H(X^n \mid B) \le H(X^n) \le H(X^n \mid B) + H(B)$ verir ve $H(B) = 1$'dir. $n$'ye bölün. Oran $\overline H = \frac12 (0.469 + 1) = 0.734$'tür. Hiçbir dizinin üssü bu değildir.
:::

@fig:aepr-mixture bazı yolları gösteriyor. Yollar iki gruba ayrılır ve hiçbir yol entropi oranına gitmez.

::: figure fig:aepr-mixture {fig=p5-aepr-mixture width=1.0}
$0.1$ ve $0.5$ paralarının karışımından on altı dizi. Her çizgi $\frac1n \log \frac1{p(X^n)}$ değerini gösterir. Birinci paralı yollar $0.469$'a yakınsar; ikinci paralı yollar $1$'e yakınsar ve tek bir çizgi gibi görünür. Kesikli çizgi $0.734$ entropi oranıdır.
:::

Depolama açısından bu kaynak kötü haberdir. $\frac12$'nin altında bir hata, $n$ harf için yaklaşık $n$ bit gerektirir, çünkü liste hilesiz paraya da hizmet etmelidir. $0.734$ oranı yalnızca, Bölüm 5'in incelediği, bir kodun ortalama uzunluğu için doğru sayıdır.

Ters giden neydi? Karışımın uzun bir dizisi kaynağın dağılımını göstermez. İki parçasından birinin dağılımını gösterir. Bu biçimde ayrılmayan bir kaynak için, uzun bir dizideki sıklıklar olasılıklara yakınsar.

::: definition def:aepr-ergodic (Ergodik kaynak) {lean="none: Mathlib has Ergodic for a map such as the shift, not this form with frequencies"}
$X_1, X_2, \ldots$ sonlu $\mathcal{X}$ alfabeli durağan bir kaynak olsun. Her $k \ge 1$ ve her $w \in \mathcal{X}^k$ kelimesi için $1$ olasılıkla aşağıdaki geçerliyse bu kaynağa **ergodik kaynak** (ergodic source) denir:
$$ \frac1n \bigl\lvert \{ i : 1 \le i \le n, \ X_i^{i+k-1} = w \} \bigr\rvert \to \mathbb{P}(X^k = w) \qquad (n \to \infty) . $$ {#eq:aepr-ergodic}
:::

Burada $n$ büyürken $k$ sabittir ve $w$'nin bulunduğu yerler örtüşebilir. $0111$ içinde $11$ kelimesi iki kez bulunur. Karışım ergodik değildir: daha $k = 1$ ve $w = 1$ için sıklık $0.1$'e ya da $0.5$'e yakınsar, $0.3$'e yakınsamaz.

::: proposition prop:aepr-chains-ergodic (Bağımsız harfler ve zincirler) {lean="none: not in Mathlib"}
$\mathcal{X}$ üzerinde aynı dağılımlı bağımsız harfler ergodik bir kaynaktır. $\mathcal{X}$ üzerindeki her durağan indirgenemez Markov zinciri de öyledir.
:::

::: proof
Dağılımı $p$ olan bağımsız harfler, $P(x, y) = p(y)$ olan bir zincirdir. $1$ olasılıkla $p$'nin desteğinde kalırlar ve orada her $P(x, y)$ pozitiftir, bu yüzden zincir destek üzerinde indirgenemezdir. Desteğin dışında bir harfi olan bir kelimenin olasılığı $0$'dır ve $1$ olasılıkla hiçbir zaman gelmez. Demek ki durağan dağılımı $\pi$ olan durağan indirgenemez bir zinciri ele almak yeter.

$k \ge 1$ sayısını sabitleyin ve $\mathcal{W}$, $P(w_1, w_2) \cdots P(w_{k-1}, w_k) > 0$ olan $w \in \mathcal{X}^k$ kelimelerinin kümesi olsun. $k = 1$ için bu $\mathcal{X}$'tir. @thm:stationary-exists-unique gereğince bütün $\pi(x)$ değerleri pozitiftir, bu yüzden $\mathcal{W}$, $\mathbb{P}(X^k = w) > 0$ olan kelimelerin kümesidir. Diğer bütün kelimelerin her yerdeki olasılığı $0$'dır ve $1$ olasılıkla hiçbir zaman gelmezler.

$W_i = X_i^{i+k-1}$ blokları, @thm:aepr-markov-aep teoreminin ispatındaki çiftler gibi, $\mathcal{W}$ üzerinde bir zincir oluşturur. Zincir $w$'den $w_2 \ldots w_k z$'ye $P(w_k, z)$ olasılıkla gider. İndirgenemezdir: $w$'den $w'$'ne gitmek için $X$'in $w_k$'den $w'_1$'e bir yolunu alın (eşitlerse yolun adımı yoktur), sonra $w'_2, \ldots, w'_k$ harflerini ekleyin. Son harften sonra blok $w'$ olur. $(X_i)$ zinciri durağandır, bu yüzden bütün blokların dağılımı aynı $\pi_k(w) = \mathbb{P}(X^k = w)$'dir. Bu, blokların zincirinin bir durağan dağılımıdır. $w$'de $1$, başka yerlerde $0$ olan fonksiyonla @thm:markov-ergodic gereğince, $w$'nin sıklığı $1$ olasılıkla $\pi_k(w)$'ye yakınsar.
:::

Periyodu olan bir zincir bu anlamda ergodik olabilir. $0$'dan $1$'e ve geriye kesin olarak giden ve hilesiz bir bitle başlayan zincir böyledir. İki ayrı durum grubunun hiçbirinden asla çıkamayan durağan bir zincir ise, iki grubun da olasılığı pozitifse, ergodik değildir. O, @ex:aepr-mixture gibi bir karışımdır.

## Genel teorem

Ergodik kaynaklar için eşbölüşüm özelliği başka hiçbir koşul olmadan geçerlidir. Bu, ihtiyacımız olan en genel biçimdir ve onu ispatsız ifade ediyoruz.

::: theorem thm:aepr-smb (Shannon, McMillan ve Breiman) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ sonlu alfabeli ve entropi oranı $\overline H$ olan ergodik bir kaynak olsun. O zaman $1$ olasılıkla $\frac1n \log \frac1{p(X^n)} \to \overline H$ olur.
:::

Fikir, yaptıklarımıza yakındır. Sabit bir $k$ için $p(x^n)$'yi, son $k$ harfi hatırlayan bir zincir altında $x^n$'nin olasılığıyla karşılaştırın. Bu zincir için üs, $k + 1$ harflik bloklar üzerinden bir toplamdır. @eq:aepr-ergodic gereğince $H(X_{k+1} \mid X^k)$'ye yakınsar ve bu, büyük $k$ için $\overline H$'ye yakındır. Zor kısım, neredeyse her yol için iki olasılığın birbiriyle ilişkisini denetlemektir. Ergodik teori üzerine olan N16 cildi teoremi ispatlar.

Ergodik teori kitapları “ergodik” sözcüğünü başka biçimde tanımlar: dizinin kaydırılması altında değişmeyen her olayın olasılığı $0$ ya da $1$'dir. Sonlu alfabeli durağan kaynaklar için iki tanım örtüşür. Bunu da ispatsız ifade ediyoruz. Bu kitapta yalnızca @eq:aepr-ergodic kullanılır ve hiçbir ispat @thm:aepr-smb teoremine dayanmaz.

## Basılı İngilizce

İngilizce durağan ergodik bir kaynak mıdır? Kesin anlamda elbette değildir. Ama İngilizcenin durağan bir modelinin entropi oranı yararlı bir sayıdır ve Shannon onu 1951'de tahmin etti [@shannon1951]. $27$ işaretli bir alfabe, yani harfleri ve boşluğu kullandı.

Önce basılı sıklık tablolarını kullandı. $27$ işaret üzerindeki düzgün dağılımın $4.76$ biti vardır. Tek harflerin sıklıkları $4.03$ bit verdi. Önündeki bir harf bilinince sonraki işaret $3.32$ bit, önündeki iki harf bilinince $3.1$ bit taşıyordu. Bunlar $n = 1, 2, 3$ için $H(X_n \mid X^{n-1})$ sayılarıdır. Daha uzun bloklar için tablolar yoktu.

Sonra bir kişiye tahmin yaptırdı. Kişi metni bir yere kadar görüyor ve sonraki işareti, tahmin doğru olana kadar tekrar tekrar tahmin ediyordu. Tahmin sayıları, aynı alışkanlıklara sahip biri için metinle aynı bilgiyi içerir. Shannon $1, 2, 3, \ldots$ tahminin sıklıklarından, sonraki işaretin entropisi için sınırlar hesapladı. $100$ işaret bilindiğinde sınırlar $0.6$ ve $1.3$ bitti. Sıradan edebî İngilizcenin oranının harf başına bir bit mertebesinde olduğunu yazdı.

Demek ki serbest işaretlerin bir listesi olarak $4.76$ milyon bit tutan bir milyon işaretlik bir metin, yaklaşık bir milyon bit içerir. Bölüm 6, bir programın dili hiç bilmeden böyle bir sayıya nasıl yaklaştığını gösterir.

::: check chk:aepr-ergodic
1. @ex:aepr-two-extremes içindeki kaynak bir hilesiz biti sonsuza kadar tekrarlar. Ergodik midir? $\frac1n \log \frac1{p(X^n)}$ entropi oranına yakınsar mı?
2. $X_1$, $\{0, 1\}$ üzerinde düzgün dağılımlı ve $X_{i+1} = 1 - X_i$ olsun. @eq:aepr-ergodic koşulunu $w = 0$ ve $w = 01$ için kontrol edin.
3. $0.1$ parasını $\frac14$ olasılıkla, $0.9$ parasını $\frac34$ olasılıkla alan bir karışım için iki limit ve olasılıkları nedir?
:::
