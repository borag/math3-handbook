---
title: Alıştırmalar
source: content/F5-computability/02-turing-machines/exercises.md
source_hash: "2bf7e7b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:turm-succ-trace {level=1}
@eq:turm-succ ile verilen Succ makinesini $111$ ve $1000$ girdileri üzerinde çalıştırın. Her çalışmayı $u\,q\,v$ biçimindeki konfigürasyonların bir listesi olarak yazın ve adım sayısını @prop:turm-binary-successor ile kontrol edin.
:::

::: exercise exr:turm-erase {level=1}
Erase makinesinin satırları $q_0, 0 \mapsto \sqcup, \mathrm{R}, q_0$, $q_0, 1 \mapsto \sqcup, \mathrm{R}, q_0$ ve $q_0, \sqcup \mapsto \sqcup, \mathrm{R}, h$ biçimindedir. Bu makine @def:turm-computable anlamında hangi $\{ 0, 1 \}^* \to \{ 0, 1 \}^*$ fonksiyonunu hesaplar? Uzunluğu $n$ olan bir kelime üzerinde kaç adım atar?
:::

::: exercise exr:turm-add-proof {level=2}
@fig:turm-trace içindeki resimde verilen Add makinesinin $1^x \sqcup 1^y$ girdisi üzerinde $2x + 2y + 4$ adım sonra durduğunu, kafanın bulunduğu hücreden itibaren $1^{x + y}$ bıraktığını ve diğer bütün hücrelerin boş olduğunu ispatlayın. Girdinin tek bir boş hücre olduğu $x = y = 0$ durumunu da ele alın.
:::

::: exercise exr:turm-shift {level=2}
$\{ 0, 1 \}$ üzerinde, $w = a_0 \cdots a_{n - 1}$ kelimesini bir hücre sağa kaydıran bir makine yazın. Makine $0$ numaralı hücreye boşluk, $j + 1$ numaralı hücreye $a_j$ yazmalı ve kafa $1$ numaralı hücredeyken durmalıdır. Adımlarını sayın. @alg:turm-from-regm algoritmasının $\mathrm{inc}$ için kullandığı kaydırma budur.
:::

::: exercise exr:turm-copy-count {level=2}
@fig:turm-copy içindeki resimde verilen Copy makinesinin, uzunluğu $n$ olan bir $w$ kelimesi üzerinde $2(n + 1)^2$ adım sonra durduğunu, şeritte $w \sqcup w$ bıraktığını ve kafanın $0$ numaralı hücrede olduğunu ispatlayın. Bir simge taşıyan döngünün bir turunu sayın, sonra son yürüyüşü sayın.
:::

::: exercise exr:turm-unary-binary {level=2}
1. $1^x$ kelimesini $x$ sayısının ikili kelimesine çeviren bir makine yazın. $x = 0$ için sonuç $0$ olsun. Bir yol: girdinin soluna bir ikili sayaç koyun ve sildiğiniz her $1$ için sayaç üzerinde Succ çalıştırın.
2. $x$ sayısının ikili kelimesini yeniden $1^x$ kelimesine çeviren bir makine yazın.
3. $\mathbb{N}$ üzerindeki bir kısmi fonksiyonun ancak ve ancak ikili gösterimde Turing hesaplanabilirse birli gösterimde Turing hesaplanabilir olduğu sonucunu çıkarın.
:::

::: exercise exr:turm-anbn {level=2}
$\{ a, b \}$ üzerinde $\{ a^n b^n : n \ge 0 \}$ kümesine, Pal makinesinde olduğu gibi $1$ veya $0$ cevabıyla karar veren bir makine yazın. Doğru olduğunu ispatlayın ve $a^n b^n$ girdisinde adım sayısının $n^2$ mertebesinde olduğunu gösterin. Paketteki AnBn makinesi $2n^2 + 3n + 2$ adım atar. Bunu kendi makinenizde ya da paketle kontrol edin.
:::

::: exercise exr:turm-bounded-space {level=2}
$M$ bir makine, $w$ uzunluğu $n$ olan bir kelime olsun. $M$'nin $w$ üzerindeki çalışmasında kafanın $-c, \dots, n + c$ hücrelerinin dışına hiç çıkmadığını varsayın.

1. Çalışmanın ya en çok $|Q| \cdot (n + 2c + 1) \cdot |\Gamma|^{n + 2c + 1}$ adımda durduğunu ya da hiç durmadığını gösterin.
2. Verilen hücrelerin içinde kalan bir çalışmanın durup durmadığına karar verilebileceğini çıkarın. Bu neden her çalışmanın durup durmadığına karar vermez?
:::

::: exercise exr:turm-regm-input {level=2}
@thm:turm-regm-simulates teoremindeki gibi $d = 2$ alın; $\sqcup$ için $0$ basamağını, $1$ için $1$ basamağını kullanın.

1. Add makinesinin $2, 1$ girdisi, yani $11 \sqcup 1$ kelimesi üzerindeki başlangıcı için $L$ ve $R$ değerlerini hesaplayın.
2. Add makinesinin ilk üç adımını $L$ ve $R$ üzerinde @eq:turm-move-numbers eşitlikleriyle uygulayın ve her ikiliyi @fig:turm-trace içindeki resimdeki şeritle kontrol edin.
:::

::: exercise exr:turm-two-tapes-copy {level=2}
İki şeritli, $w$ kelimesini birinci şeritte $O(n)$ adımda $w \sqcup w$ kelimesine çeviren bir makine yazın. Burada $n = |w|$. Bu makinenin tek şeritteki simülasyonunun adımlarını @eq:turm-square-bound sınırıyla sınırlayın ve Copy makinesinin $2(n + 1)^2$ adımıyla karşılaştırın.
:::

::: exercise exr:turm-beaver-bounds {level=2}
1. Her $n \ge 1$ için, $n$ durumlu, boş şerit üzerinde $n$ adım sonra duran ve $n$ tane $1$ bırakan bir makine yazın. $\Sigma(n) \ge n$ ve $S(n) \ge n$ olduğunu çıkarın.
2. $S(n + 1) \ge S(n) + 1$ olduğunu gösterin.
:::

::: exercise exr:turm-two-symbols-proof {level=3}
Turing hesaplanabilir her $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonunun, şerit alfabesi $\{ \sqcup, 1 \}$ olan bir makineyle hesaplandığını ispatlayın. @thm:turm-equivalence teoremini kullanın ve bir yazmaç programını @alg:turm-from-regm algoritmasındaki gibi derleyin. Ancak $R_i$ yazmacını $1^{r_i + 1}$ bloğu olarak tutun, iki blok arasında tek bir boş hücre bırakın ve $\$$ ya da $\#$ kullanmayın.

1. Makine yazmaçların sonunu nasıl bulur, $\mathrm{inc}$ ve $\mathrm{dec}$ işlemlerini nasıl yapar?
2. Bazı $x_i$ değerleri $0$ olabildiğinden iki boş hücre yan yana gelebilir. Makine blokları $1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$ girdisinden nasıl kurar?
:::

::: exercise exr:turm-simulates-regm-steps {level=3}
$P$, $R_0, \dots, R_m$ yazmaçlarına sahip ve $x_1, \dots, x_k$ girdisi üzerindeki çalışması $t$ adım sonra duran bir program olsun. @alg:turm-from-regm algoritmasındaki $M_P$ makinesinin şeridinde boş olmayan simge sayısının hiçbir zaman $x_1 + \cdots + x_k + t + m + 2$ değerini aşmadığını ve $M_P$'nin durana kadar attığı adım sayısının $(t + 1)(x_1 + \cdots + x_k + t + m + 1)$ mertebesinde olduğunu gösterin.
:::

::: exercise exr:turm-minsky {level=3}
@prop:turm-two-counters ispatını tamamlayın.

1. $A$ yazmacını $p$ ile çarpan makroyu bir geçici $B$ yazmacıyla yazın. “$p$, $A$'yı bölüyorsa $A$'yı $p$'ye bölüp devam et; bölmüyorsa $A$'yı değiştirmeden $k$. satıra git” makrosunu yazın. Kalanı bir yazmaçta değil, satır numarasında tutun.
2. $R_0, \dots, R_m$ yazmaçlı bir programı, taslaktaki gibi iki yazmaçlı bir programa çevirin ve adımlar üzerinde tümevarımla bu programın bir yazmacında $N = 2^{r_0} 3^{r_1} \cdots p_m^{r_m}$ sayısını tuttuğunu ispatlayın.
3. $2^x$ sayısını $3^x$ sayısına çeviren başlangıcı ve $N$ sayısını $2^{r_0}$ sayısına çeviren sonu yazın.
:::

::: exercise exr:turm-turing1937 {level=4 source=turing1937}
Turing'in makalesinin [@turing1937] 1'den 3'e kadar olan kısımlarını okuyun.

1. Turing'in ilk makinesi boş şeride $0 \sqcup 1 \sqcup 0 \sqcup 1 \cdots$ yazar ve hiç durmaz. Tablosunu @def:turm-machine biçiminde yazın ve uzay-zaman diyagramının ilk satırlarını çizin.
2. Turing simgeleri yalnızca bir hücre atlayarak, yani “F-karelerine” yazar ve aradaki hücreleri işaretler için kullanır. Neden? Bu bölümdeki hangi makine işaretleri aynı biçimde kullanır?
3. Turing, sonsuz sayıda $0$ ve $1$ yazan makineye dairesiz der. İkili basamaklarını dairesiz bir makinenin yazdığı gerçek sayıya da hesaplanabilir der. Bu bölümde bir makine durarak bir değer hesaplar. $1^n$ girdisinden $n$. basamağı hesaplayan bu bölümdeki bir makineyi Turing anlamında dairesiz bir makineye nasıl çevireceğinizi ve tersini gösterin. Turing'in yazdığı bir basamağı bir daha silmediğini kullanın.
:::

::: exercise exr:turm-minsky1961 {level=4 source=minsky1961}
Minsky'nin Post'un etiket problemi hakkındaki makalesini [@minsky1961] okuyun.

1. İki sayacın her Turing makinesini simüle ettiğini söyleyen ifadeyi bulun ve kodlamasını @prop:turm-two-counters önermesindeki kodlamayla karşılaştırın.
2. Minsky bu sonucu etiket probleminin çözülemez olduğunu göstermek için kullanır. Etiket problemini yazın ve durma probleminden bir indirgemenin ne yapması gerektiğini söyleyin. Bölüm 7 bu tür indirgemeleri tanımlar.
:::

::: exercise exr:turm-compute {level=2 compute=true}
`examples` dizininden `go test ./F5/tm` ile çalıştırılan `examples/F5/tm` Go paketini ya da kendi simülatörünüzü kullanın.

1. @sec:turm-machine kısmında verilen Add adım sayılarını ve @sec:turm-examples kısmında verilen Succ, Copy ve Pal adım sayılarını, uzunluğu en çok $10$ olan bütün kelimeler üzerinde kontrol edin.
2. $n = 1, 2, 3$ için `Search(n, 50)` çalıştırın ve @sec:turm-busy-beaver kısmındaki alt sınırları kontrol edin. Şampiyonları çalıştırın ve uzay-zaman diyagramlarını `Diagram` ile çizin.
3. Mult programını `FromRegm` ile derleyin, durum sayısını ve birkaç girdi üzerindeki adım sayısını sayın ve Bölüm 1'deki Mult adımlarıyla karşılaştırın.
:::

::: exercise exr:turm-lean {level=2 lean=true}
Mathlib şeritleri `Turing.Tape Γ`, yönleri `Turing.Dir`, hareketleri `Turing.Tape.move` olarak tanımlar. Lean'de, önce sola sonra sağa gitmenin aynı şeridi verdiğini `Turing.Tape.move_left_right` lemmasıyla, önce sağa sonra sola gitmenin de aynı şeridi verdiğini ispatlayın. `Turing.Tape` ile @def:turm-configuration tanımındaki şeritleri karşılaştırın: kafa nerede, boşluk nerede?
:::

::: lean exr:turm-lean
:::
