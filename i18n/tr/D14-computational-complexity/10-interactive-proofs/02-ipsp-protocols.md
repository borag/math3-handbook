---
title: Soru soran bir doğrulayıcı
source: content/D14-computational-complexity/10-interactive-proofs/02-ipsp-protocols.md
source_hash: "a04b39f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kurallar

::: definition def:ipsp-protocol (Doğrulayıcı, ispatlayıcı, konuşma) {lean="none: Mathlib has no machines that exchange messages"}
$p$, $p(n) \geq 1$ olan bir polinom olsun. Sınırı $p$ olan bir $V$ *doğrulayıcısı* deterministik bir makinedir. Uzunluğu $n$ olan bir $x$ girdisi için, hilesiz paralardan oluşan bir $r \in \{0, 1\}^{p(n)}$ kelimesi vardır. $x$'ten, $r$'den ve o ana kadarki cevapların listesinden şu üç şeyden birini hesaplar: sonraki soruyu, “kabul” sonucunu ya da “ret” sonucunu. Bütün konuşmada en çok $p(n)$ adım atar. $p(n)$'den uzun bir cevap $p(n)$ harften sonra kesilir.

Bir $P$ *ispatlayıcısı* bir fonksiyondur. $x$'i ve $q_1, \dots, q_i$ sorularını alır ve $a_i$ cevabını verir.

$V$ ile $P$'nin $x$ üzerinde $r$ paralarıyla *konuşması*, $V$ kabul ya da reddedene kadar ürettikleri $q_1, a_1, q_2, a_2, \dots$ listesidir. Bir soru cevabıyla birlikte bir *turdur*.
:::

Adımlar üzerindeki sınır, @lem:tihi-clock içindeki gibi bir saattir. $p(n)$ adımdan sonra durmamış bir doğrulayıcı reddeder. Demek ki en çok $p(n)$ tur vardır ve her sorunun en çok $p(n)$ harfi vardır. @fig:ipsp-rounds mesajları gösterir.

::: figure fig:ipsp-rounds {fig=d14-ipsp-rounds width=0.9}
İki turlu bir konuşma, yukarıdan aşağıya okunur. Paralar doğrulayıcının tarafında kalır.
:::

Paralar *gizlidir*: ispatlayıcı soruları görür, ama $r$'yi görmez. İspatlayıcı bütün önceki soruları ve kendi cevaplarını da hatırlar, çünkü cevaplarını yeniden hesaplayabilir. $P$'nin zamanı üzerinde de hiçbir sınır yoktur. Kendi paralarını atan bir ispatlayıcı en iyi fonksiyondan daha iyi olamaz, çünkü şansı fonksiyonlar üzerinden bir ortalamadır.

Sabit $V$, $P$ ve $x$ için $V$'nin kabul etmesi olasılığı bir sayımdır: konuşması kabulle biten $r \in \{0, 1\}^{p(n)}$ kelimelerinin sayısı bölü $2^{p(n)}$.

::: definition def:ipsp-class (IP sınıfı) {lean="none: Mathlib has no interactive proofs"}
Şu iki özelliği olan bir $V$ doğrulayıcısı varsa bir $A$ kümesi **IP sınıfı** (class IP) içindedir; bu sınıf $\mathrm{IP}$ ile gösterilir.

1. *Tamlık.* Öyle bir $P$ ispatlayıcısı vardır ki her $x \in A$ için doğrulayıcı, $P$ ile konuşmasında $x$'i en az $\frac23$ olasılıkla kabul eder.
2. *Sağlamlık.* Her $x \notin A$ için ve her $P^*$ ispatlayıcısı için doğrulayıcı, $P^*$ ile konuşmasında $x$'i en çok $\frac13$ olasılıkla kabul eder.
:::

Madde 1'deki ispatlayıcıya *dürüst ispatlayıcı* denir. C9 Kriptografi, Bölüm 9, aynı türden konuşmayı başka bir amaç için kullanır.

::: pitfall pit:ipsp-soundness (Doğrulayıcıyı yalancılara karşı test edin)
$V$'yi dürüst ispatlayıcıya karşı oynatan bir program yalnızca tamlığı test eder. Sağlamlık her $P^*$ fonksiyonundan söz eder. Bir yalancı herhangi bir kelime gönderebilir. Bu yüzden bir doğrulayıcı, her cevabın biçimini onu kullanmadan önce denetlemelidir.
:::

## Paralar olmadan konuşmalar

::: proposition prop:ipsp-deterministic (Paralar olmadan sınıf NP'dir) {lean="none: a statement about interactive machines"}
Bir küme, ancak ve ancak paralarını yok sayan bir doğrulayıcıyla $\mathrm{IP}$ içinde ise $\mathrm{NP}$ içindedir.
:::

::: proof
$A \in \mathrm{NP}$ olsun. Doğrulayıcı bir boş soru sorar, cevabı bir sertifika olarak alır ve onu denetler. Hata $0$'dır.

Tersine, $V$ paralarını yok saysın. O zaman her konuşma $0$ ya da $1$ olasılıkla kabul edilir. $x \in A$ için, $V$'nin kabul ettiği bir $a_1, a_2, \dots$ cevap listesi vardır. Bu liste bir sertifikadır: uzunluğu en çok $p(n)$ olan en çok $p(n)$ kelimesi vardır ve deterministik bir makine $V$'yi bu cevaplarla oynatır. $V$ böyle bir listeyi kabul ederse bu cevapları veren ispatlayıcı $V$'nin kabul etmesini sağlar ve sağlamlık gereğince $x \in A$ olur.
:::

## Tekrarlanan çalıştırmalar

::: proposition prop:ipsp-repeat (Küçük hata) {lean="none: Mathlib has no interactive proofs"}
$A \in \mathrm{IP}$ olsun ve $q$, $q(n) \geq 1$ olan bir polinom olsun. O zaman $A$ için, uzunluğu $n$ olan her girdide hatası, hem dürüst ispatlayıcı için hem de öbür her ispatlayıcı için, en çok $2^{-q(n)}$ olan bir doğrulayıcı vardır.
:::

::: proof
Yeni doğrulayıcı $V$'yi $k = 12 q(n)$ kez, art arda, her seferinde yeni paralarla çalıştırır. Her sorunun önüne çalıştırmanın numarasını yazar ve $\frac k2$'den fazla çalıştırma kabul ederse kabul eder. Böylece dürüst ispatlayıcı bir çalıştırmanın nerede başladığını bilir ve her çalıştırmayı ilkiymiş gibi ele alır.

*Bir yalancı.* $x \notin A$ olsun. Bir ispatlayıcı $i$ numaralı çalıştırmada önceki çalıştırmalarda gördüklerini kullanabilir, dolayısıyla çalıştırmaların bağımsız olması gerekmez. $i$ numaralı çalıştırma kabul ederse $X_i$, $1$, aksi hâlde $0$ olsun. $1, \dots, i - 1$ numaralı çalıştırmaların bütün paralarını sabitleyin. O zaman $i$ numaralı çalıştırmadan önceki konuşma sabittir ve $i$ numaralı çalıştırmada ispatlayıcı, bu çalıştırmanın sorularının sabit bir fonksiyonudur. Bu, @def:ipsp-class, Madde 2'deki ispatlayıcılardan biridir. Demek ki bu koşul altında $X_i = 1$'in olasılığı en çok $\frac13$'tür ve $2^{X_i}$'nin ortalaması en çok $1 + \frac13 = \frac43$'tür. Bu, önceki paraların bütün değerleri için geçerlidir. Demek ki çarpanları, sonuncusundan başlayarak birer birer kaldırabilir ve $S = X_1 + \dots + X_k$ için şunu elde ederiz:
$$ \mathbb{E} \bigl[ 2^{S} \bigr] \leq \Bigl( \frac43 \Bigr)^k . $$
Markov eşitsizliği (@thm:markov-inequality) gereğince
$$ \Pr \Bigl[ S \geq \frac k2 \Bigr] \leq \Bigl( \frac43 \Bigr)^k 2^{-k/2} = \Bigl( \frac89 \Bigr)^{k/2} = \Bigl( \frac89 \Bigr)^{6 q(n)} < 2^{-q(n)} , $$ {#eq:ipsp-repeat}
olur, çünkü $\bigl( \frac89 \bigr)^6 = 0.493\ldots < \frac12$'dir.

*Dürüst ispatlayıcı.* $x \in A$ olsun. Reddeden çalıştırmaların sayısıyla yapılan aynı hesap, en az $\frac k2$ çalıştırmanın reddetmesi olasılığı için aynı sınırı verir.
:::

## En iyi ispatlayıcı

::: example ex:ipsp-game (İki paralı bir doğrulayıcı)
Doğrulayıcının $b$ ve $c$ paraları vardır. $q = bc$ sorusunu, yani çarpımı gönderir. Cevap $b$ ise kabul eder.

Bu, şans ile bir oyuncu arasında bir oyundur. $1$ sorusu yalnızca $11$ paralarından gelir ve $1$ cevabı doğrudur. $0$ sorusu $00$, $01$ ve $10$'dan gelir. $0$ cevabı bu kelimelerden ikisi için, $1$ cevabı ise biri için doğrudur. Demek ki en iyi ispatlayıcı $4$ kelimeden $1 + 2 = 3$ tanesi için doğru cevap verir. @fig:ipsp-game-tree ağacı gösterir. Bir soruda dalların sayıları toplanır, çünkü dalı şans seçer. Bir cevapta ispatlayıcı en büyüğünü alır.
:::

::: figure fig:ipsp-game-tree {fig=d14-ipsp-game-tree width=0.95}
@ex:ipsp-game oyunu. Her yaprakta, ona götüren ve kabul edilen rastgele seçim kelimelerinin sayısı vardır. Kalın dallar en iyi ispatlayıcının seçimleridir ve oyunun değeri $\frac34$'tür.
:::

::: proposition prop:ipsp-in-pspace (IP, PSPACE içindedir) {lean="none: Mathlib has no interactive proofs and no space classes"}
$\mathrm{IP} \subseteq \mathrm{PSPACE}$ olur. Ayrıca her doğrulayıcı için, her girdide en büyük kabul olasılığına ulaşan bir ispatlayıcı vardır ve bir makine onun cevaplarını polinom alanda hesaplar.
:::

::: proof
$V$ ve $x$'i sabitleyin ve $p = p(n)$ koyun. Bir *geçmiş*, uzunlukları en çok $p$ olan soru ve cevaplardan oluşan bir $h = (q_1, a_1, \dots, q_i, a_i)$ listesidir; $i = 0$ da olabilir. $r$ paralarıyla $V$, $a_1, a_2, \dots$ cevaplarını aldığında tam olarak $q_1, \dots, q_i$ sorularını soruyorsa $r$ rastgele seçim kelimesi $h$'ye *uyar*. $N(h)$, bir ispatlayıcı konuşmayı $h$'den sürdürürse $h$'ye uyan ve kabule götüren rastgele seçim kelimelerinin en büyük sayısı olsun. Bu en büyük değer vardır: cevaplar $p$ harften sonra kesilir ve en çok $p$ tur vardır, dolayısıyla yalnızca sonlu sayıda fonksiyonun $x$ üzerindeki etkisi farklıdır.

$c(h)$, $h$'ye uyan ve $V$'nin $h$'den hemen sonra kabul ettiği rastgele seçim kelimelerinin sayısı olsun. Şunu iddia ediyoruz:
$$ N(h) = c(h) + \sum_{q} \max_{a} N(h, q, a) , $$ {#eq:ipsp-tree}
burada $q$ ve $a$, uzunluğu en çok $p$ olan bütün kelimeleri tarar. $h$'ye uyan her rastgele seçim kelimesi $V$'yi durdurur ya da $V$'ye bir $q$ sorusu sordurur. Bu durumlar birbirini dışlar. Farklı sorulardan sonra ispatlayıcı, birbiriyle hiçbir ilgisi olmayan cevaplar verebilir. Demek ki toplamın en büyük değeri, en büyük değerlerin toplamıdır.

*Alan.* @eq:ipsp-tree özyinelemesinin derinliği en çok $p$'dir. Her düzey $h$'yi, $q$'yu, $a$'yı, bir kısmi toplamı ve bir en büyük değeri saklar. Sayılar en çok $2^p$'dir, dolayısıyla en çok $p + 1$ bitleri vardır. Makine $c(h)$'yi, $V$'yi bütün rastgele seçim kelimeleriyle art arda çalıştırarak bulur. Demek ki polinom alan yeterlidir ve bütün sayılar kesindir.

*Sınıf.* $V$, $A$ için bir doğrulayıcı olsun. O zaman, boş $h_0$ geçmişi için, $x \in A$ olması ancak ve ancak $3 N(h_0) \geq 2 \cdot 2^p$ ise doğrudur.

*İspatlayıcı.* $h$ geçmişinden ve $q$ sorusundan sonra ispatlayıcı, $N(h, q, a)$'nın en büyük olduğu ilk $a$ kelimesiyle cevap verir. @eq:ipsp-tree ve tümevarım gereğince $N(h_0)$'a ulaşır. $h$'yi bilmek için kendi önceki cevaplarını yeniden hesaplar.
:::

Şans ile ispatlayıcı, $\mathrm{TQBF}$'nin bir formülünde $\forall$ ile $\exists$'in yaptığı gibi (@sec:spcx-tqbf) sırayla gelir; $\forall$'un yerinde bir toplam vardır.

Bu kısmın ispatları görelileşir (@def:phie-relativized). $V$'nin bir $A$ kâhini varsa @prop:ipsp-in-pspace, $\mathrm{IP}^A \subseteq \mathrm{PSPACE}^A$ verir, çünkü $A$ kâhinli, polinom alanda bir makine $V$'yi oynatabilir. Burada soru şeridinin hücreleri alana sayılır.

::: check chk:ipsp-protocols
1. @def:ipsp-class içinde ispatlayıcı hangi yerde $x$'e bağlıdır ve neden kimsenin onu hesaplaması gerekmez?
2. İspatlayıcı, biten çalıştırmaların bütün paralarını öğrense bile @eq:ipsp-repeat içindeki sınır neden doğrudur?
3. Doğrulayıcı $0$ ile $2$ arasında bir sayı olan $q = b + c$'yi gönderirse ve yine $b$'yi isterse @ex:ipsp-game oyununun değerini hesaplayın.
:::
