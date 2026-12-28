---
title: Küçük bir devre için sınayıcılar
source: content/D14-computational-complexity/11-pcp-theorem/07-pcpg-testers.md
source_hash: "44f94d26"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki kısımda doğrulayıcı sistemi biliyor ve bir çözüm olup olmadığını bilmek istiyordu. Şimdi biri bize bir $a$ kelimesi de veriyor ve bir devrenin *bu* kelimeyi kabul edip etmediğini soruyoruz. $a$'nın yalnızca birkaç bitini okumak istiyoruz. O zaman kabul edilen bir kelimenin hemen yanındaki bir kelime ondan ayırt edilemez. Bu yüzden daha azını isteriz: bütün kabul edilen kelimelerden uzak olan kelimeler reddedilmelidir.

## Kabul edilenden uzak

Uzunluğu $k$ olan iki kelimenin *göreli uzaklığı*, farklı oldukları yerlerin oranıdır. $C$, $k \geq 1$ girdili bir devre olsun. $a \in \{0, 1\}^k$ kelimesinin, $C$'nin kabul ettiği her kelimeye göreli uzaklığı en az $\delta$ ise $a$, $C$'den *$\delta$-uzaktır*. $C$ hiçbir kelimeyi kabul etmiyorsa her $a$, $1$-uzaktır.

::: definition def:pcpg-tester (Atama sınayıcısı) {lean="none: Mathlib has no Boolean circuits"}
$q \geq 1$ ve $\rho > 0$ olsun. $q$ bitli ve $\rho$ güçlü bir **atama sınayıcısı** (assignment tester) bir algoritmadır. $k \geq 1$ girdili bir $C$ devresinden bir $N \geq 1$ uzunluğu ve $R \geq 1$ kısıttan oluşan bir liste hesaplar. Her kısıtın, $a \in \{0, 1\}^k$ ve $\pi \in \{0, 1\}^N$ olmak üzere bir $(a, \pi)$ kelimesinde $q$ yeri ve kabul edilen cevapların bir tablosu vardır. $\pi$ kelimesi *eklenen ispattır*. Her $C$ devresi ve her $a \in \{0, 1\}^k$ için aşağıdakiler geçerlidir.

1. $C(a) = 1$ ise $(a, \pi)$'nin bütün kısıtları sağladığı bir $\pi$ vardır.
2. $0 < \delta \leq 1$ olmak üzere $a$, $C$'den $\delta$-uzaksa, *her* $\pi$ için $(a, \pi)$ kelimesi kısıtların en az $\rho \, \delta$ oranını ihlal eder.
:::

$q$ ve $\rho$ sayıları algoritmaya aittir ve bütün devreler için aynıdır. Tanım $N$'yi, $R$'yi ve çalışma süresini sınırlamaz. Bir sınayıcıyı yalnızca sonlu bir listedeki devrelere uygularız. @fig:pcpg-tester, şimdi kuracağımız sınayıcının parçalarını gösterir.

::: figure fig:pcpg-tester {fig=d14-pcpg-tester width=0.95}
@lem:pcpg-tester içindeki sınayıcı. Her kısıt on bit okur: biri $a$ kelimesinde, dokuzu eklenen ispatta.
:::

::: lemma lem:pcpg-tester (On bitli bir sınayıcı) {lean="none: uses the linearity test and circuits, which are not in Mathlib"}
$q = 10$ bitli ve $\rho = \frac{1}{20}$ güçlü bir atama sınayıcısı vardır. $N$ ve $R$ sayıları yalnızca devrenin girdilerinin ve kapılarının sayılarına bağlıdır.
:::

::: proof
*Kuruluş.* $C$'nin $k$ girdisi ve $s_0$ kapısı olsun. $s_0 = 0$ ise kullanılmayan bir kapı ekleyin. @prop:pcpg-quadratic, $s = k + s_0$ değişkenli ve $m = s_0 + 1$ denklemli bir sistem verir ve ilk $k$ değişken girdinin bitleridir. Eklenen ispat, @sec:pcpg-exponential kısmındaki iki $f$ ve $g$ tablosundan oluşur, dolayısıyla $N = 2^s + 2^{s^2}$'dir.

$y, y', B, B', c$ paralarının ve bir $i \in \{1, \dots, k\}$ yerinin her seçimi için bir kısıt vardır, dolayısıyla $R = k \cdot 2^{2s + 2s^2 + m}$'dir. Kısıt, @sec:pcpg-exponential kısmındaki sekiz biti, $f(y + e_i)$ bitini ve $a_i$ bitini okur; burada $e_i$, $i$ yerinde tek bir $1$ olan kelimedir. Test 1-3 kabul ediyorsa ve şu koşul geçerliyse kabul eder:

4. *Girdi:* $f(y + e_i) + f(y) = a_i$.

*Madde 1.* $C(a) = 1$ olsun. Sistemin $a$ ile başlayan $z$ çözümünü ve dürüst tabloları alın. O zaman $f(y + e_i) + f(y) = z_i = a_i$ olur.

*Madde 2.* $a$, $C$'den $\delta$-uzak olsun ve herhangi tablolar alın. Düzgün dağılımla seçilen bir kısıtın paraları ve onlardan bağımsız olan $i$'si düzgün dağılımlıdır. @lem:pcpg-long-proof ispatındaki gibi, $\theta = \frac{1}{20}$ ile şu durumlar vardır.

- Tablolardan birinin doğrusal fonksiyonlara uzaklığı en az $\theta$'dır. O zaman Test 1 en az $\frac{1}{20}$ olasılıkla reddeder.
- Aksi hâlde $f$, $y \mapsto u \cdot y$'ye ve $g$, $B \mapsto w \cdot B$'ye yakındır. $w \neq u u^T$ ise ya da $u$ sistemin bir çözümü değilse Test 2 ya da Test 3 en az $\frac{1}{20}$ olasılıkla reddeder.
- Şimdi $u$ bir çözüm olsun. O zaman $C$, $(u_1, \dots, u_k)$ kelimesini kabul eder. Demek ki bütün $i$'lerin en az $\delta$ oranı için $a_i \neq u_i$'dir. @lem:pcpg-correct gereğince böyle her $i$ için en az $1 - 2 \theta$ olasılıkla $f(y + e_i) + f(y) = u_i$ olur. Test 4 en az $\frac{9}{10} \delta$ olasılıkla reddeder.

$C$ hiçbir kelimeyi kabul etmiyorsa son durum ortaya çıkmaz. $\delta \leq 1$ olduğundan olasılık bütün durumlarda en az $\frac{\delta}{20}$'dir.
:::

::: example ex:pcpg-tester-size (Küçük bir sınayıcının büyüklüğü)
$C$ bir VE kapısı olsun; o hâlde $k = 2$ ve $s_0 = 1$'dir. O zaman $s = 3$ ve $m = 2$ olur. Eklenen ispatın $2^3 + 2^9 = 520$ biti vardır. Kısıtların sayısı $2 \cdot 2^{6 + 18 + 2} = 134\,217\,728$'dir. İki girdili ve on kapılı bir devre için bu sayı $2^{324}$, yani $98$ basamaklı bir sayıdır. Üssün ana kısmı $2 s^2$'dir.
:::

## Her kısıt için iki köşe

Sonraki kısım iki köşe üzerinde kısıtlar ister. Adım, @ex:pcpg-formula-graph içindekiyle aynıdır. $\Sigma_0 = \{0, 1\}^{10}$, $1024$ harfli bir alfabe olsun. $C$ için kısıtlar listesinden $\Sigma_0$ üzerinde bir $T_C$ kısıt çizgesi yaparız.

- $(a, \pi)$'nin $k + N$ yerinin her biri için bir *bit köşesi* vardır. Harfinin ilk biti bu yerdeki bittir, öbür bitler göz ardı edilir.
- $R$ kısıtın her biri için bir *test köşesi* vardır. Harfi on cevabı önerir.
- Her kısıt için, test köşesinden on yerine giden on ayrıt vardır. Bir yer listede iki kez geçiyorsa iki paralel ayrıt vardır. Önerilen on cevap kısıt tarafından kabul ediliyorsa ve $h$ numaralı cevap yerdeki bitse, $h$ numaralı ayrıt sağlanır.

::: lemma lem:pcpg-tester-graph (Kısıt çizgesi olarak sınayıcı) {lean="none: uses circuits and constraint graphs, which are not in Mathlib"}
$T_C$ çizgesinin $10 R$ ayrıtı vardır ve ilmeği yoktur. $a \in \{0, 1\}^k$ olsun.

1. $C(a) = 1$ ise, hiçbir ayrıtı ihlal etmeyen ve ilk $k$ bit köşesinde $a$'nın bitlerini taşıyan bir atama vardır.
2. $a$, $C$'den $\delta$-uzaksa, ilk $k$ bit köşesinde $a$'nın bitlerini taşıyan her atama ayrıtların en az $\frac{\delta}{200}$ oranını ihlal eder.
:::

::: proof
Madde 1 için @lem:pcpg-tester içindeki eklenen ispatı ve gerçek cevapları alın. Madde 2 için atamanın bit köşelerindeki kelimesi $(a, \pi)$ olsun. En az $\frac{\delta}{20} R$ kısıt $(a, \pi)$'yi reddeder. Böyle bir kısıtın on ayrıtının hepsi sağlansaydı, önerilen cevaplar gerçek bitler olurdu ve kısıt onları kabul ederdi. Demek ki $10 R$ ayrıtın en az $\frac{\delta}{20} R$ tanesi ihlal edilir.
:::

::: check chk:pcpg-testers
1. Bir devre yalnızca $0000$ kelimesini kabul ediyor. $0011$ ondan ne kadar uzaktır ve $T_C$'nin ayrıtlarının en az ne kadarlık bir oranı ihlal edilir?
2. Bir devre bütün kelimeleri kabul ediyor. @def:pcpg-tester tanımının 2. maddesi ne ister?
3. Dört testten hangisi $a$ kelimesini okur?
:::
