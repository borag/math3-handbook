---
title: Paralar yardımcı olur mu?
source: content/D14-computational-complexity/05-randomized-classes/09-bppr-coins.md
source_hash: "591496ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Freivalds testi $n$ para atar, @thm:bppr-walk teoremindeki yürüyüş ise $n^4$'ten fazla para atar. Bunların kaçı gereklidir? Bir makinenin paralarının yerine, fazla zaman kaybı olmadan, deterministik bir hesaplama koyma girişimine **rastgelelikten arındırma** (derandomization) denir. Para sayısı azsa bu kolaydır.

::: proposition prop:bppr-log-coins (Az para atan bir makine) {lean="none: Mathlib has no machines that toss coins"}
$c \geq 1$ bir tam sayı olsun. $A$, $\mathrm{BPP}$ içinde ya da $\mathrm{PP}$ içinde bir küme olsun ve @def:bppr-classes tanımındaki gibi, uzunluğu $n \geq 1$ olan girdilerde her yolda en çok $c \log n + c$ para atan bir makinesi olsun. O zaman $A \in \mathrm{P}$ olur.
:::

::: proof
$M$ makinesinin bir adımı, orada $\delta_0 \neq \delta_1$ ise para atar. $L$, $c \log n + c$'yi aşmayan en büyük tam sayı olsun. Deterministik bir makine bütün $w \in \{0, 1\}^L$ kelimelerinin üzerinden geçer. Her $w$ için $M$'yi $x$ üzerinde çalıştırır ve para atan her adımda $w$'nin sonraki harfini kullanır. $M$'nin kabul ettiği $w$ kelimelerini sayar.

$j$ paralı bir yolun olasılığı $2^{-j}$'dir ve bu yol tam olarak $2^{L - j}$ tane $w$ kelimesinin yoludur. Demek ki sayımın $2^L$'ye oranı, $M$'nin $x$'i kabul etme olasılığıdır. Makine, bu $\frac12$'den büyükse kabul eder. En çok $2^c n^c$ kelime vardır ve her çalıştırma polinom zaman alır.
:::

Demek ki az para kullanmak yeter. Uzun bir $r$ kelimesine ihtiyacı olan bir makine, uzun kelime makine için hâlâ yeterince iyiyse, onu kısa bir rastgele kelimeden, *tohumdan*, alabilir.

::: example ex:bppr-few-coins (Az parayla Freivalds testi)
$2^\tau$, ikinin $2n \leq 2^\tau < 4n$ olan kuvveti olsun. $\tau$ parayla $\{0, \dots, 2^\tau - 1\}$ içinden bir $a$ sayısı seçin ve $r = (1, a, a^2, \dots, a^{n - 1})$ ile test edin. $D = AB - C$'nin $0$ olmayan bir satırı varsa, $Dr$'nin bu satıra ait elemanı $a$'nın derecesi en çok $n - 1$ olan sıfırdan farklı bir polinomudur. Bu polinomun en çok $n - 1$ sıfırı vardır. Demek ki test, hatayı $\frac12$'den küçük olasılıkla kaçırır.

$n = 1000$ için bu, $1000$ para yerine $11$ paradır. Bedeli, $a$'nın kuvvetlerinin çok basamaklı olmasıdır.
:::

Burada tohum işe yarar, çünkü testin $r$ ile ne yaptığını biliyoruz. $\mathrm{BPP}$'nin bütünü için önce makinenin saatini sınırlayan bir $q$ polinomunu sabitleriz. $O(\log n)$ uzunluğundaki tohumları polinom zamanda $q(n)$ uzunluğundaki kelimelere uzatan bir fonksiyon isteriz. Saati $q$ olan *hiçbir* makine rastgele kelimelerle arasındaki farkı görmemelidir. Fonksiyon $q$'dan daha çok zamana ihtiyaç duyabilir: yeterince zamanı olan bir makine bütün tohumların üzerinden geçebilir ve farkı görür. Kabul olasılığının her girdide en çok $\frac{1}{10}$ değiştiğini varsayalım. O zaman $\frac13$'lük bir hata en çok $\frac13 + \frac1{10} < \frac12$ olur. Böylece kısa tohumlu makine yine tam olarak kümenin kelimelerini $\frac12$'den büyük olasılıkla kabul eder ve @prop:bppr-log-coins, $\mathrm{PP}$ için olan biçimiyle uygulanır. Böyle bir fonksiyona *sözde rastgele üreteç* denir. Bölüm 6, farkı görmemesi gereken devreleri tanımlar ve hangi zor fonksiyonların bir üreteç verdiğini gösterir. Sonuç, $\mathrm{BPP} = \mathrm{P}$ olduğunu düşündürür.

## Bir ispat neden zordur

$\mathrm{BPP} = \mathrm{P}$ için zor fonksiyonlara ihtiyaç duymayan bir ispat umulabilir. V. Kabanets ve R. Impagliazzo bunun olamayacağını gösterdi [@kabanetsimpagliazzo2004, Teorem 4.1]. Tek başına $\mathrm{PIT}$ problemi için bile hızlı bir algoritma, devreler için bir alt sınır verir.

Teoremlerini sözle ifade ediyoruz. Her $n$ için “ve”, “veya” ve “değil” kapılı bir devre, uzunluğu $n$ olan girdiler için bir kümeye karar veriyorsa, kümenin *polinom büyüklükte devreleri vardır*. Bu devrenin büyüklüğü $n$'ye göre polinom olmalıdır. Bölüm 6 bu kümelerin sınıfına $\mathrm{P/poly}$ der. $n \times n$ bir matrisin *permanentı*, bütün $\pi$ permütasyonları üzerinden $\sum_\pi x_{1 \pi(1)} \cdots x_{n \pi(n)}$ toplamıdır. Bu, işaretleri olmayan determinanttır. Üçüncü koşul, @def:bppr-pit tanımındaki $\mathrm{PIT}$'ten, tam sayılar üzerinde bölmesiz devreler için söz eder.

::: theorem thm:bppr-kabanets-impagliazzo (Kabanets ve Impagliazzo) {lean="none: stated only; Mathlib has neither the classes nor the circuits"}
Aşağıdaki üç önermeden en az biri yanlıştır.

1. $\mathrm{NEXP}$ içindeki her kümenin polinom büyüklükte devreleri vardır.
2. Her $n$ için $n \times n$ matrislerin permanentının, $\mathbb{Q}$ üzerinde, büyüklüğü $n$'ye göre polinom olan ve bölmelere izin verilen bir aritmetik devresi vardır.
3. Her $\varepsilon > 0$ için $\mathrm{PIT} \in \mathrm{NTIME}(2^{n^\varepsilon})$ olur.
:::

Bunu ispatlamıyoruz. $\mathrm{BPP} = \mathrm{P}$ ise @thm:bppr-pit gereğince $\mathrm{PIT} \in \mathrm{P}$ olur, dolayısıyla 3. önerme doğrudur. O zaman 1. önerme ya da 2. önerme yanlıştır. Demek ki $\mathrm{BPP} = \mathrm{P}$ için bir ispat aynı zamanda, $\mathrm{NEXP}$ içindeki en az bir kümenin küçük devrelerinin olmadığının ya da permanentın küçük devrelerinin olmadığının bir ispatıdır. Bu tür alt sınırları bulmak onlarca yıldır zor olmuştur.

24 Kasım 2026 tarihli bir ön baskıda OpenAI, karakteristiği $2$ olmayan her cisim üzerinde, permanentın aritmetik devreleri için her polinomdan daha büyük bir alt sınır iddia ediyor [@openai2026ap]. 25 Aralık 2026'da bu iddia hakem incelemesinden geçmemişti. İddia doğruysa 2. önerme yanlıştır ve teorem artık bir ispatın önünde engel değildir.

## Açık olanlar

25 Aralık 2026'da şu sorular açıktı.

- $\mathrm{BPP} = \mathrm{P}$ midir? $\mathrm{BPP} \neq \mathrm{NEXP}$ olup olmadığı bile bilinmiyordu.
- $\mathrm{BPP} \subseteq \mathrm{NP}$ midir? @thm:bppr-sigma-two gereğince $\mathrm{P} = \mathrm{NP}$ ise cevap evettir.
- $\mathrm{NP} \subseteq \mathrm{BPP}$ midir? O zaman $\mathrm{NP} = \mathrm{RP}$ olur (@exr:bppr-np-in-bpp).
- $\mathrm{BPP}$'nin $\leq_p$ altında bir tam kümesi var mıdır?

Uzmanların çoğu, paraların zamanda yalnızca polinom bir çarpan kazandırdığını bekliyor: ilk iki sorunun cevabı evet, üçüncününki hayırdır.

::: check chk:bppr-coins
1. $A \in \mathrm{RP}$ için bir makine en çok $3 \log n$ para atıyor. @prop:bppr-log-coins içindeki deterministik makine kaç çalıştırma ister?
2. Bir makine $(\log n)^2$ para atıyor ve $n^2$ zaman istiyor. Deterministik bir makinenin zamanı için hangi sınırı elde edersiniz?
3. $\mathrm{PIT} \in \mathrm{P}$ olduğunun ispatlandığını varsayın. Buradan $\mathrm{BPP} = \mathrm{P}$ çıkar mı?
:::
