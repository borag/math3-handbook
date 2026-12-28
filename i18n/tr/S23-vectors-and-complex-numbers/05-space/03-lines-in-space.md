---
title: Uzayda doğrular
source: content/S23-vectors-and-complex-numbers/05-space/03-lines-in-space.md
source_hash: "9961f38b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir uçak havalanır ve düz bir çizgi boyunca yükselir. Yerdeki bir kontrolör uçağın şimdiki yerini ve hızını biliyor ve uçağın beş dakika sonra nerede olacağını öğrenmek istiyor. Bu, Bölüm 4'teki geminin problemidir, yalnızca bir yükseklik eklenmiştir. Doğrunun vektör denklemi bunu uzayda da çözer. Ama uzayda iki doğru birbirine göre daha çok biçimde durabilir ve bir hava yolu, bir karayoluyla kesişmeden onun üzerinden geçebilir.

## Uzayda vektör denklemi

Bölüm 4'teki vektör denklemi düzlemden söz etmez. Bu yüzden uzayda değişmeden çalışır: $A$ noktasından geçen ve sıfırdan farklı bir $\mathbf{d}$ vektörü boyunca uzanan doğru, şu koşulu sağlayan noktaların kümesidir:
$$ \mathbf{r} = \mathbf{a} + t\mathbf{d}, \qquad t \text{ bir gerçek sayı}, $$
ama artık vektörlerin üç bileşeni vardır. Bileşenlerle yazılınca üç parametrik denklem verir:
$$ x = a_1 + t d_1, \qquad y = a_2 + t d_2, \qquad z = a_3 + t d_3. $$ {#eq:space-line}
Bölüm 4, Kısım 1'deki sonuçlar aynı ispatlarla geçerlidir. $A$ ve $B$ noktalarından geçen doğru $\mathbf{r} = \mathbf{a} + t(\mathbf{b} - \mathbf{a})$ doğrusudur. İki denklemin aynı doğruyu gösterme koşulu da tam olarak @prop:line-same-line önermesindeki gibidir. Bir doğrunun en yakın noktasını veren @prop:line-foot önermesi de uzayda geçerlidir. İspatı yalnızca iç çarpımları ve Pisagor bağıntısını kullanır.

::: example ex:space-line-two-points
$A = (3, 0, 1)$ ve $B = (1, 4, 3)$ noktalarından geçen doğrunun doğrultusu $\mathbf{d} = \mathbf{b} - \mathbf{a} = (-2, 4, 2)$ olduğundan denklemi şudur:
$$ \mathbf{r} = (3, 0, 1) + t(-2, 4, 2). $$
$t = \tfrac{1}{2}$ değeri $M = (2, 2, 2)$ orta noktasını verir. $(5, -4, 0)$ noktası doğru üzerinde mi? $x = 5$ koşulundan $t = -1$ buluruz, sonra $y = -4$ ve $z = -1$ olur. Üçüncü sayı $0$ değildir, yani nokta doğru üzerinde değildir. Uzayda bir denklem $t$'yi belirler ve diğer iki denklemin de buna uyması gerekir.
:::

@fig:space-line doğruyu, zemindeki gölgesiyle birlikte gösteriyor. Gölge gözün işini kolaylaştırır: doğrunun bir noktası, gölgesinin tam üstünde, $z$ yüksekliğindedir.

::: figure fig:space-line {fig=s23-space-line width=0.55}
$A = (3, 0, 1)$ ve $B = (1, 4, 3)$ noktalarından geçen doğru ve orta nokta $M = (2, 2, 2)$. Doğrunun zemindeki gölgesi ve kesik çizgili düşey doğru parçaları her noktanın yüksekliğini gösterir.
:::

Uzayda bir doğrunun $n_1 x + n_2 y + n_3 z = c$ biçiminde bir denklemi yoktur. Böyle bir denklem, @sec:planes kısmında göreceğiniz gibi, bir düzlemi gösterir. Bir doğru için bu denklemlerden iki tane gerekir.

## Uzayda iki doğru

Bir sınıfta, ön duvarla tavanın buluştuğu ayrıt ile arka köşede zeminden tavana uzanan bir ayrıt kesişmez. Paralel de değildir: biri yataydır, öbürü düşeydir. Böyle doğrular düzlemde yoktur.

::: definition def:skew-lines (Aykırı doğrular)
Uzayda paralel olmayan ve ortak noktası bulunmayan iki doğruya **aykırı doğrular** denir.
:::

::: lean def:skew-lines
:::

::: theorem thm:space-two-lines (Uzayda iki doğru)
Uzayda $\ell$, $\mathbf{r} = \mathbf{a} + t\mathbf{d}$ doğrusu ve $m$, $\mathbf{r} = \mathbf{b} + s\mathbf{e}$ doğrusu olsun. Aşağıdakilerden tek biri geçerlidir.

(a) Doğrular tek bir noktada kesişir. O zaman $\mathbf{d}$ ve $\mathbf{e}$ paralel değildir.

(b) Doğrular paraleldir: $\mathbf{d}$ ve $\mathbf{e}$ paraleldir ve doğrular ya aynı doğrudur ya da ortak noktaları yoktur.

(c) Doğrular aykırıdır.
:::

::: proof
$\mathbf{d}$ ve $\mathbf{e}$ paralelse, @thm:lines-meet-plane teoreminin (b) maddesinin ispatı, bileşen kullanmadığı için, kelimesi kelimesine geçerlidir. Bu, (b) durumunu verir.

Şimdi $\mathbf{d}$ ve $\mathbf{e}$ paralel olmasın. Doğruların birbirinden farklı iki ortak noktası $P$ ve $Q$ olduğunu varsayalım. O zaman $P$ ve $Q$, $\ell$ üzerinde olduğundan $\overrightarrow{PQ}$, $\mathbf{d}$'nin bir katıdır. $m$ üzerinde de olduklarından $\mathbf{e}$'nin bir katıdır. $\mathbf{d}$'nin ve $\mathbf{e}$'nin sıfırdan farklı birer katı birbirine eşit olsaydı $\mathbf{d}$ ve $\mathbf{e}$ paralel olurdu. Yani doğruların en fazla bir ortak noktası vardır. Bir tane varsa (a) durumundayız. Hiç yoksa doğrular aykırıdır, bu da (c) durumudur. Üç durum, tanımları gereği birbirini dışlar.
:::

::: lean thm:space-two-lines
:::

Yukarıdaki kutu, teoremi Lean ispat yardımcısının ifade ettiği biçimde gösterir.

@fig:space-skew üç durumu bir küpün ayrıtlarıyla gösteriyor. Uzayda aykırı doğrular en sık görülen durumdur. Rastgele iki doğru seçerseniz neredeyse her zaman aykırı olurlar.

::: figure fig:space-skew {fig=s23-space-skew width=0.95}
Bir küpün bir ayrıtı boyunca uzanan $\ell$ doğrusu ve başka bir ayrıt boyunca uzanan ikinci bir $m$ doğrusu. (a) $m$, $\ell$ ile bir köşede kesişir. (b) $m$, $\ell$'ye paraleldir. (c) $m$, $\ell$'ye paralel değildir ve onu kesmez: doğrular aykırıdır.
:::

Hangi durumun geçerli olduğuna karar vermek için önce doğrultuları karşılaştırın. Paralel değillerse $\mathbf{a} + t\mathbf{d} = \mathbf{b} + s\mathbf{e}$ denklemini çözün. Bu, $t$ ve $s$ olmak üzere iki bilinmeyenli üç denklemdir. İkisini çözün ve üçüncüyü kontrol edin.

::: example ex:space-meet-or-skew
$\ell$, $\mathbf{r} = (1, 2, 0) + t(1, -1, 2)$ ve $m$, $\mathbf{r} = (2, 0, 1) + s(0, 1, 1)$ olsun. Doğrultular paralel değildir. Denklemler şunlardır:
$$ 1 + t = 2, \qquad 2 - t = s, \qquad 2t = 1 + s. $$
İlk ikisi $t = 1$ ve $s = 1$ verir. Üçüncü denklem de sağlanır: $2 = 2$. Yani doğrular $(2, 1, 2)$ noktasında kesişir.

Şimdi $m$'yi bir birim aşağı öteleyin: $\mathbf{r} = (2, 0, 0) + s(0, 1, 1)$. İlk iki denklem yine $t = 1$ ve $s = 1$ verir ama üçüncüsü $2 = 1$ olur. Yani doğruların ortak noktası yoktur ve doğrular aykırıdır.
:::

::: pitfall pit:space-not-parallel (Kesişmeyen doğrular paralel olmak zorunda değildir)
Düzlemde ortak noktası olmayan iki doğru paraleldir. Uzayda bu yanlıştır, @fig:space-skew (c) içindeki resme bakın. Uzayda iki doğrunun paralel olduğunu ispatlamak için doğrultu vektörlerinin paralel olduğunu gösterin. Kesiştiklerini ispatlamak için ortak noktayı bulun ve üç denklemin hepsinde kontrol edin.
:::

::: check chk:lines-in-space
1. $(1, 0, 2)$ ve $(3, 1, -1)$ noktalarından geçen doğrunun bir vektör denklemini yazın. $(7, 3, -7)$ noktası bu doğru üzerinde mi?
2. $\mathbf{r} = t(1, 2, 3)$ ve $\mathbf{r} = (1, 0, 0) + s(-2, -4, -6)$ doğruları aynı mı, paralel mi, kesişen mi, aykırı mı?
3. Birim küpün aykırı doğrular üzerinde bulunan iki ayrıtını, uç noktalarıyla belirterek söyleyin.
:::
