---
title: Ladner teoremi
source: content/D14-computational-complexity/02-np-revisited/04-npcr-ladner.md
source_hash: "ec36db30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{P} \neq \mathrm{NP}$ olsun. $\mathrm{NP}$'de olup ne $\mathrm{P}$'de olan ne de NP-tam olan bir kümeye [[np-intermediate|**NP-ara küme**]] (NP-intermediate set) denir. R. E. Ladner 1975'te böyle kümelerin var olduğunu ispatladı [@ladner1975].

Dolgu, bir kümenin ne kadar zor olduğunu değiştirebilir. $n$ harfli her formülün arkasına $2^n$ tane bir yazarsak, bütün atamaları denemeye yetecek kadar zaman olur ve doldurulmuş küme $\mathrm{P}$'dedir. Yalnızca $n^5$ tane bir yazarsak, doldurulmuş küme hâlâ NP-tamdır. Bu ikisinin arasında, kümenin ikisi de olmadığı bir dolgu miktarı istiyoruz. Bir fonksiyon bu miktarı, küme kurulurken kümeye bakarak bulur.

::: theorem thm:npcr-ladner (Ladner) {lean="none: not in Mathlib"}
$\mathrm{P} \neq \mathrm{NP}$ ise bir NP-ara küme vardır.
:::

Bu teoreme [[ladner-theorem|**Ladner teoremi**]] (Ladner's theorem) denir. İspat için $n = |\varphi| \geq 1$ harfli her $\varphi$ formülünü $n^{H(n)}$ tane bir ile doldururuz:
$$ S = \{ \varphi \, 0 \, 1^{n^{H(n)}} : \varphi \in \mathrm{SAT}, \ |\varphi| = n \} . $$ {#eq:npcr-ladner-set}
$H(n)$ aynı kaldığı sürece dolgu polinomdur. $H$ büyüdüğünde dolgu her polinomu aşar. $H$ fonksiyonu, @prop:tihi-clocked-list içindeki $P_1, P_2, \dots$ makinelerini izler; bu makineler tam olarak $\mathrm{P}$'deki kümelere karar verir. Sıradaki makine $S$ üzerinde bir hata yaptığı her seferde $H$, $1$ artar.

## H fonksiyonu

Hiç bitmeyen bir $\Pi$ süreci düşünün. Bu süreç $i = 1, 2, 3, \dots$ aşamalarıyla çalışır. $i$ aşamasında, uzunluğa göre sıralanmış bütün $w$ kelimelerinin üzerinden geçer ve iki cevabı karşılaştırır: $P_i$, $w$'yi kabul ediyor mu ve $w \in S$ mi? İki cevap farklıysa $i$ aşaması biter ve $i + 1$ aşaması başlar. İkinci cevap için $\Pi$, $w$'deki son $0$'ı bulur, ondan önceki $\varphi$ kelimesini alır, $H(|\varphi|)$ değerini aşağıdaki tanımdan hesaplar, birleri sayar ve $\varphi$ için bütün atamaları dener. $H$'nin daha önceki bir değeri için sorulan bir soru, $\Pi$'nin bir adımı sayılır. Tanımımız şudur:
$$ H(n) = \text{şu aşama: } \Pi \text{ süreci, } n \text{ adımdan sonra bu aşamadadır.} $$ {#eq:npcr-ladner-h}

$\Pi$, $S$'yi hesapladığı ve $S$, $H$ ile tanımlandığı hâlde bu bir kısır döngü değildir. Çünkü $\Pi$ önce $w$'yi yazmak zorundadır. İlk $n$ adımında yalnızca $|w| \leq n$ olan $w$ kelimelerini yazabilir, bu yüzden yalnızca $k < n$ olan $H(k)$ değerlerini sorar. Böylece $H(0), H(1), H(2), \dots$ değerleri birbiri ardınca tanımlanır.

::: lemma lem:npcr-ladner-h (H'nin özellikleri) {lean="none: not in Mathlib"}
1. $H$ azalmayandır ve $H(0) = 1$'dir.
2. Bir makine $H(n)$'yi $1^n$'den, $n$'ye göre polinom zamanda hesaplar.
3. $S \in \mathrm{NP}$.
4. $H$ ancak ve ancak $S \in \mathrm{P}$ ise sınırlıdır.
:::

::: proof
1. $\Pi$'nin aşaması hiçbir zaman düşmez.

2. $H(0), H(1), \dots, H(n)$ değerlerini bu sırayla hesaplayın ve bir tabloda tutun. $H(k)$ için $\Pi$'nin $k$ adımını yürütün. $\Pi$, $H$'nin daha önceki bir değerine ihtiyaç duyduğunda değeri tablodan alır. Böylece bu $k$ adımın benzetimi, $k$'ye ve tablonun büyüklüğüne göre polinom zamanda yapılır. $k \leq n$ üzerinden toplam, $n$'ye göre polinomdur.

3. $w$ verildiğinde son $0$'ı, ondan önceki $\varphi$ kelimesini ve ondan sonraki birlerin sayısı olan $e$'yi bulun. $h = H(|\varphi|)$ değerini hesaplayın ve $e$'yi $|\varphi|^h$ ile karşılaştırın; burada çarpma, sonuç $e$'yi aşar aşmaz durur. Sonra $\varphi$ için bir atama tahmin edin ve onu kontrol edin. Bunların hepsi $|w|$'ye göre polinom zaman alır.

4. $H$ sınırlıysa $\Pi$ sonsuza kadar bir $i$ aşamasında kalır. Bu yüzden $P_i$ ile $S$ bütün kelimelerde uyuşur ve $S \in \mathrm{P}$ olur. Tersine, $S \in \mathrm{P}$ olsun. O zaman bir $P_i$, $S$'ye karar verir. Bu yüzden $\Pi$ ona ulaşırsa $i$ aşaması hiç bitmez ve bütün $n$ için $H(n) \leq i$ olur.
:::

::: proof (@thm:npcr-ladner için ispat)
$\mathrm{P} \neq \mathrm{NP}$ olsun. $S \in \mathrm{NP}$ olduğunu biliyoruz ve iki durumu dışlıyoruz.

*Durum 1: $S \in \mathrm{P}$.* O zaman $H$ sınırlıdır ve azalmayandır. Bu yüzden öyle $h$ ve $n_0$ vardır ki bütün $n \geq n_0$ için $H(n) = h$ olur. $\varphi$'yi $\varphi \, 0 \, 1^{|\varphi|^h}$ kelimesine götüren fonksiyon polinom zamanda hesaplanabilir. $|\varphi| \geq n_0$ için bu fonksiyonun değeri ancak ve ancak $\varphi \in \mathrm{SAT}$ ise $S$'dedir ve sonlu sayıdaki daha kısa formülleri bir tablo tutar. Demek ki $\mathrm{SAT} \in \mathrm{P}$ olur, bu bir çelişkidir.

*Durum 2: $S$ NP-tamdır.* O zaman $\mathrm{P} \neq \mathrm{NP}$ olduğundan $S \notin \mathrm{P}$ olur. Lemma gereğince $H$ sınırsızdır ve azalmayan olduğundan sonsuza gider. $\mathrm{SAT}$'tan $S$'ye polinom zaman alan bir $f$ indirgemesi vardır, bu yüzden bir $k \geq 1$ ve $n = |\varphi|$ olmak üzere bütün $\varphi$ için $|f(\varphi)| \leq n^k + k$ olur.

$f$'yi formülleri kısaltmak için kullanırız. $\varphi$ verildiğinde $f(\varphi)$'yi hesaplayın ve $m = |\psi| \geq 1$ olmak üzere $\psi \, 0 \, 1^{m^{H(m)}}$ biçiminde olup olmadığını kontrol edin. Değilse $\varphi \notin \mathrm{SAT}$ olur. Bu biçimdeyse, ancak ve ancak $\psi \in \mathrm{SAT}$ ise $\varphi \in \mathrm{SAT}$ olur. $\psi$ ne kadar uzundur? Bütün $m \geq m_0$ için $H(m) \geq 2k$ olacak şekilde bir $m_0 \geq 2$ alın. $m \geq m_0$ ise $m^{2k} \leq m^{H(m)} < |f(\varphi)| \leq n^k + k$ olur. Bu, bütün $n \geq n_1$ için $m < n$ verir; burada $n_1 \geq m_0$ bir sabittir, çünkü $n^{2k} < n^k + k$ büyük $n$ için yanlıştır. $m < m_0$ ise yine $m < n$ olur.

Demek ki $|\varphi| \geq n_1$ için $\psi$ formülü $\varphi$'den kısadır. Bu adımı uzunluk $n_1$'den küçük olana kadar tekrarlayın, sonra sonlu bir tabloya bakın. Uzunluğu en çok $n$ olan formüller üzerinde en çok $n$ tur vardır. Demek ki $\mathrm{SAT} \in \mathrm{P}$ olur, bu bir çelişkidir.
:::

$\mathrm{P} = \mathrm{NP}$ ise $S$ kümesi yine vardır ama $\mathrm{P}$'dedir ve $H$ bir değerde durur. İspat görelileşir, çünkü yalnızca makineleri çalıştırır ve atamaları ya da $\mathrm{SAT}$'ın yerine bir makinenin yollarını dener.

::: example ex:npcr-ladner (Küçük bir modelde H'nin ilk sıçramaları)
Sıçramaların gerçek yerleri hesaplanamayacak kadar büyüktür. Bu yüzden $\mathrm{SAT}$'ın yerine palindromların geçtiği bir model alırız. $P_i$ makinesi, $v$'nin $1 \leq |v| < i$ koşulunu sağlayan bir palindrom olduğu $v \, 0 \, 1^{|v|}$ kelimelerini kabul eder, başka hiçbir kelimeyi kabul etmez. $\Pi$'nin, uzunluğu $l$ olan bir kelime için cevapları karşılaştırırken $2^l$ adım atmasını kabul ederiz.

*Aşama 1.* $P_1$ hiçbir şeyi kabul etmez. $S$'nin ilk kelimesi $001$'dir, çünkü $0$ bir palindromdur ve $1^{H(1)} = 1$'dir. En çok iki harfli kelimeler $1 + 4 + 16 = 21$ adım tutar, $000$ ve $001$ kelimelerinin her biri $8$ adım tutar. Bu yüzden $1$ aşaması $37$ adımdan sonra biter ve $H(37) = 2$ olur.

*Aşama $i$.* $i < 37$ olduğu sürece $P_i$'nin ilk hatası $0^i \, 0 \, 1^i$ üzerindedir. Bunun önünde daha kısa bütün kelimeler ve aynı $2i + 1$ uzunluğunda olan $2^i - 1$ kelime vardır. Bu yüzden aşamanın aldığı adım sayısı şudur:
$$ \sum_{l=0}^{2i} 2^l \cdot 2^l + 2^i \cdot 2^{2i+1} = \frac{4^{2i+1} - 1}3 + 2^{3i+1} $$ {#eq:npcr-ladner-cost}
$i = 1, 2, 3, 4$ için bunlar $37$, $469$, $6485$ ve $95\,573$ adımdır. Bu yüzden $H$, @fig:npcr-ladner-steps içindeki gibi $n = 37$, $506$, $6991$ ve $102\,564$ değerlerinde sıçrar.
:::

::: figure fig:npcr-ladner-steps {fig=d14-npcr-ladner-steps width=0.85}
@ex:npcr-ladner içindeki modelde $H$ fonksiyonu. $n$ ekseni logaritmiktir.
:::

Kurulum daha fazlasını verir. $A$ boş olmamak ve bütün kelimelerin kümesi olmamak üzere, $B \not\le_p A$ olan karar verilebilir iki $A \le_p B$ kümesinin arasında üçüncü bir küme vardır (@exr:npcr-density). Birbirine indirgenmeyen ara kümeler de vardır (@exr:npcr-incomparable). U. Schöning 1982'de bütün bu kurulumların arkasındaki genel bir teorem buldu [@schoening1982], bakınız @exr:npcr-uniform-diagonal.

::: check chk:npcr-ladner
1. $H(5) = 2$ ve $H(25) = 3$ ise hangi formüller, arkalarında tam $25$ tane bir ile $S$'dedir?
2. Durum 2'de, $f(\varphi)$'nin polinom zamanda hesaplanması ve $H(m) \geq 1$ olması neden yeterli değildir?
3. $P_1$ rastlantı sonucu $S$'ye karar versin. O zaman $H$ nedir?
:::
