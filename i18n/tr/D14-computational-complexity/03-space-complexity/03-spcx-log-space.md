---
title: Logaritmik alan
source: content/D14-computational-complexity/03-space-complexity/03-spcx-log-space.md
source_hash: "7fbe0594"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{P}$ içindeki problemleri karşılaştırmak için D12'nin indirgemeleri fazla güçlüdür. Polinom zamanı olan bir makine, $\mathrm{P}$ içindeki her problemi kendisi çözüp sabit bir cevap verebilir. Bu yüzden burada indirgemelere daha azı verilir: logaritmik alan.

::: definition def:spcx-log-reduction (Logaritmik alanlı indirgeme) {lean="none: Mathlib has no space classes"}
Bir $f \colon \{0, 1\}^* \to \{0, 1\}^*$ fonksiyonunu çıktı şeridi olan deterministik bir makine $O(\log n)$ alanda hesaplıyorsa, bu fonksiyona *logaritmik alanda hesaplanabilir* denir. Bir $A$ kümesi için, eğer aşağıdakini sağlayan böyle bir $f$ varsa, $B$'ye *logaritmik alanda indirgenir* denir ve $A \le_{\ell} B$ yazılır:
$$ x \in A \iff f(x) \in B \qquad \text{her kelime için: } x . $$
Bu $f$ fonksiyonuna [[log-space-reduction|**logaritmik alanlı indirgeme**]] (log-space reduction) denir. $B \in \mathrm{NL}$ ise ve her $A \in \mathrm{NL}$ için $A \le_{\ell} B$ ise, $B$ kümesine *NL-tam* denir.
:::

@lem:spcx-configurations gereğince $f$ için olan makine polinom sayıda adımdan sonra durur. Bu yüzden $|f(x)|$ en çok $|x|$'in bir polinomu kadardır ve $A \le_{\ell} B$ olması $A \le_p B$ olmasını gerektirir.

## Bileşke

Polinom zamanda iki indirgemenin bileşkesini basit yoldan alırız: $f(x)$'i bir şeride yazarız, sonra $g(f(x))$'i hesaplarız. Logaritmik alanda bu başarısız olur, çünkü $f(x)$ bellekten daha uzun olabilir.

::: proposition prop:spcx-log-composition (Logaritmik alanda bileşke) {lean="none: Mathlib has no space classes"}
$f$ ve $g$ logaritmik alanda hesaplanabilir olsun. O zaman $x \mapsto g(f(x))$ de öyledir. Dolayısıyla $\le_{\ell}$ bağıntısı geçişkendir. $A \le_{\ell} B$ ve $B \in \mathrm{L}$ ise $A \in \mathrm{L}$ olur ve aynısı $\mathrm{L}$ yerine $\mathrm{NL}$ konduğunda da doğrudur.
:::

::: proof
$F$ makinesi $f$'yi, $G$ makinesi $g$'yi hesaplasın. Yeni bir $H$ makinesinin girdisi $x$'tir ve bu makine $G$'nin $f(x)$ girdisi üzerindeki çalışmasını benzetir; $f(x)$'i hiçbir zaman yazmaz.

*Şeritler.* $H$'nin, $F$'nin ve $G$'nin çalışma şeritleri ile iki sayacı vardır. Birinci sayaç, $G$'nin girdi kafasının $f(x)$ kelimesi üzerindeki $i$ konumunu ikili yazımla tutar. İkincisi, $F$'nin verdiği harfleri sayar.

*$G$'nin bir adımı.* $H$'nin, $f(x)$'in $i$ yerindeki harfe ihtiyacı vardır. $i = 0$ ise bu harf bir boşluktur. $i \geq 1$ ise $H$, $F$'nin şeritlerini siler ve $F$'yi $x$ üzerinde baştan çalıştırır. Çıktının harflerini yazmaz ama onları sayar. $i$ numaralı harf geldiğinde $H$ onu durumunda tutar ve $F$'yi durdurur. $F$ daha önce durursa $i = |f(x)| + 1$ olur ve harf bir boşluktur. Bu durumda $G$'nin sağa doğru bir hareketinin etkisi yoktur. Şimdi $H$, $G$'nin adımını yapar ve $i$'yi en çok $1$ değiştirir.

*Sayım.* $F$'ye $O(\log n)$ hücre gerekir. Bir $p$ polinomu için $|f(x)| \leq p(n)$ olur, bu yüzden $G$'ye $O(\log p(n)) = O(\log n)$ hücre gerekir. İki sayacın en çok $\ell(p(n) + 1) = O(\log n)$ basamağı vardır. $G$'nin bütün çalışması durur, bu yüzden $H$ durur.

$f$ ve $g$ indirgeme ise bileşke de indirgemedir ve $\le_{\ell}$ geçişkendir. Son iddia için $G$, $g$'nin yerine $B$ için bir makine olsun. Bu makine nondeterministik olabilir, $F$ ise her zaman deterministiktir. O zaman $H$'nin her yolu, $G$'nin $f(x)$ üzerindeki bir yolunu izler.
:::

$H$ makinesi, $G$'nin her adımı için $f(x)$'i yeniden hesaplar. Bu ödünleşim bütün bölümde karşımıza çıkar: bir değeri yeniden hesaplayın ve onu saklamayın.

::: pitfall pit:spcx-output (Çıktı bir bellek değildir)
Çıktı şeridinin hücreleri sayılmaz, çünkü makine yazmış olduğunu okuyamaz.
:::

## Bir kez okunan sertifikalar

$\mathrm{NL}$ içindeki bir kümenin, $\mathrm{NP}$'de olduğu gibi, sertifikaları vardır ama doğrulayıcı onları özel bir biçimde okumak zorundadır.

::: proposition prop:spcx-read-once (NL için sertifikalar) {lean="none: Mathlib has no space classes"}
$A \subseteq \{0, 1\}^*$ olsun. $A$ kümesi, ancak ve ancak aşağıdaki gibi bir $p$ polinomu ve deterministik bir $V$ makinesi varsa $\mathrm{NL}$ içindedir. $V$'nin bir şeridi daha vardır; bu şerit bir $y$ kelimesi tutar ve $V$ onu yalnızca okuyabilir, hiçbir zaman sola gitmeyen bir kafayla. $|y| \leq p(|x|)$ olan bütün $x$ ve $y$ için $V$ makinesi $O(\log |x|)$ alan kullanır ve durur, ayrıca
$$ x \in A \iff V \text{ şunu kabul eder: } (x, y) \text{, en az bir } y \text{ için, öyle ki } |y| \leq p(|x|) . $$
:::

::: proof
$N$, $A$'ya logaritmik alanda karar versin. Bir $p$ polinomu için, $N$'nin bir yolunun en çok $p(n)$ adımı vardır. $y$, yolun seçimlerinin kelimesi olsun. $V$, $N$'yi benzetir ve her adım için $y$'nin bir harfini okur. Kelime çok erken biterse $V$ reddeder.

Tersine, $V$ verilmiş olsun. Nondeterministik bir $N$ makinesi $V$'yi benzetir. $y$'nin her harfini, $V$'nin kafasını o harfe götürdüğü anda tahmin eder ve durumunda yalnızca bu harfi tutar. Kelimenin burada bittiğini de tahmin edebilir; o zaman sonraki bütün harfler boşluktur. Bir sayaç $|y| \leq p(n)$ olmasını sağlar. $V$ makinesi eski bir harfe hiçbir zaman geri dönmez, bu yüzden $N$'nin onu hatırlaması gerekmez.
:::

$V$, $y$ üzerindeki kafayı her iki yönde hareket ettirebilirse sertifikalar tam olarak $\mathrm{NP}$'yi verir. Böyle bir $V$ yine polinom zamanda çalışır, bu yüzden kümeler $\mathrm{NP}$ içindedir. Tersine, $N$, $A$'ya polinom zamanda karar versin. $y$, kabul eden bir yolun konfigürasyonlarının listesi olsun; hepsi aynı uzunlukta yazılsın. Birkaç sayacı olan bir makine komşu konfigürasyonlar arasında gidip gelir ve onları hücre hücre karşılaştırır. Böylece listeyi logaritmik alanda denetler.

Ama soldan sağa sabit sayıda geçiş hiçbir şey eklemez. $N$, $V$'nin geçişler arasındaki konfigürasyonlarını tahmin edebilir, bütün geçişleri aynı anda çalıştırabilir ve tahminlerini sonunda denetleyebilir. Adımlar için bir sayaç her yolu durdurur.

## Yol problemi

$G$, köşeleri $1, \dots, m$ olan yönlü bir çizge olsun. Onu bir kelime olarak, önce $1^m 0$, sonra tablosunun $m^2$ elemanı ile yazarız; burada $(u, v)$ için olan eleman, $u$'dan $v$'ye bir ayrıt varsa $1$'dir. Şu kümeye [[directed-path-problem|**yönlü çizgede yol problemi**]] (path problem in a directed graph) denir:
$$ \mathrm{PATH} = \{ \langle G, s, t \rangle : \text{bir yol vardır, başlangıcı } s \text{, bitişi } t \text{, çizgesi } G \} . $$

::: theorem thm:spcx-path-nl-complete (PATH NL-tamdır) {lean="none: Mathlib has no space classes"}
$\mathrm{PATH}$ kümesi NL-tamdır.
:::

::: proof
*$\mathrm{NL}$ içindedir.* $s$'den $t$'ye bir yol varsa, $m$'den az ayrıtı olan bir yol da vardır. Nondeterministik bir makine, bir $v$ köşesinin numarasını ve adımlar için bir sayaç tutar. $v = s$ ile başlar. $v \neq t$ olduğu sürece bir $w$ köşesi tahmin eder, $v$'den $w$'ye bir ayrıt olduğunu tabloda denetler, $v$'nin yerine $w$'yi koyar ve sayaca $1$ ekler. Böyle bir ayrıt yoksa ya da sayaç $m$'ye ulaşırsa reddeder. $v = t$ ise kabul eder. Sayıların en çok $\ell(m)$ basamağı vardır ve $m \leq n$ olur.

*$\mathrm{NL}$ içindeki her küme ona indirgenir.* $N$, $A$'ya $c \, \ell(n)$ alanda karar versin. $N$'yi, kabul eden tek bir konfigürasyonu olacak şekilde değiştiririz. $N$, uğradığı her hücrede bir işaret tutar ve kabul etmeden önce bütün bu hücreleri siler ve bütün kafaları başlangıca geri getirir. Uzunluğu $n$ olan bir $x$ girdisi üzerinde her konfigürasyonu, @thm:spcx-space-time ispatındaki gibi, hepsi aynı $L = O(\log n)$ uzunluğunda olan birer kelime olarak yazarız. $G_x$ çizgesinin, uzunluğu $L$ olan $2^L$ kelimenin her biri için bir köşesi vardır. $C$ ve $D$ konfigürasyon ise ve $N$'nin $x$ üzerindeki bir adımı $C$'den $D$'ye götürüyorsa, $C$'den $D$'ye bir ayrıt gider. $s$ başlangıç konfigürasyonu, $t$ de kabul eden konfigürasyon olsun. O zaman $N$, $x$'i ancak ve ancak $G_x$'in $s$'den $t$'ye bir yolu varsa kabul eder.

Bir makine $\langle G_x, s, t \rangle$'yi logaritmik alanda yazar. Önce $L$ hücreyi işaretler ve bir sayacın yardımıyla $2^L$ tane bir, sonra da bir $0$ yazar. Ardından $L$ basamaklı iki sayaçla bütün $(C, D)$ ikililerinden geçer. Her ikili için $C$'deki girdi kafasının $i$ konumunu okur, girdi şeridinde $x_i$ harfini bulur ve $D$'yi $C$'nin bir ya da iki ardılıyla karşılaştırır. $1$ ya da $0$ yazar. Sonunda $s$ ve $t$'yi yazar.
:::

::: example ex:spcx-reduction-size (Çizgenin büyüklüğü)
@ex:spcx-two-blocks içindeki $R'$ makinesini ve $n = 1000$ harfli girdileri alın. Girdi kafasının konumu için $10$ basamak, durum için $3$ basamak, çalışma şeridinin $12$ hücresi için de $36$ basamak gerekir; bir sembol ve kafanın işareti için $3$ basamak kullanılır. Bu yüzden $L \leq 49$ olur ve çizgenin $2^{49} \approx 5.6 \cdot 10^{14}$ köşesi vardır; bunların neredeyse hepsi ayrıtsızdır.
:::

Demek ki @prop:spcx-log-composition gereğince, ancak ve ancak $\mathrm{PATH} \in \mathrm{L}$ ise $\mathrm{L} = \mathrm{NL}$ olur. Savitch'in labirent için yöntemi $\mathrm{PATH}$'i $O(\log^2 n)$ alanda çözer. 24 Aralık 2026'da onu $o(\log^2 n)$ alanda çözmenin hiçbir yolu bilinmiyordu. Yönsüz çizgeler için logaritmik alan yeter. Bu, O. Reingold'un bir teoremidir [@reingold2008] ve Bölüm 5 ona geri döner.

::: check chk:spcx-log-space
1. $G$ makinesi $f(x)$ üzerinde $10^4$ adım yapıyor. @prop:spcx-log-composition içindeki $H$ makinesi $F$'yi kaç kez başlatır?
2. $\mathrm{L}$ makinelerinin, bir çizgenin tablosunu ayrıtlarının bir listesinden hesaplayabildiğini gösterin.
3. $\mathrm{PATH} \in \mathrm{NL}$ olduğunun ispatının hangi kısmı, adımlar için olan sayaç olmadan bozulur?
:::
