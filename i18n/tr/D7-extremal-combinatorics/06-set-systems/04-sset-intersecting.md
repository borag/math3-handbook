---
title: Kesişen aileler
source: content/D7-extremal-combinatorics/06-set-systems/04-sset-intersecting.md
source_hash: "32661c79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün $S, T \in \mathcal{F}$ için $S \cap T \ne \emptyset$ olan bir $\mathcal{F}$ ailesine **kesişen aile** (intersecting family) denir. $S = T$ olmasına da izin veririz, bu yüzden $\emptyset$ hiçbir zaman üye değildir. Üyeler herhangi bir büyüklükte olabiliyorsa, $[n]$'nin alt kümeleri için en büyük sayı $2^{n-1}$'dir. Bu, D4'teki @prop:corr-kleitman-union önermesinin $k = 1$ durumudur: $k$ kesişen ailenin birleşiminin en çok $2^n - 2^{n-k}$ üyesi vardır. @exr:sset-any-size alıştırması bu durumun kısa bir ispatını ister.

Bu kısımda bütün üyelerin büyüklüğü aynı $k$ sayısıdır. $n < 2k$ ise $[n]$ içindeki herhangi iki $k$-küme kesişir ve $\binom{[n]}{k}$ kesişen bir ailedir. $n \ge 2k$ için basit bir aday vardır: bir $x$ elemanını sabit tutalım ve onu içeren bütün $k$-kümeleri alalım. Bu aileye $x$'in *yıldızı* deriz. Yıldızın $\binom{n-1}{k-1}$ üyesi vardır.

::: theorem thm:sset-ekr (Erdős, Ko ve Rado)
$k \ge 1$ ve $n \ge 2k$ olsun ve $\mathcal{F}$, $[n]$ içindeki $k$-kümelerden oluşan kesişen bir aile olsun. O zaman şu geçerlidir:
$$ \lvert \mathcal{F} \rvert \le \binom{n-1}{k-1} . $$ {#eq:sset-ekr}
$n > 2k$ için eşitlik yalnızca bir elemanın yıldızı için geçerlidir.
:::

Bu teoreme **Erdős-Ko-Rado teoremi** (Erdős-Ko-Rado theorem) denir. G. O. H. Katona çember kullanan bir ispat buldu ve biz onu izliyoruz. Plan şudur: $[n]$'nin elemanlarını bir çembere yerleştirin ve yalnızca elemanları komşu olan $k$-kümelere bakın. Bir çember üzerinde bu kümelerin en çok $k$ tanesi $\mathcal{F}$'de olabilir. Sonra bütün çemberler üzerinden alınan bir ortalama sınırı verir. Eşitlik durumu için çemberi, iki komşunun yer değiştirmeleriyle değiştiririz.

## Çember üzerinde yaylar

$n$ yeri olan bir çember alın. Art arda gelen $k$ yerden oluşan kümeye *yay* denir. $n > k$ için, her ilk yer için bir tane olmak üzere $n$ yay vardır.

::: lemma lem:sset-circle
$k \ge 1$ ve $n \ge 2k$ olsun ve $\mathcal{G}$, $n$ yeri olan bir çember üzerinde $k$ yerli yaylardan oluşan kesişen bir aile olsun. O zaman $\lvert \mathcal{G} \rvert \le k$ olur. $n > 2k$ ve $\lvert \mathcal{G} \rvert = k$ ise $\mathcal{G}$, bir $p$ yerini içeren bütün yaylardan oluşur.
:::

::: proof
$A \in \mathcal{G}$ olsun. Yerleri, $A$'nın yerleri $1, \dots, k$ olacak şekilde numaralandırırız. $1 \le i \le k - 1$ için $L_i$ son yeri $i$ olan yay, $R_i$ de ilk yeri $i + 1$ olan yay olsun. $n \ge 2k$ olduğundan, $A$ ile kesişen ve $A$ olmayan her yay bunlardan biridir. $L_i$ ve $R_i$ yaylarının birlikte art arda gelen $2k \le n$ yeri vardır, bu yüzden ayrıktırlar. Demek ki her $i$ için bunların en çok biri $\mathcal{G}$'dedir. Bu, $\lvert \mathcal{G} \rvert \le 1 + (k - 1) = k$ verir.

Şimdi $n > 2k$ ve $\lvert \mathcal{G} \rvert = k$ olsun. O zaman her $i$ için $L_i$ ve $R_i$ yaylarından yalnız biri $\mathcal{G}$'dedir. $L_i$ ve $R_{i+1}$ yayları, $i - k + 1$ yerinden $i + k + 1$ yerine uzanan $2k + 1 \le n$ yerin içindedir ve ayrıktır. Bu yüzden $L_i \in \mathcal{G}$ olması $R_{i+1} \notin \mathcal{G}$ verir, bu da $L_{i+1} \in \mathcal{G}$ verir. Demek ki $1 \le p \le k$ olan öyle bir $p$ sayısı vardır ki $i < p$ için $R_i \in \mathcal{G}$ ve $i \ge p$ için $L_i \in \mathcal{G}$ olur. Bu yayların ilk yerleri $2, \dots, p$ ve $p - k + 1, \dots, 0$'dır. $A$ ile birlikte, ilk yeri $p - k + 1$ ile $p$ arasında olan bütün yayları elde ederiz. Bunlar $p$'yi içeren yaylardır.
:::

@fig:sset-circle, ispattaki ikilileri $n = 8$ ve $k = 3$ için gösteriyor.

::: figure fig:sset-circle {fig=d7-sset-circle width=1}
$n = 8$ yeri olan çember ve $k = 3$ yerli yaylar. Yaylar çemberin dışında kalın çizgilerle çizilmiştir. (a) Yerleri 1, 2, 3 olan $A$ yayı ve onunla kesişen dört yay. Bunlar, ayrık yaylardan oluşan $L_1, R_1$ ve $L_2, R_2$ ikililerini oluşturur, bu yüzden en çok $1 + 2 = 3$ yay birbiriyle kesişir. (b) Sınıra ulaşan üç yay. Bunlar 3 yerini içeren bütün yaylardır.
:::

$n = 2k$ için ikinci önerme yanlıştır: $L_i$ ve $R_i$ yayları birbirinin tümleyenidir ve her tümleyen ikilisinden bir yay seçmenin her yolu işe yarar.

## Teoremin ispatı

::: proof {of=thm:sset-ekr}
*Sınır.* $[n]$'nin elemanlarını çembere yerleştirmenin, dönme farkıyla, bir yoluna *devirli sıralama* denir. Bunlardan $(n-1)!$ tane vardır. Bir $k$-küme olan $S$'nin elemanlarının yerleri komşu ise $S$, devirli sıralamanın bir yayıdır. Bu, $k! \, (n-k)!$ devirli sıralamada olur: $S$'nin elemanları bir sırayla gelir, sonra da öbür elemanlar bir sırayla gelir.

Bir devirli sıralama ile $\mathcal{F}$'nin onda yay olan bir üyesinden oluşan ikilileri sayarız. @lem:sset-circle gereğince her sıralama en çok $k$ ikilide bulunur. Buna göre
$$ \lvert \mathcal{F} \rvert \cdot k! \, (n-k)! \le k \cdot (n-1)! , $$ {#eq:sset-circle-count}
ve $\frac{k \, (n-1)!}{k! \, (n-k)!} = \binom{n-1}{k-1}$ olur.

*Eşitlik.* $n > 2k$ ve $\lvert \mathcal{F} \rvert = \binom{n-1}{k-1}$ olsun. $k = 1$ için ailenin tek bir üyesi vardır ve bu bir yıldızdır. $k \ge 2$ olsun. Şimdi @eq:sset-circle-count bir eşitliktir, bu yüzden her devirli sıralamada tam olarak $k$ yay $\mathcal{F}$'dedir. Lemma gereğince bunlar bir elemanı içeren yaylardır. Bu elemana sıralamanın *merkezi* deriz. Merkez biriciktir, çünkü $p$'yi içeren yayların ortak yeri yalnızca $p$'dir.

*Merkez değişmez.* Bir devirli sıralama alın ve yerlerini, $x$ merkezinin yeri 0 olacak şekilde, $n$ modülüne göre $0, 1, \dots, n - 1$ ile numaralandırın. $T_s$, ilk yeri $s$ olan yay olsun. Buna göre $T_s \in \mathcal{F}$ olması ancak ve ancak $-k + 1 \le s \le 0$ ise doğrudur. $1 \le i \le n - 2$ olmak üzere $i$ ve $i + 1$ yerlerindeki elemanların yerlerini değiştirin. $x$'in yeni sıralamanın da merkezi olduğunu iddia ediyoruz.

Yalnızca iki yay başka kümelere dönüşür: $i$ yerinde biten $T_{i-k+1}$ ve $i + 1$ yerinde başlayan $T_{i+1}$. Birincisi 0 yerini yalnızca $i \le k - 1$ ise içerir. İkincisi onu yalnızca $i + k \ge n$ ise içerir. $k - 1 < n - k$ olduğundan bunların en çok biri $x$'i içerir. Hiçbiri içermiyorsa, $x$'i içeren $k$ yay önceki kümelerle aynıdır, bu yüzden $x$ merkez olarak kalır.

Aksi hâlde $i \le k - 1$ olduğunu varsayabiliriz, çünkü öbür durum bunun ayna görüntüsüdür. O zaman $x$'i içeren yayların $k - 1$ tanesi $\mathcal{F}$'nin değişmemiş üyeleridir. $x$'i içermeyen yaylar, $T_{i+1}$ dışında, $\mathcal{F}$'nin dışındaki değişmemiş kümelerdir. Demek ki yeni sıralamanın bir yayı daha $\mathcal{F}$'dedir ve bu yay $T_{i-k+1}$ veya $T_{i+1}$'dir. $T_{i-k+1}$ ise $x$ merkezdir. $T_{i+1}$ olduğunu varsayalım. Lemma gereğince $\mathcal{F}$'deki $k \ge 2$ yayın ilk yerleri komşudur, bu yüzden $i$ veya $i + 2$ bunlardan biridir. Ama $1 \le i$ ve $i + 2 \le k + 1 \le n - k$'dir ve $i + 1$ dışındaki bütün ilk yerler, $n$ modülüne göre, $n - k + 1$ ile $n$ arasındadır. Bu bir çelişkidir.

*Son.* $1, \dots, n-1$ yerlerindeki komşuların yer değiştirmeleri, bir devirli sıralamadan bütün öbürlerine götürür. Demek ki $x$ bütün devirli sıralamaların merkezidir. $x$'i içeren her $k$-küme bir devirli sıralamanın yayıdır, bu yüzden $\mathcal{F}$'dedir. Demek ki $\mathcal{F}$, $x$'in yıldızını içerir ve her ikisinin üye sayısı aynıdır.
:::

::: example ex:sset-seven-three ($n = 7$ ve $k = 3$ için sayılar)
$[7]$ içinde 35 üçlü ve $6! = 720$ devirli sıralama vardır. Her üçlü bunların $3! \cdot 4! = 144$ tanesinde bir yaydır. Kesişen bir ailenin her sıralamada en çok 3 yayı vardır, bu yüzden en çok $3 \cdot 720 / 144 = 15$ üyesi vardır. Bu, bütün üçlülerin yedide üçüdür. Genel olarak sınır, bütün $k$-kümelerin $k/n$ kesridir, çünkü $\binom{n-1}{k-1} = \frac{k}{n} \binom{n}{k}$ olur.
:::

::: pitfall pit:sset-small-n ($n$'nin aralığı)
@eq:sset-ekr sınırı $n < 2k$ için yanlıştır. $n = 5$ ve $k = 3$ için 10 üçlünün tamamı kesişen bir aile oluşturur, ama $\binom{4}{2} = 6$'dır. $n = 2k$ için sınır doğrudur, ama ona ulaşan aile yalnızca yıldız değildir. $n = 4$ ve $k = 2$ için $12, 13, 23$ üçgeninin 3 üyesi vardır, yani bir yıldızınki kadar. @exr:sset-half alıştırması $n = 2k$ için en büyük büyüklükteki bütün aileleri sayar.
:::

## Kaydırmalar

Teoremin ilk ispatı başka bir araç kullandı ve sonraki kısımlarda bu araca ihtiyacımız var. Bir ailenin üyelerini, her seferinde bir değiştirmeyle, küçük elemanlara doğru iteriz.

::: definition def:sset-shift (Kaydırma)
$\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan bir aile ve $1 \le i < j \le n$ olsun. $A \in \mathcal{F}$ için şöyle tanımlayalım:
$$ S_{ij}(A) = \begin{cases} (A \setminus \{j\}) \cup \{i\} & \text{eğer } j \in A, \; i \notin A, \; (A \setminus \{j\}) \cup \{i\} \notin \mathcal{F}, \\ A & \text{aksi hâlde.} \end{cases} $$
$\mathcal{F}$'nin *kaydırması* $S_{ij}(\mathcal{F}) = \{ S_{ij}(A) : A \in \mathcal{F} \}$ ailesidir. $S_{ij}(\mathcal{F}) = \mathcal{F}$ ise $\mathcal{F}$, $S_{ij}$ altında *kararlıdır* deriz.
:::

Bir ailenin yerine aynı büyüklükte daha basit bir aile koyan bu türden bir işleme **sıkıştırma** (compression) denir. Tanımı okumanın yararlı bir yolu şudur. Bir $A$ kümesi için $A^*$, $i$ ile $j$ rollerini değiştirdiğinde elde ettiğimiz küme olsun. Buna göre $A$ bunların her ikisini içeriyorsa veya hiçbirini içermiyorsa $A^* = A$ olur ve $A^{**} = A$'dır. O zaman şu geçerlidir:
$$ A \in S_{ij}(\mathcal{F}) \iff \begin{cases} A \in \mathcal{F} \text{ veya } A^* \in \mathcal{F} & \text{eğer } i \in A, \; j \notin A, \\ A \in \mathcal{F} \text{ ve } A^* \in \mathcal{F} & \text{eğer } j \in A, \; i \notin A, \\ A \in \mathcal{F} & \text{aksi hâlde.} \end{cases} $$ {#eq:sset-shift-rule}
$A$ ve $A^*$ kümelerinden biri $\mathcal{F}$'de ise, $i$'yi içeren küme kaydırmadadır. $j$'yi içeren küme ise yalnızca her ikisi de $\mathcal{F}$'de idiyse kaydırmadadır.

::: proposition prop:sset-shift
$\mathcal{F}$, $[n]$'nin alt kümelerinden oluşan bir aile olsun.

1. $S_{ij}(\mathcal{F})$ ailesinin her büyüklükten üye sayısı $\mathcal{F}$'ninkiyle aynıdır.
2. $\mathcal{F}$ kesişen ise $S_{ij}(\mathcal{F})$ de kesişendir.
3. Aileyi değiştiren kaydırmalar uygularsak, süreç sonlu sayıda adımdan sonra durur.
:::

::: proof
*Madde 1.* @eq:sset-shift-rule gereğince $S_{ij}(\mathcal{F})$ ve $\mathcal{F}$ ailelerinin her $\{A, A^*\}$ ikilisindeki üye sayısı aynıdır ve $A$ ile $A^*$ aynı büyüklüktedir.

*Madde 2.* $A, B \in S_{ij}(\mathcal{F})$ ve $A \cap B = \emptyset$ olduğunu varsayalım. Bunların ikisi birden $\mathcal{F}$'de değildir, bu yüzden $A \notin \mathcal{F}$ olsun. @eq:sset-shift-rule gereğince $A$, $i$'yi içerir ve $j$'yi içermez, ayrıca $A^* \in \mathcal{F}$ olur. $B$ ile $A$ ayrık olduğundan $i \notin B$'dir. $j \in B$ ise kuralın ikinci satırı gereğince $B^* \in \mathcal{F}$ olur. $j \notin B$ ise üçüncü satır gereğince $B^* = B \in \mathcal{F}$ olur. Her iki durumda $A^*$ ve $B^*$, $\mathcal{F}$'nin üyeleridir ve $A^* \cap B^* = (A \cap B)^* = \emptyset$ olur. Bu bir çelişkidir.

*Madde 3.* Bütün üyelerin bütün elemanlarının toplamını ele alalım. Değişen her üye $j$'nin yerine daha küçük olan $i$ sayısını koyar, bu yüzden toplam küçülür. Toplam negatif olmayan bir tam sayıdır, bu yüzden bu sonlu sayıda kez olur.
:::

::: example ex:sset-shift (Bir üçgen aşağı iner)
$\mathcal{F} = \{23, 24, 34\}$ ailesini alın. $S_{12}$ kaydırması $23$'ün yerine $13$'ü, $24$'ün yerine $14$'ü koyar. Sonra $S_{23}$, $13$'ün yerine $12$'yi, $34$'ün yerine $24$'ü koyar ve elimizde $\{12, 14, 24\}$ olur. $S_{34}$ kaydırması $\{12, 13, 23\}$ verir. Bu aile bütün kaydırmalar altında kararlıdır. $S_{12}$ ve $S_{13}$ onu $13$'e veya $12$'ye taşıyabilecek olsa da $23$ kümesi yerinde kalır, çünkü her ikisi de ailededir. Bütün elemanların toplamı 18'den 16'ya, 14'e ve 12'ye iner.
:::

Son aile kaydırmaların sırasına bağlı olabilir. $12, 14, 23$ ailesinden $S_{34}$ kaydırması $12, 13, 23$ ailesine, $S_{12}$ ise $12, 13, 14$ ailesine götürür ve her ikisi de kararlıdır. Ama son ailenin her zaman şu özelliği vardır: $j \in A \in \mathcal{F}$, $i \notin A$ ve $i < j$ ise $(A \setminus \{j\}) \cup \{i\} \in \mathcal{F}$ olur.

::: check chk:sset-intersecting
1. $[5]$ içinde 4 ikiliden oluşan kaç kesişen aile vardır? Cevabı hangi teorem verir?
2. $n = 8$ ve $k = 3$ için verilen bir üçlü kaç devirli sıralamada yaydır? @eq:sset-circle-count eşitsizliğinin 21 sınırını verdiğini kontrol edin.
3. $S_{12}$ kaydırmasını $\{2\}, \{1, 3\}, \{2, 3\}$ ailesine uygulayın. Hangi üyeler yerinde kalır ve neden?
:::
